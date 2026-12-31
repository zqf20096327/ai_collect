<div align="center">

<img src="./assets/cosmic-logo.svg" alt="Cosmic Bots" width="76" height="76" />

# Cosmic Bots

A desktop workspace for conversations, coding, files and collaboration across agents. Connect a hosted model or use Cosmic Factory for local inference.

**English** · [**简体中文**](./README.zh-CN.md) · [**Launch Essay (EN)**](./docs/LAUNCH_ARTICLE_EN.md) · [**首发长文 (中文)**](./docs/LAUNCH_ARTICLE_ZH.md) · [**Reproducible Benchmarks**](./benchmarks/README.md) · [**Website**](https://cosmicagi.cn/software)

</div>

## Desktop downloads

[Cosmic Bots 0.2.24 release notes](./RELEASE_NOTES_v0.2.24.md) · [Official website](https://cosmicagi.cn/software)

- macOS (Apple Silicon) · [Cosmic-Bots-0.2.24-arm64.dmg](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-arm64.dmg) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-arm64.dmg.sha256)
- macOS (Intel) · [Cosmic-Bots-0.2.24-x64.dmg](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x64.dmg) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x64.dmg.sha256)
- Windows x64 (NSIS) · [Cosmic-Bots-0.2.24-setup.exe](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-setup.exe) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-setup.exe.sha256)
- Linux AppImage (x86_64) · [Cosmic-Bots-0.2.24-x86_64.AppImage](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x86_64.AppImage) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-x86_64.AppImage.sha256)
- Linux Debian / Ubuntu (amd64) · [Cosmic-Bots-0.2.24-amd64.deb](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-amd64.deb) · [SHA-256](https://github.com/mark-agi/cosmic-bots/releases/download/v0.2.24/Cosmic-Bots-0.2.24-amd64.deb.sha256)

This release covers all 5 desktop targets: macOS (Apple Silicon & Intel), Windows x64, and Linux x86_64 (AppImage & DEB). C Dive is limited to Apple Silicon Macs.

## Archived benchmarks and screenshots

The following sections document the v0.1.215 test suite and feature set. Results depend on the model, tool permissions and context size. They do not establish performance on extended tasks or memory across sessions.

Zero cherry-picked clips. Every score below is backed by raw per-task JSON logs inside [`benchmarks/results/`](./benchmarks/results/), executed in isolated temporary sandboxes and graded strictly by official hidden unit tests.

```bash
python3 benchmarks/summarize_results.py
```

<p align="center">
  <img src="./assets/cosmic-v215-capability-benchmark.png" alt="Cosmic Bots v0.1.215 Comprehensive Agent Capability Benchmark" width="100%" />
</p>

### 1. Primary Zero-Overlap Coding Split (`heldout_final_v4` · 36 Tasks)

Combines **BigCodeBench-Hard (12)**, **Polyglot-JS (6)**, **Polyglot-Rust (6)**, and **HumanEval+ (12)**.

| System | Base Model & Reasoning Tier | Overall | BigCodeBench-Hard | Polyglot-JS | Polyglot-Rust | HumanEval+ |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol (Ultra)`** | **`34/36` (`94.44%`)** | **10/12** | **6/6** | **6/6** | **12/12** |
| Antigravity | `Gemini 4 Neon` | `34/36` (`94.44%`) | 10/12 | 6/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-5.4` | `29/36` (`80.56%`) | 6/12 | 5/6 | 6/6 | 12/12 |
| OpenAI Codex CLI | `GPT-6.2-Sol (Ultra)` *(identical model)* | `28/36` (`77.78%`) | 5/12 | 5/6 | 6/6 | 12/12 |
| **Cosmic Bots v0.1.215** | `Claude Opus 5.5 (Max)` | `27/36` (`75.00%`) | 8/12 | 5/6 | 4/6 | 10/12 |
| Claude Code | `Claude Opus 5.5` *(identical model)* | `24/36` (`66.67%`) | 7/12 | 4/6 | 2/6 | 11/12 |
| Cosmic Bots v0.1.205 | Prior Baseline | `22/36` (`61.11%`) | 5/12 | 5/6 | 3/6 | 9/12 |

> **Controlled Same-Model Lift**: On the **exact same `GPT-6.2-Sol Ultra` model**, Cosmic Bots' self-evolving architecture adds **`+16.66%` (+6 full engineering tasks)** over official ChatGPT Codex CLI (`94.44%` vs `77.78%`), and on **`Claude Opus 5.5`** adds **`+8.33%`** over Claude Code (`75.00%` vs `66.67%`).

### 2. Full 72-Task Combined Cross-Split (`heldout_final_v4` + Unseen `heldout_reserve_v2`)

Zero task overlap between the two 36-task splits (`36 ∩ 36 = 0`, verified programmatically by `summarize_results.py`).

| System | Model | `heldout_final_v4` | Unseen `heldout_reserve_v2` | **Combined (72 Tasks)** |
| :--- | :--- | :---: | :---: | :---: |
| Antigravity | `Gemini 4 Neon` | 34/36 | 29/36 | `63/72` (`87.50%`) |
| **Cosmic Bots v0.1.215** | **`GPT-6.2-Sol (Ultra)`** | **34/36** | **27/36** | **`61/72` (`84.72%`)** |
| Claude Code | `Claude Opus 5.5` | 24/36 | 35/36 | `59/72` (`81.94%`) |
| OpenAI Codex CLI | `GPT-5.4` | 29/36 | 27/36 | `56/72` (`77.78%`) |
| OpenAI Codex CLI | `GPT-6.2-Sol (Ultra)` | 28/36 | 27/36 | `55/72` (`76.39%`) |
| Cosmic Bots v0.1.205 | Prior Baseline | 22/36 | 30/36 | `52/72` (`72.22%`) |

---

## How Cosmic's Self-Evolving Architecture Works

Why does the exact same frontier model leap from **`61.1% → 94.4%`** inside Cosmic Bots? Because real engineering intelligence isn't one-shot prompting — it's **verification, adversarial blind review, and continuous evolutionary feedback**:

<p align="center">
  <img src="./assets/cosmic-memory-and-architecture.png" alt="Cosmic Space Active Memory Benchmark & Self-Evolving System Architecture" width="100%" />
</p>

1. **Deterministic Multi-Language Spec-Contract AST Auditor (`<25ms`)**
   Before an agent declares victory, Cosmic runs a fast deterministic syntax-tree & contract audit across Python, TypeScript/JavaScript, and Rust — catching drifted signatures, wrong return containers, leaked file/figure handles, deprecated APIs, and missed boundary conditions in under `25ms` with zero extra tokens.
2. **Independent Cross-Model Adversarial Blind Review**
   Single-model agents suffer from self-confirmation bias — re-reading their own reasoning convinces them a buggy patch looks fine. Cosmic dispatches an independent reviewer in a **clean, isolated context** that never sees the author's excuses, hunting strictly for spec drift and silent defects.
3. **Closed-Loop Bayesian Causal Self-Evolution**
   Every failure trace and verified fix updates a scored engineering playbook tracked by Bayesian causal utility (`verified wins / exposure`). Strategies that measurably improve real pass rates get promoted; noisy or stale rules are automatically pruned — so the framework evolves continuously without prompt bloat.
4. **Native 1M–2M Zero-Truncation Context + "Change the World" Ultra/Max Thinking**
   Direct passthrough to native provider endpoints (`/v1/responses` with `ultra` reasoning for `GPT-6.2-Sol`; `/v1/messages` with `max` + `128K` adaptive thinking for `Claude Opus 5.5`) and full native 1M–2M context windows.

| Evolution Stage (`heldout_final_v4`) | Pass Rate | Lift vs Baseline |
| :--- | :---: | :---: |
| `v0.1.205` Baseline | `22/36` (`61.11%`) | — |
| Gen 1: Native Full Context & Clean Relay | `27/36` (`75.00%`) | `+13.89%` |
| Gen 2: + Deterministic Spec-Contract AST Auditor (`<25ms`) | `30/36` (`83.33%`) | `+22.22%` |
| Gen 3: + Independent Cross-Model Adversarial Blind Critic | `33/36` (`91.67%`) | `+30.56%` |
| **`v0.1.215` Final: + Bayesian Causal Self-Evolution** | **`34/36` (`94.44%`)** | **`+33.33%`** |

---

## Cosmic Space: Knowledge Base + Active Long-Term Memory

Traditional knowledge bases sit passively until you manually search exact keywords, while chat agents forget your updated decisions the next morning.

**Cosmic Space natively fuses your personal Knowledge Base with an Active Long-Term Memory engine directly inside every agent:**

- **Multi-Format Ingestion + DuckDB Structured Tables**: Drop in PDFs, DOCX, PPTX, Excel/CSV, Markdown, and meeting notes. Spreadsheets materialize into local **DuckDB SQL tables** for exact arithmetic (zero spreadsheet hallucination), indexed alongside local ONNX neural embeddings + rank fusion and a live Knowledge Graph.
- **Active Long-Term Memory Recall v2 (`24/24 = 100.0%`, P50 `1.41ms`)**: Even with **zero lexical overlap** (*"design this the way I usually prefer"*), Cosmic automatically recalls your preferences, active projects, and latest decisions in **`1.41ms` P50** (`1.54ms` P95), automatically supersedes contradicted stale facts (`4/4`), survives a **50-document distractor stress test** (`4/4`), and enforces strict **Group / Personal / Bot Scope ACL isolation** (`4/4`).

| Memory Benchmark Track (24 Scenarios) | Legacy Baseline | Search-Only RAG | **Cosmic Active Recall v2** |
| :--- | :---: | :---: | :---: |
| Implicit Preferences (Zero Lexical Overlap) | 2/4 (`50.0%`) | 2/4 (`50.0%`) | **`4/4` (`100%`)** |
| Cross-Session Project Continuity | 3/4 (`75.0%`) | 3/4 (`75.0%`) | **`4/4` (`100%`)** |
| Fact Updates & Contradiction Superseding | 1/5 (`20.0%`) | 5/5 (`100%`) | **`5/5` (`100%`)** |
| 50-Document Distractor Stress Test | 3/4 (`75.0%`) | 3/4 (`75.0%`) | **`4/4` (`100%`)** |
| Concise & Bilingual (CN/EN) Auto-Extraction | 1/3 (`33.3%`) | 2/3 (`66.7%`) | **`3/3` (`100%`)** |
| Scope / ACL Privacy Isolation | 4/4 (`100%`) | 4/4 (`100%`) | **`4/4` (`100%`)** |
| **Total (24 Scenarios)** | **`14/24` (`58.3%`)** | **`19/24` (`79.2%`)** | **`24/24` (`100.0%`) · P50 `1.41ms`** |

<p align="center">
  <img src="./assets/ui-cosmic-space.png" alt="Cosmic Space Knowledge Graph and Long-Term Memory" width="100%" />
  <br />
  <em>Cosmic Space — 6 automatic memory partitions, live Knowledge Graph, Cosmic Vector + Rank local retrieval, and scheduled auto-organization.</em>
</p>

---

## Real-Time Voice Engine

Built-in real-time voice calls pair instant conversational responsiveness with seamless background frontier reasoning and tool execution:

- **20-Turn Multilingual Voice Evaluation**: **`20/20` (`100%`)** multilingual routing accuracy, **`20/20` (`100%`)** clean spoken output (zero markdown symbols read aloud), and **`3/3` (`100%`)** spoken reasoning accuracy.
- **Instant Local + Cloud Resilience**: On-device Apple Silicon fast-response acceleration plus automatic dual-hub CN/Global streaming TTS failover (**`100% HTTP 200`**).

---

## 106 Real Executable Plugins & Local Cosmic Factory

Zero prompt-only filler plugins. Cosmic Bots includes **106 real executable plugins**, full **MCP**, a built-in **Skills Marketplace**, and seamless pairing with **Cosmic Factory** for local GPU / Apple Silicon inference:

<p align="center">
  <img src="./assets/ui-plugins-106.png" alt="Cosmic Bots Plugins, MCP, and Skills Ecosystem" width="100%" />
</p>

<p align="center">
  <img src="./assets/ui-cosmic-vllm.png" alt="Cosmic Factory Local Inference Workstation" width="100%" />
  <br />
  <em>Seamless integration with Cosmic Factory — automatic MoE GPU/RAM offloading + local Apple Silicon MLX powering offline chat and the 204ms Voice Fast-Talker.</em>
</p>

---

## Repository Structure

```text
cosmic-bots/
├── README.md                              # English overview & benchmark showcase
├── README.zh-CN.md                        # Chinese overview (简体中文旗舰文档)
├── RELEASE_NOTES_v0.1.215.md              # 3-OS release notes & full SHA-256 checksums
├── docs/
│   ├── LAUNCH_ARTICLE_EN.md               # Deep-dive English launch essay
│   └── LAUNCH_ARTICLE_ZH.md               # Deep-dive Chinese launch essay (中文首发长文)
├── benchmarks/
│   ├── README.md                          # Reproducible benchmark protocol
│   ├── splits.json                        # Exact 72-task zero-overlap specification
│   ├── summarize_results.py               # One-command raw JSON verifier
│   └── results/                           # 17 sanitized raw JSON logs (Coding, Voice, Memory)
└── assets/                                # Real v0.1.215 desktop UI screenshots & Retina charts
```

---

## Links & Community

- **Official Website & Downloads**: [cosmicagi.cn/software](https://cosmicagi.cn/software)
- **Releases (macOS / Windows / Linux)**: [GitHub Releases](https://github.com/mark-agi/cosmic-bots/releases)
- **Issues & Feature Requests**: [GitHub Issues](https://github.com/mark-agi/cosmic-bots/issues)
- **License**: [Apache-2.0](./LICENSE)

<div align="center">
  <sub>Built with relentless curiosity by Mark & the CosmicAGI team.</sub>
</div>
