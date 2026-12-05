# VeriGraph

English | [中文](README_ZH.md)

[![Python 3.10+](https://img.shields.io/badge/python-3.10%2B-blue.svg)](pyproject.toml)
[![LangGraph](https://img.shields.io/badge/orchestration-LangGraph-1c3c3c.svg)](SDYJ_Agents/workflow/graph.py)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/hwfengcs/VeriGraph/actions/workflows/ci.yml/badge.svg)](https://github.com/hwfengcs/VeriGraph/actions/workflows/ci.yml)

**Evidence-grounded LangGraph multi-agent research with human-in-the-loop checkpoints, deterministic Trace v2 replay, and reproducible benchmark gates.**

> Most open-source "deep research" demos chain opaque LLM loops that burn tokens, invent citations, and break silently on API timeouts. **VeriGraph** *(Python package: `SDYJ_Agents`; CLI: `verigraph` / `sdyj`)* treats multi-agent research as an auditable state machine: plans pause at an explicit `interrupt_before` approval gate backed by SQLite checkpoints, every claim is audited against deduplicated `[E#]` evidence IDs, and every run emits a replayable Trace v2 bundle.

---

## 30-Second Zero-Key Quickstart

Experience the full LangGraph workflow — **Planning -> HITL Interrupt -> Multi-Source Retrieval & Dedup -> Citation Guard -> Trace v2 Replay** — with **zero API keys**:

```bash
git clone https://github.com/hwfengcs/VeriGraph.git
cd VeriGraph
pip install -e ".[dev]"

# 1. Interactive Zero-Key demo (approve or revise the plan at the HITL gate)
python main.py demo

# 2. Non-interactive Zero-Key demo (auto-approves; add --simulate-revision to test the revise loop)
python main.py demo --auto-approve

# 3. Run the 6-scenario Offline Deterministic Guardrail Ablation
python main.py benchmark ablation

# 4. Deterministically replay the bundled Trace v2 run offline
python main.py replay examples/sample_trace.json
```

---

## LangGraph Architecture

Every transition, interrupt, retry, and citation validation step maps directly to [SDYJ_Agents/workflow/graph.py](SDYJ_Agents/workflow/graph.py) and [SDYJ_Agents/workflow/nodes.py](SDYJ_Agents/workflow/nodes.py):

```mermaid
flowchart TD
    START([START]) --> COORD["Coordinator<br/>(intent classification & state init)"]
    COORD --> C_EDGE{should_continue_to_planner}
    C_EDGE -->|GREETING / INAPPROPRIATE| END_SIMPLE([END: direct response])
    C_EDGE -->|RESEARCH| PLAN["Planner<br/>(create_research_plan / modify_plan)"]
    PLAN --> HITL[["HITL Interrupt Gate<br/>interrupt_before=['human_review']<br/>SqliteSaver checkpoint"]]
    HITL --> REVIEW["human_review<br/>(approve or attach user_feedback)"]
    REVIEW --> H_EDGE{should_continue_research}
    H_EDGE -->|plan_approved = False| PLAN
    H_EDGE -->|plan_approved = True| RES["Researcher<br/>(Tavily / arXiv / MCP + URL Dedup -> E1..En)"]
    RES --> R_EDGE{should_generate_report<br/>evidence summary + task progress + max_iter}
    R_EDGE -->|insufficient & pending tasks| RES
    R_EDGE -->|sufficient / budget / degraded| RAP["Rapporteur + Citation Guard<br/>(relevance budget -> inline [E#] -> validate_citations)"]
    RAP --> END_DONE([END: Report + Trace v2 + SqliteSaver Bundle])
```

Deep engineering design notes, trade-offs, and known limitations live in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

---

## Reproducible Guardrail Evaluation

Instead of cherry-picked qualitative screenshots, VeriGraph ships a 6-scenario Golden Dataset ([SDYJ_Agents/evaluation/scenarios.py](SDYJ_Agents/evaluation/scenarios.py)) and a 3-way ablation runner ([SDYJ_Agents/evaluation/ablation.py](SDYJ_Agents/evaluation/ablation.py)).

> **Honest Scope Note (`offline_deterministic_guardrail_benchmark`):** The table below is generated in **offline deterministic mode** using canned LLM responses (with deliberate fabricated citation IDs `[E99]`/`[E42]` and injected tool/LLM failures) over fixed multi-source fixtures. It measures **engineering guardrails** (URL deduplication, post-generation citation validation, fault degradation, trace completeness) — **not** real LLM reasoning quality. Run `--live` with your own provider key to benchmark a real model on the exact same 6 scenarios.

| Configuration | Overall Score | Citation Validity | Invalid IDs Surviving | Body Citation Coverage | Grounded Key Findings | Trace Completeness | Avg Evidence Items | Avg Tokens |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Single-Pass Baseline (Unverified) | 0.6830 | 47.14% | 16 | 91.67% | 0.00% | 80.00% | 2.67 | N/A (offline) |
| Multi-Agent (No Dedup / No Citation Guard) | 0.9121 | 82.47% | 18 | 85.00% | 95.83% | 100.00% | 4.00 | N/A (offline) |
| **VeriGraph Full (Dedup + Citation Guard + Retry)** | **0.9465** | **100.00%** | **0** | **93.33%** | **95.83%** | **100.00%** | **3.50** | N/A (offline) |

Inspect the committed artifacts directly without running any code:

- Full 6-scenario ablation breakdown: [evals/results/offline_guardrail_ablation.md](evals/results/offline_guardrail_ablation.md) | [JSON](evals/results/offline_guardrail_ablation.json)
- Real generated evidence-grounded report: [examples/sample_report.md](examples/sample_report.md)
- Replayable Trace v2 artifact: [examples/sample_trace.json](examples/sample_trace.json)
- CI benchmark gate summary (6 scenarios, determinism repeats = 2): [examples/eval_summary.json](examples/eval_summary.json)

### Excerpt from [examples/sample_report.md](examples/sample_report.md)

Generated by `python main.py demo --auto-approve` (the draft deliberately injects a fabricated `[E99]`, which `validate_citations()` strips before delivery while preserving verified `[E1]`–`[E5]` links):

> - Explicit graph checkpoints with pre-execution interrupts let humans revise plans before broad tool calls execute `[E1][E5]`.
> - Post-generation citation validation strips fabricated IDs so body coverage cannot be inflated `[E4]`.
>
> **References**
> - `[E1]` LangGraph Overview: Durable Execution and Human-in-the-Loop — `docs.langchain.com`
> - `[E4]` Evaluating Citation Grounding in Retrieval-Augmented Research Agents — `arxiv.org`
> - `[E5]` Human Approval Gates for Cost-Bounded Multi-Agent Planning — `arxiv.org`

---

## Key Engineering Capabilities

- **3-Layer Citation Integrity** ([SDYJ_Agents/utils/evidence.py](SDYJ_Agents/utils/evidence.py)): Relevance- and character-budgeted evidence selection (`select_evidence_for_prompt`) -> prompt-enforced `[E#]` inline citations with metered heuristic backfill -> post-generation `validate_citations()` that strips every non-existent `[E#]` and excludes auto-generated reference lists from body coverage.
- **Human-in-the-Loop + Durable SQLite Resume** ([SDYJ_Agents/workflow/graph.py](SDYJ_Agents/workflow/graph.py)): `interrupt_before=["human_review"]` pauses before any retrieval runs. Every research run persists `outputs/runs/<run-id>/checkpoint.sqlite` so crashed or cancelled runs continue via `python main.py resume <run-id>`.
- **Graceful Fault Degradation** ([SDYJ_Agents/utils/llm_retry.py](SDYJ_Agents/utils/llm_retry.py)): Exponential backoff retries transient LLM failures (429 / timeout / 5xx) inside `InstrumentedLLM` while keeping 1 logical call per trace entry. Permanent section or task failures degrade to visible placeholders and record `degraded_events` rather than aborting the run.
- **Trace v2 & Prompt-Hash Replay** ([SDYJ_Agents/utils/tracing.py](SDYJ_Agents/utils/tracing.py), [SDYJ_Agents/replay.py](SDYJ_Agents/replay.py)): Stores `trace.json`, `events.jsonl`, `state.final.json` (or `state.partial.json`), and `replay_cache`. Replay matches normalized prompt hashes (stripping `CURRENT_TIME`) so traces survive call-order refactors.
- **Dual-Track CI Benchmark Gates** ([SDYJ_Agents/evaluation/runner.py](SDYJ_Agents/evaluation/runner.py), [SDYJ_Agents/evaluation/judge.py](SDYJ_Agents/evaluation/judge.py)): Deterministic offline CI gates (`--fail-under`, `--determinism-repeats`, `--compare-summary`) plus `--live` real-model runs with batched LLM-as-judge faithfulness scoring.

---

## Full Live Setup (With Real LLM & Search APIs)

### 1. Configure `.env`

```bash
cp .env.example .env    # Windows PowerShell: Copy-Item .env.example .env
```

Set **one** LLM provider key (leave unused provider keys empty):

```dotenv
LLM_PROVIDER=deepseek
LLM_MODEL=deepseek-chat
DEEPSEEK_API_KEY=sk-...

# Optional: enables Tavily web search (arXiv works with no key)
TAVILY_API_KEY=tvly-...
```

Supported providers: `deepseek` (`DEEPSEEK_API_KEY`), `openai` (`OPENAI_API_KEY`), `claude` (`ANTHROPIC_API_KEY`), `gemini` (`GOOGLE_API_KEY`).

### 2. Run Live Research, Resume, and Live Evals

```bash
# Live interactive research (pauses at HITL approval gate)
verigraph research "Compare LangGraph, AutoGen, and CrewAI for production research agents"
# (or: python main.py research "..." / sdyj research "...")

# Resume an interrupted or crashed run from its SQLite checkpoint
python main.py resume <run-id>

# Inspect Trace v2 timeline or diff two runs
python main.py inspect-run <run-id> --timeline
python main.py diff-runs <run-a> <run-b>

# Run the 6-scenario benchmark or 3-way ablation with a live LLM
python main.py benchmark run --live --provider deepseek --model deepseek-chat --scenario agent_reliability_hard
python main.py benchmark ablation --live --provider deepseek --model deepseek-chat
```

Add `--live-search` to replace canned evidence fixtures with live Tavily/arXiv queries during live evaluation.

---

## Testing & CI

All unit tests run completely offline without API keys:

```bash
ruff check SDYJ_Agents tests
pytest
```

The GitHub Actions pipeline ([.github/workflows/ci.yml](.github/workflows/ci.yml)) runs `ruff`, `pytest`, `demo --simulate-revision`, `replay examples/sample_trace.json`, `benchmark run --fail-under 0.75 --determinism-repeats 2`, and `benchmark ablation` on Python 3.10–3.12.

---

## Documentation & Project Layout

| Document | Focus |
| --- | --- |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Engineering design decisions, LangGraph state semantics, citation guard, checkpoint resume, and known limits |
| [docs/trace-replay.md](docs/trace-replay.md) | Trace v2 schema, prompt-hash replay matching, `inspect-run`, `diff-runs`, and `resume` |
| [docs/benchmark.md](docs/benchmark.md) | Operational guide for CI gates, thresholds, determinism checks, and live benchmarks |
| [docs/evaluation.md](docs/evaluation.md) | Evaluation dimensions, metrics definitions, and LLM-as-judge faithfulness scoring |
| [ROADMAP.md](ROADMAP.md) | Shipped v0.1–v0.6 milestones and v0.7 priorities |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Development workflow and PR checklist |

```text
SDYJ_Agents/
  agents/       # Coordinator, Planner, Researcher, Rapporteur
  cli/          # CLI entry point (verigraph / sdyj) and Rich terminal views
  evaluation/   # 6 golden scenarios, metrics, runner, LLM-as-judge, 3-way ablation
  llm/          # Provider-agnostic wrappers (DeepSeek, OpenAI, Claude, Gemini) with token usage
  prompts/      # Jinja2 templates with stable [PROMPT_ID: ...] contract markers
  tools/        # Tavily, arXiv, and HTTP MCP adapters
  workflow/     # LangGraph StateGraph, ResearchState schema, SqliteSaver checkpoint/resume
  utils/        # Evidence dedup/citation validation, Trace v2, retry policy, config
  demo.py       # Zero-Key interactive demo engine
  replay.py     # Prompt-hash deterministic replay engine
evals/results/  # Committed offline guardrail ablation snapshots (JSON + Markdown)
examples/       # Real generated report, replayable Trace v2, and eval summary
docs/           # Architecture deep dive, operational guides, and launch writeups
tests/          # 95 offline unit tests (0 API keys required)
```

## License

MIT — see [LICENSE](LICENSE).
