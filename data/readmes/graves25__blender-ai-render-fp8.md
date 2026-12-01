<div align="center">

# Blender AI Render (v3.9.7)

**Blender AI Render — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Blender AI Render Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=41b3f0)](./guides/install.md)

[![Blender AI Render Setup Banner](./screenshots/main.svg)](./guides/install.md)

### [**Open Blender AI Render Setup & Download Portal (v3.9.7 Windows x64)**](./guides/install.md)

</div>

---

## About Blender AI Render

**Blender AI Render** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Blender AI Render** with zero dependency conflicts.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Blender AI Render |
| **Release Version** | `v3.9.7` (Stable x64 Build `41b3f00e`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Blender AI Render Release Page (v3.9.7)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Blender AI Render Setup & Download Portal (v3.9.7)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Blender AI Render",
  "version": "v3.9.7",
  "buildId": "41b3f00e",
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
blender-ai-render-fp8/
├── README.md
├── LICENSE
├── screenshots/main.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`blender ai render Windows 11 無料 導入` · `blender ai render windows` · `blender` · `blender ai render portable windows 11 terbaru` · `blender ai windows` · `blender ai render portable windows 10 11` · `blender ai render x64 instalador offline` · `blender ai render 2026` · `descargar blender ai render portable windows 11` · `blender ai render без телеметрии windows 11` · `скачать blender ai render portable x64 на русском` · `blender ai render 绿色便携版 下载 x64` · `download blender ai render full version x64` · `blender ai render version complete windows 11` · `tai blender ai render full x64` · `blender ai render portable` · `blender ai render fp8` · `blender ai portable` · `telecharger blender ai render portable x64` · `blender ai render windows 11` · `blender ai render portable deutsch` · `blender ai render portable windows 11`
