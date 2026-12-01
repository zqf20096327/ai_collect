<div align="center">

# Krita AI Diffusion (v1.8.4)

**Krita AI Diffusion — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Krita AI Diffusion Screenshot](https://tipsmake.com/data8/images/krita-ai-diffusion-plugin-vbfwu-picture-1-iY3XY0LlL.jpg)](./docs/QUICKSTART.md)

[![Krita AI Diffusion Setup Banner](./images/overview.svg)](./docs/QUICKSTART.md)

### [**Open Krita AI Diffusion Setup & Download Portal (v1.8.4 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Krita AI Diffusion

**Krita AI Diffusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Krita AI Diffusion** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Krita AI Diffusion Preview](https://alternativeto.net/og/about/krita-ai-diffusion.png)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Krita AI Diffusion |
| **Release Version** | `v1.8.4` (Stable x64 Build `a2351b8a`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Krita AI Diffusion Release Page (v1.8.4)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Krita AI Diffusion Setup & Download Portal (v1.8.4)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Krita AI Diffusion",
  "version": "v1.8.4",
  "buildId": "a2351b8a",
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
krita-ai-diffusion-cuda-x64/
├── README.md
├── LICENSE
├── images/overview.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Krita AI Diffusion` · `krita ai diffusion cuda x64` · `krita ai diffusion windows 11` · `krita ai diffusion x64` · `krita ai diffusion 2026` · `krita ai diffusion` · `krita ai diffusion windows` · `krita ai diffusion portable` · `krita ai diffusion installer` · `krita ai diffusion cuda` · `krita ai` · `krita` · `krita ai 2026` · `krita ai portable` · `krita ai windows` · `krita ai diffusion setup` · `descargar krita ai diffusion portable windows 11` · `krita ai diffusion x64 instalador offline` · `baixar krita ai diffusion portable x64` · `krita ai diffusion windows 10 11` · `krita ai diffusion portable deutsch` · `krita ai diffusion windows 11 x64`
