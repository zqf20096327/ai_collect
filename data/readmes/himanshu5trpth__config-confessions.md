<div align="center">

<img src="assets/logo.png" alt="Config Confessions logo" width="220" />

# Config Confessions

*Your YAML made promises your Python never kept.*

[![MIT license](https://img.shields.io/badge/license-MIT-287c65)](LICENSE) [![Version 0.1.0](https://img.shields.io/badge/version-0.1.0-4268b2)](pyproject.toml) [![Platforms](https://img.shields.io/badge/platforms-Claude%20%7C%20Antigravity%20%7C%20ChatGPT%20%2F%20Codex-6957a0)](#install) [![CI workflow](https://img.shields.io/badge/CI-unittest-3b82f6)](.github/workflows/ci.yml)

</div>

Config Confessions (`cfg` in the terminal, `/cfg` in agent hosts) interrogates YAML, JSON, TOML, and INI configuration files against Python codebases to expose placebo hyperparameters. It traces every declared key from config file to `argparse` flags, AST read sites, bounded runtime wiretaps, and single-key perturbation checks, then scores honest wiring from 0 to 100.

## Why it matters and who benefits

A training script or service often parses a YAML file cleanly at startup while silently ignoring half of its keys. Someone sets `learning_rate: 0.0003` in `experiment.yaml` while `model.py` overwrites `lr = 0.01` on the next line, misspells `warmup_steps` as `warmup_step`, forgets to read `dropout`, or lets `argparse` `default=32` overwrite `batch_size: 64`. Experiments run for hours on placebo knobs nobody ever tested.

- **ML engineers and researchers** verify before launching expensive runs that ablation flags, learning rates, and regularization knobs actually reach the model and alter outputs.
- **Backend and platform developers** catch misspelled settings, `argparse` precedence clashes, and undeclared config reads before shipping broken defaults to production.
- **Students and reproducibility reviewers** audit paper repositories in seconds to confirm published `experiment.yaml` files control the training loop rather than sitting decorative beside hardcoded constants.
- **Team leads and CI maintainers** enforce `--fail-on-dead` gates in pull requests and inspect an offline dark-mode HTML Parameter Lineage Board without sending source files anywhere.

## How it works

![Config Confessions quick overview](assets/overview.png)

## See it run

![Config Confessions terminal and HTML board walkthrough](assets/demo.gif)

[Read the full recorded command transcript](assets/demo-transcript.txt)

## Install

Requires Python 3.10 or newer. The core runtime uses only the Python standard library. Installing `PyYAML` or `Pydantic` is optional and adds native parser support when present.

### Claude

Install as a Claude plugin from GitHub:

```text
/plugin marketplace add himanshu5trpth/config-confessions
/plugin install config-confessions@config-confessions-marketplace
/config-confessions:cfg
```

Or copy the portable skill into a local workspace:

```sh
python config-confessions/scripts/cfg.py install-host claude --workspace /path/to/your/project
```

### Antigravity

Clone directly into your Antigravity plugins folder or install into a workspace:

```sh
# Windows PowerShell
git clone https://github.com/himanshu5trpth/config-confessions.git "$HOME\.gemini\config\plugins\config-confessions"

# macOS / Linux
git clone https://github.com/himanshu5trpth/config-confessions.git ~/.gemini/config/plugins/config-confessions
```

This repository ships root `plugin.json` and `.agents/plugins/marketplace.json` for native Antigravity plugin discovery, plus `cfg install-host antigravity --workspace /path/to/your/project` for per-workspace `/cfg` installation.

### ChatGPT / Codex

Install the portable skill into a Codex workspace (uses `$cfg`):

```sh
# Windows PowerShell
git clone https://github.com/himanshu5trpth/config-confessions.git "$HOME\.codex\skills\config-confessions"

# macOS / Linux
git clone https://github.com/himanshu5trpth/config-confessions.git ~/.codex/skills/config-confessions
```

Or run `python config-confessions/scripts/cfg.py install-host codex --workspace /path/to/your/project`. For environments loading a plugin manifest, point to the repository root `plugin.json`.

### Terminal CLI via pip

```sh
git clone https://github.com/himanshu5trpth/config-confessions.git
cd config-confessions
python -m pip install .
cfg --help
```

### Direct ZIP download

[Download the source ZIP](https://github.com/himanshu5trpth/config-confessions/archive/refs/heads/main.zip), extract it, and run `python config-confessions/scripts/cfg.py --help` (or `cfg.cmd` on Windows, `./cfg` on macOS and Linux).

## Quick start

Run the offline demo against the bundled `examples/placebo-trainer` fixture first:

```sh
cfg --version
cfg demo --verbose
cfg audit --config-file examples/placebo-trainer/experiment.yaml --entry examples/placebo-trainer/train.py --format html --output lineage-board.html
cfg audit --config-file examples/clean_trainer/experiment.yaml --entry examples/clean_trainer/train.py --fail-on-dead
cfg trace --config-file examples/placebo-trainer/experiment.yaml --entry examples/placebo-trainer/train.py --smoke-cmd "python train.py --config experiment.yaml"
cfg perturb --config-file examples/placebo-trainer/experiment.yaml --entry examples/placebo-trainer/train.py --smoke-cmd "python train.py --config experiment.yaml" --keys learning_rate,dropout,epochs
cfg schema-gen --config-file examples/placebo-trainer/experiment.yaml --entry examples/placebo-trainer/train.py
cfg doctor
```

## Detailed workflow

![Config Confessions full component architecture](assets/architecture.png)

1. **Safe Config Parsing (`parsers.py`)**: Reads YAML (built-in nested subset parser or `yaml.safe_load` when installed), JSON, TOML (`tomllib` or built-in subset fallback on Python 3.10), and INI files while indexing exact declaration line numbers. Any key matching `*key*`, `*token*`, `*secret*`, or `*password*` is masked as `***REDACTED***` across all reports and skipped during perturbation.
2. **Static AST Wiring Audit (`static_wiring.py`)**: Follows local imports starting from `--entry`, extracts `argparse` flags, `dataclass` and `BaseModel` fields, `os.getenv` reads, dict subscripts (`cfg["lr"]`), `.get()` fallbacks, and attribute reads (`args.lr`). Classifies `DEAD_KEY` (declared, never read), `GHOST_KEY` (read, never declared), `TYPO_SUSPECT` (Levenshtein edit distance `<= 2`), `DEFAULT_CLASH` (YAML value vs code default mismatch), and `SHADOWED_KEY` (read from config, then overwritten with a hardcoded constant).
3. **Opt-In Bounded Runtime Wiretap (`smoke_tracer.py`)**: When `--smoke-cmd` or `cfg trace` is invoked, copies the project into an isolated temporary folder, instruments config reads without touching original files, executes the command within `--timeout`, and records exact runtime `file:line` read sites. Distinguishes `OBSERVED_READ` from `UNOBSERVED` (`UNKNOWN`).
4. **Opt-In Single-Key Perturbation Polygraph (`perturb_check.py`)**: When `cfg perturb` runs, tests one non-secret key at a time inside fresh temporary workspace copies and checks whether stdout, stderr, exit code, or artifact files change within `--timeout`. Classifies responsive keys as `BEHAVIOR_VERIFIED` (`PASS`) and unresponsive keys as `PLACEBO_NO_EFFECT` (`FAIL`).
5. **Strict Schema & Non-Mutating Repair Diff (`schema_patch.py`)**: Generates strict `dataclass` and `Pydantic` (`extra="forbid"`) schemas alongside unified diffs that remove hardcoded overwrites, fix typos, and align `argparse` defaults without editing original files.
6. **Multi-Format Reporting (`reporters.py`)**: Computes a 0 to 100 Wiring Fidelity Score and emits terminal dossiers, JSON, Markdown, SARIF 2.1.0, or a single-file offline dark-mode HTML **Parameter Lineage Board**.

## Commands and options

| Command | Purpose |
| --- | --- |
| `cfg audit [TARGET]` | Run static AST wiring audit (plus optional `--smoke-cmd` trace) |
| `cfg trace [TARGET]` | Run bounded runtime wiretap in an isolated temporary workspace |
| `cfg perturb [TARGET]` | Perturb one safe key at a time in temporary copies to check sensitivity |
| `cfg schema-gen [TARGET]` | Generate strict `dataclass` and `Pydantic` schemas plus repair diff |
| `cfg demo` | Run an offline showcase against `examples/placebo-trainer` |
| `cfg install-host HOST` | Copy the portable `/cfg` skill into `claude`, `antigravity`, `codex`, or `cursor` |
| `cfg doctor` | Check Python version, optional adapters, and bundled fixtures |

Supported options:

- `--config-file FILE`: Path to YAML, JSON, TOML, or INI config file.
- `--entry FILE`: Path to Python entrypoint file.
- `--smoke-cmd CMD`: Bounded command for opt-in runtime wiretapping or perturbation.
- `--keys K1,K2`: Comma-separated list of keys to test in `perturb`.
- `--timeout SEC`: Subprocess timeout in seconds (default: `15.0`).
- `--fail-on-dead`: Exit with code 1 if any `FAIL` finding (`DEAD_KEY`, `TYPO_SUSPECT`, `SHADOWED_KEY`, `PLACEBO_NO_EFFECT`) is detected.
- `--config FILE`: Load default options from a JSON file (see `skills/cfg/assets/cfg.config.example.json`).
- `--output FILE`: Write report output to a file instead of stdout.
- `--format {terminal,json,markdown,html,sarif}`: Select output format.
- `--verbose`: Print detective progress notes and repair diffs.
- `--quiet`: Print only the compact one-line score summary.
- `--dry-run`: Preview actions or output writes without modifying disk.
- `--help` and `--version`: Show usage help or `Config Confessions (cfg) 0.1.0`.

## Wiring Fidelity Score breakdown

Each audit starts at 100 and deducts points per verified wiring defect (`SHADOWED_KEY`: 20, `TYPO_SUSPECT`: 18, `PLACEBO_NO_EFFECT`: 18, `DEAD_KEY`: 15, `DEFAULT_CLASH`: 8, `GHOST_KEY`: 8), clamped to `[0, 100]`.

| Score | Verdict | Meaning |
| --- | --- | --- |
| 90 to 100 | **Under Oath** | Every declared parameter clocked in and did real work. |
| 75 to 89 | **Minor Perjury** | Most keys are wired, with minor fallback clashes or ghost reads. |
| 50 to 74 | **Placebo Theater** | Multiple config keys are dead, misspelled, or shadowed by constants. |
| 0 to 49 | **Full Confession Required** | Config file and runtime behavior diverge across core parameters. |

## Testing

Run the standard-library test suite from the repository root:

```sh
python -m unittest discover -s tests -v
```

## License

MIT License. Copyright (c) 2026 Himanshu Tripathi. See [LICENSE](LICENSE).
