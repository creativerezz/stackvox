# CLAUDE.md

This file guides Claude Code (claude.ai/code) when working in this repository.

## Overview

stackvox is offline text-to-speech built on Kokoro-82M (Apache 2.0, ~340MB ONNX
model) via `kokoro-onnx`, running CPU-real-time and playing straight to the
system audio device. It is usable three ways: as an importable Python library,
as the `stackvox` CLI, and as a long-lived unix-socket daemon that keeps the
model resident so shell scripts can request speech in ~13ms.

## Commands

This is a setuptools/pip project (`pyproject.toml`, no lockfile). Use **pip** in
a venv — do not introduce another package manager.

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"            # editable dev install with test/lint tooling

pytest                              # run the test suite (tests mock the model — no 340MB download)
ruff check .                        # lint
ruff format .                       # auto-format
ruff format --check .               # verify formatting without changing files
mypy                                # type-check (config in pyproject targets stackvox + tests)

pre-commit install --install-hooks            # ruff lint/format on staged files
pre-commit install --hook-type commit-msg     # commitizen conventional-commit validation
```

CLI / daemon (the `stackvox` console script → `stackvox.cli:main`; also
`python -m stackvox`):

```bash
stackvox "Hello world"              # bare text → speak in-process (loads model each run)
stackvox speak "Hi" --voice bf_emma # explicit; --out FILE writes a wav instead of playing
stackvox voices                     # list voice ids
stackvox welcome                    # multilingual welcome
stackvox completion bash            # print bash completion script
stackvox install-helper             # copy the stackvox-say bash helper to ~/.local/bin (--prefix DIR)

stackvox serve                      # run the daemon in the foreground (model stays resident)
stackvox say "Hello"                # send text to the running daemon (fails if not running)
stackvox status                     # daemon up? + version / PyPI update info
stackvox stop                       # graceful daemon shutdown

stackvox-say "text"                 # bash helper: talks to the daemon socket via nc (~13ms)
```

Tests run on Python 3.10–3.13; keep new tests model-free (mock `Stackvox`).
Releases are automated via release-please — do **not** run `cz bump` or tag/publish manually.

## Architecture

Package lives in `stackvox/`. Key modules:

- `engine.py` — core `Stackvox` class plus module-level `speak()` / `synthesize()`
  one-shot helpers. Loads the Kokoro ONNX model (downloading + caching weights on
  first use), exposes `synthesize`, `speak` (blocking/non-blocking), `voices`, and
  `speak_sequence` (concurrent synthesis, gapless concatenated playback). The
  one-shot helpers reuse a lazily-built, lock-guarded module-level engine.
- `cli.py` — argparse CLI. `main()` dispatches subcommands (`speak`, `say`,
  `serve`, `stop`, `status`, `voices`, `welcome`, `completion`, `install-helper`);
  bare text or piped stdin defaults to `speak`. This is the only place that
  `print()`s user-facing output.
- `daemon.py` — long-lived daemon over a `UnixStreamServer`. Preloads Kokoro,
  runs a single worker thread draining a bounded queue (`MAX_QUEUE = 2`, excess →
  `busy`). Protocol: one JSON object per connection, replies `ok` / `busy` /
  `err: <msg>`; plain text is accepted as `{"text": line}`. Commands `ping` /
  `stop`. On macOS a CoreAudio property listener marks audio "dirty" on default-
  output-device changes so playback follows device switches via PortAudio
  re-init. Also the Python daemon client API (`say`, `send`, `stop`, `ping`,
  `is_running`).
- `paths.py` — single source of truth for filesystem paths: `cache_dir()`
  (`~/.cache/stackvox`, override `STACKVOX_CACHE_DIR`), `socket_path()`
  (`daemon.sock`), `pid_path()`. Always go through this module, not ad-hoc
  `~/.cache/...`.
- `config.py` — loads per-user `[defaults]` (voice/speed/lang) from a TOML config
  (`~/.config/stackvox/config.toml`, override `STACKVOX_CONFIG`). CLI flags win
  over config, config wins over built-in defaults.
- `updates.py` — opt-in PyPI update check, invoked only at `status` and daemon
  startup; skipped in CI. `STACKVOX_NO_UPDATE_CHECK=1` disables it.
- `data/stackvox-say` — the bash helper shipped as package data and installed onto
  PATH by `stackvox install-helper` (not auto-installed by setuptools).
- `__main__.py` — `python -m stackvox` entry point delegating to `cli.main`.

Defaults: voice `af_sarah`, speed `1.0`, lang `en-us`. Tests live in `tests/`,
examples in `examples/`.

## Conventions

- Library code (`stackvox/`) uses `logging`, never `print()`; only `cli.py` prints
  user-facing output.
- All filesystem paths go through `stackvox.paths`.
- Wire-protocol constants (queue sizes, timeouts, buffer sizes) are named module
  constants, not inline magic numbers.
- Conventional Commits, enforced by a commit-msg hook (`cz commit` is available).
