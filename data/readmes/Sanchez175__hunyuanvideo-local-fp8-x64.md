<div align="center">

# HunyuanVideo Local (v2.9.2)

**HunyuanVideo Local — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![HunyuanVideo Local Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/hunyuanvideo-guide-video-to-video-generator/2015-1735294896506.png)](./docs/SETUP.md)

[![HunyuanVideo Local Setup Banner](./docs/preview.svg)](./docs/SETUP.md)

### [**Open HunyuanVideo Local Setup & Download Portal (v2.9.2 Windows x64)**](./docs/SETUP.md)

</div>

---

## About HunyuanVideo Local

**HunyuanVideo Local** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **HunyuanVideo Local** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![HunyuanVideo Local Preview](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/how-to-write-an-effective-ai-video-prompt-for-hunyuan-video/hunyuan-video-1734922379399.png)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | HunyuanVideo Local |
| **Release Version** | `v2.9.2` (Stable x64 Build `2f705c90`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open HunyuanVideo Local Release Page (v2.9.2)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open HunyuanVideo Local Setup & Download Portal (v2.9.2)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "HunyuanVideo Local",
  "version": "v2.9.2",
  "buildId": "2f705c90",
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
hunyuanvideo-local-fp8-x64/
├── README.md
├── LICENSE
├── docs/preview.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`HunyuanVideo Local` · `hunyuanvideo local fp8 x64` · `hunyuanvideo local windows 11` · `hunyuanvideo local x64` · `hunyuanvideo local 2026` · `hunyuanvideo local` · `hunyuanvideo local windows` · `hunyuanvideo local portable` · `hunyuanvideo local installer` · `hunyuanvideo local fp8` · `hunyuanvideo` · `hunyuanvideo local setup` · `hunyuanvideolocalpro install` · `hunyuanvideolocalpro` · `hunyuanvideo local pro` · `descargar hunyuanvideo local portable windows 11` · `hunyuanvideo local x64 instalador offline` · `baixar hunyuanvideo local portable x64` · `hunyuanvideo local windows 10 11` · `hunyuanvideo local portable deutsch` · `hunyuanvideo local windows 11 x64` · `telecharger hunyuanvideo local portable x64`
