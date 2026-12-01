# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This repo is the Bittensor side (mainnet subnet 42) of CADmind's **einstein** engine. It holds the validator (job
desk, Watt gate, scoring, hourly weights and reports) and two reference miners. Watt (the CAD toolchain) and the
CADmind platform (accounts, job queue, billing, the agent bench) are hosted services reached over HTTP. None of
their code is here.

`DESIGN.md` is the authoritative description of the protocol and its principles. Module docstrings cite its
sections ("DESIGN.md section 5"), so read the cited section before you change behaviour. The docstrings are long,
precise specifications of behaviour. Keep them accurate when the code changes.

## Commands

```bash
python3.12 -m venv .venv
.venv/bin/pip install -e '.[dev]'                       # bittensor 11, pytest, ruff ('.[review]' adds the Anthropic/OpenAI SDKs)
.venv/bin/python -m pytest -q                           # full suite
.venv/bin/python -m pytest tests/test_einstein_points.py -q
.venv/bin/python -m pytest tests/test_einstein.py::TestDesk::test_name -q
.venv/bin/python -m pytest -q -k weight_ramp
.venv/bin/ruff check . && .venv/bin/ruff format --check .   # line length 100
```

CI (`.github/workflows/ci.yml`) runs ruff check, ruff format --check and pytest on Python 3.12. Run pytest from the
repo root, because test modules import shared fakes with `from tests.test_einstein import ...`. Don't install the
separate `bittensor-cli` package: bittensor 11 ships its own `btcli`, and the two collide.

Console scripts (see `[project.scripts]`): `cadmind-einstein` (validator), `cadmind-recompute` (auditor),
`cadmind-einstein-operator`, `cadmind-einstein-miner`, `cadmind-einstein-fake-miner`, `cadmind-einstein-fetch-mcp`,
`cadmind-miner-stats`, `cadmind-review`, `cadmind-calibrate`, `cadmind-judge`.

For a local end-to-end run without a chain, start `python -m cadmind_einstein.daemon ... --dev-uri //Validator
--metagraph-file hotkeys.json` (always a dry run) with `python -m cadmind_einstein.fake_miner --uri //Alice ...`.
Both need a platform at `--platform`. The full command lines are in those modules' docstrings.

## Architecture

The README's "Layout" table gives one line per module. The big picture is three groups in `cadmind_einstein/`.

**The validator** (`daemon.py`, the `cadmind-einstein` command):
- `daemon.py` parses flags, wires everything together and runs the main loop. Every hour it writes
  `STATE/reports/hour-N.json` (canonical JSON, hash-chained), sets weights on chain and commits the report's
  SHA-256.
- `desk.py` (the largest module) is the job state machine: claimed → assigned → working → judging → done. It
  covers routing, acceptance, reassignment, job endings (delivered / not finished / declined / didn't finish /
  no change), admission and abuse disables (`Desk.enforce`).
  - The gate is `Desk._gate`. The miner's `watt status` must say deliverable. The validator then reruns the
    mutation guard on its own fork.
  - Slow platform calls run in a bounded worker pool, so `tick()` never blocks. The lease heartbeat runs on its
    own thread.
- `scoring.py` holds `JobOutcome`, `Ledger` and the `POINTS` event table. Each event has rating points (`s`, which
  decide the lane) and weight points (`w`, which decide pay). The module also computes dated point changes, the
  rating, the 7-day weight, the vector and the hourly report. It contains `recompute` / `cadmind-recompute`,
  which rebuilds every score from the published reports.
- `store.py` keeps durable state in one SQLite file (WAL, `synchronous=FULL`) as JSON rows in a namespaced
  key-value table. A desk mutation and its ledger writes share one `Store.tx()`. The lock order is always the
  desk's lock, then the store's.
- Supporting modules:
  - `platform.py`: client of the platform's agent and queue APIs, with three operator keys by role.
  - `chain.py`: metagraph reads, weights within the rate limit, commitments.
  - `service.py`: the HTTP face on stdlib `http.server`. Miner routes are signed with `btauth/1`, operator
    routes use a bearer desk token, and public routes need no auth.
  - `similarity.py`: copy detection.
  - `improvement.py`: improvement-lane jobs.
  - `answers.py` and `style.py`: gate checks that read the project export.
  - `stats.py`: miner stats.
  - `onboarding.py`: operator commands.

