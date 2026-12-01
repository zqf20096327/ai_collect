<div align="center">

# SwarmUI Stable Diffusion (v2.3.2)

**SwarmUI Stable Diffusion — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![SwarmUI Stable Diffusion Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/swarmui-image-generator/1573-1729496528157.jpeg)](./docs/SETUP.md)

[![SwarmUI Stable Diffusion Setup Banner](./docs/preview.svg)](./docs/SETUP.md)

### [**Open SwarmUI Stable Diffusion Setup & Download Portal (v2.3.2 Windows x64)**](./docs/SETUP.md)

</div>

---

## About SwarmUI Stable Diffusion

**SwarmUI Stable Diffusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **SwarmUI Stable Diffusion** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![SwarmUI Stable Diffusion Preview](https://techtactician.com/wp-content/uploads/2024/12/SwarmUI-settings.jpg)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | SwarmUI Stable Diffusion |
| **Release Version** | `v2.3.2` (Stable x64 Build `e35e2b23`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open SwarmUI Stable Diffusion Release Page (v2.3.2)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open SwarmUI Stable Diffusion Setup & Download Portal (v2.3.2)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "SwarmUI Stable Diffusion",
  "version": "v2.3.2",
  "buildId": "e35e2b23",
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
swarmui-stable-diffusion-webui-x64/
├── README.md
├── LICENSE
├── docs/preview.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`SwarmUI Stable Diffusion` · `swarmui stable diffusion webui x64` · `swarmui stable diffusion windows 11` · `swarmui stable diffusion x64` · `swarmui stable diffusion 2026` · `swarmui stable diffusion` · `swarmui stable diffusion windows` · `swarmui stable diffusion portable` · `swarmui stable diffusion installer` · `swarmui stable diffusion webui` · `swarmui stable` · `swarmui` · `swarmui stable 2026` · `swarmui stable portable` · `swarmui stable windows` · `swarmui stable diffusion setup` · `descargar swarmui stable diffusion portable windows 11` · `swarmui stable diffusion x64 instalador offline` · `baixar swarmui stable diffusion portable x64` · `swarmui stable diffusion windows 10 11` · `swarmui stable diffusion portable deutsch` · `swarmui stable diffusion windows 11 x64`
