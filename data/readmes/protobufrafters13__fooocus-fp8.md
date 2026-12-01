<div align="center">

# Fooocus (v3.4.9)

**Fooocus — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Fooocus Screenshot](https://doimages.nyc3.cdn.digitaloceanspaces.com/010AI-ML/content/images/2023/12/Screenshot-2023-12-08-at-5.11.24-PM.png?v=b0cc59)](./guides/setup-guide.md)

[![Fooocus Setup Banner](./images/gui.svg)](./guides/setup-guide.md)

### [**Open Fooocus Setup & Download Portal (v3.4.9 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Fooocus

**Fooocus** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Fooocus** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![Fooocus Preview](https://thedailyworkflow.com/static/screenshots/Fooocus_screenshot.jpg?v=cc5963)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Fooocus |
| **Release Version** | `v3.4.9` (Stable x64 Build `b0cc5963`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Fooocus Release Page (v3.4.9)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Fooocus Setup & Download Portal (v3.4.9)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Fooocus",
  "version": "v3.4.9",
  "buildId": "b0cc5963",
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
fooocus-fp8/
├── README.md
├── LICENSE
├── images/gui.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`stable diffusion` · `fooocus 2026` · `fooocus 免安装 专业版 2026` · `fooocus` · `Fooocus` · `fooocus portable windows 10 11` · `fooocus x64` · `descargar fooocus portable windows 11` · `fooocus portable` · `fooocus pro` · `fooocus installer` · `fooocus portable windows 11 terbaru` · `tai fooocus full x64` · `fooocus portable windows 11` · `fooocus ポータブル版 ダウンロード x64` · `download fooocus full version x64` · `fooocus version complete windows 11` · `fooocus windows 11` · `ollama` · `fooocus fp8` · `fooocus windows 11 x64` · `fooocus Windows 11 無料 導入`
