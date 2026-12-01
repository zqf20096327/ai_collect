<div align="center">

# Flux.1 Dev GGUF (v2.9.5)

**Flux.1 Dev GGUF — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Flux.1 Dev GGUF Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/building-a-flux--gguf-workflow-on-mimicpc/760-1725448958330.png)](./guides/install.md)

[![Flux.1 Dev GGUF Setup Banner](./assets/ui-banner.svg)](./guides/install.md)

### [**Open Flux.1 Dev GGUF Setup & Download Portal (v2.9.5 Windows x64)**](./guides/install.md)

</div>

---

## About Flux.1 Dev GGUF

**Flux.1 Dev GGUF** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Flux.1 Dev GGUF** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Flux.1 Dev GGUF Preview](https://www.tauceti.blog/images/turn-your-computer-into-ai-machine/comfy-ui-flux1-dev-workflow-loaded.png)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Flux.1 Dev GGUF |
| **Release Version** | `v2.9.5` (Stable x64 Build `5071ee3a`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Flux.1 Dev GGUF Release Page (v2.9.5)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Flux.1 Dev GGUF Setup & Download Portal (v2.9.5)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Flux.1 Dev GGUF",
  "version": "v2.9.5",
  "buildId": "5071ee3a",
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
flux-1-dev-gguf-portable-x64/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Flux.1 Dev GGUF` · `flux 1 dev gguf portable x64` · `flux.1 dev gguf windows 11` · `flux.1 dev gguf x64` · `flux.1 dev gguf 2026` · `flux.1 dev gguf` · `flux.1 dev gguf windows` · `flux.1 dev gguf portable` · `flux.1 dev gguf installer` · `flux 1 dev gguf portable` · `flux 1` · `flux 1 dev` · `flux` · `flux 1 2026` · `flux 1 portable` · `flux 1 windows` · `flux 1 dev gguf` · `flux 1 dev gguf windows` · `flux 1 dev gguf installer` · `flux 1 dev setup` · `descargar flux.1 dev gguf portable windows 11` · `flux.1 dev gguf x64 instalador offline`
