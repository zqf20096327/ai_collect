<div align="center">
  <a href="https://youtu.be/nOMOyyguFKM">
    <img src="https://img.youtube.com/vi/nOMOyyguFKM/0.jpg" alt="HorizonKV Github: Can 10MB Memory Handle a 1 Million Context!? (2,560× Memory Claim Tested)">
  </a>
  <h3>📺 <a href="https://youtu.be/nOMOyyguFKM">Watch the full tutorial on YouTube</a></h3>
</div>

# HorizonKV & Nanbeige 4.3 3B Lab

![License](https://img.shields.io/badge/License-MIT-blue.svg)
![Model](https://img.shields.io/badge/Reference-Nanbeige%204.3%203B%20Q4__K__M-emerald)
![Cache](https://img.shields.io/badge/Engine-HorizonKV%20v0.5.1-cyan)
![Platform](https://img.shields.io/badge/Platform-Windows%20PowerShell-lightgrey)

> A reproducible Windows-first laboratory comparing local **Nanbeige 4.3 3B** inference in Ollama separately from **HorizonKV's** NVMe KV-cache paging engine benchmarks.

## 📊 Production Test Workflows

| Workflow | Capability Tested | Input Artifact | Expected Deliverable |
| --- | --- | --- | --- |
| Hidden Fact Finder | Recovers buried facts across huge book text | Long novel chapter filled with planted clues | Visual recall ribbon showing matched clue positions |
| Coding Agent Tracer | Follows bug paths inside big repositories | Real workflow scheduler issue and module list | Dependency flow diagram and fix summary report |
| Multi Workspace Planner | Plans fixes across three folders safely | Three connected app folders with shared bug | Workspace overview dashboard confirming clean history |

## Installation & Setup

```powershell
# 1. Create and activate a Python 3.11+ virtual environment
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1

# 2. Install runtime dependencies and clone HorizonKV
python -m pip install --upgrade pip
python -m pip install psutil torch huggingface_hub
git clone https://github.com/ashhart/HKV.git horizonkv-engine
python -m pip install -e ".\horizonkv-engine[dev]"

# 3. Pull the local reference model into Ollama
hf download Nanbeige/Nanbeige4.3-3B-GGUF Nanbeige4.3-3B-Q4_K_M.gguf --local-dir models/nanbeige
ollama pull hf.co/Nanbeige/Nanbeige4.3-3B-GGUF:Q4_K_M
```

## Run Production Pipeline

```powershell
python main.py
```

## Practical Use Cases

- 🛡️ Keep sensitive long-context cache pages encrypted on local NVMe storage with AES-256-GCM.
- 🩺 Resume massive research or code-reading sessions in milliseconds without re-reading documents.
- ⚡ Bound active GPU KV cache memory while offloading cold attention blocks to SSD tiers.
- 📊 Separate measured local LLM generation metrics from cache-engine microbenchmarks cleanly.
- 💳 Reduce reliance on expensive high-VRAM cloud GPUs for long-context memory experiments.

## Future Feature Roadmap

- 🔌 Add native llama.cpp and GGUF KV-paging compatibility probes once upstream support lands.
- 🧪 Expand automated Windows CUDA MLA microbenchmark scripts with repeatable receipt verification.
- 📈 Add live NVMe read/write bandwidth tracking alongside active working-set memory graphs.
- 🧭 Integrate interactive depth-by-depth retrieval scoring for multi-document financial and legal corpora.

---

<sub>Keywords: horizonkv, hkv, kv cache, nvme paging, nvme offload, long context, 1m context, 1m tokens, gpu vram, vram saving, kv compression, int8 cache, wht compression, local llm, local ai, llm memory, oom fix, qwen4 35b, qwen3 30b, qwen2.5, llama 3.1, deepseek v2, nanbeige 4.3, ai agents, coding agents, ollama local, 4gb vram llm, ssd as vram, qwen4 local, local ai setup, local ai models, free ai, ssd nvme, qwen code, github repositories, kv cache in llm, github trending</sub>
