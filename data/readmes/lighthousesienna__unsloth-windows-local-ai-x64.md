<div align="center">

# Unsloth Windows (v1.7.5)

**Unsloth Windows — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Unsloth Windows Screenshot](https://raw.githubusercontent.com/unslothai/unsloth/main/studio/frontend/public/studio github landscape colab display.png)](./docs/INSTALL.md)

[![Unsloth Windows Setup Banner](./assets/window-x64.svg)](./docs/INSTALL.md)

### [**Open Unsloth Windows Setup & Download Portal (v1.7.5 Windows x64)**](./docs/INSTALL.md)

</div>

---

## About Unsloth Windows

**Unsloth Windows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Unsloth Windows** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Unsloth Windows Preview](https://dwaves.de/wp-content/uploads/2026/04/2026-04-30-unsloth-screenshot.png)](./docs/INSTALL.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Unsloth Windows |
| **Release Version** | `v1.7.5` (Stable x64 Build `1bbd7691`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Unsloth Windows Release Page (v1.7.5)**](./docs/INSTALL.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Unsloth Windows Setup & Download Portal (v1.7.5)**](./docs/INSTALL.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Unsloth Windows",
  "version": "v1.7.5",
  "buildId": "1bbd7691",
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
unsloth-windows-local-ai-x64/
├── README.md
├── LICENSE
├── assets/window-x64.svg
├── docs/INSTALL.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Unsloth Windows` · `unsloth windows local ai x64` · `unsloth windows windows 11` · `unsloth windows x64` · `unsloth windows 2026` · `unsloth windows` · `unsloth windows windows` · `unsloth windows portable` · `unsloth windows installer` · `unsloth windows local ai` · `unsloth` · `unsloth windows setup` · `unslothwindowspro installer` · `unslothwindowspro` · `unsloth windows pro` · `descargar unsloth windows portable windows 11` · `unsloth windows x64 instalador offline` · `baixar unsloth windows portable x64` · `unsloth windows windows 10 11` · `unsloth windows portable deutsch` · `unsloth windows windows 11 x64` · `telecharger unsloth windows portable x64`
