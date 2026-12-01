<div align="center">

# Flux.1 Dev Local Studio GGUF Forge Suite (v2.7.3)

**Flux.1 Dev Local Studio GGUF Forge Suite — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Flux.1 Dev Local Studio GGUF Forge Suite Screenshot](https://pic2.zhimg.com/v2-982f48154e1f286b286f13b08468d4f3_1440w.jpg)](./guides/install.md)

[![Flux.1 Dev Local Studio GGUF Forge Suite Setup Banner](./docs/img/screen.svg)](./guides/install.md)

### [**Open Flux.1 Dev Local Studio GGUF Forge Suite Setup & Download Portal (v2.7.3 Windows x64)**](./guides/install.md)

</div>

---

## About Flux.1 Dev Local Studio GGUF Forge Suite

**Flux.1 Dev Local Studio GGUF Forge Suite** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Flux.1 Dev Local Studio GGUF Forge Suite** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Flux.1 Dev Local Studio GGUF Forge Suite Preview](https://andreaskuhr.com/dateien/bilder/flux/flux_forge_webui.png)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Flux.1 Dev Local Studio GGUF Forge Suite |
| **Release Version** | `v2.7.3` (Stable x64 Build `00c13683`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Flux.1 Dev Local Studio GGUF Forge Suite Release Page (v2.7.3)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Flux.1 Dev Local Studio GGUF Forge Suite Setup & Download Portal (v2.7.3)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Flux.1 Dev Local Studio GGUF Forge Suite",
  "version": "v2.7.3",
  "buildId": "00c13683",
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
flux-1-dev-local-gguf-forge-webui-x64/
├── README.md
├── LICENSE
├── docs/img/screen.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Flux.1 Dev Local Studio GGUF Forge Suite` · `flux 1 dev local gguf forge webui x64` · `flux.1 dev local studio gguf forge suite windows 11` · `flux.1 dev local studio gguf forge suite x64` · `flux.1 dev local studio gguf forge suite 2026` · `flux.1 dev uncensored gguf forge suite` · `flux.1 dev uncensored gguf forge suite windows` · `flux.1 dev uncensored gguf forge suite portable` · `flux.1 dev uncensored gguf forge suite installer` · `flux 1 dev local gguf forge webui x` · `flux 1` · `flux 1 dev` · `flux` · `flux 1 2026` · `flux 1 portable` · `flux 1 windows` · `flux 1 dev setup` · `flux dev` · `comfyui` · `cuda` · `deepseek r1` · `descargar flux.1 dev uncensored gguf forge suite portable windows 11`
