<div align="center">

# ImageBlender (v3.0.9)

**ImageBlender — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ImageBlender Screenshot](https://cdn.prod.website-files.com/63daf1fa1abcbc5e7969d7c9/691700a5728dfac7be71758a_screenshot.webp?v=8c0098)](./docs/QUICKSTART.md)

[![ImageBlender Setup Banner](./media/screen.svg)](./docs/QUICKSTART.md)

### [**Open ImageBlender Setup & Download Portal (v3.0.9 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About ImageBlender

**ImageBlender** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ImageBlender** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![ImageBlender Preview](https://spolearninglab.com/curriculum/images/beta_2_5/basics/interface.png?v=009890)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ImageBlender |
| **Release Version** | `v3.0.9` (Stable x64 Build `8c009890`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ImageBlender Release Page (v3.0.9)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ImageBlender Setup & Download Portal (v3.0.9)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ImageBlender",
  "version": "v3.0.9",
  "buildId": "8c009890",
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
imageblender-webui/
├── README.md
├── LICENSE
├── media/screen.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`imageblender ポータブル版 ダウンロード x64` · `imageblender` · `imageblender portable windows 11 terbaru` · `comfyui` · `imageblender 免安装 专业版 2026` · `imageblender windows 11 x64` · `download imageblender full version x64` · `imageblender x64` · `imageblender 绿色便携版 下载 x64` · `скачать imageblender portable x64 на русском` · `imageblender windows` · `imageblender pro` · `imageblender 2026` · `tai imageblender full x64` · `imageblender windows 10 11` · `imageblenderpro installer` · `imageblender installer` · `imageblender portable` · `imageblender version complete windows 11` · `imageblender portable windows 11` · `imageblender windows 11` · `imageblender portable windows 10 11`
