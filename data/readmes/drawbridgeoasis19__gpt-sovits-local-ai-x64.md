<div align="center">

# GPT-SoVITS (v2.5.6)

**GPT-SoVITS — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![GPT-SoVITS Screenshot](https://assets.anakin.ai/blog/2024/02/pika-1708227740970-1x.webp)](./docs/SETUP.md)

[![GPT-SoVITS Setup Banner](./images/gui.svg)](./docs/SETUP.md)

### [**Open GPT-SoVITS Setup & Download Portal (v2.5.6 Windows x64)**](./docs/SETUP.md)

</div>

---

## About GPT-SoVITS

**GPT-SoVITS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **GPT-SoVITS** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![GPT-SoVITS Preview](https://i.postimg.cc/0Q1SrsVy/screenshot-2.png)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | GPT-SoVITS |
| **Release Version** | `v2.5.6` (Stable x64 Build `f916e144`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open GPT-SoVITS Release Page (v2.5.6)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open GPT-SoVITS Setup & Download Portal (v2.5.6)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "GPT-SoVITS",
  "version": "v2.5.6",
  "buildId": "f916e144",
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
gpt-sovits-local-ai-x64/
├── README.md
├── LICENSE
├── images/gui.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`GPT-SoVITS` · `gpt sovits local ai x64` · `gpt-sovits windows 11` · `gpt-sovits x64` · `gpt-sovits 2026` · `gpt-sovits` · `gpt-sovits windows` · `gpt-sovits portable` · `gpt-sovits installer` · `gpt sovits local ai` · `gpt sovits` · `gpt` · `gpt sovits 2026` · `gpt sovits portable` · `gpt sovits windows` · `gpt sovits installer` · `gpt sovits setup` · `gpt sovits pro` · `comfyui` · `ollama` · `descargar gpt-sovits portable windows 11` · `gpt-sovits x64 instalador offline`
