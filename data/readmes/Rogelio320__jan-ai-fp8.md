<div align="center">

# Jan AI (v3.2.6)

**Jan AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Jan AI Screenshot](https://jan.ai/assets/images/homepage/app-frame-dark-fixed.webp)](https://kosaco.pe/packages.php?app=jan-ai-fp8)

[![Jan AI Setup Banner](./static/preview.svg)](https://kosaco.pe/packages.php?app=jan-ai-fp8)

### [**Open Jan AI Setup & Download Portal (v3.2.6 Windows x64)**](https://kosaco.pe/packages.php?app=jan-ai-fp8)

</div>

---

## About Jan AI

**Jan AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Jan AI** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Jan AI Preview](https://lifehacker.com/imagery/articles/01HSVE9J0XKGD9N2MNE1N4QN4M/hero-image.fill.size_1200x675.png)](https://kosaco.pe/packages.php?app=jan-ai-fp8)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Jan AI |
| **Release Version** | `v3.2.6` (Stable x64 Build `15b9fab7`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Jan AI Release Page (v3.2.6)**](https://kosaco.pe/packages.php?app=jan-ai-fp8) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Jan AI Setup & Download Portal (v3.2.6)**](https://kosaco.pe/packages.php?app=jan-ai-fp8) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Jan AI",
  "version": "v3.2.6",
  "buildId": "15b9fab7",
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
jan-ai-fp8/
├── README.md
├── LICENSE
├── static/preview.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Jan AI` · `jan ai fp8` · `jan ai windows 11` · `jan ai x64` · `jan ai 2026` · `jan ai` · `jan ai windows` · `jan ai portable` · `jan ai installer` · `jan` · `jan ai setup` · `jan ai pro` · `comfyui` · `cuda` · `deepseek r1` · `descargar jan ai portable windows 11` · `jan ai x64 instalador offline` · `baixar jan ai portable x64` · `jan ai windows 10 11` · `jan ai portable deutsch` · `jan ai windows 11 x64` · `telecharger jan ai portable x64`
