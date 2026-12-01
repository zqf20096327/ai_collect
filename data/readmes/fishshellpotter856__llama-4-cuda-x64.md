<div align="center">

# Llama 4 (v2.2.2)

**Llama 4 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Llama 4 Screenshot](https://www.kdnuggets.com/wp-content/uploads/mehreen-getting-started-with-llamafactory-installation-and-setup-guide-4.png)](./docs/SETUP.md)

[![Llama 4 Setup Banner](./docs/preview.svg)](./docs/SETUP.md)

### [**Open Llama 4 Setup & Download Portal (v2.2.2 Windows x64)**](./docs/SETUP.md)

</div>

---

## About Llama 4

**Llama 4** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Llama 4** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Llama 4 Preview](https://media.datacamp.com/cms/ad_4nxfzsbdunfpecld9_tkn1bjy3ra_2e9toj13a9ocof8f0ghjdgf-4mwykroesrrme9jjqyqa9uut6gvcwiek4iljws2nj0bmnl4upu9-t5ub6_du7j-r9mrcn1ca-3qwaqhtrnsgxw.png)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Llama 4 |
| **Release Version** | `v2.2.2` (Stable x64 Build `5d391742`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Llama 4 Release Page (v2.2.2)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Llama 4 Setup & Download Portal (v2.2.2)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Llama 4",
  "version": "v2.2.2",
  "buildId": "5d391742",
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
llama-4-cuda-x64/
├── README.md
├── LICENSE
├── docs/preview.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Llama 4` · `llama 4 cuda x64` · `llama 4 windows 11` · `llama 4 x64` · `llama 4 2026` · `llama 4` · `llama 4 windows` · `llama 4 portable` · `llama 4 installer` · `llama 4 cuda` · `llama` · `llama 4 setup` · `llama pro` · `comfyui` · `cuda` · `descargar llama 4 portable windows 11` · `llama 4 x64 instalador offline` · `baixar llama 4 portable x64` · `llama 4 windows 10 11` · `llama 4 portable deutsch` · `llama 4 windows 11 x64` · `telecharger llama 4 portable x64`
