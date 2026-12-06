<div align="center">
  <a href="https://youtu.be/LkgbR30aXco">
    <img src="https://img.youtube.com/vi/LkgbR30aXco/0.jpg" alt="Qwen4 35B + Strata on 4GB GPU: Shocking 75% Faster Speed! (Full Local Setup)">
  </a>
  <h3>📺 <a href="https://youtu.be/LkgbR30aXco">Watch the full tutorial on YouTube</a></h3>
</div>

# Strata Qwen 4 — Local 57B MoE Coding & Audit Pipeline

![License](https://img.shields.io/badge/Model_License-Apache_2.0-7C6BFF?style=flat-square)
![Engine](https://img.shields.io/badge/Engine-Strata_%2F_RustingStrata_(MIT)-FF8A2B?style=flat-square)
![Parameters](https://img.shields.io/badge/Params-57B_Total_%7C_3B_Active-2DD4BF?style=flat-square)
![Context](https://img.shields.io/badge/Context-1M_Tokens-FFD400?style=flat-square)

> **Run Alibaba's 57B-parameter Qwen4-35B-A3B Mixture-of-Experts model locally on consumer Windows hardware by keeping ~3B active experts on GPU while streaming the 20.5B word-lookup table from NVMe SSD.**

---

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| --- | --- | --- | --- |
| Slow Message Sender Fixer | Finds hidden pauses that freeze customer updates | Python message sender with hidden freeze bugs | Visual bug report with step-by-step flow chart |
| Risky Old Backup Cleanup | Spots unsafe shortcuts in old backup scripts | Hand-me-down backup script that ignores errors | Safety checklist showing what to fix first |
| Expense Sheet Mistake Finder | Catches double bills and wrong tax math | Company expense sheet with hidden billing errors | Clean audit report highlighting every bad row |

---

## ⚡ Quick Start (Windows PowerShell)

### Step 1: Setup Environment, Download Weights & Start Local Server

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install openai huggingface_hub

irm https://raw.githubusercontent.com/RustingStudio/RustingStrata/main/install.ps1 | iex
hf download unsloth/Qwen4-35B-A3B-GGUF --include "*UD-IQ2_XS*" --local-dir models/qwen4

$env:STRATA_TINY_CACHE = "1"
rustingstrata serve `
  --model "models/qwen4/Qwen4-35B-A3B-UD-IQ2_XS-00001-of-00002.gguf" `
  --ple --gpu --ctx 16384 --chunk 512 --mtp 1 --threads 6 --pretty
```

### Step 2: Run Production Pipeline

```powershell
python main.py
```

---

## 🛠️ Practical Use Cases

- 🛡️ **Offline Security & Concurrency Auditing:** Inspect sensitive internal Python services and async workers without sending proprietary source code to external cloud APIs.
- ⚡ **Low-VRAM Mixture-of-Experts Acceleration:** Pin frequently routed experts in GPU memory while streaming cold lookup tables from fast NVMe storage.
- 📊 **Automated Financial & Ledger Verification:** Cross-check multi-row accounting exports for duplicate invoices, unbalanced debit-credit pairs, and tax discrepancies.
- 🩺 **Legacy Script Modernization:** Diagnose brittle command-line utilities, bare exception handlers, and shell-injection risks before refactoring.
- 💳 **Zero-Cost Local Agent Endpoint:** Expose OpenAI- and Anthropic-compatible APIs locally so Python scripts and coding agents run with zero per-token fees.

---

## 🗺️ Future Feature Roadmap

- 🚀 **Auto-Calibrated Hardware Profiles:** Automatic `--chunk` and `--tail-skip` tuning based on detected GPU VRAM and NVMe read throughput.
- 🔍 **Multi-File Directory Ingestion:** Stream entire cloned repositories directly into the 1M-token hybrid context window.
- 📈 **Live Token-Per-Second Telemetry:** Real-time prefill and decode latency tracking across quant tiers (`UD-IQ2_XS` vs. `UD-IQ3_XXS`).
- 🧩 **Interactive Fix Patching:** Export ready-to-apply unified diffs alongside HTML audit reports.

---

**Keywords:** strata ai, strata qwen 4, rustingstrata, strata qwen4 35b, polystrata, basalt vs strata, strata llm, strata engine, strata vs ollama, rustingstrata qwen4, qwen4 3b active, strata inference engine, strata local llm, strata vs llama.cpp, strata github, strata qwen4 setup, qwen4 strata, qwen4 57b, qwen4 3b, qwen4 moe, qwen4 mtp, qwen4 ple, qwen4 gguf, qwen4 quant, qwen4 compact, strata windows, unsloth qwen4, qwen4 python, qwen4 local, qwen4 benchmark, strata benchmark

