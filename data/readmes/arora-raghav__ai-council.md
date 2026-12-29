# AI Council

**Bounded, read-only multi-model council to stress-test decisions, propositions, and code with blind rotated peer critique, Devil's Advocate review, and SHA-256 citation grounding.**

[![PyPI](https://img.shields.io/pypi/v/ai-council-cli.svg)](https://pypi.org/project/ai-council-cli/)
[![CI](https://github.com/arora-raghav/ai-council/actions/workflows/ci.yml/badge.svg)](https://github.com/arora-raghav/ai-council/actions/workflows/ci.yml)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/downloads/)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache_2.0-green.svg)](LICENSE)
[![Code style: ruff](https://img.shields.io/badge/code%20style-ruff-000000.svg)](https://docs.astral.sh/ruff/)

Single LLMs often agree with whichever way you frame a question. AI Council sends any proposition, tradeoff, or code snapshot to three independent specialist models (**Analyst**, **Critic**, **Practical**) and a **Coordinator**, runs blind rotated peer critique where reviewers must name a weakness even when agreeing, stress-tests the draft with a **Devil's Advocate**, and outputs a zero-JS static HTML decision log plus Markdown report. Reviewers never edit files, run commands, or browse the web.

<p align="center">
  <img src="docs/assets/terminal-demo.gif" alt="AI Council CLI demo running uvx ai-council-cli with blind rotated peer critique, Devil's Advocate objection, and SHA-256 citation grounding" width="840" />
</p>

---

## 30-Second Quickstart

**1. Install** (Python 3.12+):

```bash
pip install ai-council-cli
# Or run directly from a local clone:
pip install -e .
# Or run without permanent install:
uvx ai-council-cli --help
```

**2. Set your provider API key(s):**

The default multi-model profile uses Anthropic, OpenAI, and Google (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, and `GEMINI_API_KEY`):

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
export OPENAI_API_KEY="sk-..."
export GEMINI_API_KEY="..."
# Or use a single OpenRouter key (override role models with --model or --config below):
export OPENROUTER_API_KEY="sk-or-..."
```

**3. Run a proposition check or grounded file review, and open the static HTML report:**

```bash
# Test any "this vs that" proposition or tradeoff (no repo/files required):
ai-council \
  --prompt "Should we split our modular monolith into microservices now or wait 12 months?" \
  --reasoning medium \
  --view

# Or attach immutable files/notes for SHA-256 line-level citation grounding:
ai-council \
  --prompt "Review this API handler for race conditions and retry safety." \
  --repo . \
  --context src/api.py \
  --view
```

Using only `OPENROUTER_API_KEY` (or local Ollama)? Set every role with `--model all=provider/model`, and any single role with `--model role=provider/model` (a named role wins over `all`):

```bash
ai-council \
  --prompt "Review this API handler for race conditions and retry safety." \
  --repo . \
  --context src/api.py \
  --model all=openrouter/anthropic/claude-sonnet-4-6 \
  --model critic=openrouter/google/gemini-2.5-pro \
  --model coordinator=openrouter/openai/gpt-5 \
  --view
```

Want to inspect the exact files, line numbers, and SHA-256 snapshot *before* making any paid model calls? Add `--prepare-only`:

```bash
ai-council --prompt "Review src/api.py" --repo . --context src/api.py --prepare-only --run-dir ./preview
```

<p align="center">
  <img src="docs/assets/report-preview.svg" alt="AI Council static HTML report preview showing consensus verdict, disagreements, devil's advocate objection, and exact file:line citations" width="840" />
</p>

---

## See It Run (live)

<p align="center">
  <img src="docs/assets/live-run.gif" alt="Live recording of a six-model AI Council reviewing a refund handler: Qwen, GPT-OSS, Nemotron, DeepSeek and Gemini find four planted bugs and a CI gate exits with code 3" width="840" />
</p>

Two real runs, recorded live with six models from five vendors, all free or nearly free:

| Seat | Model |
|---|---|
| Analyst | `groq/qwen/qwen3.8-27b` |
| Critic | `groq/openai/gpt-oss-120b` |
| Practical | `openrouter/nvidia/nemotron-3.5-super-vl:free` |
| Coordinator | `deepseek/deepseek-chat` |
| Devil's Advocate | `google/gemini-3.5-flash-lite` |
| Explainer | `openrouter/nvidia/nemotron-3.5-lightning:free` |

**Code: "Is this refund handler safe to ship?"** (22 lines, four planted bugs)
- Found all four: SQL injection, unchecked zero or negative amounts, a check-then-update race, and paying before the database commit.
- Voted down one member's unsafe fix (wrapping an external payout in a DB transaction) and rejected the Devil's Advocate's claim that SQLite's lock removes the race, with reasons.
- `findings --fail-on high` exited with **3**, the code a CI job uses to block a merge.

**Everyday decision: "Should I buy a $650k flat now or keep renting and investing?"** (no files)
- The Devil's Advocate challenged the draft's assumption of a 20% deposit. The coordinator **accepted the objection and changed the answer**: get lender quotes at 10% and 15% down first, and lean towards renting if a move within five years is likely.

Each run also wrote a static `report.html` (no JavaScript, no network requests), and both runs can be browsed in the local web UI (`ai-council ui --open`).

Both reports are honestly labelled **draft, not accepted**: 3 of 20 code citations were only approximate, and one model left out a required field. The host checks list both rather than hiding them.

---

## Why AI Council?

| Capability | Single LLM | Naive Multi-Agent Chat | AI Council |
|---|---|---|---|
| **Blind Rotated Critique** | No cross-review | Agents see author names & reply order | Strips author identity (`F1`, `F2`, ...), rotates order across rounds |
| **Forced Weakness & Devil's Advocate** | Sycophantic agreement | Optional, often skipped | Mandatory `weakness` on every peer response + independent Devil's Advocate pass |
| **SHA-256 Line-Level Grounding** | Unchecked quotes & hallucinated lines | Unverified file references | Domain-separated SHA-256 snapshot + exact `start_line..end_line` & substring checks |
| **Zero-JS Static HTML Decision Log** | Ephemeral chat history | Console logs | Offline `report.html`, `index.html`, `report.md`, and `decisions.md` (`CSP: default-src 'none'`) |
| **Fail-Closed Resume** | Re-runs from scratch | Silent duplicate calls on retry | Exclusive `run.lock` + atomic `state.json`; marks interrupted calls `unknown` to block blind retries |

---

## How It Works

```mermaid
flowchart TB
    Task["User Prompt + Explicit --context Files"] --> Snapshot["SHA-256 Snapshot & Numbered Line Packs"]
    Snapshot --> Intake["Intake Agent (optional: up to 5+3 clarifications & depth)"]
    Intake --> Preflight["Coordinator Preflight (tool-free contract check)"]

    subgraph Graph["LangGraph Bounded State Machine (Read-Only, Text-Only)"]
        direction TB
        Preflight --> Spec1["Analyst"] & Spec2["Critic"] & Spec3["Practical"]
        Spec1 & Spec2 & Spec3 --> Critique["Blind Rotated Peer Critique (mandatory weakness)"]
        Critique --> Coord["Coordinator Synthesis + Host Citation Grounding"]
        Coord -->|"More rounds & rounds < max"| Advocate["Devil's Advocate (1-3 objections on draft)"]
        Advocate --> Spec1
    end

    Coord -->|"Complete or round limit"| Explainer["Explainer (plain-language summary)"]
    Explainer --> Outputs["report.html + report.md + index.html + decisions.md"]
```

1. **Snapshot & Budget Guard:** `--repo` alone never scans your codebase. Only explicitly listed `--context` files are snapshotted into immutable numbered packs (`60,000` UTF-16 units max per specialist), rejecting symlinks, junctions, and secret-named paths.
2. **Parallel Specialists & Blind Critique:** Each specialist runs in an isolated conversation thread. On round 2+, peer findings are anonymized (`F1`, `F2`, ...), rotated so each specialist is read first by exactly one peer, and checked to ensure every finding receives a `verdict` plus a non-empty `weakness`.
3. **Host Verification:** Every citation (`path`, `start_line`, `end_line`, `quote`) is checked byte-for-byte against the SHA-256 snapshot before the Coordinator's `complete` flag is accepted.

---

## Reasoning Levels & Backends

### Reasoning Levels (`--reasoning`)

| Level | Profile | Rounds | Calls (with default helpers) | Best For |
|---|---|---:|---:|---|
| `low` | Quick | 1 | 5 | Fast comparison with no peer debate or Devil's Advocate |
| `medium` | Standard | 2 | 10 | Code or architecture review with blind peer critique & Devil's Advocate |
| `high` | Deep | 3 | 14 | High-stakes decisions with multiple interacting constraints |
| `auto` | Adaptive (default) | 1–3 | Varies | Intake assesses ambiguity and recommends `low`, `medium`, or `high` |

*Add 1 preflight call and up to 2 intake turns to total call counts. `--max-iterations` caps rounds at `1`, `2`, or `3`.*

### Model Backends (`--transport`)

AI Council ships with a zero-bloat `ApiTransport` (`--transport api`, default) and an optional Amp workspace transport (`--transport amp`):

| Provider / Backend | Model ID Format | Auth / Configuration |
|---|---|---|
| **OpenAI** | `openai/gpt-5` | `OPENAI_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **Anthropic** | `anthropic/claude-sonnet-4-6`, `anthropic/claude-opus-4-6` | `ANTHROPIC_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **Google Gemini** | `google/gemini-2.5-pro` | `GEMINI_API_KEY` or `GOOGLE_API_KEY` |
| **OpenRouter** | `openrouter/anthropic/claude-sonnet-4-6` | `OPENROUTER_API_KEY` |
| **Groq** | `groq/llama-3.3-70b-versatile` | `GROQ_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **DeepSeek** | `deepseek/deepseek-reasoner` | `DEEPSEEK_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **Mistral** | `mistral/<model>` | `MISTRAL_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **Together AI** | `together/<organization>/<model>` | `TOGETHER_API_KEY` (or `AI_COUNCIL_API_KEY`) |
| **Local Ollama** | `ollama/qwen2.5-coder:32b` | Local Ollama server (`OLLAMA_HOST`, default `http://localhost:11434`) |
| **Custom OpenAI / Anthropic Endpoint** | `openai/<model>` or `anthropic/<model>` | `--base-url https://your-gateway.example/v1` |
| **Amp Workspace (optional extra)** | `provider/model` | `pip install "ai-council-cli[amp]"` + `ai-council setup --origin https://<workspace>.ampcode.app` |

---

## CLI & Configuration Reference

### Shell Completions

```bash
# bash (add to ~/.bashrc; works across macOS default bash 3.2+ and modern bash)
eval "$(ai-council completions bash)"

# zsh (add to ~/.zshrc, after compinit)
eval "$(ai-council completions zsh)"

# fish
ai-council completions fish > ~/.config/fish/completions/ai-council.fish
# Optional: also enable autoloaded completions when invoking the `ai-council-cli` alias
ai-council completions fish > ~/.config/fish/completions/ai-council-cli.fish
```

### Common Commands

```bash
# Run with a single model provider across all roles
ai-council \
  --prompt "Compare SQLite WAL vs Postgres for an edge telemetry buffer." \
  --model all=openai/gpt-5 \
  --reasoning medium \
  --yes

# Non-interactive run skipping intake questions
ai-council --prompt-file task.md --reasoning low --skip-intake --run-dir ./runs/task-01

# Prepare an offline snapshot with zero credentials or network calls
ai-council --config examples/council.example.json --prepare-only --run-dir ./runs/preview

# Resume an interrupted/finished run or ask a follow-up (up to 5 per finished run)
ai-council --resume --run-dir ./runs/task-01 --view
ai-council --resume --run-dir ./runs/task-01 --follow-up "What metric should we alert on first?"

# Rebuild static HTML decision log from saved runs
ai-council view --runs-root ./runs --open

# Inspect local home, workspace origin, and runs directory
ai-council setup --show

# Review local Git changes with read-only snapshot grounding
ai-council --prompt "Review local changes" --repo . --git-diff --yes

# Use a built-in or user preset and custom specialist roles
ai-council --prompt "Audit auth flow" --preset code-review --role security_reviewer --role performance_reviewer --role code_maintainer --yes

# Start the local-only loopback web UI
ai-council ui --open

# Export machine-readable JSON (ai-council-report-v1) or SARIF 2.1.0 reports
ai-council report --run-dir ./runs/task-01 --format all

# Filter structured findings from a saved run
ai-council findings --run-dir ./runs/task-01 --severity high --sort confidence

# Gate CI on a finished run: exit 3 on high or critical findings, 2 if the run is unfinished
ai-council findings --run-dir ./runs/task-01 --fail-on high

# See what blocks a saved run; allow a possibly billed call to be made again; clear a stale lock
ai-council recover --run-dir ./runs/task-01
ai-council recover --run-dir ./runs/task-01 --retry-unknown
ai-council recover --run-dir ./runs/task-01 --clear-lock

# Browse history, compare runs, or prepare a verified rerun
ai-council history list --usage
ai-council history compare --left ./runs/run-a --right ./runs/run-b

# Export and verify a deterministic, sanitized review bundle (.zip)
ai-council bundle export --run-dir ./runs/task-01 --bundle ./task-01.zip
ai-council bundle verify --bundle ./task-01.zip

# Manage presets, specialist roles, and batch / scheduled runs
ai-council presets list
ai-council roles list
ai-council batch run --spec ./batch.json --runs-root ./runs/batch --yes
```

### When a Call Fails

- **Rate limited (HTTP 429):** retried up to twice, waiting as long as the provider asks (at most 30 seconds per wait).
- **Refused or never reached** (missing key, no credit, wrong model, no connection): recorded as `rejected`. Nothing was generated, so `--resume` makes the call again.
- **Timed out, cut off or server error:** recorded as `unknown`, because it may have been billed. `--resume` refuses until you run `ai-council recover --retry-unknown`.

Replies that are already saved are never paid for again.

### Machine-Readable Reports (`report.json` & `report.sarif`)

Every completed or partial council run writes `report.json` (`schema_version: "ai-council-report-v1"`) alongside `report.md` and `report.html`. Each JSON report contains `run_id`, `status`, `snapshot_sha256`, `models`, `citations` verification summary, structured `findings` (with `finding_id`, `title`, `decision`, `severity`, `confidence`, `category`, `status`, `evidence`, and `risks`), `disagreements`, `unresolved`, and `usage` availability metadata without exposing credentials or local environment secrets. Use `ai-council report --run-dir <dir> --format sarif` (or `--sarif` on `run`) to emit SARIF 2.1.0 for CI code-scanning integration.

### Configuration File (`examples/council.example.json`)

Use [`examples/council.example.json`](examples/council.example.json) as a template for reusable tasks, custom specialist role IDs, or helper overrides (`intake`, `advocate`, `explainer`). CLI flags (`--prompt`, `--model`, `--context`, `--reasoning`, `--transport`, `--base-url`) override file settings.

Run data is stored outside your repository by default (`~/.local/share/ai-council` on Linux, `~/Library/Application Support/ai-council` on macOS, `%LOCALAPPDATA%\AI-Council` on Windows), overridable via `AI_COUNCIL_HOME`.

---

## Roadmap

Ordered by what most increases trust that a council beats asking one model. The full plan is in [ROADMAP.md](ROADMAP.md).

| Stage | Focus | Highlights |
|---|---|---|
| **Now (v0.3)** | Safe to leave unattended | Spend cap with an estimate shown up front · model fallback for refused calls only · release automation ([#21](https://github.com/arora-raghav/ai-council/issues/21)) |
| **Next (v0.4)** | Prove it, and go where reviews happen | Public benchmark (council vs a single model on planted issues) · GitHub Action with PR comments, SARIF and `--fail-on` · MCP server for Claude Code, Cursor and other agents |
| **Later (v0.5+)** | Deeper councils, more decisions | Suggested context you approve · outcome tracking · councils for contracts, vendors, hiring and property · PDF and web input · team decision log with Slack or Teams |

The read-only, text-only boundary will not change: reviewers will never run code, edit files or browse.

---

## Documentation & Community

- **[Architecture Deep Dive](docs/architecture.md)** — LangGraph state machine, blind rotated critique, SHA-256 citation grounding, `RunLedger`, and `LLMTransport` boundary.
- **[Windows & Enterprise Setup](docs/windows-enterprise.md)** — PowerShell launchers (`launchers/`), custom pip indices (`PIP_INDEX_URL`), corporate TLS certificates, and Amp workspaces.
- **[Contributing Guide](CONTRIBUTING.md)** — Development setup, running tests & `ruff`, and pull request checklist ([starter issues](https://github.com/arora-raghav/ai-council/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [GitHub Discussions](https://github.com/arora-raghav/ai-council/discussions)).
- **[Roadmap](ROADMAP.md)** — What comes next and why, in priority order.
- **[Security Policy](SECURITY.md)** — Threat model, read-only boundaries, and vulnerability reporting.

## License

[Apache-2.0](LICENSE)
