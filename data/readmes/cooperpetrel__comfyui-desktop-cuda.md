<div align="center">

# ComfyUI Desktop (v2.9.5)

**ComfyUI Desktop — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ComfyUI Desktop Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=dc1db8)](./docs/SETUP.md)

[![ComfyUI Desktop Setup Banner](./assets/ui-banner.svg)](./docs/SETUP.md)

### [**Open ComfyUI Desktop Setup & Download Portal (v2.9.5 Windows x64)**](./docs/SETUP.md)

</div>

---

## About ComfyUI Desktop

**ComfyUI Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ComfyUI Desktop** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ComfyUI Desktop |
| **Release Version** | `v2.9.5` (Stable x64 Build `dc1db88b`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ComfyUI Desktop Release Page (v2.9.5)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ComfyUI Desktop Setup & Download Portal (v2.9.5)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ComfyUI Desktop",
  "version": "v2.9.5",
  "buildId": "dc1db88b",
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
comfyui-desktop-cuda/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`comfyui desktop portable windows 11` · `baixar comfyui desktop portable x64` · `comfyui desktop full indir x64` · `download comfyui desktop full version x64` · `comfyuidesktoppro installer` · `comfyui desktop cuda` · `comfyui desktop portable windows 10 11` · `comfyui desktop windows` · `comfyui desktop ポータブル版 ダウンロード x64` · `comfyui desktop pobierz x64` · `comfyui` · `ollama` · `comfyui desktop windows 10 11` · `comfyui desktop 免安装 专业版 2026` · `comfyui desktop` · `comfyui desktop Windows 11 無料 導入` · `comfyui desktop 2026` · `telecharger comfyui desktop portable x64` · `comfyui desktop x64` · `comfyui desktop windows 11 x64` · `comfyui desktop без телеметрии windows 11` · `descargar comfyui desktop portable windows 11`
