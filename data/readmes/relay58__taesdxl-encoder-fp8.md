<div align="center">

# TAESDXL Encoder (v1.5.9)

**TAESDXL Encoder — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![TAESDXL Encoder Screenshot](https://zencoder.ai/hs-fs/hubfs/image1 29.webp?width=672&height=336&name=image1 29.webp&v=1e91fb)](./docs/QUICKSTART.md)

[![TAESDXL Encoder Setup Banner](./docs/gui-snapshot.svg)](./docs/QUICKSTART.md)

### [**Open TAESDXL Encoder Setup & Download Portal (v1.5.9 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About TAESDXL Encoder

**TAESDXL Encoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **TAESDXL Encoder** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![TAESDXL Encoder Preview](https://zencoder.ai/hs-fs/hubfs/Frame 1000007380.webp?width=1280&height=1280&name=Frame 1000007380.webp&v=91fb6f)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | TAESDXL Encoder |
| **Release Version** | `v1.5.9` (Stable x64 Build `1e91fb6f`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open TAESDXL Encoder Release Page (v1.5.9)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open TAESDXL Encoder Setup & Download Portal (v1.5.9)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "TAESDXL Encoder",
  "version": "v1.5.9",
  "buildId": "1e91fb6f",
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
taesdxl-encoder-fp8/
├── README.md
├── LICENSE
├── docs/gui-snapshot.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`taesdxl encoder fp8` · `telecharger taesdxl encoder portable x64` · `taesdxlencoderpro installer` · `taesdxl encoder installer` · `taesdxl encoder без телеметрии windows 11` · `taesdxl` · `taesdxl encoder x64` · `taesdxl encoder ポータブル版 ダウンロード x64` · `taesdxl encoder` · `скачать taesdxl encoder portable x64 на русском` · `taesdxl encoder full indir x64` · `taesdxl encoder portable windows 11 terbaru` · `taesdxl encoder Windows 11 無料 導入` · `taesdxl encoder portable windows 10 11` · `taesdxl encoder pobierz x64` · `comfyui` · `taesdxl encoder windows 10 11` · `taesdxl encoder 绿色便携版 下载 x64` · `TAESDXL Encoder` · `taesdxl encoder windows 11` · `descargar taesdxl encoder portable windows 11` · `baixar taesdxl encoder portable x64`
