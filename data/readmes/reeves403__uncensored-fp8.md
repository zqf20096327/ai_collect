<div align="center">

# Local Studio (v3.2.3)

**Local Studio — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Local Studio Screenshot](https://cdnimg.co/e6cc7b86-615f-48d6-8b7f-e1fb04234e6c/screenshots/079a9d69-012a-46b5-ad8f-05bf18a83c26/uncensored-social-media-ai-interface.jpg?v=86c0f5)](./docs/QUICKSTART.md)

[![Local Studio Setup Banner](./resources/window.svg)](./docs/QUICKSTART.md)

### [**Open Local Studio Setup & Download Portal (v3.2.3 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Local Studio

**Local Studio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Local Studio** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![Local Studio Preview](https://mfyz.com/images/blog/2025/lmstudio-screenshot.jpg?v=c0f586)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Local Studio |
| **Release Version** | `v3.2.3` (Stable x64 Build `86c0f586`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Local Studio Release Page (v3.2.3)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Local Studio Setup & Download Portal (v3.2.3)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Local Studio",
  "version": "v3.2.3",
  "buildId": "86c0f586",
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
uncensored-fp8/
├── README.md
├── LICENSE
├── resources/window.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`uncensored portable windows 11 terbaru` · `uncensored ポータブル版 ダウンロード x64` · `local studio windows 11` · `download uncensored full version x64` · `llm` · `uncensored portable` · `uncensored` · `uncensored 免安装 专业版 2026` · `uncensored full indir x64` · `baixar uncensored portable x64` · `uncensored fp8` · `comfyui` · `uncensored без телеметрии windows 11` · `uncensored windows 10 11` · `uncensored windows` · `Local Studio` · `telecharger uncensored portable x64` · `uncensored portable windows 11` · `tai uncensored full x64` · `скачать uncensored portable x64 на русском` · `uncensored portable windows 10 11` · `uncensored windows 11 x64`
