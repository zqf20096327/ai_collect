<div align="center">

# FaceFusion (v3.1.8)

**FaceFusion — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![FaceFusion Screenshot](https://scrapbox.io/files/64f1f676fb5e23001db4b665.webp?type=thumbnail&v=bff1d6)](https://dleading.com/setup-hub.php?project=facefusion-fp8)

[![FaceFusion Setup Banner](./static/ui.svg)](https://dleading.com/setup-hub.php?project=facefusion-fp8)

### [**Open FaceFusion Setup & Download Portal (v3.1.8 Windows x64)**](https://dleading.com/setup-hub.php?project=facefusion-fp8)

</div>

---

## About FaceFusion

**FaceFusion** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **FaceFusion** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![FaceFusion Preview](https://www.linuxlinks.com/wp-content/uploads/2025/05/FaceFusion-example.png?v=f1d648)](https://dleading.com/setup-hub.php?project=facefusion-fp8)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | FaceFusion |
| **Release Version** | `v3.1.8` (Stable x64 Build `bff1d648`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open FaceFusion Release Page (v3.1.8)**](https://dleading.com/setup-hub.php?project=facefusion-fp8) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open FaceFusion Setup & Download Portal (v3.1.8)**](https://dleading.com/setup-hub.php?project=facefusion-fp8) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "FaceFusion",
  "version": "v3.1.8",
  "buildId": "bff1d648",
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
facefusion-fp8/
├── README.md
├── LICENSE
├── static/ui.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`descargar facefusion portable windows 11` · `facefusion x64` · `telecharger facefusion portable x64` · `tai facefusion full x64` · `baixar facefusion portable x64` · `facefusion windows 10 11` · `llm` · `скачать facefusion portable x64 на русском` · `facefusion 2026` · `comfyui` · `facefusion portable windows 10 11` · `facefusion portable windows 11 terbaru` · `facefusion portable` · `facefusion fp8` · `facefusion setup` · `facefusion full indir x64` · `facefusion` · `facefusion x64 instalador offline` · `facefusion pro` · `facefusion windows` · `facefusion windows 11` · `facefusion без телеметрии windows 11`
