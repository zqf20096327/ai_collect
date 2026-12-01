<div align="center">

# Hunyuan3D-2 (v3.2.4)

**Hunyuan3D-2 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Hunyuan3D-2 Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=1d2a54)](./docs/QUICKSTART.md)

[![Hunyuan3D-2 Setup Banner](./docs/interface.svg)](./docs/QUICKSTART.md)

### [**Open Hunyuan3D-2 Setup & Download Portal (v3.2.4 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Hunyuan3D-2

**Hunyuan3D-2** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Hunyuan3D-2** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Hunyuan3D-2 |
| **Release Version** | `v3.2.4` (Stable x64 Build `1d2a54af`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Hunyuan3D-2 Release Page (v3.2.4)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Hunyuan3D-2 Setup & Download Portal (v3.2.4)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Hunyuan3D-2",
  "version": "v3.2.4",
  "buildId": "1d2a54af",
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
hunyuan3d-2-webui/
├── README.md
├── LICENSE
├── docs/interface.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`ollama` · `hunyuan3d-2 windows 11` · `tai hunyuan3d-2 full x64` · `hunyuan3d-2 免安装 专业版 2026` · `download hunyuan3d-2 full version x64` · `hunyuan3d 2` · `hunyuan3d-2 绿色便携版 下载 x64` · `hunyuan3d pro` · `hunyuan3d-2 portable windows 11 terbaru` · `hunyuan3d-2 windows 10 11` · `hunyuan3d-2 full indir x64` · `hunyuan3d-2 installer` · `comfyui` · `hunyuan3d 2 windows` · `hunyuan3d-2` · `Hunyuan3D-2` · `hunyuan3d 2 setup` · `hunyuan3d 2 2026` · `hunyuan3d-2 windows` · `hunyuan3d-2 Windows 11 無料 導入` · `hunyuan3d-2 pobierz x64` · `hunyuan3d 2 installer`
