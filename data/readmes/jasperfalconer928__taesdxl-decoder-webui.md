<div align="center">

# TAESDXL Decoder (v1.8.6)

**TAESDXL Decoder — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![TAESDXL Decoder Screenshot](https://www.heise.de/download/media/tesladecoder-97398/tesladecoder-1_1-1-23.png?v=153a5f)](./docs/DOWNLOAD.md)

[![TAESDXL Decoder Setup Banner](./assets/overview.svg)](./docs/DOWNLOAD.md)

### [**Open TAESDXL Decoder Setup & Download Portal (v1.8.6 Windows x64)**](./docs/DOWNLOAD.md)

</div>

---

## About TAESDXL Decoder

**TAESDXL Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **TAESDXL Decoder** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![TAESDXL Decoder Preview](https://avlab.pl/wp-content/uploads/2016/02/tesladecoder.png?v=3a5f6f)](./docs/DOWNLOAD.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | TAESDXL Decoder |
| **Release Version** | `v1.8.6` (Stable x64 Build `153a5f6f`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open TAESDXL Decoder Release Page (v1.8.6)**](./docs/DOWNLOAD.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open TAESDXL Decoder Setup & Download Portal (v1.8.6)**](./docs/DOWNLOAD.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "TAESDXL Decoder",
  "version": "v1.8.6",
  "buildId": "153a5f6f",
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
taesdxl-decoder-webui/
├── README.md
├── LICENSE
├── assets/overview.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`download taesdxl decoder full version x64` · `taesdxl decoder ポータブル版 ダウンロード x64` · `taesdxl decoder 2026` · `TAESDXL Decoder` · `tai taesdxl decoder full x64` · `taesdxl decoder version complete windows 11` · `baixar taesdxl decoder portable x64` · `taesdxl decoder portable` · `taesdxl decoder windows 11` · `taesdxl decoder pobierz x64` · `taesdxl decoder installer` · `telecharger taesdxl decoder portable x64` · `taesdxl decoder x64 instalador offline` · `taesdxl decoder 免安装 专业版 2026` · `taesdxl decoder webui` · `taesdxldecoderpro installer` · `descargar taesdxl decoder portable windows 11` · `taesdxl decoder portable deutsch` · `taesdxl decoder` · `taesdxl decoder portable windows 10 11` · `comfyui` · `taesdxl decoder windows`
