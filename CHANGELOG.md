# Changelog

All notable changes to this project are listed here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow
[Semantic Versioning](https://semver.org/). Each release's spec version (`10000*MAJOR + 100*MINOR + PATCH`) is the
`version_key` the validator sets weights with.

## [Unreleased]

### Changed

- The README's module table names the validators' judge prompt as `judge_prompt_1.3f.md` (it named 1.3b) and lists
  the modules it was missing: `answers.py`, `style.py`, `archive.py`, `self_review.py`, `miner_bundle.py` and
  `auto_update.py`. Its OpenRouter example uses the default judge, `--judge 1.3f` (it used 1.3b), and
  `judge.for_validator`'s docstring says what it accepts: any released judge that is not a `-tools` one.

## [0.6.32] - 2026-12-01

### Changed

- **A repeat-served honest miss earns 0.25 weight points.** An improvement try that ends as an honest miss (not
  judged a level higher, failed the Watt gate, timed out: `scoring.HONEST_MISSES`) on a device the same hotkey had
  already tried before earns 0.25 weight points (`improvement_repeat_miss` in `constants.points`, `parts.repeat`).
  The rating is unchanged: an honest miss is still not counted in it. Being served a device again is the network's
  choice, not the miner's. The first try on a device never earns it, a repeat that passes scores as any pass, and a
  copy, a refused workspace or a reject never earns it. Each outcome records `repeat` when the ledger adds it and
  publishes it; outcomes already in the ledger are marked at the validator's next start, so the rule reaches the
  tries of the last 7 days. A report published before this release has no `repeat` in its rows and recomputes as
  it was made.

## [0.6.31] - 2026-11-30

### Changed

- **An honest miss on an improvement try no longer lowers the rating.** An improvement try that ends
  `improvement_failed` because it was not judged a level higher, failed the Watt gate or timed out is left out of
  the rating's sum and count (`scoring.HONEST_MISSES`, `scoring.rated`). A copy and a try the platform refused
  still count at 0, as does a client job that was not delivered. Weight points are unchanged (a failed try is
  worth 0 either way), and there is no limit on tries. Reports publish the excluded kinds in
  `constants.rating.uncounted_improvement_failures`; `cadmind-recompute` reads a report without them as before
  (every failed try counted), so older reports still recompute exactly. The stats pages' `rating.counted` follows
  the same rule.

## [0.6.30] - 2026-11-29

### Added

- **The weight ramp**: weights move from equal among the launch cohort to the formula, linearly over 14 days after the lanes first open.
  The first opening of the lanes under the launch rule freezes the launch cohort (the hotkeys the launch rule
  weighted then) and starts a ramp: every hourly vector is `(1 - p) * E + p * F`, E equal among the cohort members
  still admitted, registered and reachable, F the formula of section 5, each normalised to sum 1, and `p` linear
  from 0 to 1 over the ramp's days. A hotkey admitted after the opening is never in E. If F weights nobody the
  vector is E. `--weight-ramp-days N` (default 14, 0: the formula at once) is saved and kept like `lanes_open`;
  `GET`/`POST /v1/operator/weight_ramp {days?, end?, restart?}` and `cadmind-einstein-operator weight-ramp` read
  and set it. Closing and reopening the lanes does not restart it; `restart` (lanes closed only) does.
- Every hourly report publishes `ramp: {from_ms, days, p, cohort, equal, formula}` (null when not ramping) and
  its `rule` names it; `cadmind-recompute` recomputes `p`, both parts and the blend from the report. The public
  leaderboard (`GET /v1/stats/network`) carries `ramp: {from_ms, days, p}` of the current vector (no hotkeys).

## [0.6.29] - 2026-11-29

The package version is 0.6.29 (spec version 629). Nothing in the scoring, the judge or the weights changed: this release carries the reference miner's prompt and the miner guide for change requests to sub-projects to miners, whose auto-update follows release tags.

### Changed

- **One change request per part.** An assembly may now ask a change of several of its parts in one round, one request
  each, never two on the same part; each is checked with only that part imported. A part's fault is never got round
  with an Assumed hold or a decision that accepts it. The reference miner's prompt and the miner guide say so.
- Docs and deploy examples name the live network: Bittensor mainnet (`finney`), subnet 42. The testnet row and the
  "netuid to be announced" roadmap item are gone; the systemd, pm2 and Docker examples default to `finney` and 42.

## [0.6.28] - 2026-11-27

The package version is 0.6.28 (spec version 628). Nothing in the scoring, the judge or the weights changed: this release carries the miner guide and the reference miner's prompt for the client's own 3D files to miners, whose auto-update follows release tags.

### Added

- **The client's own 3D files.** A client may attach a STEP, STL or 3MF of a part they already have to a brief or
  a change. The miner guide says where the file is (`brief/model-*`, with its statement), that it is measured with
  Watt and never downloaded, viewed or copied, how a change to that part is rebuilt and held within 0.5 mm of the
  file (0.1 mm for a STEP), and what to do with an STL that is too coarse or states no unit. The reference miner's prompt adds the same
  rules when the brief names such a file. A bundle never holds the files: our validator's `bundle.json` lists
  them (`models`), and `read_bundle` reads a manifest with that listing as one without. What the manifest states of
  a part built again from one (`models_rebuilt`; `models_measured` when present, both optional) is added to the fact
  sheet as plain lines (`client_files`). The judge's prompt, schemas, scoring, version and digest are unchanged.

## [0.6.27] - 2026-11-26

The package version is 0.6.27 (spec version 627): the scoring rule changed, and `cadmind-recompute` checks a report
only with the version that made it.

### Added

- **Two values per event, and dated point changes.** Every outcome is read as one event worth **rating points** (a
  miner's standing) and **weight points** (its pay); the table is `scoring.POINTS`, published in every report's
  `constants`. On a client job the two are the points of before (0.5 delivered, 1 downloaded or rated 3 to 5
  stars, 0 rated 1 to 2 stars or refunded for quality, 0 failed). A change of points is **dated when it happens**
  and derived from the outcome's facts and its dated signals (`scoring.changes_of`); nothing new is stored.
- **The rating.** The rating points of a miner's jobs that ended in the last 7 days over their number, fewer than 10
  jobs counted as 10 (the missing ones 0). At or above 0.4 it reads `production`, below it `improvement`. It is
  published in the hourly report (`rating`, `lane`), on `work` (`lane`, `rating`, `threshold`), in the miner stats
  and on the public leaderboard. **With the lanes closed it decides nothing.**
- **The hourly report** adds `changes` (every dated change of the window), `rating`, `record` (the router's number
  while the lanes are closed), `lane` (per eligible hotkey), `lanes_open`, and per job `w`, `lane`, `device`,
  `levels` and `parts.event`; `constants` carries the whole rule. Its `jobs` are those that ended in the window or
  had a change dated in it. `cadmind-recompute` rebuilds the points, the changes, the ratings, the weights and the
  vector from a report alone and lists any difference (`differences`).
- **Miner stats** (`POST /v1/miners/stats`, `GET /v1/stats/miners`): `lane`, `lanes_open`, `rating` (value,
  threshold, distance, the counted jobs and the padding), `weight` (points, share, rule), `changes` (30 days, newest
  first) and `improvement`. `formula.text` is the events table. `GET /v1/stats/network` adds `lane`, `rating`,
  `improvements_accepted_7d` and `improvements_accepted` per miner, and `lanes_open` and `launch_equal`.
- **Open lanes, built and off** (`DESIGN.md` section 14). A saved switch, `lanes_open`: `--lanes-open on|off`,
  `cadmind-einstein-operator lanes-open on|off|status`, `GET`/`POST /v1/operator/lanes_open`. Opening the lanes
  turns the launch rule off in the same act, and the launch rule cannot be turned on while they are open (`409`).
  With the lanes open:
  - client jobs go to the **production lane** (rating 0.4 or more): best rating first, ties to the longest wait,
    one job in five to the longest wait (a persisted counter), a `priority` claim to the best rating outside that
    rule; while no approved miner seen polling in the last 10 minutes has a production rating, to the
    highest-rated free approved miner, with an alert at most hourly;
  - the other approved miners are served **improvement jobs**: a delivered device a judge scored low, forked for
    the miner with a read-only copy beside it and the judge's notes. The miner may reject the device before it accepts the
    job (final for that miner and device, never counted; `409` once accepted). The result is gated as any job, then judged beside the delivered
    version, and only a result at least one level higher is offered to the client. A judged improvement is worth
    0.5 rating points and 0.25 weight points while its offer is pending, 1 and 1 once accepted, 0 after "try
    again", and keeps its pending value after "not interested" or a withdrawal;
  - `POST /v1/signals` takes the answer to an offer (`accepted`, `try_again`, `not_interested`, `withdrawn`), with
    the try's id as `job`;
  - the entry test is retired (`POST /v1/miners/admission` answers `{admitted: true, retired: true, lane, rating}`)
    and the weights are made over every approved, keyed, unblocked hotkey.
- **Reference miner: improvement jobs.** `cadmind-einstein-miner` builds an improvement job like any job, telling
  its agent what the workspace holds, where the delivered version is and what the judge said of it; it accepts
  every device it is served, and an agent that gives up has its try submitted as it stands. It logs its lane and rating whenever they change, and goes on without an entry
  test when the validator says the test is retired.

### Changed

- **A miner's weight follows dated changes.** It was the sum of the current points of the jobs that ended in the
  last 7 days; it is the sum of the weight-point changes dated in the last 7 days, whatever the job's age, never
  below zero. A reaction that arrives after its job left the window is now paid, in the week it arrives; a late low
  rating takes points away the same way. Under the launch rule (equal weights) the vector is unchanged.
- **Outcomes are kept 180 days** from their end (they were dropped after 7), so a late signal finds its job. A
  signal on a job delivered before this release's first week still answers 404: its outcome was already dropped.
- A claim's `priority` is stored with the job (read only while the lanes are open).
- The hourly report's `votes` still covers the window's jobs only.

### Removed

- **Practice jobs.** `POST /v1/practice` and `GET /v1/practice` answer `410` (`code: practice_retired`);
  `cadmind-einstein practice` and `cadmind-einstein-miner practice` are gone, with the reference miner's second
  builder and its `practice` state directory. `--practice-per-day` is still accepted and ignored. A `work` answer
  no longer carries `practice_job`. The platform routes the validator called for practice are replaced by the
  improvement routes (`/api/engine/einstein/improvement/...`), and the review bundle audience `practice` is now
  `compare`.
- `--setup` and a submit's `setup` stay as a free label kept with the attempt; nothing is grouped by it.

## [0.6.26] - 2026-11-23

### Fixed

- **The miner stats answer reads the votes once.** `GET /v1/stats/miners` read every vote once per delivered job, about
  20 s per miner on the mainnet store, so the platform's 10 s call timed out and miners saw "validator unreachable".
  `Reviewer.votes_by_job()` groups the votes from one read; the answer is unchanged.

## [0.6.25] - 2026-11-19

### Changed

- **Every sub-device contract states the whole device's mass** (`budget carried_mass`); a contract without it is
  refused. A sub-device delivered before this was built to a contract with none, so once its main project's record
  states one it no longer meets its contract: **legacy split parts are rebuilt at their next assembly**.
- **A part is rebuilt only when it fails its record's contract.** `watt status` reports each part's
  `contract_verdict` (`same`, `kept`, `stale`); a brief-only change of the main project, or a contract change the part
  still meets, keeps it. The reference miner never adds revision notes to a part's brief.
- **A main project runs its sub-devices by itself by default.** A sub-device round is started again only when its
  delivered version fails what the main project now requires (a changed contract it fails, or an answer of the
  client's it does not record): never for a brief-only change. A sub-device whose guard did not finish within the
  validator's budget at every try is not started again automatically.
- **One answer register for the whole device.** Every round of a device with parts gets
  `brief/answers-<date>-<HHMMSS>.toml`: every answer the client gave, wherever they gave it, with the sub-device that
  owns its decision. Its own answers also arrive as answer files to record; the others are context. The reference miner
  never asks them again, and asks a revision of a sub-device whose imported version does not record its answer.
- The reference miner keeps a lead a sub-device publishes clear of the main project's bodies where it is held.
- **A guard that runs out of time is said by code.** A round whose guard did not finish within the validator's time
  carries `gate_code = "guard_timeout"` in its result: the platform does not start it again by itself.

### Fixed

- **A revision whose source workspace is busy waits instead of ending.** A revision's grant forks the delivered
  workspace, and the platform may still have a run going on it after the delivery. Watt refused that fork after two
  minutes, and the validator counted each refusal as one that can never succeed, so three of them ended the client's
  revision "didn't finish". A busy refusal (Watt's code `workspace_busy`, a 409 the platform answers as `busy`, or
  the refusal's words where it carries no code) is now a wait: the grant is offered again after 30 s, doubling up to
  2 minutes, until the job's own deadline from its claim, and never counted toward the three. A source still busy at
  that deadline ends the job "didn't finish", not charged, nobody scored. A refusal that can never succeed still ends
  the job at its third.

## [0.6.24] - 2026-11-19

### Added

- The validator sends each vote of its own to the platform (`POST /api/engine/einstein/jobs/{job}/vote`: the 0-3 score
  the vote's value came from, that value, how many votes stand on the job, the judge's version), the votes it already
  holds included. The platform shows the scores averaged per gallery category and gates nothing with them; the vote
  still has no role in scores, weights or routing.

## [0.6.23] - 2026-11-19

### Changed

- **A failed gate run names what failed.** The verdict names, in order: the run's limit; the errors its report found
  (their codes and the first few found lines, cut short; the codes also in the verdict's `cause.codes`); the guard's
  survivors; and only then that the mutation guard did not pass. A report error was said to be a guard failure before.
- **The gate's run budget follows the miner's own run.** The validator gives its guard run (and the files-only report
  on a full record) the larger of `--gate-run-s` and 1.5 times the miner's longest `report --mutate` on the same
  digest, capped by the new `--gate-run-max-s` (default 7200 s). A run stopped at Watt's own wall fails at once instead
  of being run again at the same budget; a run that ran out of the validator's own budget is retried once at the cap.
- **The reference miner wires a split at its stand-ins.** Its prompt says that each crossing between sub-devices is
  wired on the stand-ins (a net per contact, a cable of its own); that a required electrical interface states its
  signal, voltage and, carrying power, current; that a published member stays Unused only when its contract marks it
  spare; and that a sub-device's contacts work across the voltage its contract gives and draw no more than it allows.

## [0.6.22] - 2026-11-18

### Added

- **The reference miner checks `watt status` at `DONE`.** An agent that ends with `DONE` on a workspace `watt status`
  does not call deliverable, with at least 5 minutes left, is sent back once with its stage and what to run (`watt
  check` for errors; `watt test` or the final `report` with mutate otherwise), and the corrected run's `DONE` is the one
  submitted. A certain gate failure becomes a fixable one. Asked by a miner.

## [0.6.21] - 2026-11-17

### Changed

- **Judge `cadmind-judge/1.3f`: a precise fit is not met on a guess.** 1.3f is 1.3e's prompt plus one rule: the fact
  sheet's `fit` says, for each named product in the client's world, how many of its sizes and places were `measured`
  (read off the product's own drawing or 3D model), `cited`, the `client`'s or `guessed`, the guessed ones by name, and
  which fetched product models were never measured. A line about a precise fit to the client's product is never `ok` on
  the fact sheet's word while the values it depends on are guessed: it is ruled from the pictures and that provenance,
  `fails` or `cannot_tell` by the existing rules. Its own prompt, `judge_prompt_1.3f.md`; 1.3e's prompt and digest are
  unchanged (now pinned in the tests), and `--judge 1.3e` is still accepted. 1.3f is the default for the validators'
  vote and the miner's self-review.

## [0.6.20] - 2026-11-17

### Added

- **The operator can void a wrong copy verdict.** `POST /v1/operator/void {job, reason, kind: "copy"}`
  (`cadmind-einstein-operator void JOB --kind copy --reason ...`): the job's copy verdicts count for nothing, and
  each is taken out of its miner's copy count (the abuse policy and the stats), as a voided rejection is. Without
  `kind` it voids rejections, as before.

## [0.6.19] - 2026-11-16

### Fixed

- **A sweep of a miner's grants closes only one job's, and only this validator's.** The sweeps after a restart
  mid-grant, at a quota refusal and when a job ends froze every open job workspace of the miner -- another
  validator's grants to it included. Each is now job-scoped (the platform's `keys/disable {hotkey, job, keep}`):
  that job's open grants to the miner made by this operator, the attempts live here kept. At a quota refusal it
  closes the jobs the miner holds no live work on here: those whose grant to it may have been made with the answer
  lost (a restart, a timeout, a gateway error, remembered per miner), then the open jobs, 20 at most. Only a
  platform that does not take a job-scoped close (it answers without `job`, or 400/422) gets the whole-hotkey
  close, and only while the miner holds no live work here; the validator logs that once. A grant answered
  `existing` (the platform's open workspace of the same job for the same miner, its answer lost before) is used
  as the attempt's workspace; one that is an earlier attempt's is frozen and the job offered again. A grant
  refused `seed_not_found` is permanent (a bare 404 from an older platform still is).
- **A refused grant no longer loops.** A grant the platform refused put the job straight back in the queue,
  silently, and the next tick picked the same miner again: a miner at its quota of open job workspaces (429
  `miner_job_quota`) or a revision whose seed workspace was gone (404) was asked about 30 times a minute for hours,
  which spent the validator's own per-minute rate and starved its judging (the gate's retries got 429 in turn).
  Now a refusal about the miner (`miner_job_quota`, `hotkey_network`; `agent_suspended` and `miner_not_linked` as
  before) holds that miner off for 10 minutes and the job goes to another miner on the next tick; a refusal about
  the job backs that job off (30 s, doubling to 10 minutes, persisted); one that can never succeed (400, 404 or 410
  not about the miner) ends the job "didn't finish" at its third, not charged, nobody scored, the platform told
  with the reason. Grant calls are bounded to 12 a minute, all jobs together (`Desk(grant_per_min=...)`), and none
  is made for a minute after a 429 on the validator's own rate. Each refusal kind (a job's or a miner's platform
  code) is logged at its first occurrence, then at most every 10 minutes with the count since.
- **A grant lost to a restart no longer holds a miner's place.** A restart while a grant was in flight re-queued
  the job, and the workspace the platform had made -- its id never learned -- stayed open, holding one of the
  miner's two open job workspaces; granted the same job again, the miner reached its quota and every later grant
  was refused. The job now records whom it is being granted to, and after a restart that miner's open job
  workspaces are frozen on the platform (`close_grants`) before it is offered any job. A miner refused at its
  quota while this validator holds none of its live work is swept the same way (those workspaces are grants
  nobody tracks), and its hold lifts at once when the sweep freed something. A job that ends, however it ends
  (delivered by another miner, cancelled, failed), has every workspace granted for it frozen, once.

- **A round that rebuilds an earlier version of its own project is no copy.** The copy check subtracted only the
  seed's features (the last version), so a round asked to undo what the last round changed -- an honest builder
  handing in what an earlier version had -- was judged a copy of that earlier version's output, by another hotkey,
  while it was still in the window: the attempt scored 0 and counted toward the copy limit. The platform's claim
  now names the project's earlier versions (`lineage`: a list of job ids, at most 64, dropped whole past that),
  the validator keeps it with the job, and the copy check never compares an output with theirs (as it never
  compares attempts at the same job, or rounds started from the same project); those pairs are not in the hourly
  `watch.copy_pairs`. A claim without `lineage` (an older platform) is checked as before, and jobs stored before
  the field load with none.

## [0.6.18] - 2026-11-16

### Added

- **Practice beside the client work.** A miner that asks for a practice job with `{"parallel": true}` builds it
  while it serves: the practice job holds no job slot, so it is handed out even while the miner holds a client job
  or one waits for it, and the miner keeps being routed client jobs. `work` names it apart, as `practice_job` (an
  object with a job's fields); accept, submit and reject take its id as before. One open at a time and the daily
  cap are unchanged, it is still never scored, and it stays open while the subnet is on hold. A client's cancel or
  the operator taking the client job back leaves it alone; a revoked key, a disable or a deregistration ends it. An
  empty body asks the earlier way, unchanged.
- **Reference miner: a second builder for practice.** `cadmind-einstein practice` now asks with `parallel`
  (`--one-at-a-time` asks the earlier way), and the running miner builds a `practice_job` with a second agent, in
  its own directory (`practice` in the state directory: its own prompt, deadline and MCP config), while the first
  goes on with the client job. That is two agents on the miner's model account at once. The miner updates itself
  only when neither builder is at work, and stops (`--max-jobs`) only once the practice builder has handed its job
  over. A practice agent that cannot start hands the practice job back; it never counts toward the 3 launch
  failures that stop the miner.

### Changed

- **Reference miner: a function that needs a controller still gets its hardware.** The builder prompt says the board,
  the sensor, the driver and the actuator are chosen, held and wired like any other part, and that what Watt cannot
  prove is not a miss: a need the design is built to meet keeps its must.
- **Reference miner: a delivered project's summary keeps its head.** A summary that ends with `DONE` keeps its first
  2000 characters (a missed need first, sources last), not its last.
- **The reference miner rejects a brief that asks for nothing physical.** A greeting, a test word, a note about the
  client, or a question or plan about the subnet, mining, the platform or a program is rejected `not-capable`, with a
  message asking for a new job that describes the object to make. Before, the builder could read such a brief as a
  device of its own choosing and the client paid for a design they never asked for. A brief that names a thing but
  leaves out its details is still a request, as before.

### Fixed

- **Validator: practice never takes a client job's place.** Practice jobs counted toward `--max-inflight`, so an
  open practice job could keep a client job from being claimed or handed out. They no longer count: one is handed
  out only after the queued client work and while the count with practice is under the limit.
- **The gate asks for the full guard.** The validator's guard run asks Watt for every mutant (`full`), so a design is
  proved in full even on a Watt bench not set to run the full guard by itself. A platform or bench that refuses
  `full` is asked the earlier way, once, and not asked for it again.
- **The scripted miner reads a run's answer beside a notice.** `fake_miner` took the platform's notice blocks as part
  of the run's JSON and logged every run as failed; it now reads the first block that is a JSON object.

## [0.6.17] - 2026-11-16

### Changed

- **Practice stays open while the subnet is on hold.** A hold now holds back client jobs and weights only: an
  approved key holder may still ask for a practice job (`POST /v1/practice`), which is never scored. The `409 hold`
  answer to a practice request is gone.

### Added

- **The judge's notes on a practice result.** `GET /v1/practice` gives each voted result its `notes`: the lines of the
  brief the deciding sample did not rule `ok` (`id`, `line`, `main`, `verdict`, what it `seen`), main lines first, at
  most 8, and the sample's nudges. `cadmind-einstein practice --status` prints them under each result. A client
  delivery's finding is unchanged.

## [0.6.16] - 2026-11-15

### Changed

- **Docs: the baseline was the setup of CADmind's test miners.** The miner guide, the reference miner's docstring and
  the 0.6.x changelog now say it was the setup CADmind's test miners ran on testnet before mainnet.

- **Judge `cadmind-judge/1.3e`: a requirement's roles are the checker's reading.** 1.3e is 1.3d's prompt plus one
  rule: a requirement in the fact sheet may list `roles` (what an item or a feature is for, read by the design
  checker on the model on every build), with `met` and what was `found`. That reading weighs as a measured fact about
  the model as declared: `met` false on what a line asks makes it fail unless the pictures show another way; `met`
  true counts only as far as the role's target, direction and range are the ones the need names. A requirement with no
  role is not a flaw on that account. `built_for` absent means no size was assumed. Its own prompt,
  `judge_prompt_1.3e.md`; 1.3d's prompt and digest are unchanged, and `--judge 1.3d` is still accepted. 1.3e is the
  default for the validators' vote and the miner's self-review.

## [0.6.15] - 2026-11-14

### Fixed

- **The reference miner no longer sits on a finished job.** The agent's run now ends when its CLI exits, not when
  its output closes: a process the agent left running (a background command, a server) kept the output open, and
  the miner waited on it until the builder's time ran out, so a job finished in 45 minutes was handed in hours
  later. After the CLI exits, what it left running is stopped within 30 seconds. A CLI that wrote its ending
  (`DONE`, `REJECT`, `HOST_REFUSED`) and does not exit within 60 seconds is stopped too, and the job goes on to
  its submit.

## [0.6.14] - 2026-11-14

### Changed

- **The validator no longer runs a full guard again.** When the miner's own guard record is a full guard (every
  mutant built, in the design's own order, so there is no draw to re-roll), the validator's run on its fork makes
  the delivery's files only (`watt report` without `--mutate`) and checks that the record is still a full guard
  of the same design. A run of the same guard would only repeat its verdict, at about twice the time: on big
  devices it ran past the validator's budget and good designs were not delivered. The record is the platform's
  own (a miner cannot write `verify/`, and its code runs confined). A sampled record is guarded on the
  validator's own draw, as before.

## [0.6.13] - 2026-11-14

### Changed

- **Routing: the operator's calibration briefs go round in turn.** A job the operator tagged as calibration goes to
  the available miner that has waited longest, whatever its record, so every admitted miner gets its share of them
  and is judged on similar briefs. Clients' jobs are routed as before: the best record first, and every fifth to
  the longest wait. A miner cannot tell a calibration brief from a client's: the tag never reaches it.

## [0.6.12] - 2026-11-14

### Changed

- **A broken agent never holds a client's job.** The reference miner runs its agent once on a test prompt at
  startup and stops, with the agent's own words, when it does not answer (`--no-agent-probe` skips it). A job's
  first agent run that fails within 60 seconds (not logged in, no key in the miner's environment, a wrong model id,
  no credit) is handled as a launch failure: the job is handed back to another builder at once instead of being
  resumed to its deadline with an empty project, and 3 in a row stop the miner. A failed run's log line shows the
  end of its normal output when its error output is empty (Claude Code prints those errors on stdout).
- **Judge `cadmind-judge/1.3d`: firmware and software are out of scope.** 1.3d is 1.3c's prompt plus one rule:
  firmware, software and programs are never a defect and never a point; the device is judged as hardware (its parts,
  their wiring and contacts). Its own prompt, `judge_prompt_1.3d.md`; 1.3c's prompt and digest are unchanged, and
  `--judge 1.3c` is still accepted. 1.3d is the default for the validators' vote and the miner's self-review.
- **Reference miner prompt:** `misses` is only for what can be neither built nor bought, and firmware and software
  are never written, shipped, planned or tested, nor made a requirement, a decision or a miss.

## [0.6.11] - 2026-11-14

### Added

- **Validator: the waitlist on the public leaderboard.** `GET /v1/stats/network` carries `waitlist`: each place's
  UID and position, front first. Duplicates hold no place and are not listed; no hotkey, note, address or coldkey
  of a request is published.

## [0.6.10] - 2026-11-13

### Added

- **The waitlist.** The subnet is full for now, and a new miner's key request waits in line. Requests are approved
  first come, first served, **one place per coldkey**: a second hotkey of a coldkey that already waits (or already
  has an approved miner) holds no place, so it never moves anyone back -- and when such a duplicate is found, everyone
  behind it moves up. Nothing changes in what you run: register your hotkey, link it on platform.cadmind.ai, start
  the miner with `--contact`, and it keeps asking on its own. While pending, the 202 answer to
  `POST /v1/miners/agent_key` carries `waitlist: {position, of, coldkey_known}` (`of`: the places in line), or
  `{position: null, duplicate_of, duplicate_kind}` for a duplicate; the reference miner logs
  `agent key: on the waitlist: #N of M` with each ask, and the Miner page on platform.cadmind.ai shows it too. A
  hotkey whose coldkey the validator has not read yet keeps its own place until it does. A hotkey that moves to
  another coldkey after its approval asks again at the end of the line.
- **Validator:** the operator's `GET /v1/operator/key_requests` (and `cadmind-einstein-operator pending`) gives each
  request its `waitlist` place; the platform's `GET /v1/stats/miners` gives each hotkey its own `key_request`
  (state, first and last ask, reason, place on the waitlist -- never its note or address).

## [0.6.9] - 2026-11-13

### Fixed

- **Validator: a right decline no longer counts against you.** A job you rejected that ends **declined** (every
  attempt that judged it a rejection, from miners of at least two coldkeys: nobody could build it) now makes your
  rejection **void**: it leaves your router record (points per job), your weight and average, your stats' rejection
  counters and the rejection telemetry and disable rule, as if you had not been assigned it. Before, it stayed a 0,
  so building anything on an unreadable brief (0.5) beat declining it (0). Only confirmed declines are neutral: a
  rejection whose job is still open is a 0 and a rejection until the job ends, one another miner then delivers stays
  a 0 (and counts as overturned when that miner is of another coldkey), and one owner's hotkeys declining between
  them confirm nothing. A void outcome stays in your receipt and the hourly report, with `void` saying why (and
  `parts.void`); `cadmind-recompute` reproduces every report as before. Deliveries score exactly as before.

### Added

- **Validator: `POST /v1/operator/void {job, reason}`** (and `cadmind-einstein-operator void JOB --reason ...`). The
  operator voids every rejection of a job still in the 7-day window -- for example a brief that said nothing to
  build -- with the same effect as a confirmed decline (an overturned one is no longer counted overturned). Saved
  with the outcome (a restart keeps it), logged, and voiding twice changes nothing. Deliveries and other failures are
  never touched.

## [0.6.8] - 2026-11-13

### Added

- **Validator: `POST /v1/operator/release {job, reason}`.** The operator takes a client job back from the miner
  working it, when that miner cannot work it: the attempt ends without scoring anyone (`released`, not counted
  toward the job's attempts), the miner is told to stop as for a cancel and keeps its key and admission, and the
  job goes to a miner that has not tried it, with the whole deadline from its own accept.

## [0.6.7] - 2026-11-13

### Changed

- **Reference miner: self-review is off by default.** `--self-review` now defaults to `off`; pass
  `--self-review on` (with `--self-review-key-file`) to run the validators' judge on your own key before the submit,
  as before. A miner already started with `--self-review on` is unchanged.

## [0.6.6] - 2026-11-13

### Fixed

- **Reference miner: an agent that cannot start never holds a client's job.** The agent program not starting (not
  installed, not on the PATH, not executable, its working directory missing) crashed the miner with the job accepted;
  restarted, it crashed again on the same job, which waited for its deadline. Now the miner checks its agent program
  before asking for any work (it refuses to start, saying what is wrong), and a launch that fails hands the job back
  at once (`reject`, `not-capable`: another miner takes it), waits, and stops the miner after 3 in a row.
- **Reference miner: a 429 on the key request is waited out.** The miner exited on it, so a supervisor restarting it
  every few seconds flooded the validator; it now waits the validator's `retry_after_s` (else 10 minutes) and asks
  again.

## [0.6.5] - 2026-11-12

### Fixed

- **Validator: an entry test's workspace says no-questions.** The entry test has no client, and the gate refuses
  an open client decision, but its workspace was made as one whose client can be asked, so Watt (W0753) wanted
  a citation or an open client decision for every estimated fact. The grant now says `no_questions` (the
  platform honours it for a workspace with no client job behind it).

### Added

- **Validator: `POST /v1/operator/admit {hotkey, reason}`.** The operator admits an approved, keyed hotkey that
  is not disabled, without another entry test, and takes back its entry-test failures: for a test the subnet's
  own fault failed. Logged and persisted.

## [0.6.4] - 2026-11-12

### Changed

- **Validator: the entry test goes on during the hold.** Under `--hold` an approved miner may take its entry test
  and be admitted, so it is ready on the day the subnet opens. Client jobs and weight stay held (the validator
  still burns every hour and claims nothing), and practice jobs are still refused (`409 hold`).

## [0.6.3] - 2026-11-12

### Added

- **Validator: the operator's hold (`--hold`).** Every hour burns (all weight on the subnet owner's uid) whoever
  is admitted, and no miner is given work: no client job is claimed from the platform (they wait in its queue),
  no entry test or practice job is started (`409` with code `hold`), and the validator's room counts no active
  miner. Key requests and approvals go on, and a job already handed out (an entry test included) runs to its
  end. The hour's report records `hold`, its rule is "hold: ...", and `cadmind-recompute` follows it. Restart
  without the flag to open the subnet.

## [0.6.2] - 2026-11-10

### Changed

- **Validator: a hotkey registered moments ago is told when to retry.** The `403` for a hotkey missing from the
  validator's last metagraph read now says how often the chain is re-read and to retry after that ("hotkey is not
  registered on the subnet (the validator re-reads the chain every 5 minutes: if you registered just now, retry
  after that)"), from the daemon's `--sync-s`. The words still contain "not registered", which the reference miner
  reads as "wait and ask again".

### Documentation

- **Miner onboarding (from a newcomer's test run).** `docs/MINER.md` opens with one numbered list of the six steps
  to join, used everywhere, saying who does each and where: the account (app.cadmind.ai), the hotkey link and the
  agent key (platform.cadmind.ai) are done once by a person in a browser, which an AI agent cannot do itself; help
  at contact@cadmind.ai. The docs no longer explain wallets, TAO or registration commands: miners know
  Bittensor. The answers table reads a `403` "not registered" right after
  registering as "wait 5 minutes", not a refusal. A personal subscription that may not allow this use: run Claude
  Code on `ANTHROPIC_API_KEY` in the miner's environment (the systemd unit has a commented `EnvironmentFile=`).

## [0.6.1] - 2026-11-10

### Fixed

- **Answers gate: a later change request replaces an earlier answer.** A client who answered a question and then
  asked for the opposite in a change request had the delivery refused ("does not quote the client's answer"), since
  no decision could quote the replaced answer. The answer now counts as recorded when the decision that supersedes
  the answered one is settled and its `found_by` names the later `brief/change-*.md` file with a `reading` quoting
  it. The refusal's reason says so.

### Added

- **Reference miner: auto-update between jobs.** A miner run from a git checkout reads the repository's release
  tags every 30 minutes (`--auto-update-interval`); a newer `vX.Y.Z` is applied only between jobs: the current job
  is built and submitted (or ends), no new job is accepted, the tag is checked out, reinstalled (`pip install -e`,
  with the installed extras) and verified to import with the tag's version, then the miner re-executes itself on
  the same command line (same PID). Any failure returns to the previous commit and reinstalls it; the miner keeps
  running. A checkout with local changes is never updated. `--no-auto-update` (or `--auto-update off`) and
  `CADMIND_MINER_AUTO_UPDATE=0` turn it off, never penalised. `--auto-update follow-checkout` restarts onto a
  checkout's new HEAD instead (no fetch, no install). `cadmind_einstein.auto_update`.
- **Reference miner: the answers check before the submit.** The miner runs the validator's own answers check on its
  workspace's export before it submits; while the check would refuse the delivery and time is left, the builder runs
  again with the reason (twice at most). The builder's prompt says how to record an answer a change request replaced.

### Changed

- **The reference miner's builder looks at its device and does not narrow a need.** Its self-review now starts with
  one render of the whole device, looked at with `view_image`: it writes what a buyer would object to on sight and
  fixes the worst of it while time allows (deliverable is the floor, not the goal). A must written for a client need
  covers everything the need names; what cannot be met stays in the must or is said to the client, never left out
  by writing a narrower must. Found on a delivered headset whose builder had not looked at it once, and whose "no
  sharp edges" must read one handle.

## [0.6.0] - 2026-11-10

**A protocol change for miners: update the miner and the validator together.** A miner before 0.6.0 cannot get a
key from a 0.6.0 validator, and a 0.6.0 miner does not work with an older validator.

### Changed

- **Routing: the best record first, and every fifth job to the longest wait.** A client job without a preferred
  builder goes to the available miner with the best record: points per job over the last 7 days, a miner with fewer
  than 10 jobs read as if the missing ones were unrated (0.5). Every fifth client assignment goes to the miner that
  has waited longest whatever its record, and that wait is counted per coldkey. Equal records fall to the longest
  wait. Each hourly report publishes the two numbers (`constants.router`).
- **Scoring: a rating or a quality refund outranks a download.** The client's latest verdict decides whenever there
  is one; a download counts only while there is none, so a download after a 1-star rating or a quality refund no
  longer makes the job 1.
- **Scoring: only the job's own client scores.** A download by a public project's reader is recorded as
  `by: "visitor"` and no longer counts: a builder could otherwise lift its own delivery from a second account.
- **Scoring: only a delivery has points.** An outcome scores as a delivery only when its kind is `pass`; an attempt
  of any other kind scores 0 whatever its other facts say.
- **A miner works on its own agent key.** The validator no longer makes a miner's key, and never sees its secret.
  - A miner creates an account on the developer platform, links its hotkey to it by signature, and creates an agent
    key there that names the hotkey. Its operator gives the secret to the miner program in a 0600 file:
    `--agent-key-file`, else `$CADMIND_AGENT_KEY_FILE`, else `agent.key` in the miner's `--state` directory. The
    miner stops at startup, saying how to get one, when the file holds no key.
  - `POST /v1/miners/agent_key` keeps its route and its whole approval flow (pending, refused, revoked, a coldkey
    change). Once approved it asks the platform which agent key names the hotkey and answers `{key_id}`: no secret,
    no `sealed`. The `x25519_public` field older miners send is accepted and ignored.
  - A hotkey the platform has no key for (linked to no account, or named by no live agent key) is answered
    `409 {error, code: "miner_not_linked"}` with the platform's own instruction. The reference miner logs it and
    asks again every 15 minutes.
  - The reference miner checks that the key the validator names is the key it runs on (the platform's
    `GET /api/agent/usage` names the calling key) and stops with a message when it is not: the newest live agent
    key naming the hotkey is the one used. While idle it asks the validator again every hour, so a validator that
    dropped it (a block since lifted, a deregistration) takes it back.
  - `cadmind-einstein-fake-miner` takes `--agent-key-file` too (required).
- **Watt compute is paid in credits, and a miner needs none of its own.** Each job workspace the validator grants
  carries its allowance from the platform, and a job workspace is the only place a miner's key runs compute. The
  grant call is unchanged.
- **Disabling, revoking or deregistering a miner freezes its open job workspaces** on the platform (the same
  operator route as before, queued and retried). No key is deleted: the miner's key is its own. At the validator
  the hotkey is no longer keyed, loses its admission, and its job goes to another miner unscored, as before.
- A grant the platform refuses because the miner's key is gone (`miner_not_linked`) frees the job for another
  miner, and that miner gets no job until it asks the validator again.
- The validator's **keys** role key is named `--keys-key-file`; `--mint-key-file` stays as its older name. The
  deployment examples use the new name and give the miner its `--agent-key-file`.
- A refusal a miner's program acts on carries a `code` beside `error`.
- **The reference miner's builder runs the whole guard once.** The final `report` with mutate is now the last step,
  after the prices and the self-review (an edit after it needs the whole guard again); if it warns of thinly guarded
  musts, the builder strengthens all of them in one pass, checks them with a scoped guard, and runs the `report`
  once more, whose pass stands. A builder that followed the old order ran the whole guard five times in one job.

### Removed

- The sealed agent key: `cadmind_einstein/sealing.py` and the `pycryptodome` dependency.
- The validator's key-mint budgets. `--mint-per-hour` and `--mint-per-coldkey-hour` are accepted and ignored (one
  log line); the 429 answers "your key was just minted" and "no more keys this hour" are gone. The route's own
  rate limits (6 per hotkey and 60 per address an hour) stay.

## [0.5.20] - 2026-11-10

### Changed

- **The reference miner's builder loses fewer round trips** (a study of 91 builder sessions, 2026-11-10).
  - Every tool is loaded with the session (`ENABLE_TOOL_SEARCH=false`): builders spent 133 round trips searching for
    their Watt tools.
  - The builder's deadline is sent with each Watt request (`X-Watt-Deadline`), so every `watt` answer says the minutes
    left and the builder no longer has to ask.

## [0.5.19] - 2026-11-09

### Fixed

- **A newcomer's miner no longer quits or goes silent** (an onboarding test, 2026-11-09).
  - The reference miner waits out the validator's "hotkey is not registered" answer: right after registering, the
    validator has not read the chain yet. It asks again every minute instead of exiting.
  - While its key request is pending it logs one line per ask.
  - After its entry test it watches its own signed stats and logs `ADMITTED` or `NOT passed`.
  - `cadmind-miner-stats` shows registered, admitted and any block on its first line.
  - The denied tools no longer name `MultiEdit`, `LS` or `NotebookRead`, which Claude Code no longer has (every run
    logged a warning for them).
  - The miner guide says how much test TAO to get and what the miner logs while waiting.

- **The miner docs work for a newcomer** (an onboarding test, 2026-11-09). The `btcli` commands are bittensor 11's
  (`wallet new-coldkey`, `subnets register`, `--wallet`, `--network`). The docs say `btcli` comes with this package
  and warn against the separate `bittensor-cli`. The testnet's netuid, validator URL and hotkey now point to the
  developer platform's *Networks* section instead of a placeholder and an unlinked "announcement". The guide says the
  baseline is a model and an effort run through an API key whose terms allow automated use.

### Changed

- **The baseline is stated, and the reference miner runs it.** `docs/MINER.md` has a new section, "The baseline": Claude
  Code running Claude Sonnet 5.5 alone at reasoning effort `high`, the setup CADmind's test miners ran on testnet. A
  miner may change model, effort and harness. A miner whose delivered quality falls below what the baseline delivers
  today is not allowed to operate (its key is refused or revoked). `cadmind-einstein-miner` now defaults to
  `--model claude-sonnet-5-5` and a new `--effort high`, passed to the CLI. Either can be set empty for the CLI's
  own default.
- The miner guide names judge 1.3c (it still named 1.3b).

## [0.5.18] - 2026-11-09

### Added

- **Burn mode before the first miner (`--burn-when-empty`, off by default).** An hour with no admitted miner to
  weight puts all weight on the subnet owner's uid, instead of setting no weights at all, so a new subnet's
  validator keeps setting weights (and stays active) before anyone mines. The miners' share of the emission is
  burned meanwhile. When the subnet owner's validator is our own hotkey, the burn goes to that uid. The first
  hour with an admitted miner sends the normal vector, with no manual step. The owner's uid is never weighted
  otherwise.

### Fixed

- **A validator on bittensor 11.3.2 refused every signed request.** That release stopped trusting sr25519 senders
  by default: `http_auth.verify` now refuses unless told the sender's signature scheme. The service passes sr25519,
  which every Bittensor hotkey uses, whenever the installed `verify` takes the argument; older releases behave as
  before. CI, which installs the newest bittensor, failed ten signed-route tests on it.

## [0.5.17] - 2026-11-09

### Added

- **An assembly's judge sees what its parts proved (judge `cadmind-judge/1.3c`).** A review bundle of an assembly
  made of sub-projects carries `parts.json`: each vendored part's purpose, promises, published requirements with the
  checker's verdict on each, whether it meets the contract the assembly requires of it, and its open decisions. 1.3c
  shows it to the judge as the fact sheet's `subprojects`, with the validator's own latest vote on each part
  (`judged`), and rules that a function proved inside a part counts as shown at the assembly that places the part as
  its contract says. Its own prompt, `judge_prompt_1.3c.md`; 1.3b's prompt and digest are unchanged, and
  `--judge 1.3b` rolls back. Votes stay shadow.
- **A failing main line reaches the client.** A vote whose deciding sample rules a `main` line `fails` is sent to the
  platform as a finding (`POST /api/engine/einstein/jobs/{job}/finding`: the line, its quote of the brief, the nudge
  on it), sent again until taken. The platform shows it as a notice; it gates nothing.

### Fixed

- **CI runs the tests again.** The lint step had failed since 0.5.5 on formatting and line length, so the test step
  never ran there. The code is reformatted with `ruff format` and the long lines are wrapped; no behaviour changes.

## [0.5.16] - 2026-11-08

### Added

- **The operator can lift a wrong disable.** `POST /v1/operator/unblock {hotkey, reason, readmit?}` and
  `cadmind-einstein-operator unblock HOTKEY --reason WHY [--readmit]`: the block ends, the last strike is taken back
  (the next block is the shorter one again), and the abuse counts the hotkey has so far are marked acted on, so the
  same counts do not disable it again on the next tick. `readmit` gives back the admission only to a hotkey that had
  passed its entry test and is still approved; otherwise it takes the test again. It never grants a key: the miner
  mints a new one through its usual key request. Logged and kept in the validator's state. Before, a false disable
  could only be undone by editing the state with the validator stopped.

### Changed

- **Reference miner: fit first.** The prompt and `docs/MINER.md` now ask a builder to walk only the client's own
  use of the device, to source a fit-critical size from a reference model and then the client's measure before a
  drawing, to price each question's options in numbers, to test a whole feature rather than one point of it, to keep
  covered controls workable, to grip a flexible part by a declared interference, and to make the notes state the
  values the model has.

### Fixed

- **The copy check no longer compares rounds of one project started from the same files.** An attempt now records
  what it started from (the job's seed workspace, a continuation's base, and the design digest each one's export
  states); an output that shares one of those starts is not compared. With the seed's features subtracted, the small
  delta of a round (an assembly) is the same for every builder: a client's next round, started from the same kept
  version as a round that never delivered, was failed as a copy of it and its miner disabled. Different starts are
  compared as before, and copy entries kept before this release (no start recorded) are compared as before.
- **A miner whose key was revoked while it was down mints a new one at startup.** The agent key loaded from state
  is checked with the platform first; one it no longer takes (401) is minted again at once, where before the miner
  waited up to an hour for its idle check. When the platform cannot tell, the stored key is kept.

## [0.5.15] - 2026-11-07

### Fixed

- The copy check no longer compares an attempt with other attempts at the same job. Builders of one job start from
  fresh grants of the same seed and never see each other's work; an assembly of fixed parts comes out identical for
  every builder, and later attempts were failed as copies (and an honest miner disabled for it).

## [0.5.14] - 2026-11-07

### Changed

- **Reference miner: what a `watt` command costs.** Every build, test, inspect, render and report builds the whole
  design again, minutes on a large one: the prompt says to check while editing, run one `test` rather than build,
  inspect and test in a row, and never run a heavy command again on unchanged files.

### Fixed

- **A client's answer to a split project's decision is checked where the part records it.** A parent assembled
  from vendored parts may state a decision only as Watt's link, `same_as = "subs.<key>.decision.<id>"`, whose
  status and answer live in the part's `subprojects/<key>/spec/*.toml`. The answers gate read only the parent's own
  `spec/` and did not follow the link, so an answer the part recorded properly failed with "does not quote". The
  gate now reads the vendored parts' specs, follows the link (a part's own links and supersedes too, bounded, never
  outside `subprojects/<key>/`) and applies the same open, quote and choice checks there; its reasons name the
  link (`decision mount (same as subs.lid.decision.fixing)`), and a link whose target is missing says the linked
  part's decision is missing.

## [0.5.13] - 2026-11-06

### Fixed

- **A job begun before a Watt release with the as-delivered check is gated as it was when it started.** A Watt
  release keeps the workspaces it began, so a job assigned before the release runs its gate on the older Watt,
  which refuses `check` with `as_delivered` by name (`` `watt check` takes project; not ['as_delivered'] ``). 0.5.12
  read that as its own side and retried until the job's deadline. Now that answer skips the as-delivered stage for
  that job (logged); every other stage, the guard run included, is unchanged.

## [0.5.12] - 2026-11-06

### Added

- **The gate checks the tree as delivered.** After the miner's `watt status` says deliverable and before its own
  guard run, the validator runs `watt check --as-delivered` on its fork (the agent API's `check` with
  `{"as_delivered": true}`): Watt's check of the tree a delivery carries, without `.watt/` and `build/`. A design
  that passes only with its local records (a removed role recorded only in `.watt/trace.jsonl`, which an importing
  project never sees) fails the gate at stage `as-delivered`, its codes in the miner's `failures`. A run that answers
  neither a pass nor errors is the validator's side and is retried. Needs a Watt that knows the mode: deploy it
  first.
- **Blocked by the platform.** A run of the gate whose answer carries `host_refused` (`{code: "host_refused",
  why}`: the platform refused the run's result for a reason of its own, not the design's) ends the round
  **blocked by the platform**: the result `{label: "host_blocked", kind: "host_blocked", charge: false, why,
  host_refused, workspace, digest, hotkey, attempts, summary?}` goes to the platform with the project (the fork)
  kept, an `ALERT` is logged, and the attempt is uncounted (no 0 in the ledger, not toward the attempt cap, not a gate
  failure or "not finished" against the miner, its wait clock put back where its submit found it). An entry test so
  blocked may be asked for again at once; a practice job ends without a result.
- **A miner reports a host refusal.** `POST /v1/jobs/submit` takes `host_refused` (`{code, why}` or the why). The
  validator reproduces it with its own guard run on the fork even though the miner's record is not deliverable: refused
  too, the round is blocked by the platform; not refused, the round is judged on that run (delivered when it passes,
  else as the record stands, the claim counting for nothing).
- **Reference miner: a host refusal is never resumed.** The prompt tells the agent that a `watt` answer with
  `host_refused` is the platform's, never the design's: no retry, no work-around, no dropped part, and it ends with
  `HOST_REFUSED <why>`. The miner then does not resume it (it used to, three times), skips the self-review and submits
  with `host_refused`. The scripted fake miner stops and reports the same way.

### Changed

- **A client's cancel keeps the builder's place in the line.** A cancel, and a job the platform takes back when the
  validator's lease lapses, free the miner with its wait clock untouched; only its own submit, hand-back or timeout
  moves it.
- **A "not finished" round names its kept project for every gate failure**, the as-delivered check's included, so the
  platform can read the change requests an assembly round wrote on a part that blocked it.

- **Scoring.** A client job delivered by a builder that passes the validator's Watt gate scores **0.5** while the
  client has done nothing; **1** when the client downloaded it (in the app or by API) or rated it 3, 4 or 5 stars;
  **0** when the client rated it 1 or 2 stars, or a refund was granted for its quality. The client's latest signal
  decides (a download then 1 star is 0; 1 star then 5 stars is 1); free and paid count the same (`trust` is
  ignored). Not delivered, failed the gate, timed out, handed back (rejected), a copy: **0**, at once. A miner's
  weight is the sum of its job points over the last 7 days (a job counts for 7 days from its end, flat, no decay)
  over the sum of all miners' (registered, admitted, seen in 24 hours). Genesis, launch, never-empty and owner rules
  are unchanged. Reports, `/v1/scores`, `/v1/miners/receipt` and the stats publish `weight` and `average` (points per
  job) in place of `quality`, each job's `parts` as `{signal}` or `{failed}`, and `constants` as the window and the
  three point values.
- **Routing.** The next client job goes to the job's `prefer` miner if it is available, else to the available
  builder that has waited longest since its last client assignment ended (a new `free_ms` wait clock per miner,
  persisted); a builder that hands a job back goes to the back of the line. Every availability rule is unchanged.
- **Every failed attempt scores 0 at once.** A rejection or gate failure is no longer held until another miner
  passes the job; job endings (declined, not finished, didn't finish, second opinions from another coldkey, the
  attempt cap) and the overturned-rejection abuse count are unchanged. Failures an older release held on a job are
  scored 0 when the upgraded validator loads them.
- **Recompute at start.** Stored outcomes keep their facts and signals, never their points: every start scores the
  7-day window by the running rule, so no miner holds a mix of old and new scores.
- **The judge's vote scores nobody.** Votes are still made, signed, published, shown to miners, archived and compared
  with practice runs; no score, weight or route reads them. `--votes` defaults to `shadow`; `counted` and `live` are
  accepted as its names. A report's `votes.per_job` holds `V` and the vote count.

### Removed

- From scoring: efficiency `E` (compute and wall-time medians, brief size classes), on-time `T`, the immediate part
  `I`, the baseline `B`, the vote's `V` and `u` (`review.U_MAX`), trust weights, the partial download credit, the
  24-hour half-life decay, the 25% remix credit (the claim's `remix_credit` is still checked and recorded with the
  job), routing by quality (the decayed mean, the 10% exploration), and `Ledger.vote`, `Ledger.quality`,
  `Reviewer.apply`/`apply_all`. Outcomes no longer carry `size`, `compute_s`, `vote` or `credit`.

- **The reference miner's prompt** says that when a device is split, every connection between sub-devices (a lead, a
  hose, a signal) is an interface in each contract and the parent wires it: an extension lead is the parent's own
  cable. A sub-device never stands in another sub-device's hardware to wire to.

## [0.5.11] - 2026-11-06

### Added

- **Practice jobs: try a new setup with nothing at stake.** `POST /v1/practice` (signed; approved key holders,
  admitted or not) asks the platform for a delivered public project's brief, exactly as its gallery page shows it,
  that this miner has not practised on, and runs it as a job of kind `practice`: assigned to that miner alone,
  `no_questions`, granted on the platform's practice lane and quota (`practice: true`), and gated as any job with
  the validator's own guard draw. It is never in the ledger, quality, weights or routing, never sent to another
  miner, and never handed out while the miner holds a job or a client job it could take is queued. One open at a
  time, 3 per miner per UTC day (`--practice-per-day`, the platform's own cap mirrored).
- **Practice votes.** A deliverable practice result is voted on exactly as a delivery is (same judge, prompt,
  rubric and sample count), and so is the delivered version of the same brief under today's judge; that reference
  vote is cached per (delivered job, judge digest). A result that fails the gate is reported with the gate's reason
  and no vote. Each result is reported to the platform for the operator, kept in the store (namespace `practice`)
  and shown to its miner on `GET /v1/practice` (signed, no body), grouped by setup.
- **`setup` on submit.** `POST /v1/jobs/submit` takes an optional `setup`, the miner's own label for its setup
  (80 characters). The reference miner sends `--setup` or `$CADMIND_MINER_SETUP`.
- **`cadmind-einstein practice [--status]`** (also `cadmind-einstein-miner practice`): ask for a practice job, or
  print the results so far. Documented in [`docs/MINER.md`](docs/MINER.md#trying-a-new-setup) "Trying a new setup".

### Changed

- **A delivery the platform refuses for what the build did is the builder's failure.** The platform refuses an
  assembly round that dropped a part it was given (`409 parts_dropped`) or a change request whose failing check
  passes with the part imported (`409 change_unfounded`). The validator no longer retries such a result: the
  attempt fails (`refused`, scored 0 at once, counted toward the job's attempts), the job's pass is withdrawn, and
  the job goes to another miner from scratch; past the attempt cap it ends "didn't finish". The platform's words
  are in the miner's receipt (`failures`).
- **The reference miner's prompt** says an assembly round keeps every imported part; a part that truly breaks one
  of the project's checks gets one change request on its record (`[subproject.<id>.change]`: `test`, `measured`,
  `proposal`), and otherwise the builder rejects the job and says why.

## [0.5.10] - 2026-11-06

### Changed

- **A delivery that waits for its parts is judged once they are built.** A main project delivered at its interface
  stage (its sub-projects' interfaces defined, each still a placeholder) is not voted on at once. The platform says so
  on the delivery's review bundle (`parts`: `awaiting`, `built`, `total`, `delivered_ms`, `assembled`); the validator
  defers the vote, asks again every 30 minutes, and votes once every part is built, on the bundle the platform makes
  again with the parts assembled in view. Five days after the delivery it votes on the device as it stands. A
  sub-project's own job is judged as any job. The judge, its prompt and its rubric are unchanged.
- **Until that vote, the job scores as a job with no vote** (`B = I`): never a 0, never a missing-vote penalty. A
  vote made after the job left the 7-day scoring window is recorded, archived and published, and scores nothing.
- A platform that sends no `parts` gets the vote at once, as before. The vote's record and its calibration archive
  say whether it waited (`parts`: `built` or `as it stands`).

## [0.5.9] - 2026-11-05

### Changed

- **The reference miner runs Claude Code isolated from the operator's own Claude Code configuration.** The agent
  learns Watt from `watt_guide` alone, so an operator's skills, memory, hooks or `CLAUDE.md` no longer change a run or
  add instructions to it. `cadmind-einstein-miner` now passes `--setting-sources project,local` (no user settings),
  `--settings` turning off claude.ai-synced skills and plugins, auto-memory and every plugin, and
  `--disable-slash-commands`; it denies the `Skill` tool; and it sets `CLAUDE_CODE_DISABLE_CLAUDE_MDS=1` and
  `CLAUDE_CODE_DISABLE_AUTO_MEMORY=1` in the agent's environment (the first run, every resume and every self-review
  correction). An `--agent-command` agent is unchanged.
- An operator whose model provider is configured in `~/.claude/settings.json` moves it into the miner's environment,
  or passes the new **`--agent-user-settings`** (off by default), which reads the user settings again; everything
  else stays isolated. `--agent-arg` flags still come last and win.

## [0.5.8] - 2026-11-04

### Added

- **Remix credit.** A delivered job that remixes a project built on this subnet pays its original miners a credit in
  weight: together they share 25% of the job's score, split equally. It decays with the job, moves with its score and
  leaves with it (`JobOutcome.credit`, `standing`). The miner that built the remix keeps its full score, and nobody's
  quality changes. The platform's claim names the original miners (`remix_credit`); the validator checks them against
  what it saw delivered. A remix of a remix credits the original at the root of the chain only. Hourly reports carry
  `credit` on such a job and `constants.remix_credit`, and `cadmind-recompute` rebuilds it; a report with no remix is
  unchanged. Miner stats list them under `standing.remix_credits`.

- A builder is told about a workspace with `brief/references.toml`: an accessory of another device, checked against that
  device's package under `references/<id>/`. Nothing else changes for a miner: the platform writes the package before the
  workspace is handed over, and the gate reads it from the frozen workspace.

## [0.5.7] - 2026-11-03

### Changed

- **Every job now has 240 minutes**, from the accept, up from 120 (`JOB_DEADLINE_S`, `--job-deadline-min`). The entry
  test has the same deadline.
- **A round that builds nothing is no longer a copy.** A later round handed in at the digest of the version it started
  from used to fail as a copy of that version (or, for the miner that built that version, to be delivered and charged).
  - When the client only answered questions, each by picking an offered option, the round ends **no change**: its
    project, with the answers recorded, is handed back uncharged and goes to no other miner. Nobody is scored or
    penalised. Watt's digest stays only when such an answer picks the assumption the device was built on.
  - Any other such round (a change request, a photo, an answer in the client's own words, a style round, a
    continuation back at its delivered version) fails the gate at stage `unchanged`, with the reason kept, and ends
    **not finished**.

### Fixed

- The gate keeps the specific cause of every failure, and the fake miner waits out a proxy error and decides what it
  may not ask.

## [0.5.6] - 2026-11-02

### Changed

- **A positive client signal only ever raises a score.** A `C` of 0.75 or more (four or five stars, or a download with
  no change or re-run) counts as `max(C, B)`. Before, a download or four stars lowered a job whose `B` was over 0.75.
  Hours scored before this release no longer recompute with this version.
- `--review-samples` now defaults to 1 and `--review-effort`, `cadmind-review --effort` and the judge's `--effort` to
  `high`, the effort the judge is calibrated at.
- The docs on how miners are rated and weighted were checked against the code and corrected.

### Fixed

- `POST /v1/miners/stats` now returns `formula`, as documented.

## [0.5.5] - 2026-11-02

### Changed

- **Judge 1.3b is the validators' judge** (`cadmind_einstein/judge_prompt_1.3b.md`). A version Watt refuses today
  scores at most 1, in the prompt and mechanically (`capped_by: watt_refuses_today`), and the judge reads Watt's
  message. Mounting and cables are ruled from the fact sheet's new `assembly` section, which the pictures cannot show.
  A vote of one sample now keeps that sample's valid nudges; before, a nudge needed two samples, so it kept none.
  Judges 1.3 and 1.2b are unchanged and withhold that section.

## [0.5.4] - 2026-10-27

### Added

- **The reference miner reviews its own device before the submit** (`--self-review on`, the default;
  `cadmind_einstein/self_review.py`). After the agent's `DONE`, the validators' own judge (1.3: a one-sample
  reviewer, a 3-sample check, a final check) looks at the built device; the agent fixes the upheld points (Claude
  Code's session resumed; an `--agent-command` agent started again, told the workspace holds its work), and the
  final check's points still there or new get up to `--self-review-loops` (2) more corrections. The agent is told
  a deadline 18 minutes earlier so the round has its time; 3 minutes are always kept for the submit. The judge is
  the miner's own model and cost: `--self-review-model` (default `openai:anthropic/claude-opus-5.5` on
  OpenRouter), `--self-review-key-file`, `--self-review-effort` (default high), `--self-review-samples` (default
  3), `--self-review-base-url`. With no key file the round is skipped with a log line and the miner works as before.
  A check costs about $0.8-0.9 on OpenRouter at effort high; each job's log line and
  `logs/<job>.self-review.json` say what the round found, fixed and cost. See docs/MINER.md.
- **The miner draws its own review bundle** (`cadmind_einstein/miner_bundle.py`) from the workspace export: the
  client's words and photos, and the judge's picture set (`view-*`, `world-*`, `section-*`) drawn from the build's
  view mesh in pure Python, with a smaller fact sheet from the project's own files. The validators' bundle is served
  to validators only, for delivered versions; the differences are stated in docs/MINER.md.

## [0.5.3] - 2026-10-27

### Fixed

- **The OpenRouter judge calls OpenRouter.** With `--judge-backend openrouter`, an `openai:<model>` with no
  `--review-base-url` now goes to `https://openrouter.ai/api/v1`; before, the SDK's default (api.openai.com) was
  called. The same default applies to `cadmind-judge`, `cadmind-review` and `cadmind-calibrate`.
- **The judge's daily cap counts real money.** Each OpenRouter reply's `usage.cost` is what `--review-daily-usd`
  counts; the `--review-usd-per-mtok-*` prices are the fallback for a reply without a cost. A capped validator
  whose provider reports no cost and that has no prices set refuses to start, and a reply with neither stops the
  day's calls with an ALERT (before, every call counted $0 and the cap never tripped).
- **`cadmind-recompute` reads the validator's own commitment.** The validator commits one `Sha256` field, and
  recompute only parsed a `sha256:<hex>` text, so it reported "no sha256 commitment found". It now reads the field,
  and the text form still reads.

### Added

- **Each hourly report names the einstein version that computed it** (`einstein: {version, spec_version}`; part of
  the hashed bytes). `cadmind-recompute` recomputes a report only as the version that made it would: a report from
  another version (or from before this field) whose numbers differ is listed under `not_checked` with a plain note,
  not called a mismatch; its hash and chain links are still checked.

## [0.5.2] - 2026-10-26

### Changed

- **No effort levels.** Every job has one deadline: 120 minutes from the builder's accept
  (`--job-deadline-min`, default 120). The builder may still submit sooner, and the client can still run
  another round on the job. The job's `effort` is gone from `work`, job status and the hourly report; an
  `effort` the platform still sends with a claim is accepted and ignored, and older saved jobs that carry one
  still load.
- **Efficiency compares like with like by brief size alone** (the bucket was effort and size).
- **The entry test** has the same 120-minute deadline. `--admission-effort` is still accepted, so an
  existing service file keeps working, and it does nothing.

## [0.5.1] - 2026-10-25

The validators' judge is now `cadmind-judge/1.3`, approved by the subnet owner after a calibration re-judge.

### Fixed
- A result the platform refuses for one job (a 503 with that job's own code) no longer holds the validator's whole
  queue role: only that job waits, with a growing delay (10 s doubling to 5 min, kept across restarts), and it is
  sent after the others. A long-refused result is logged once as an ALERT. A 429 `too_many_in_flight`, or a 503
  with no code or `busy`, still holds the role.

### Added
- **`cadmind-judge/1.3` and `1.3-tools`** (prompt `judge_prompt_1.3.md`): 1.2b plus the fact sheet's
  `assumptions` section (review facts format /3: what the builder decided in the client's place, why it could not
  be known, what the design was built for, the bought parts' unpublished facts, the facts to verify on the part, and
  whether the client could be asked) and rules on it. An assumption counts against the device only when it was
  avoidable (the client's words or photos, or a maker's data, give the fact; or the builder could ask and did not)
  or the design is fragile to it (it works only at the guessed value where a reasonable design covers the plausible
  range). An unavoidable, stated assumption the device covers is not a failure and is never a nudge. The blind turn,
  the schemas, the caps and the sampling are 1.2b's.
- `judge.RELEASED`: the versions a validator may vote with (`1.3`, `1.2b`; the tools judges are refused). Any
  other version is for offline re-judging; `for_validator` refuses it. The default `--judge` is `1.3`.

### Unchanged
- `cadmind-judge/1.2b` and its digest. On a /3 fact sheet 1.2b withholds `assumptions` from the model, so it sees
  exactly what a /2 fact sheet gave it.

## [0.5.0] - 2026-10-24

Proposed as **0.5.0**: the vote protocol and the value scale change. A change to the judge needs the subnet
owner's approval (DESIGN.md section 13).

### Added
- **CADmind's device judge** (`cadmind_einstein/judge.py`, the prompt `judge_prompt.md` as package data). One core, four modes (`rate`, `nudge`, `check`, `final`), one entry point `judge(mode,
  inputs, model, version=...)`. One sample is one two-turn conversation: a **blind turn 1** (the client's words and
  photos only: use steps and 5-8 "useless if" lines, 1-4 of them the main job), then the pictures and the fact sheet
  (rulings, at most 3 nudges, a score 0-3). The **main-job cap** is in the prompt and applied mechanically. Two
  versions, switched by configuration (`--judge`, `Judge(version=...)`), each with its own `JUDGE_VERSION` and
  digest (prompt, schemas, switches, sampling, aggregation, constants, injection lists):
  - `cadmind-judge/1.2b`: no tools, 3 samples, the lower median, a nudge kept on 2 of 3. The validators' judge.
  - `cadmind-judge/1.2b-tools`: read-only Watt instruments (`entities`, `inspect`, `measure`) on the delivered
    project in a workspace, at most 12 calls (configurable), locked until turn 1 is answered, output scrubbed of
    instruction-like text; ONE sample, taken as it is. For CADmind's pipeline and the miner-side reviewer only. The
    read-only rule is enforced by our client (`judge_tools.ReadOnlyWatt`, four allowed requests), not by the key.
- **`--judge-backend openrouter|claude-cli`**: a validator's judge runs on its review key (`openrouter`, the
  default) or on a Claude subscription (`claude-cli`: `claude -p` isolated as the reference miner, no tools,
  `ANTHROPIC_*`/`OPENROUTER*` stripped from its environment). The subscription's dollars are notional list prices,
  archived as `usd_kind: notional-subscription` and counted toward the same `--review-daily-usd` cap.
- **`cadmind-judge`**: run the judge on a review bundle in any mode and either version (development and our
  pipeline; `claude-cli:<model>` or an API model). `judge_tools` (the instruments and their stdio MCP server) and
  `judge_workspace` (load a delivered project into a workspace for the tools judge).
- **The client's photos** in our validator's bundle are read and checked (`photos.sha256`) and go to the judge's
  blind turn 1; they are not part of the image set.
- **The calibration archive** (`<state-dir>/archive/jobs/<job>.jsonl`, one append-only file per job, 0600): what
  the store's 7-day window used to forget. Every vote as it is recorded, with every model call made for it -- the
  raw reply text, what it parsed to or why it was unavailable, the model that answered, tokens, dollars and latency
  -- the judge (rubric version and digest, model, samples, mode) and the bundle read (its sha256, image set and
  manifest); the calls that made no vote (too few valid samples, a provider error); and every job's row with all its
  attempts (timeline, rejections, gate errors, retries) as the platform takes its result and again as the store
  drops it. A vote recorded before the archive existed is archived as it ages out. Never served or published.
- **Versions in a job's result** (`versions`: this einstein, the job's deadline and the gate run's budget, and the
  judge its delivery is voted under), so the platform stamps each delivery with what it was judged under. The
  stored vote row carries its cost (`cost`).
- **The operator's calibration tag**: a claim's `calibration` object (a canary's set and id, a generator) is kept on
  the job and in its archive, and never reaches the miner's `work`.
- **`POST /v1/signals {kind: forget}`**: the platform says the client deleted the job; its archive is removed and
  nothing more of it is archived (also after a restart).

### Changed
- **The vote is the judge's** (`cadmind-einstein-vote/2`): `review.py` and `votes.py` call `judge("rate")` with
  1.2b. A vote's samples are the judge's, it names the judge digest and version (`judge`, `judge_version`, where v1
  named `rubric`), its value is `V_MAP[lower median]` with `V_MAP = {0: 0, 1: 0.3, 2: 0.65, 3: 1.0}`, and a spread
  of 2 or more is noisy. `u` is unchanged and votes stay counted. The public form carries each sample's score,
  cap flag, ruling and nudge counts; the miner's own view adds the derived lines, rulings and kept nudges.
  `cadmind-recompute` checks v2 values as `V_MAP` of the lower median, and v1 votes still in the window as before.
  A vote costs about three to four times rubric 3's: re-set `--review-daily-usd`.
- **The calibration archive** records the judge's version, digest and mode, the samples asked, every conversation
  (both turns' raw answers, requests, tokens, dollars and their kind, latency), the grouping calls, the instrument
  calls and their Watt compute.
- **A validator refuses to start with `--judge 1.2b-tools`**, with why.
- `cadmind-review` and `cadmind-calibrate` judge with 1.2b.
- **The reference miner reads Watt's guide topics**: the core (brief, primer, scope), then each topic the device
  needs (`watt_guide <topic>`; the primer's Topics table says when).

### Removed
- **Rubric 3** (R1-R5, `FUNCTION_CAP`, `SYSTEM_PROMPT`, `REPLY_SCHEMA`, `parse_sample`, `sample_cap`,
  `capped_value`, `ask_samples`, `rubric_digest`, `user_text`): replaced by the device judge.
- **The `needs-client` rejection** (no questions: the miner assumes and records). On a job
  whose client asked not to be asked questions, a need no option keeps is the builder's own decided decision with
  `misses` (Watt's W0240 accepts it on such a job) and the job is delivered: the gate no longer refuses it, the
  desk takes `not-allowed` and `not-capable` only, and the reference miner's prompt says assume, record and deliver.

## [0.4.8] - 2026-10-23

### Added
- **Manual miner onboarding** (`--key-approval manual`, the new default; `auto` keeps the self-serve key). A
  registered hotkey that the subnet team has not approved gets no agent key: `POST /v1/miners/agent_key` records
  the request (hotkey, coldkey, first and last ask, client address, and an optional `contact` note from the miner)
  and answers `202 {"pending": true, "message", "retry_after_s"}`. Once approved, the same call mints the sealed key
  as before. A refused or revoked hotkey is answered 403 with the team's reason. An approval is bound to the
  hotkey's coldkey. Decisions persist in the validator's state (namespace `approval`); a pending request of a
  hotkey that deregistered is dropped. Starting under manual approval revokes every key that was never approved
  (as a revocation: deleted on the platform, job reassigned unscored) and puts its hotkey back to pending.
  `--pending-message-file` sets what a pending miner reads.
- **Operator routes and CLI.** `GET /v1/operator/key_requests?state=...`, `POST /v1/operator/approve {hotkey}`,
  `POST /v1/operator/refuse {hotkey, reason}`, `POST /v1/operator/revoke {hotkey, reason}`,
  `GET`/`POST /v1/operator/launch_equal {on}` (Bearer), and
  `cadmind-einstein-operator pending|approve|refuse|revoke|launch-equal` over them (the token read from a 0600 file, never
  printed). Revoking deletes the key, drops the admission, ends the miner's job for it without scoring anyone
  (`revoked`, uncounted) and sends it to another miner; a revoked hotkey approved again takes the entry test again.
- **Launch-equal weights**, a manual switch saved in the validator's state: `--launch-equal on|off` sets and saves
  it; without the flag the saved value is kept across restarts (off when none was ever saved), so a regenerated
  unit never switches it silently; the operator's route changes it at runtime, saved the same way. The startup
  log names the value and its source (flag, saved or default). While on, equal weight per admitted,
  registered, reachable hotkey, history ignored, never the owner's, never empty while a miner is admitted; off,
  the usual rules. The report records `launch_equal` and names the rule ("launch: equal among admitted miners");
  `cadmind-recompute` follows the record.
- **A real entry test.** `--admission-effort` (`high` by default) sets the entry test's effort and so its deadline.
  The entry test carries `no_questions` (no client to ask: the builder decides every open question), passes only
  through the client jobs' gate (the validator's own guard run, no unproven must, and the client-answers check: no
  client decision left open), and only when submitted before its deadline. The built-in brief is now a generic
  small device instead of "bring in Watt's worked example"; deployments pass their own with
  `--admission-brief-file`. Still once a day.
- The reference miners wait while their key request is pending and ask again (`--contact` sends a note).

### Changed
- **Only approved key holders take the entry test**, and only admitted miners are weighted under every rule and
  fallback.

### Fixed
- **The "kept" fallback re-sent hotkeys no longer admitted.** When the rules weighted nobody, the last non-empty
  vector was sent again for every hotkey still registered, so a revoked, disabled or deregistered-and-returned
  miner kept its share. It now keeps only the hotkeys still admitted.

## [0.4.7] - 2026-10-23

### Fixed
- **A gate refusal names every must the validator's guard refused.** Besides the survivors' `unguarded` musts, the
  words now name the musts whose per-requirement guard verdict is `unproven` (W0825), `read` or `excused`, which
  `watt-guard 9` refuses with no survivor to name (they used to say only "did not pass"). A guard without
  per-requirement verdicts still names its survivors; the words never decide the refusal.

## [0.4.6] - 2026-10-22

### Added
- **Whether a job may be split into sub-projects.** The platform sends `subprojects` (true or false) with each job;
  the validator keeps it and passes it to the builder on `work` (absent when the platform did not say). With
  `false`, the reference miner's prompt says to deliver one project. The workspace's `brief/job.toml` carries the
  same choice, and Watt refuses any `[subproject.<id>]` when it is false (W0233), so the gate's `watt status`
  refuses such a delivery with no separate check here.

## [0.4.5] - 2026-10-22

### Added
- **The lease says which jobs a builder has accepted.** The validator's lease call now sends
  `{"jobs": [...], "working": [...]}`. `working` lists the jobs whose current attempt a builder has accepted and
  that are being worked or judged. The platform uses it to charge a client's cancel only once a builder has
  accepted. Accepts, submits and rejections now send the lease on the next heartbeat (within about 5 s) instead of
  waiting up to 30 s. A platform that predates the field ignores it (it reads only `jobs`).
- **A delivered round keeps the builder's summary.** The delivered result now carries `summary` (and
  `summary_by: "builder"`) when the miner sent one with its submit. Before, a summary was kept only on undelivered
  rounds.
- **One structured log line per job event.** The format is `job-event {"event": ..., "job": ..., ...}` for these
  events: `assigned`, `accepted`, `rejected` (with its category), `submitted`, `deadline`, `gate-start` (with its
  run id), `gate-attach`, `gate-lost`, `gate-run`, `judge-retry` (with its reason), `verdict`, `attempt-failed`,
  `requeued`, `cancelled`, `ended` and `vote-recorded`. The lines hold ids, kinds and counts only: no key, no brief
  and no message to the client. An attempt keeps its last retry reason (`last_retry`) after it is judged.

### Changed
- **One rule for a part that cannot be delivered.** When the client can be asked, the builder builds everything
  that can be delivered without giving up a need and leaves the missing part as an open client decision with
  `misses`. On a `no_questions` job the same decision ends the job with `REJECT needs-client`, never a delivery;
  every other would-be question is still decided and built as usual. The reference prompt and docs/MINER.md say it
  once, the same way.
- **Sub-projects.** The prompt and docs/MINER.md say when to split a device (too big for one round), what the parent
  delivers (its own parts and each sub-device's interface, not the sub-devices), and what a sub-device's workspace
  holds (`brief/contract.toml`, `brief/parent.md`).
- **The client always reads the builder's summary.** A submission now carries the agent's final text without its
  `DONE` line, so the builder's notes on a delivered project reach the client too. A model provider's usage-limit
  notice is never sent as the builder's words.
- **A `REJECT` message is kept whole**: everything from the line to the end of the output, not its first line only.
- **Resume.** An agent that stops early is resumed up to 3 times (was once). A session that ended with no output or
  answers `No response requested.` is replaced by a new session told that the workspace holds its earlier work.
  Every run's exit code and error output are logged and kept in the job's log.
- **Answers.** The prompt says to keep a decision's `assumption` line when recording the client's answer: an answer
  that picks the assumption keeps the recorded guard. A `watt` answer now says when the client wrote and the builder
  has not read it.

### Fixed
- **A network blip no longer throws away the validator's guard run.** A failed poll of a run is asked again 3
  times (2, 4, then 8 s apart) before it counts. A judgement retried on the validator's side, or judged again after
  a validator restart, now re-attaches to the guard run it already started (`gate_run`, with what is left of its
  budget) instead of starting a second `watt report --mutate` run on the fork. A run the platform no longer knows
  (404) is started again. Before this fix, a blip cost a 6 to 15 minute rerun of the guard.
- **A miner is free for its next job as soon as it submits.** A miner used to stay busy until the validator
  finished judging its job, which could take up to 30 minutes. `max_inflight` still counts the jobs being judged,
  so the validator's load stays bounded. A job's end frees its miner of that job only, so a miner that has taken
  another job keeps it. A cancel of a submitted job no longer tells the miner to stop or cools it off. After a
  restart, a submitted job being judged holds no miner. A job judged at its deadline (never submitted) still
  holds its miner until the verdict.
- **A job every miner has tried no longer stays claimed forever.** Once every admitted miner that could take a
  job has tried it (for example one rejection and one missed accept), the job ends uncharged, instead of being
  re-queued and leased indefinitely. It ends declined, with the miners' messages, if every attempt was a
  rejection, and "didn't finish" otherwise. The second-opinion wait still applies, and a job never ends while a
  miner (busy, waiting or held off) could still take it.
- **A job re-claimed after a lapsed lease is worked again.** When the lease lapses, the platform re-queues the job
  and the validator stops its own copy. A later claim of that job now reopens the copy as a fresh round: its open
  attempt is kept as `lost` (uncounted, and its miner may take the job again), and its held failures are kept.
  Before this fix, the claim found the cancelled copy and only answered its status, so the job went round the
  platform's queue for up to 7 days.
- **The overturned-rejection rule.** A `needs-client` rejection is never overturned: on a no-questions job,
  missing a need is the client's decision alone, so that rejection is honest even when another builder later
  delivered the job. A delivery by a hotkey of the same coldkey as the rejecting one overturns nothing either. The
  rest of the abuse policy is unchanged (needs-client rejections still count in the rejection rate, and a
  rejection another miner overturns still scores 0).
- **A lost submit or reject is sent again** with a backoff on no answer, 429 or 5xx; 200, 404, 410 and other 4xx
  answers are final.
- **A revoked key or a dropped admission recovers.** While idle, the miner checks every hour that the platform still
  takes its agent key and asks for admission again; a revoked key is minted again. Before, both happened only at
  startup.
- **The local fetch reaches dual-stack hosts when IPv6 has no route.** `fetch_to_workspace` tries each checked
  address in turn, so a host whose IPv6 address comes first is reached over IPv4 instead of failing with
  `Network is unreachable`.
- **The local fetch percent-encodes the url's path and query**, so a non-ASCII or spaced path no longer fails with
  `UnicodeEncodeError` or `InvalidURL`. A redirected fetch says so plainly, so the builder checks that the stored page
  is the product it meant.


## [0.4.4] - 2026-10-22

### Added
- **A third rejection category, `needs-client`.** On a job whose client asked not to be asked questions
  (`no_questions`), a decision whose option leaves a need of the brief unmet (Watt's W0240, a decision with
  `misses`) is the client's alone. The reference miner does not decide it and does not deliver: it ends with
  `REJECT needs-client: <the decision's question>; options: ...`. The desk accepts the category (the job goes to a
  miner of another coldkey, as for the other two; when every attempt rejects, it ends declined, not charged, with the
  question shown), and the validator's answers check refuses a no-questions delivery that carries such a decision.

### Changed
- **Deliver what you can.** The reference miner's prompt and docs/MINER.md: when part of a request cannot be
  delivered, build the rest and make that part an open client decision whose option leaves it out
  (`misses = ["<need>"]`); reject only when nothing in the request can be delivered. A client's "you may quit if it
  is impossible" does not change that.
- **Fit-around data.** When a maker publishes no drawing of a product the device fits, keep looking (to-scale
  community drawings, case and accessory makers' templates, published CAD measurements) and cite one with its
  tolerance; if none exists, ask the client for measurements or a photo beside a ruler. Never refuse for missing
  data alone, and never guess silently.
- **The parts a client selected in the 3D view.** A change file may end with a block from CADmind listing them by
  view key (`build/view/device.json`), name and place. The reference miner's prompt and docs/MINER.md tell the builder
  to read the change file itself (`client_answers` gives only the client's words) and to see the parts with
  `watt inspect` (`show`).

## [0.4.3] - 2026-10-21

### Changed
- **A light judge: rubric 3** (`cadmind-einstein-rubric/3`, docs/VALIDATOR.md). The vote is a base rating, allowed
  to be imprecise, that scores miners when clients do not rate (or rate late); it does not re-do Watt. The review
  bundle's function evidence (`facts.function`) is context for the model, never read mechanically: rubric 2's caps
  and bounds from `summary.fails` and `summary.unverified` are removed. The one cap left is the reviewer's own R2 of 0
  ("it would not work as made"), which caps the sample at 0.35. The weights are unchanged; the rubric digest is now
  `sha256:48c0f1c63e43d5a883386c1a27b8e164c061b8f5c8bba6faf1cd7662f3bb086f`.
- **The vote counts at most `u = 0.4`** (was 0.6 with our vote alone, up to 0.9 with three third-party coldkeys):
  0.4 with our vote, alone or with third parties, so a client's stars clearly dominate it.
- **Votes are counted** (`--votes counted`, now the default; `live` is accepted as its old name). `--votes shadow`
  (recorded and published, `u = 0`) is still an option. At start the validator re-applies every recorded vote under
  its mode, so a switch between shadow and counted takes effect at once.
- **The calibration bar** (`cadmind_einstein.calibration.go_no_go`): every good item (`expect_min`, or a hand score of
  at least 0.5) must score above every bad item (`expect_max`, a lower hand score, or a swapped brief), and every bad
  item under 0.6. It replaces "within 0.15 of the hand score"; each item's distance from its hand score is still
  reported, and the result carries the `separation` (lowest good, highest bad, margin).

## [0.4.2] - 2026-10-21

### Changed
- **Rubric 2** (`cadmind-einstein-rubric/2`, docs/VALIDATOR.md): a device that does not work scores at most 0.35,
  whatever it looks like. The cap is applied mechanically after the reply is parsed, from the review bundle's
  **function evidence** (`facts.function`, fact sheet format 2: Watt's own verdicts -- each must and how it is
  checked, the controls and the client's products with their findings, the version re-checked under today's Watt):
  a reason in `summary.fails` (a must failing, a control a must relies on undeclared, unwired, worked by no operator or without
  travel, the client's product unreachable or not fitting) sets R2 to 0 and caps the value; a reason in
  `summary.unverified` bounds R2 at 2; the reviewer's own R2 of 0 caps the value too. Each sample records
  `raw_value`, `cap` and `value`; the public vote publishes each sample's cap (`caps`) and `cadmind-recompute`
  checks values against them. The cap rules are part of the rubric digest, which changes.
- R2's question says Watt judges the client's products as modelled: no finding is not proof of a fit with the real
  product.

## [0.4.1] - 2026-10-21

### Fixed
- **The reviewer's reply schema** showed each criterion's score as a quoted placeholder (`"<0-4>"`); a judge copied
  the type and answered `"score": "3"`, which the strict reply check refuses, so every sample was unavailable. The
  schema now shows a JSON number and the prompt says so (3, never "3"). The strict checks are unchanged; the rubric
  digest changes with the prompt.
- **`cadmind-calibrate`** stopped the whole run when the platform refused one item's bundle (404 for a version whose
  project its client deleted). That item now gets no vote (a no-go, as before) and the run goes on. An item may name
  a kept bundle file (`"bundle"`, relative to the set's file) that is reviewed instead of asking the platform. The
  reasons of unavailable samples are logged.

## [0.4.0] - 2026-10-21

### Added
- **Miner stats** (`cadmind_einstein/stats.py`): `POST /v1/miners/stats` (signed by the miner, answer signed by the
  validator) answers everything that affects a hotkey's weight: standing and its share of the current vector,
  counters over 24 hours, 7 days and lifetime (and over its coldkey's hotkeys), its last 100 jobs with every score
  part, the client's signals (downloaded yes/no, stars, changes, re-runs, refunds), the validators' votes with their
  evidence, disable counts against their thresholds, 30 days of deliveries, and the weight formula with its
  constants. Lifetime counts outlive the 7-day window through a daily rollup written at each hour's close.
  `GET /v1/stats/miners?hotkeys=` (Bearer, up to 20 hotkeys) serves the platform's miner dashboard;
  `GET /v1/stats/network` is the public leaderboard. `cadmind-miner-stats` prints your stats and checks the
  validator's signature. Imports are not counted yet (they arrive with project reuse); the answer says so.
- **Refunds as signals**: `POST /v1/signals {kind: "refund", quality, trust}`. A refund granted for the delivery's
  quality counts as a one-star rating in its place among the ratings; any other refund is recorded, not scored.
- **Quality votes, in shadow** (`cadmind_einstein/review.py`, `votes.py`, `models.py`, `calibration.py`;
  `DESIGN.md` section 13, new `docs/VALIDATOR.md`): the reference reviewer -- the rubric `cadmind-einstein-rubric/1`
  (R1 0.35, R2 0.30, R3 0.15, R4 0.10, R5 0.10), its prompt and digest, strict replies with verbatim R1 quotes,
  prompt-injection measures, review bundle checks, signed votes and the average across validators. The validator
  reviews every delivery the platform took (`--votes shadow`, the default; `--review-model`, `--review-key-file`,
  `--review-samples`, `--review-effort`, `--review-daily-usd` with an ALERT at the cap, `--review-usd-per-mtok-*`),
  publishes the votes in the hourly report (scores and signatures, never the words) and shows them to miners; in
  shadow they change no score. `cadmind-review` runs the reviewer on a bundle with your own model and key.
  `cadmind-recompute` checks every published vote's signature and value. The calibration set's structure and the
  go/no-go a model must pass before votes count; `cadmind-calibrate` runs a model over a calibration set from the
  platform's bundles, under a spend cap, and prints the go/no-go.
- Optional dependencies `review` (the Anthropic and OpenAI SDKs), only for a validator that votes.

### Changed
- The score has a baseline `B = u*V + (1 - u)*I` between the immediate part and the client's signal:
  `s = 0.4*I + 0.6*(w*C + (1 - w)*B)`. In shadow `u = 0`, so `B = I` and every score is what it was. Job parts gain
  `T`, `V`, `u` and `B`.
- **The weight vector is never empty while a miner is admitted** (under Null consensus an empty vector spreads the
  miners' emission over every registered UID): an hour whose rules weight nobody sends the last non-empty vector
  again, or, before any, equal shares per coldkey among the admitted, reachable miners. With the default genesis
  this replaces "before the first delivery nothing is weighted". Reports publish `last_vector` and
  `vector_by_hotkey`; an hour with nothing to weight logs an ALERT.
- `DESIGN.md` section 10 describes Null consensus (one weight setter: the largest stake); the principle "there is no
  LLM grader" is restated: no model decides delivery, model votes score miners.

## [0.3.12] - 2026-10-21

### Changed
- The reference miner allows Claude Code's web search: `WebSearch` is no longer in `--disallowedTools` and is
  pre-approved in `--allowedTools`. A part that fits around a product needs that product's drawings (the positions
  and sizes of its buttons, ports, camera and other protrusions), and a spec page's outline was all the agent could
  find without it. Web search runs on the model provider's side and touches nothing on the miner's machine.
  `WebFetch` stays denied: every page the agent uses is downloaded with `fetch_to_workspace` (or the hosted
  `fetch`), so it is stored in the project and cited. Every other built-in tool stays denied.
- The reference miner's prompt no longer says to use ONLY the Watt MCP tools: it names the Watt tools, the local
  `fetch_to_workspace` tool and web search, says to search the web for drawings and dimensions of every product the
  device must fit, to store each page used with `fetch_to_workspace` (or with the hosted `fetch` when the local
  tool is not there, `--no-local-fetch`) and cite it, and that a spec sheet's overall size is not enough for a part
  that fits around a product.
- `docs/MINER.md` and `SECURITY.md` say why web search is allowed and web fetch is not.

## [0.3.11] - 2026-10-20

### Changed
- The platform's MCP tools now answer a finished `watt` run, a fetch, an upload and a part lookup as short text:
  every current error first, one line each (code, location, what was found, the fix), grouped by code and fix;
  a command run again in the workspace marks the new errors and counts what else is unchanged since its last run.
  `detail: true` answers the full JSON. The REST routes answer the full JSON as before. `docs/MINER.md` says so.
- The scripted miner (`cadmind-einstein-fake-miner`) asks `detail: true` on `watt` and `watt_wait`, since it reads
  the JSON.
- The local `fetch_to_workspace` tool answers the platform's text for the upload (with the url it was asked for when
  it was redirected). A platform that gives no text answer is a tool error that names what was stored.
## [0.3.10] - 2026-10-20

### Changed
- The reference miner's prompt says there is no hand-over: an unfinished project earns nothing. When the remaining
  work looks too large, the agent starts its most valuable piece (one control, one hold), builds and tests it, then
  takes the next; the only endings are `DONE`, `REJECT`, or `time_left` under 5 minutes. It no longer says "never
  stop or hand over early because you think time is up", which left stopping because the work looked too large open.
- The reference miner's prompt no longer asks for an `UNFINISHED: <what blocks delivery>` line when time runs out
  (with "your work is kept, and the client may pay for a round that continues it"): it read as an exit.
- Without `DONE`, the reference miner's `summary` is the agent's final text (whitespace collapsed, the last 2000
  characters), or an `UNFINISHED:` line when an agent still writes one.

### Added
- The reference miner resumes an agent that ends without `DONE` or `REJECT` while more than 10 minutes remain: once,
  in the same session, told how many minutes are left and to continue with the next most valuable piece, until
  2 minutes before the deadline. Only Claude Code's CLI is resumed (`--session-id` on the first run, `--resume` on
  the second: `ClaudeSession`); an `--agent-command` agent is submitted as it ended, and the miner logs why.

## [0.3.9] - 2026-10-20

### Changed
- A round ends after one attempt the miner worked that does not deliver (a gate failure, or late and failing):
  the result is `not finished`, not charged, naming the validator's fork of the project (kept, no longer deleted),
  the gate's `stage` and `error`, and a `summary` of what blocks delivery -- the builder's own words when it gave
  them (`summary_by: "builder"`), else a sentence from the gate (`"gate"`). It no longer goes to another miner from
  scratch, so the `out of reach` ending is no longer reached. Not-accepted timeouts, copies and rejections keep their
  rules (another miner, from scratch; two coldkeys to decline). Scoring is unchanged: a timeout scores 0 at once and
  a held gate failure counts 0 unless the job's opinions came from two coldkeys.

### Added
- Continuations: a claim may carry `continuation: {base}`, its `seed` the unfinished project and `base` the
  operator's workspace of the last delivered version (`""`: none). The validator grants it with
  `continuation: true` (and `base`), the platform answering a read-only fork of the base (`reference`); `work` says
  `continuation: true` and `base: {kind: "delivered", workspace}` or `{kind: "brief"}`. The copy check subtracts the
  base's features as well as the seed's.
- `submit` takes an optional `summary`. The reference miner ends an unfinished job with `UNFINISHED: <what blocks
  delivery>` and sends it as the summary; its prompt says what a continuation is and how to start over.
- The hourly report's `watch.endings_by_coldkey` counts `not_finished` endings.

## [0.3.8] - 2026-10-20

### Changed
- The reference miner's prompt says a change round is delivered only when the whole project passes `watt status`:
  failures inherited from a version delivered under older checks are part of the job, and time left is only what
  `time_left` says.

## [0.3.7] - 2026-10-20

### Changed
- The reference miner's style-round prompt asks its agent to list every visible difference between the picked
  image and the delivered render and, for each, build it or record a decided agent decision saying why not; sizes are
  free in a style round, so a feature too thin to round can be thickened.

## [0.3.6] - 2026-10-20

### Added
- Style rounds (cadmind-watt ADR-020): a claim may carry `style.baseline`, the settled contract the platform's
  `watt style begin` answered for the delivered version the round reshapes. The validator's gate refuses a delivery
  whose own `watt report` shows another contract digest, another set of bought and world items, or any item more than
  0.001 mm or 0.001 degree from where it was delivered (stage `style`; `cadmind_einstein/style.py`). `work` says
  `style: true`, and the reference miner's prompt says what a style round may change. The no-questions check leaves
  a style round's settled client decisions open: exactly the baseline's `settled_decisions`, and none when the
  baseline does not name them.

### Changed
- The reference miner's prompt tells its agent where the client's photos are (`brief/photo-*`, named in the brief,
  and a photo sent with a change, listed by `client_answers` as kind `photo`) and to look at each with `view_image`.
  The platform now writes a client's photos into the job workspace's `brief/` (with the brief, with a change while the
  job is built, and with a change on the result), as Watt's own designer gets them; before, they never reached the miner.
  MINER.md says the same.

## [0.3.5] - unreleased

### Added
- A miner is told when the client cancels its job: `work` answers `cancelled: <job>` until the miner accepts another
  job, and `accept`, `submit` and `reject` of that job answer 410. The reference miner stops its agent (the whole
  process group) when the job is cancelled or no longer its own, and submits nothing for it.
- After a cancel the miner gets no new job for `--cancel-cooloff-s` (45 s); its first assignment after the cancel, if
  not accepted in time, scores nothing and does not count toward the job's attempts (kind `stale`).
- A cancel while the job is being judged stops the validator's guard run and deletes the validator's fork. Every fork
  that delivers nothing (a failed gate, a copy, a late attempt, a job that could not be judged) is deleted; a
  delivered fork is kept.
- `--gate-run-s` (1800 s): the budget of one validator guard run. Past it the validator stops the run, so it no longer
  holds the validator's run slot, and counts a gate timeout, as for a run Watt stopped at its wall-clock limit; the
  second gate timeout fails the attempt.
- `--judge-max-retries` (20) and `--judge-give-up-s` (4 h): a judgement that keeps failing on the validator's side
  ends the job "didn't finish", not charged, nobody scored, with an ALERT in the log.
- Agent keys: the validator mints at most `--mint-per-hour` (40) keys in all and `--mint-per-coldkey-hour` (12) per
  owner, below the platform's own ceiling; past them it answers 429 without asking the platform. Revocations are
  never counted.

### Changed
- Judging errors on the validator's side -- rate limits (429), Watt busy (409), the validator's own quotas, timeouts,
  5xx, an unreachable platform -- are retried with an exponential back-off (15 s, or 5 s for the validator's busy
  key, doubling to 10 min, with jitter), never counted against the miner and never sent to another miner. A run
  Watt stopped at its wall-clock limit is a gate timeout, no longer an immediate gate failure.
- An export the gate cannot read fails the attempt's gate; any other unexpected error while judging is retried with
  the same back-off, never in a tight loop.
- A delivered result the platform answers `charged: false` (the client cancelled while it was sent, or the delivery
  could not be kept) has its scores withdrawn and is not sent again.
- `agent_key` checks the X25519 public key before anything else (400, and no place taken in the rate limit), and a
  hotkey whose live key was minted less than 10 minutes ago gets 429 instead of a new key.
- The reference miner denies Claude Code's built-in tools (`--disallowedTools`): `--allowedTools` only pre-approves
  the MCP tools, it does not remove the shell, file and web tools. It builds nothing for an assignment whose accept
  was refused.

### Compatibility
- The validator reads the platform's `{accepted, charged, label}` answer to a result; a platform that answers without
  `charged` keeps the earlier behaviour.
- A miner should stop working on a job when `work` names it in `cancelled`; a miner that does not is not penalised for
  the first assignment it misses.

## [0.3.0] - unreleased (proposed)

### Added
- The client's answers: while a job is built its client sees the builder's open client decisions as questions and
  may answer them (or ask for a change); the platform writes each into the job workspace's `brief/` as the dated
  file Watt's own designer gets (`brief/answer-<date>-<decision>-<HHMMSS>.md`, `brief/change-<date>-<HHMMSS>.md`).
  The validator's gate now checks, on its own export of its fork (`cadmind_einstein/answers.py`), that every answer
  that arrived before the hand-over is recorded in its decision (not open, an `answer.from` quoting the file, the
  option picked as its choice); an answer after the hand-over never counts against the miner.
- No-questions jobs: a claim's `no_questions: true` (the client asked not to be asked; every developer-API job) is
  on the miner's `work` answer, and the gate refuses such a delivery while a client decision is open.
- The miner's receipt lists its recent attempts that did not pass, with why (`failures`).
- The reference miner's prompt checks `client_answers` after each `watt` command, records each answer and re-runs
  what it reaches, checks once more before it submits, and in a no-questions job decides every would-be question
  itself (`{questions}` and `{no_questions}` in a `--prompt-file` template).
- `fetch_to_workspace`, a local fetch tool for the reference miner's agent (`cadmind_einstein/fetch_mcp.py`, a stdio
  MCP server named `cadmind-fetch`, also `cadmind-einstein-fetch-mcp`): it downloads a source from the miner's own
  connection, which many sites answer when they refuse the platform's address, and uploads it into the job's
  workspace through the platform's upload route (`upload_source`). Standard library only; http and https to public
  addresses only, every redirect checked, 5 s to connect, 20 s and 8 MB per download. The reference miner writes it
  into its MCP config and allows it beside the Watt MCP tools; `--no-local-fetch` leaves it out.

### Changed
- The reference miner's prompt prefers `fetch_to_workspace` for makers' pages and datasheets (the hosted `fetch`
  remains), and asks for `fetched_by = "builder"` on the source records of what it stored.
- The reference miner's prompt runs the full mutation guard only after a passing scoped guard that covers every
  must requirement, never as a first check.

### Compatibility
- Miners must check the client's answers (the platform's `client_answers` tool) and record them, and decide every
  question in a no-questions job: a delivery that ignores an answer no longer passes the gate. Deploy the
  platform's answer relay before this validator.

## [0.2.0] - 2026-10-14

### Added
- Bittensor-style command-line flags on the validator and the reference miner: `--wallet.name`, `--wallet.hotkey`,
  `--wallet.path`, `--subtensor.network`, `--subtensor.chain_endpoint`, `--netuid`, `--logging.debug`,
  `--logging.trace`, and `--version`. `cadmind-recompute` accepts `--subtensor.network` and
  `--subtensor.chain_endpoint`.
- `__spec_version__`, derived from `__version__`, used as the weights `version_key`; a warning when the subnet's
  `weights_version` hyperparameter requires a newer validator.
- A release check: at startup (and daily on the validator) the latest GitHub release is read and a newer one is logged
  as a warning. It never downloads or runs anything; `--no-version-check` turns it off.
- The reference miner, given `--netuid`, checks once at startup that its hotkey is registered (a warning only).
- Docker: a `Dockerfile` and `deploy/docker/compose.yml` (validator and miner profiles).
- pm2: `deploy/pm2/ecosystem.config.js`.
- An opt-in updater, `scripts/auto_update.sh`, with a systemd user service and timer.
- `min_compute.yml`, GitHub Actions CI (ruff and pytest), `SECURITY.md`, `CONTRIBUTING.md` and this changelog.

### Changed
- Log output goes through the standard `logging` module (bittensor 11 has no `bittensor.logging`), with the same line
  prefixes as before.
- The weights' `version_key` is the validator's spec version rather than the subnet's current `weights_version`.

### Fixed
- A validator whose port is already taken now reports the bind error instead of an `AttributeError`.

### Compatibility
- Every earlier flag still works: `--wallet-name`, `--wallet-hotkey` and `--network` are aliases of the new names.

## [0.1.0]

The first public release.

- **Validator** (`cadmind-einstein`): claims client jobs from the CADmind platform's queue and routes each to one
  admitted miner; grants, freezes and forks job workspaces; gates the miner's result on the hosted Watt check,
  including the validator's own run of the mutation guard; reassigns failed, timed-out or copied jobs to another
  miner; delivers passing results; records the client's reaction; scores jobs from the gate, efficiency, timeliness
  and the client's signals; sets weights hourly within the rate limit (plain or commit-reveal); publishes hourly
  reports and commits each report's SHA-256 on chain.
- **Miners**: a reference agent miner (`cadmind-einstein-miner`) that runs an agent CLI restricted to the hosted Watt
  MCP server, and a scripted miner (`cadmind-einstein-fake-miner`) for local end-to-end runs.
- **Identity**: hotkey-bound agent keys, sealed to the miner (X25519, HKDF-SHA256, AES-256-GCM); every answer on a
  miner route signed by the validator's hotkey.
- **Anti-abuse**: copy detection on normalised features, second opinions across coldkeys, rejection telemetry,
  admission tests, escalating disables, and a `watch` section in every report.
- **Auditability**: `cadmind-recompute` rebuilds every score and the weight vector from the published reports and
  checks them against the on-chain commitment.
- Durable state in one SQLite file; operator credentials split by role; a hardened HTTP face meant to sit behind a
  TLS reverse proxy.
