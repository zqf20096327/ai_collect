<div align="center">

# Sora Desktop (v1.1.6)

**Sora Desktop — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Sora Desktop Screenshot](https://uiuxshowcase.com/wp-content/uploads/2025/12/Sora-by-OpenAI-scaled.webp?v=d801b0)](./guides/setup-guide.md)

[![Sora Desktop Setup Banner](./assets/screenshot.svg)](./guides/setup-guide.md)

### [**Open Sora Desktop Setup & Download Portal (v1.1.6 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Sora Desktop

**Sora Desktop** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Sora Desktop** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Sora Desktop Preview](https://eu-images.contentstack.com/v3/assets/blt69509c9116440be8/bltff8bd7cd151ce548/69c595f8ca50f9f1f24df218/032626_BTS_OpenAISora.png?width=1280&auto=webp&quality=80&format=jpg&disable=upscale&v=01b0a9)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Sora Desktop |
| **Release Version** | `v1.1.6` (Stable x64 Build `d801b0a9`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Sora Desktop Release Page (v1.1.6)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Sora Desktop Setup & Download Portal (v1.1.6)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Sora Desktop",
  "version": "v1.1.6",
  "buildId": "d801b0a9",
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
sora-desktop-fp8/
├── README.md
├── LICENSE
├── assets/screenshot.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`soradesktoppro installer` · `sora desktop portable windows 10 11` · `comfyui` · `sora desktop installer` · `sora desktop 2026` · `sora desktop x64 instalador offline` · `скачать sora desktop portable x64 на русском` · `sora desktop portable windows 11 terbaru` · `descargar sora desktop portable windows 11` · `sora desktop ポータブル版 ダウンロード x64` · `sora desktop windows 10 11` · `Sora Desktop` · `sora desktop version complete windows 11` · `tai sora desktop full x64` · `sora desktop portable deutsch` · `sora desktop windows 11` · `sora desktop setup` · `sora desktop` · `sora desktop x64` · `baixar sora desktop portable x64` · `sora desktop без телеметрии windows 11` · `download sora desktop full version x64`
