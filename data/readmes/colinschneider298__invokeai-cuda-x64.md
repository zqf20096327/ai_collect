<div align="center">

# InvokeAI (v2.7.8)

**InvokeAI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![InvokeAI Screenshot](https://briancaffey.github.io/_ipx/_/static/flux/invokeai_workflow.png)](./docs/SETUP.md)

[![InvokeAI Setup Banner](./static/app-view.svg)](./docs/SETUP.md)

### [**Open InvokeAI Setup & Download Portal (v2.7.8 Windows x64)**](./docs/SETUP.md)

</div>

---

## About InvokeAI

**InvokeAI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **InvokeAI** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![InvokeAI Preview](https://miro.medium.com/v2/resize:fit:1358/1*JKM2PMAN0IeK5iVyEZKLeg.png)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | InvokeAI |
| **Release Version** | `v2.7.8` (Stable x64 Build `dc023f31`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open InvokeAI Release Page (v2.7.8)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open InvokeAI Setup & Download Portal (v2.7.8)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "InvokeAI",
  "version": "v2.7.8",
  "buildId": "dc023f31",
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
invokeai-cuda-x64/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`InvokeAI` · `invokeai cuda x64` · `invokeai windows 11` · `invokeai x64` · `invokeai 2026` · `invokeai` · `invokeai windows` · `invokeai portable` · `invokeai installer` · `invokeai cuda` · `invokeai setup` · `invokeai pro` · `comfyui` · `ollama` · `stable diffusion` · `descargar invokeai portable windows 11` · `invokeai x64 instalador offline` · `baixar invokeai portable x64` · `invokeai windows 10 11` · `invokeai portable deutsch` · `invokeai windows 11 x64` · `telecharger invokeai portable x64`
