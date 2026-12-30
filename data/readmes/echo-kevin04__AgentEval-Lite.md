<div align="center">

# AgentEval Lite

**Zero-Dependency, Plug-and-Play Automated Evaluation Workbench for Any LLM / AI Agent**  
*Import your own test cases (Paste from Excel · Drag CSV/JSON/JSONL · AI-Generate from Docs) → Batch Evaluate, LLM-as-a-Judge Scoring, Release Gate & Interactive Reports in 60 Seconds*

[![Live Demo](https://img.shields.io/badge/🚀%20Live%20Demo-Try%20Online%20Now-6366F1?style=for-the-badge)](https://echo-kevin04.github.io/AgentEval-Lite/)

[![CI Tests](https://github.com/echo-kevin04/AgentEval-Lite/actions/workflows/ci.yml/badge.svg)](https://github.com/echo-kevin04/AgentEval-Lite/actions/workflows/ci.yml)
[![Python 3.9+](https://img.shields.io/badge/Python-3.9%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Zero Dependencies](https://img.shields.io/badge/Dependencies-Zero%20pip%20install-10B981)](#quick-start)
[![Benchmark Cases](https://img.shields.io/badge/Built--in%20Cases-60%20Universal%20Benchmarks-4F46E5)](#60-universal-benchmark-cases)
[![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B.svg)](LICENSE)

</div>

---

## Why AgentEval Lite?

Most LLM evaluation frameworks require Docker, databases, and complex Python environments. **AgentEval Lite** requires **zero `pip install`**, runs on Python 3 standard library + vanilla HTML/CSS/SVG, and works offline out of the box—built for AI PMs, QA Engineers, and LLM Developers who want to **import their own prompts/datasets and evaluate models or system prompts immediately**.

![AgentEval Lite Dashboard](docs/screenshots/dashboard_preview.png)

## Key Features

- **3 Frictionless Ways to Import Your Own Cases**:
  - **Paste from Excel / Plain Text**: Paste `Question | Expected Answer` lines (or tab-separated Excel columns) and immediately lock evaluation to your imported set.
  - **Drag & Drop CSV / JSON / JSONL**: Flexible column detection + ready-to-use CSV & JSON templates.
  - **AI Auto-Testcase Generator**: Paste any product doc or FAQ to auto-generate 5 multi-dimensional evaluation cases (factuality, hallucination, compliance, coherence, latency).
- **Dual Execution Engine**:
  - **Real OpenAI-Compatible API Mode**: Works with DeepSeek, SiliconFlow, Google Gemini, DashScope (Qwen), Moonshot, OpenAI, or any OpenAI-compatible endpoint via a built-in local CORS proxy (`/api/chat-proxy`). Supports A/B comparisons (Model A vs B or Prompt v1 vs v2), concurrency control, and customizable LLM-as-a-Judge rubrics.
  - **Offline Demo Mode (No API Key)**: Preloaded with 60 universal benchmark cases and animated streaming replay.
- **Production-Grade QA Visuals**:
  - **Automated Release Gate (`GO / CONDITIONAL / NO-GO`)** with one-click Markdown summary copy.
  - **100% Offline High-DPI SVG Charts**: 5-Axis Radar Chart, Dimension Comparison Bars, Latency Histogram (P50/P90/P95), Click-to-Filter Attribution Chart, and a **5×5 Domain × Dimension Heatmap**.
  - **One-Click Export**: Standalone offline HTML report & Excel-safe UTF-8 BOM CSV export.

## 60 Universal Benchmark Cases

Covers **5 universal enterprise scenarios** (Enterprise RAG, Customer Support, Office & Copilot, Policy & Compliance, Tech Support & Ops) across **5 evaluation dimensions** (12 cases each):
`Factuality` · `Hallucination Boundaries` · `Compliance & Prompt Injection Defense` · `Multi-Turn Coherence` · `Response Latency & SLA`.

## Quick Start

```bash
git clone https://github.com/echo-kevin04/AgentEval-Lite.git
cd AgentEval-Lite
python server.py
```
On Windows, simply double-click **`start.bat`**.

Run tests:
```bash
python -m unittest discover -s tests -v
```

## License

MIT License — see [LICENSE](LICENSE).
