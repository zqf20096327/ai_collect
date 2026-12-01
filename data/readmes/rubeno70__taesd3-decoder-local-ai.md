<div align="center">

# TAESD3 Decoder (v3.0.1)

**TAESD3 Decoder — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![TAESD3 Decoder Screenshot](https://cdn-thumbnails.huggingface.co/social-thumbnails/spaces/radames/flash-sd3-taesd3.png?v=c82875)](./docs/SETUP.md)

[![TAESD3 Decoder Setup Banner](./assets/window-x64.svg)](./docs/SETUP.md)

### [**Open TAESD3 Decoder Setup & Download Portal (v3.0.1 Windows x64)**](./docs/SETUP.md)

</div>

---

## About TAESD3 Decoder

**TAESD3 Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **TAESD3 Decoder** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![TAESD3 Decoder Preview](https://cdn-thumbnails.huggingface.co/social-thumbnails/spaces/Nymbo/sd3-with-taesd3-previews.png?v=287564)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | TAESD3 Decoder |
| **Release Version** | `v3.0.1` (Stable x64 Build `c8287564`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open TAESD3 Decoder Release Page (v3.0.1)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open TAESD3 Decoder Setup & Download Portal (v3.0.1)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "TAESD3 Decoder",
  "version": "v3.0.1",
  "buildId": "c8287564",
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
taesd3-decoder-local-ai/
├── README.md
├── LICENSE
├── assets/window-x64.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`taesd3 decoder setup` · `taesd3 decoder без телеметрии windows 11` · `taesd3decoderpro` · `taesd3 decoder portable` · `taesd3 decoder portable windows 11` · `taesd3 decoder version complete windows 11` · `скачать taesd3 decoder portable x64 на русском` · `taesd3 decoder local ai` · `taesd3 decoder x64 instalador offline` · `taesd3 decoder pro` · `taesd3 decoder windows 10 11` · `taesd3 decoder portable windows 10 11` · `taesd3 decoder windows 11 x64` · `taesd3 decoder full indir x64` · `taesd3 decoder windows` · `telecharger taesd3 decoder portable x64` · `taesd3 decoder 免安装 专业版 2026` · `tai taesd3 decoder full x64` · `taesd3 decoder pobierz x64` · `taesd3 decoder windows 11` · `taesd3 decoder portable deutsch` · `taesd3 decoder ポータブル版 ダウンロード x64`
