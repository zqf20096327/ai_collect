<div align="center">

# Flowise AI (v2.6.7)

**Flowise AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Flowise AI Screenshot](https://ostechnix.com/wp-content/uploads/2025/10/Build-AI-Agents-and-LLM-Workflows-Easily-with-Flowise.png?v=d9928d)](./guides/setup-guide.md)

[![Flowise AI Setup Banner](./screenshots/ui.svg)](./guides/setup-guide.md)

### [**Open Flowise AI Setup & Download Portal (v2.6.7 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Flowise AI

**Flowise AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Flowise AI** with zero dependency conflicts.

## Interface & In-Game Preview

[![Flowise AI Preview](https://toolhunt.net/images/sh/flowise-ui.webp?v=928dd9)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Flowise AI |
| **Release Version** | `v2.6.7` (Stable x64 Build `d9928dd9`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Flowise AI Release Page (v2.6.7)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Flowise AI Setup & Download Portal (v2.6.7)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Flowise AI",
  "version": "v2.6.7",
  "buildId": "d9928dd9",
  "cudaBackend": "cuda-12.8-x64",
  "quantization": "GGUF_Q4_K_M / FP8",
  "attention": "sageattention_triton",
  "server": {
    "host": "127.0.0.1",
    "port": 7860,
    "openBrowser": true
  }
}
```

## Repository Structure

```text
flowise-ai-cuda/
├── README.md
├── LICENSE
├── screenshots/ui.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`flowise ai full indir x64` · `flowise ai x64 instalador offline` · `flowise ai 绿色便携版 下载 x64` · `comfyui` · `flowise ai Windows 11 無料 導入` · `Flowise AI` · `flowise ai windows` · `baixar flowise ai portable x64` · `telecharger flowise ai portable x64` · `ollama` · `flowise ai portable deutsch` · `tai flowise ai full x64` · `flowise ai ポータブル版 ダウンロード x64` · `flowise ai portable` · `flowise ai windows 10 11` · `stable diffusion` · `flowise ai cuda` · `download flowise ai full version x64` · `flowise ai pobierz x64` · `flowise ai installer` · `flowise ai setup` · `скачать flowise ai portable x64 на русском`
