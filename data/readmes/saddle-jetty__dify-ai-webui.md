<div align="center">

# Dify AI (v3.9.2)

**Dify AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Dify AI Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=b9b37f)](./docs/QUICKSTART.md)

[![Dify AI Setup Banner](./static/app-view.svg)](./docs/QUICKSTART.md)

### [**Open Dify AI Setup & Download Portal (v3.9.2 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Dify AI

**Dify AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Dify AI** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Dify AI |
| **Release Version** | `v3.9.2` (Stable x64 Build `b9b37f9f`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Dify AI Release Page (v3.9.2)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Dify AI Setup & Download Portal (v3.9.2)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Dify AI",
  "version": "v3.9.2",
  "buildId": "b9b37f9f",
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
dify-ai-webui/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`dify ai 绿色便携版 下载 x64` · `dify ai windows` · `dify ai webui` · `скачать dify ai portable x64 на русском` · `dify ai windows 11` · `baixar dify ai portable x64` · `dify ai version complete windows 11` · `dify ai pobierz x64` · `dify ai portable deutsch` · `dify ai portable windows 11 terbaru` · `tai dify ai full x64` · `dify ai portable` · `comfyui` · `dify ai ポータブル版 ダウンロード x64` · `dify ai pro` · `dify ai Windows 11 無料 導入` · `dify ai portable windows 11` · `stable diffusion` · `dify ai x64 instalador offline` · `dify ai portable windows 10 11` · `dify ai installer` · `descargar dify ai portable windows 11`
