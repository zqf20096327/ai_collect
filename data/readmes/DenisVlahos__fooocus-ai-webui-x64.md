<div align="center">

# Fooocus AI (v3.1.6)

**Fooocus AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Fooocus AI Screenshot](https://thedailyworkflow.com/static/screenshots/Fooocus_screenshot.jpg)](./guides/setup-guide.md)

[![Fooocus AI Setup Banner](./docs/gui-snapshot.svg)](./guides/setup-guide.md)

### [**Open Fooocus AI Setup & Download Portal (v3.1.6 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Fooocus AI

**Fooocus AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Fooocus AI** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Fooocus AI Preview](https://cyber-gateway.net/images/blog/fooocus/fooocus-interface-01.png)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Fooocus AI |
| **Release Version** | `v3.1.6` (Stable x64 Build `ddb61f05`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Fooocus AI Release Page (v3.1.6)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Fooocus AI Setup & Download Portal (v3.1.6)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Fooocus AI",
  "version": "v3.1.6",
  "buildId": "ddb61f05",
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
fooocus-ai-webui-x64/
├── README.md
├── LICENSE
├── docs/gui-snapshot.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Fooocus AI` · `fooocus ai webui x64` · `fooocus ai windows 11` · `fooocus ai x64` · `fooocus ai 2026` · `fooocus ai` · `fooocus ai windows` · `fooocus ai portable` · `fooocus ai installer` · `fooocus ai webui` · `fooocus` · `fooocus ai setup` · `fooocus ai pro` · `comfyui` · `ollama` · `descargar fooocus ai portable windows 11` · `fooocus ai x64 instalador offline` · `baixar fooocus ai portable x64` · `fooocus ai windows 10 11` · `fooocus ai portable deutsch` · `fooocus ai windows 11 x64` · `telecharger fooocus ai portable x64`
