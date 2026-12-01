<div align="center">

# UVR5 (v3.2.3)

**UVR5 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![UVR5 Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=535c6e)](./docs/QUICKSTART.md)

[![UVR5 Setup Banner](./static/app-view.svg)](./docs/QUICKSTART.md)

### [**Open UVR5 Setup & Download Portal (v3.2.3 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About UVR5

**UVR5** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **UVR5** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | UVR5 |
| **Release Version** | `v3.2.3` (Stable x64 Build `535c6e2e`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open UVR5 Release Page (v3.2.3)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open UVR5 Setup & Download Portal (v3.2.3)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "UVR5",
  "version": "v3.2.3",
  "buildId": "535c6e2e",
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
uvr5-local-ai/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`uvr5 portable` · `uvr5 绿色便携版 下载 x64` · `uvr5 windows 10 11` · `uvr5 portable windows 11 terbaru` · `скачать uvr5 portable x64 на русском` · `uvr5 windows 11 x64` · `uvr5 portable deutsch` · `download uvr5 full version x64` · `uvr5 portable windows 11` · `descargar uvr5 portable windows 11` · `comfyui` · `uvr5 installer` · `uvr5 без телеметрии windows 11` · `uvr5 full indir x64` · `uvr5 local ai` · `uvr5 2026` · `uvr5 ポータブル版 ダウンロード x64` · `tai uvr5 full x64` · `uvr5 x64` · `uvr5 portable windows 10 11` · `uvr5 x64 instalador offline` · `uvr5 windows`
