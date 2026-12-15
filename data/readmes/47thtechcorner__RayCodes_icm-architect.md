<div align="center">
  <a href="https://youtu.be/n6FWvxymJms">
    <img src="https://img.youtube.com/vi/n6FWvxymJms/0.jpg" alt="ICM Architect: 0-MB Multi-Agent AI That Destroys CrewAI Locally!">
  </a>
  <h3>📺 <a href="https://youtu.be/n6FWvxymJms">Watch the full tutorial on YouTube</a></h3>
</div>

# 🗂️ ICM Architect — Folder-Based Multi-Agent Workflows

[![License: MIT](https://img.shields.io/badge/License-MIT-emerald.svg)](https://opensource.org/licenses/MIT)
[![Paper: arXiv:2603.16021](https://img.shields.io/badge/arXiv-2603.16021-b31b1b.svg)](https://arxiv.org/abs/2603.16021)
[![Runtime: Ollama / Local CLI](https://img.shields.io/badge/Runtime-Ollama%20%7C%20Local%20CLI-blue.svg)](#installation--setup)
[![Framework Overhead: 0 MB](https://img.shields.io/badge/Orchestration%20Overhead-~0%20MB-gold.svg)](#)

> **Replace heavy multi-agent Python frameworks with plain numbered folders and Markdown state files.** Built on the Interpretable Context Methodology (`arXiv:2603.16021`) by Jake Van Clief (`RinDig`), `icm-architect` lets a single local AI step through isolated folders sequentially without choking your memory.

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| :--- | :--- | :--- | :--- |
| **Messy Folder Rescue** | Sorts cluttered scripts and checks folder clarity | Tangled Python project with duplicate helper scripts | Visual migration map and clean routing guide |
| **3-Step Script Factory** | Runs sequential folder stages with human review | Simple video topic brief with strict length rules | Three staged drafts and interactive pipeline board |
| **Quote Fact-Checker** | Verifies extracted claims against original source text | Plain-text research paper downloaded from public archive | Verified quote report linked to exact paragraphs |

---

## 🛠️ Installation & Setup

### Step 1: Setup Environment, Install `icm-architect` Skill & Pull Local Model

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install ollama

git clone https://github.com/RinDig/icm-architect.git .agents/skills/icm-architect
ollama pull qwen2.5:3b
```

> **Note**: You can swap `qwen2.5:3b` with any small local Ollama model (e.g. `llama3.2:3b`, `gemma3:4b`) by setting `$env:OLLAMA_MODEL="llama3.2:3b"` before running `main.py`. For Antigravity / Claude Code / Gemini CLI, the cloned `.agents/skills/icm-architect/SKILL.md` is detected automatically.

### Step 2: Run Production Pipeline

```powershell
python main.py
```

---

## 💡 Practical Use Cases

- 🛡️ **Zero-Code Agent Pipelines**: Simulate multi-agent teams using numbered folders (`01_`, `02_`, `03_`) instead of writing complex Python state graphs.
- 🩺 **Instant Human Review Gates**: Pause between folder steps to inspect or edit plain Markdown files before the next stage runs.
- ⚡ **Low-Memory Local Execution**: Keep small local models fast and focused by loading only the active folder's tiny index file.
- 📊 **Audit-Ready Research**: Cross-check every extracted quote or summary directly against its original source paragraph.
- 🔄 **Zero Vendor Lock-In**: Switch freely between Ollama, Gemini CLI, Claude Code, and Codex using standard `AGENTS.md` and `SKILL.md` files.

---

## 🗺️ Future Feature Roadmap

- 🚀 **Auto-Trimming Index Router**: Automatically split oversized root index files when project vaults grow past 1,000 files.
- 🧩 **Live Walk-Test CLI Checker**: One-command linter that verifies every folder passes a cold zero-memory AI walk test.
- 📦 **One-Click Topology Templates**: Pre-built folder scaffolds for Pipeline, Record Library, Knowledge Bundle, Context Map, and System Map.
- 🔍 **Visual Stage Diff Viewer**: Side-by-side HTML diffing between human-edited Markdown gates and model outputs.

---

**Keywords:** `claude code skill`, `icm-architect`, `antigravity agent skills`, `icm architect`, `github copilot skills`, `hermes agent skill`, `jake van clief icm`, `crewai alternative`, `icm methodology`, `autogen alternative`, `langgraph alternative`, `gemini cli skill`, `cursor agent skills`, `codex cli skill`, `open agent skills`, `icm-architect github`, `icm-architect repo`, `icm-architect skill`, `ai agent skills`, `agent skills`, `ai automation`, `interpretable context methodology`