**Quality votes** (recorded and published, never scored):
- `judge.py`: one judge, with versions in `VERSIONS` and prompts in `judge_prompt*.md`.
- `judge_tools.py` and `judge_workspace.py`: the tools variant, used only in CADmind's pipeline and never by a
  validator.
- `review.py`: the review bundle and signed votes.
- `votes.py`: the validator's review queue.
- `models.py`: Anthropic and OpenAI SDK backends, with a daily spend cap.
- `calibration.py`.
- `archive.py`: per-job JSONL kept past the 7-day window and never served.

**Miners**:
- `agent_miner.py`: runs an agent CLI against the Watt MCP server.
- `fetch_mcp.py`: local stdio MCP fetch tool.
- `self_review.py` and `miner_bundle.py`: optional pre-submit review with the validators' judge.
- `auto_update.py`: picks up release tags between jobs, then `os.execv`.
- `fake_miner.py`: a scripted miner with no model, for local runs.

`cli.py` holds the shared Bittensor-style flags (`--wallet.name`, `--subtensor.network`, `--netuid`, ...) and the
logging setup. `version.py` holds the release check.

## Invariants to preserve

- **No model decides** a delivery, a score, a weight or a route. Judge votes are recorded and published only.
- **Weights:**
  - Weight is never burned.
  - The subnet owner's hotkey is never weighted.
  - Only admitted miners are ever weighted, under every rule and fallback.
  - The vector is never empty while a miner is admitted.
- **Older reports must still recompute.** A scoring rule change publishes its parameters in the report's
  `constants`. `cadmind-recompute` reads a report that lacks them the way it was made. For examples, see how 0.6.31
  added `uncounted_improvement_failures` and 0.6.32 added `repeat`. A report from another version whose numbers
  differ is listed `not_checked`, not reported as a mismatch.
- **The judge is versioned by digest.** `Judge.digest` hashes the prompt file, reply schemas, switches, sampling
  and check constants. Never edit an existing `judge_prompt*.md` or anything else a version's digest covers. A
  change is a new version with its own prompt file. Register it in `judge.VERSIONS` and in `pyproject.toml`'s
  `package-data`. It needs the subnet owner's approval, because it changes every validator's value scale.
- **Command-line flags are a deployment contract.** Never remove or rename a flag. Add new names as aliases.
- **Durable state goes through `Store.tx()`.** A crash then leaves either the state before the mutation or the
  state after it, never something in between.

## Tests

- Tests run in process against fakes, with no network and no chain. The shared rig lives in
  `tests/test_einstein.py`:
  - `FakePlatform`: an in-memory platform. A miner "works" by setting its workspace's files and verdict.
  - `Clock`, `wait_state`, `passing`, `GOOD`.
  - Keypairs `A`–`D`, `OWNER` and `VALIDATOR`, made from `//Alice`, `//Bob` and so on.
- Other rigs are also imported across modules, for example `Rig` from `test_einstein_durable.py` and `ReviewRig`
  / `FakeModel` / `BundlePlatform` from `test_einstein_votes_stats.py`. Reuse them rather than writing new fakes.
- Desk tests build a `Desk` with an injected `Clock` and a seeded `random.Random`. They drive it with
  `desk.tick()` and then `desk.wait_idle()`, so worker-pool tasks finish.
- The suite mixes `unittest.TestCase` classes and plain pytest functions. Test-only ruff ignores are in
  `pyproject.toml`.

## Changes, docs and releases

- **Docs:** behaviour that miners or validators see is described in several places. Update the relevant ones
  together:
  - `DESIGN.md` (and the section the code cites)
  - `docs/MINER.md`
  - `docs/VALIDATOR.md`
  - `README.md`
  - the module docstrings
- **Changelog and PRs:** add a `CHANGELOG.md` entry under `## [Unreleased]`. A change to scoring, weights or the
  protocol changes what miners are paid for. Its pull request should explain that effect (CONTRIBUTING.md).
- **Releases:** releases are tagged `vMAJOR.MINOR.PATCH` from `main`. In history, a release is its own commit
  (`release X.Y.Z: <summary>`). It bumps `__version__` in `cadmind_einstein/__init__.py` and moves the Unreleased
  entries under a dated version heading.
- **Spec version:** it is `10000*MAJOR + 100*MINOR + PATCH`, with each part below 100. The validator uses it as
  its `version_key` when it sets weights.
- **Commit subjects** state the new behaviour in plain words: `area: ...` or `feat(area): ...`.
