<div align="center">

# Pinokio (v3.3.8)

**Pinokio — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Pinokio Screenshot](https://www.robinglauser.ch/blog/wp-content/uploads/2024/08/CleanShot-2024-08-08-at-18.37.03-1024x850.png?v=472b10)](./docs/QUICKSTART.md)

[![Pinokio Setup Banner](./resources/window.svg)](./docs/QUICKSTART.md)

### [**Open Pinokio Setup & Download Portal (v3.3.8 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Pinokio

**Pinokio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Pinokio** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Pinokio Preview](https://autowork.co.il/wp-content/uploads/2026/06/Pinokio.jpg?v=2b10a3)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Pinokio |
| **Release Version** | `v3.3.8` (Stable x64 Build `472b10a3`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Pinokio Release Page (v3.3.8)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Pinokio Setup & Download Portal (v3.3.8)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Pinokio",
  "version": "v3.3.8",
  "buildId": "472b10a3",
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
pinokio-local-ai/
├── README.md
├── LICENSE
├── resources/window.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`pinokio local ai` · `pinokio ポータブル版 ダウンロード x64` · `tai pinokio full x64` · `telecharger pinokio portable x64` · `pinokio windows 10 11` · `pinokio setup` · `pinokio windows` · `descargar pinokio portable windows 11` · `pinokio x64` · `baixar pinokio portable x64` · `pinokio` · `pinokio portable windows 11 terbaru` · `pinokio version complete windows 11` · `Pinokio` · `ollama` · `pinokio windows 11 x64` · `pinokio без телеметрии windows 11` · `pinokio portable windows 10 11` · `pinokio Windows 11 無料 導入` · `pinokio portable deutsch` · `pinokio 绿色便携版 下载 x64` · `pinokio x64 instalador offline`
