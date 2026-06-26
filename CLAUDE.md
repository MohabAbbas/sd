# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

OctoBot is an open-source cryptocurrency trading bot (Python 3.13). Historically OctoBot was split across many separate repositories (OctoBot-Commons, OctoBot-Trading, OctoBot-Tentacles, etc.). This repo is a **monorepo** that vendors all of those as subpackages under `packages/`, built and tested with [Pants](https://www.pantsbuild.org/) 2.30.

## Repository layout

- `octobot/` — the top-level orchestration package (`octobot.cli:main` is the entrypoint). Loads config, authenticates with the community/cloud, installs/repairs tentacles, then constructs and runs an `OctoBot`, `OctoBotNode`, or `OctoBotBacktestingFactory` instance. Importable as `octobot.*`.
- `packages/<name>/` — the former standalone repos, each its own source root with its own `BUILD`, `requirements.txt`, `standard.rc`, and `tests/`. Each imports under a name distinct from its folder (see mapping below).
- `packages/tentacles/` — source for the **Default** tentacles (evaluators, strategies, trading modes, exchange connectors, web/telegram interfaces). These are NOT imported directly; they are packaged into a tentacles zip and installed into a `tentacles/` folder at runtime (see Tentacles below).
- `tests/` — integration tests for the top-level `octobot` package plus shared test utilities (`tests/test_utils/`) consumed by tentacle tests.
- `additional_tests/` — backend integration tests (exchanges, supabase, historical backends) run outside the standard matrix.
- `pants-plugins/python_plugins/` — local Pants backend plugin.
- `infra/` — Ansible deployment for the sync server.

### Package folder → import name (from `pants.toml` / root `BUILD`)

| folder | import name |
|---|---|
| `packages/commons` | `octobot_commons` |
| `packages/trading` | `octobot_trading` |
| `packages/trading_backend` | `trading_backend` |
| `packages/evaluators` | `octobot_evaluators` |
| `packages/backtesting` | `octobot_backtesting` |
| `packages/services` | `octobot_services` |
| `packages/tentacles_manager` | `octobot_tentacles_manager` |
| `packages/async_channel` | `async_channel` |
| `packages/connectors` | `octobot_connectors` |
| `packages/agents` | `octobot_agents` |
| `packages/flow` | `octobot_flow` |
| `packages/node` | `octobot_node` |
| `packages/sync` | `octobot_sync` |
| `packages/binary` | (native/binary helpers) |

## Architecture notes

- **Layered dependency flow**: `octobot_commons` is the shared base (config, logging, databases, enums, profiles, signals). `octobot_trading`, `octobot_evaluators`, `octobot_backtesting`, and `octobot_services` build on it. The top-level `octobot` package wires everything together and is the only place that knows about all layers at once. Cross-package communication is heavily async and channel-based via `async_channel`.
- **Tentacles are the plugin system.** Strategies, evaluators, trading modes, exchange connectors, and UI all live as tentacles, not in the core. Per the contributing guide: changes specific to a strategy or an exchange belong in a tentacle, not in core code. Core changes for a single cryptocurrency/pair are rejected unless generalized.
- **Distributions / run modes** (selected in `octobot/cli.py`): standard self-hosted bot, `node` (master/consumer cluster mode, `OctoBotNode`), `sync` server, and `backtesting`. The `--simulate` flag forces paper trading. Cloud vs self-hosted behavior branches on `constants.IS_CLOUD_ENV`.
- **Community/cloud integration** lives in `octobot/community/`: authentication, remote profile/config fetching, Supabase backends, and Sentry error tracking.
- **Optional dependencies**: per the contributing guide, non-essential third-party imports must be made optional at import time so the core still imports without them (`cli.py` itself wraps its imports in a `try/except ImportError` with an install hint).

## Common commands

This project builds with **Pants**, but day-to-day development is usually done with **pip + pytest** directly (as CI does). Pants is required for building wheels and Docker images.

### Run the bot
```sh
python3 -m pip install -Ur requirements.txt   # or requirements + full_requirements
python3 start.py                               # start the bot
python3 start.py -s                            # simulator (paper trading) only
python3 start.py -b -bf <file>                 # backtesting on a data file
python3 start.py tentacles --install --all     # install tentacles (required before first real run)
python3 start.py --help                        # all CLI args and subcommands (tentacles/node/sync)
```
After installing the wheel, the entrypoint is also exposed as the `OctoBot` console script.

### Tests (pip/pytest, matches CI)
Tests are run **per package**, from inside that package's directory, because each is its own source root:
```sh
# top-level octobot package (run from repo root, requires installed tentacles)
pytest tests -n auto --dist loadfile

# a subpackage
cd packages/commons && pytest tests -n auto --dist loadfile

# packages/node and packages/flow need the repo root on PYTHONPATH (for tentacles import)
PYTHONPATH=.:$PYTHONPATH pytest packages/node/tests -n auto --dist loadfile

# packages/tentacles_manager runs without xdist
cd packages/tentacles_manager && pytest tests

# a single test
pytest tests/path/to/test_file.py::test_name
```
Set `DISABLE_SENTRY=True` when running tests. `pytest-asyncio`, `pytest-xdist`, `pytest-timeout`, and `pytest-cov` are configured (`dev_requirements.txt`).

### Tests (Pants)
```sh
pants test ::                          # everything
pants test packages/commons::         # one package
```

### Lint
Pylint with per-area config (`standard.rc`, `max-line-length=100`; CI treats only pylint exit code 1 as failure):
```sh
pylint --rcfile=standard.rc octobot/
pylint --rcfile=packages/commons/standard.rc packages/commons/   # package-local rc when present
```

### Build / package (Pants)
```sh
pants package :OctoBot          # build the python wheel/sdist (dist/)
pants package :docker           # build the Docker image locally
pants package :start            # build the pex binary
```

## Conventions

- Target Python is **3.13** (Pants pins `==3.13`; min interpreter `>=3.12`).
- PEP8, max line length **120** per the contributing guide (note pylint's `standard.rc` is set to 100).
- Prefer generators/comprehensions over explicit loops; prefer `try/except` over `if` when the branch is almost always true; use local variables only when they improve clarity.
- New dependencies are discouraged — discuss in an issue first, or make the import optional.
- All source files carry the GPL-3.0 header (copyright Drakkar-Software). Keep it on new files.
- PRs against the upstream OctoBot and Tentacles repos target the `dev` branch (other repos use `master`); every change should come with pytest test(s) under the relevant `tests/` directory.
</content>
</invoke>
