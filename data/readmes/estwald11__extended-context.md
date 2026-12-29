# extended-context

[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![CI](https://github.com/estwald11/extended-context/actions/workflows/ci.yml/badge.svg)](https://github.com/estwald11/extended-context/actions/workflows/ci.yml)

**A practical alternative to RAG for large, chaotic document archives.**

`extended-context` is an MCP server that turns an entire project folder into a **tool** for your standard AI agent. Files are split into ~80k-token pieces and assigned to cheap, cached **subagents**—so **the sum of all subagent contexts equals 100% of the project folder**, with no embeddings, summaries, or direct folder access.

Works on folders of any size. Validated on **50–100 GB of chaotic documents** (PDFs, `.p7m`, drawings, scans, Excel, Word, emails, images) using **Gemini Helium Medium** as the orchestrator and **Muse Ember 1.1 Low** as subagents; compatible with any MCP client and backend.

![How extended-context splits a project folder into cached subagent fragments](assets/architecture-v8.svg)

## Recommended Model Pairing

The pairing is deliberately engineered to split **reasoning** from **exhaustive reading**—cost-effective, fast, and precise (other MCP clients and backends remain supported):

| Role | Recommended model | Why |
|---|---|---|
| **Orchestrator** *(standard agent)* | **Gemini Helium Medium** | Chosen for strong reasoning and speed over verified facts—never wastes context on raw folder noise. |
| **Subagents** *(default: `ember-low`)* | **Muse Ember 1.1 Low** | Chosen for raw speed, price, and accuracy: `41/41` (`187/190` repeated) at `1.9 s` median, far fewer wasted `NO` tokens than `high` and much steadier than `minimal`. |

## Architecture

- **Subagents as a tool:** Each holds one static ~80k-token raw slice, runs concurrently, and returns only verified verbatim facts (`[#doc p.page]`) or `NO`.
- **Constant context:** Every subagent call is stateless (`[cached prefix] + [single question]`). Questions, answers, and spreadsheet outputs are discarded after each turn (verified: identical prompt token count on the 1st and 10th call).
- **Caching & keep-alive:** Uses provider-managed caches (Muse Ember `/files` + `/responses`) or 60-minute TTL caches kept warm by `agents.py hold` (pinging idle pieces at 50 min for ~1/20th of a load; auto-stops after 14 h).
- **Why API subagents:** Local CLI subscription subprocesses need ~0.16 GB RAM each—hundreds of concurrent agents hit PC RAM limits (~100 max on 32 GB, plus startup overhead). Cloud API backends run the entire pool in parallel with ~0 GB local RAM.

## Quick Start

Requires Python 3.12+ (`pip install -r requirements.txt`). Optional: Tesseract OCR for scans, OpenSSL for `.p7m`.

```bash
python agents.py setup "C:\path\to\project"
python agents.py start          # extract & split (no model calls)
python agents.py verify         # confirm 100% coverage
python agents.py load --load    # warm subagent caches
python agents.py connect "C:\path\to\agent-workspace"
```

Or register directly with any stdio MCP client:

```bash
claude mcp add extended-context -s user -- python -X utf8 "/path/to/extended-context/server.py"
```

## Backends

Set `"backend"` in `config.json` (presets in [`config.example.json`](config.example.json)):

| Backend | Provider / Kind | Key env var |
|---|---|---|
| `ember-low` *(default / recommended)* / `minimal` / `high` | Meta `responses-api` | `MODEL_API_KEY` |
| `haiku-api` | Anthropic `claude-api` | `PIECE_API_KEY` |
| `haiku` | Local `claude-cli` (RAM-limited) | — |
| `local-example` | `openai-compatible` (Ollama, vLLM, etc.) | Optional |

> API backends upload files to the provider for up to `files_days` (default `30`); remove anytime with `python agents.py delete-uploads`.

## TODO

- [ ] **Test whether one subscription-backed CLI server can handle concurrent requests like the Muse Ember API.** The working `ember-low` backend sends many requests from one Python process. The current `claude-cli` backend launches a process per active call. Try one persistent Codex App Server with a separate conversation thread per piece. Inference still runs in the cloud.

  1. Confirm supported subscription use and limits. Give each thread a distinct synthetic ~80k-token piece with a unique fact. Verify answers and citations stay isolated.
  2. Compare all three approaches on the same workload. Start with 1 thread, then try 10, 50, 100, 500 and 1,000 as limits permit. Track queued requests, in-flight requests and overlapping response streams separately. Only report simultaneous provider-side inference if directly observable.
  3. Measure peak RAM across the process tree, added RAM per active thread, child processes, throughput, round latency, throttling and quota use. Ask fresh questions against unchanged pieces to compare cold and warm runs. Record provider cache hits where visible.
  4. Publish the highest sustainable concurrency and first bottleneck in [benchmarks](docs/benchmarks.md). The long-term target of 100,000 simultaneous readers represents 8 billion context tokens. Creating that many thread IDs alone would leave concurrency unproven.

## Docs & Tests

```bash
python -m unittest discover -s tests -v
```

- Benchmarks & design details: [`docs/benchmarks.md`](docs/benchmarks.md)
- Security & data handling: [`SECURITY.md`](SECURITY.md)
- Contributing: [`CONTRIBUTING.md`](CONTRIBUTING.md)
- License: [MIT](LICENSE)
