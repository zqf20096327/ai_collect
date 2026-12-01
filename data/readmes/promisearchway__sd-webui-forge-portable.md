<div align="center">

# SD WebUI Forge (v1.2.3)

**SD WebUI Forge — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![SD WebUI Forge Screenshot](https://img2024.cnblogs.com/other/2153830/202409/2153830-20240910224926619-676398288.png?v=d52053)](./guides/install.md)

[![SD WebUI Forge Setup Banner](./static/preview.svg)](./guides/install.md)

### [**Open SD WebUI Forge Setup & Download Portal (v1.2.3 Windows x64)**](./guides/install.md)

</div>

---

## About SD WebUI Forge

**SD WebUI Forge** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **SD WebUI Forge** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![SD WebUI Forge Preview](https://i-blog.csdnimg.cn/direct/f870fa36a5b24d7388421fa4ab9aff46.png?v=205312)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | SD WebUI Forge |
| **Release Version** | `v1.2.3` (Stable x64 Build `d5205312`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open SD WebUI Forge Release Page (v1.2.3)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open SD WebUI Forge Setup & Download Portal (v1.2.3)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "SD WebUI Forge",
  "version": "v1.2.3",
  "buildId": "d5205312",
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
sd-webui-forge-portable/
├── README.md
├── LICENSE
├── static/preview.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`sd webui forge setup` · `sd webui forge windows 11` · `tai sd webui forge full x64` · `sd webui forge portable windows 11 terbaru` · `sd webui forge installer` · `download sd webui forge full version x64` · `sd webui forge x64` · `comfyui` · `sd webui forge portable deutsch` · `baixar sd webui forge portable x64` · `sd webui forge windows 11 x64` · `descargar sd webui forge portable windows 11` · `sd webui forge 免安装 专业版 2026` · `sd webui forge 2026` · `sd webui forge windows 10 11` · `sd webui windows` · `скачать sd webui forge portable x64 на русском` · `sd webui forge portable windows 10 11` · `sd webui forge portable windows 11` · `sd webui forge windows` · `sd webui` · `sd webui forge 绿色便携版 下载 x64`
