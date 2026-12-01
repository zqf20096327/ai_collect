<div align="center">

# ESRGAN x4 (v1.5.9)

**ESRGAN x4 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ESRGAN x4 Screenshot](https://user-images.githubusercontent.com/54370274/230518006-58968e60-fe2c-4ce2-9ebd-c695d2037648.png?v=06e135)](./docs/DOWNLOAD.md)

[![ESRGAN x4 Setup Banner](./assets/ui-banner.svg)](./docs/DOWNLOAD.md)

### [**Open ESRGAN x4 Setup & Download Portal (v1.5.9 Windows x64)**](./docs/DOWNLOAD.md)

</div>

---

## About ESRGAN x4

**ESRGAN x4** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ESRGAN x4** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![ESRGAN x4 Preview](https://softaro.jp/wp/wp-content/uploads/2024/05/real-esrgan-gui-2.png?v=e13581)](./docs/DOWNLOAD.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ESRGAN x4 |
| **Release Version** | `v1.5.9` (Stable x64 Build `06e13581`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ESRGAN x4 Release Page (v1.5.9)**](./docs/DOWNLOAD.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ESRGAN x4 Setup & Download Portal (v1.5.9)**](./docs/DOWNLOAD.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ESRGAN x4",
  "version": "v1.5.9",
  "buildId": "06e13581",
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
esrgan-x4-fp8/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`esrgan x4 x64` · `esrgan x4 免安装 专业版 2026` · `download esrgan x4 full version x64` · `esrgan x4 ポータブル版 ダウンロード x64` · `tai esrgan x4 full x64` · `esrgan x4 full indir x64` · `esrgan x4 setup` · `esrgan` · `esrgan x4 绿色便携版 下载 x64` · `esrgan x4 portable` · `esrgan x4 portable windows 11 terbaru` · `stable diffusion` · `esrgan x4 windows` · `comfyui` · `esrgan x4 version complete windows 11` · `esrgan x4 x64 instalador offline` · `esrgan x4 portable windows 11` · `esrgan x4 installer` · `esrgan x4 pro` · `esrgan x4 windows 11` · `telecharger esrgan x4 portable x64` · `descargar esrgan x4 portable windows 11`
