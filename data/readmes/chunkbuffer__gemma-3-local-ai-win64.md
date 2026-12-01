<div align="center">

# Gemma 3 (v3.6.3)

**Gemma 3 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Gemma 3 Screenshot](https://ai-stories.io/images/portfolio/gemma3-imageextraction.png)](./docs/DOWNLOAD.md)

[![Gemma 3 Setup Banner](./media/interface.svg)](./docs/DOWNLOAD.md)

### [**Open Gemma 3 Setup & Download Portal (v3.6.3 Windows x64)**](./docs/DOWNLOAD.md)

</div>

---

## About Gemma 3

**Gemma 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Gemma 3** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Gemma 3 Preview](https://habrastorage.org/r/w1560/getpro/habr/upload_files/8dc/a82/b38/8dca82b386151c7949a00d50bd1299bf.png)](./docs/DOWNLOAD.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Gemma 3 |
| **Release Version** | `v3.6.3` (Stable x64 Build `1230ab73`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Gemma 3 Release Page (v3.6.3)**](./docs/DOWNLOAD.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Gemma 3 Setup & Download Portal (v3.6.3)**](./docs/DOWNLOAD.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Gemma 3",
  "version": "v3.6.3",
  "buildId": "1230ab73",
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
gemma-3-local-ai-win64/
├── README.md
├── LICENSE
├── media/interface.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Gemma 3` · `gemma 3 local ai win64` · `gemma 3 windows 11` · `gemma 3 x64` · `gemma 3 2026` · `gemma 3` · `gemma 3 windows` · `gemma 3 portable` · `gemma 3 installer` · `gemma 3 local ai` · `gemma` · `gemma 3 setup` · `gemma pro` · `comfyui` · `cuda` · `descargar gemma 3 portable windows 11` · `gemma 3 x64 instalador offline` · `baixar gemma 3 portable x64` · `gemma 3 windows 10 11` · `gemma 3 portable deutsch` · `gemma 3 windows 11 x64` · `telecharger gemma 3 portable x64`
