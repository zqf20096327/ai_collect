<div align="center">

# Forge WebUI (v1.7.1)

**Forge WebUI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Forge WebUI Screenshot](https://www.keyvalue.systems/blog/content/images/size/w1600/2025/02/forge.png?v=4b112d)](./docs/QUICKSTART.md)

[![Forge WebUI Setup Banner](./assets/screenshot.svg)](./docs/QUICKSTART.md)

### [**Open Forge WebUI Setup & Download Portal (v1.7.1 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Forge WebUI

**Forge WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Forge WebUI** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![Forge WebUI Preview](https://andreaskuhr.com/en/dateien/bilder/forge/forge_webui_en.png?v=112dde)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Forge WebUI |
| **Release Version** | `v1.7.1` (Stable x64 Build `4b112dde`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Forge WebUI Release Page (v1.7.1)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Forge WebUI Setup & Download Portal (v1.7.1)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Forge WebUI",
  "version": "v1.7.1",
  "buildId": "4b112dde",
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
forge-webui-local-ai/
├── README.md
├── LICENSE
├── assets/screenshot.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`baixar forge webui portable x64` · `forge webui без телеметрии windows 11` · `forge webui portable windows 10 11` · `Forge WebUI` · `stable diffusion` · `forge webui portable windows 11` · `скачать forge webui portable x64 на русском` · `forge webui portable deutsch` · `forge` · `forge webui` · `forge webui 免安装 专业版 2026` · `forge webui portable` · `forge webui portable windows 11 terbaru` · `forge webui local ai` · `download forge webui full version x64` · `ollama` · `forge webui version complete windows 11` · `telecharger forge webui portable x64` · `forge webui x64 instalador offline` · `forge webui ポータブル版 ダウンロード x64` · `forge webui x64` · `forge webui pro`
