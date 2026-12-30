# Atlas Nexus — Nexus-Router (Core)

[English](README.md) | [繁體中文](README.zh-TW.md) | [简体中文](README.zh-CN.md)

**Zero-dependency, deterministic Scan-Depth-2 Context Router for AI Agents.**

![Multi-Agent Shared Specs Demo](assets/demo-multi-agent.gif)
*Live stdout capture of [`examples/multi_agent_team/run_team_demo.py`](examples/multi_agent_team/run_team_demo.py): PM, Backend, and QA agents sharing one spec library with deterministic routing and session deduplication.*

Large always-on rule files bloat every turn. Vector retrieval can be hard to predict or debug. **Nexus-Router** uses plain Git-friendly Markdown files and deterministic keyword routing so you can see exactly what got injected and why. In our own long sessions we measured a 91.5–93.5% cache hit rate (see Measured results). Injections stay traceable.

---

## Why Nexus-Router?

| Approach | Token Cost | Predictability | Setup |
| :--- | :--- | :--- | :--- |
| Monolithic Rule Files | High (bloats every turn) | High | Easy |
| Vector Database RAG | Medium | Low (fuzzy chunking) | Heavy (external DB) |
| Nexus-Router (Core) | Low (cache-friendly prefix) | Deterministic | Zero-Dependency Python |

---

## 3-Layer Architecture

1. **Layer 1 — `POLICY.md` (Always-On)**: Concise team rules and boundaries (< 500 words) that stay static at the prompt prefix for maximum Prompt Cache hits.
2. **Layer 2 — `nexus_kb/SPRINT.md` + `WORK_LOG.md` (SessionStart)**: Shared active status + append-only log so multiple agents never overwrite each other.
3. **Layer 3 — `nexus_router.py` (PreInvocation · Scan Depth 2)**:
   - Scans only the latest user message + previous assistant reply.
   - **Word-boundary protection** for ASCII keys (prevents false triggers).
   - **Path stripping** (ignores file paths so directory names never trigger cards).
   - **Per-conversation deduplication** & **per-turn token/card caps**.

---

## 5-Minute Quick Start

1. Copy `nexus-router/` into your project workspace.
2. Edit `nexus_config.json` to customize `data_dir`, `max_cards_per_turn`, or `max_chars_per_turn`.
3. Add your own Markdown cards under `nexus_kb/roles/` or `nexus_kb/knowledge/` and register their keywords in `nexus_kb/index.json`.
4. Wire `hooks.json` into your Agent IDE / runtime (supports `SessionStart` and `PreInvocation` JSON stdin/stdout hooks).
5. Run the zero-dependency interactive demo to see all 4 routing & anti-false-trigger scenarios live:

```bash
python demo.py
```

---

## Measured results (author's own sessions)

Measured across long-running multi-tool agent sessions (727 messages, 302 tool calls, 86.1M total tokens):

* **Prompt Cache Hit Rate**: **91.5% → 93.5% peak** (79.1M cached out of 85.8M prompt tokens)
* **Error Rate**: **~1.5%** across multi-hour continuous sessions
* **Cost Efficiency**: **~$0.01–$0.02 / min** under heavy real-world usage

![Peak 93.5% Cache Hit Rate](assets/benchmark-cache-93.5.png)
![Cumulative 86.1M Tokens & 92.1% Cache Hit Rate](assets/benchmark-cache-92.1.png)

> **Note**: Actual cache hit rate and cost efficiency depend on how you collaborate with your agent—conversational, incremental, low-noise workflows naturally keep the prompt prefix stable and maximize cache reuse.

---

## Paid extensions (DLC)

This Core repository is MIT-licensed and fully usable on its own. The optional paid add-ons below are not required.

- **[Atlas Nexus DLC-1: Multi-Source Hot-Reload & Regression Pack](https://atlasnexus.gumroad.com/l/koeaif)** — USD $12. Includes `nexus_sync.py` (incremental multi-source indexer for `.md` / `.txt` / `.json`, YAML frontmatter parsing, mtime+size hot-reload with stable UIDs, `index.json` + `INDEX.md`, `--watch` mode) and a 7-point regression suite. Requires this Core repo cloned as a sibling folder named `nexus-router`.
- **[Atlas Nexus DLC-2: Enterprise Guard & Tamper-Evident Audit Pack](https://atlasnexus.gumroad.com/l/qalrgl)** — USD $19. Includes `nexus_guard.py` (deterministic secret blocking, PII redaction, role-based category allowlist, SHA-256 hash-chained audit log with `verify_audit_chain`) and a 4-point test suite.

Both packs are pure Python 3.10+ standard library with zero external dependencies.

---

*Built by **Atlas Nexus**.*
