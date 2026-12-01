<div align="center">

# ChatTTS (v3.0.9)

**ChatTTS — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ChatTTS Screenshot](https://github.com/cronrpc/ChatTTS-webui/raw/main/images/webui_image.png?v=95b4f2)](./docs/INSTALL.md)

[![ChatTTS Setup Banner](./assets/ui-banner.svg)](./docs/INSTALL.md)

### [**Open ChatTTS Setup & Download Portal (v3.0.9 Windows x64)**](./docs/INSTALL.md)

</div>

---

## About ChatTTS

**ChatTTS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ChatTTS** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![ChatTTS Preview](https://img.pconline.com.cn/images/upload/upc/tx/pcncc/2506/20/c2/527379226_1750432566319.png?v=b4f264)](./docs/INSTALL.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ChatTTS |
| **Release Version** | `v3.0.9` (Stable x64 Build `95b4f264`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ChatTTS Release Page (v3.0.9)**](./docs/INSTALL.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ChatTTS Setup & Download Portal (v3.0.9)**](./docs/INSTALL.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ChatTTS",
  "version": "v3.0.9",
  "buildId": "95b4f264",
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
chattts-fp8/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── docs/INSTALL.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`chattts windows` · `chattts pobierz x64` · `chattts installer` · `telecharger chattts portable x64` · `chattts без телеметрии windows 11` · `chattts portable` · `chattts portable windows 10 11` · `chattts x64` · `chattts full indir x64` · `chattts portable windows 11 terbaru` · `chattts 绿色便携版 下载 x64` · `chattts ポータブル版 ダウンロード x64` · `comfyui` · `chattts` · `chattts 免安装 专业版 2026` · `chattts fp8` · `chattts windows 10 11` · `chattts windows 11` · `ChatTTS` · `chattts 2026` · `chattts portable deutsch` · `llm`
