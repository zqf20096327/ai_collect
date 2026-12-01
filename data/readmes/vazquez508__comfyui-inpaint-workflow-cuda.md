<div align="center">

# ComfyUI inpaint workflow (v2.2.4)

**ComfyUI inpaint workflow — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ComfyUI inpaint workflow Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg?v=c78481)](./guides/setup-guide.md)

[![ComfyUI inpaint workflow Setup Banner](./images/capture.svg)](./guides/setup-guide.md)

### [**Open ComfyUI inpaint workflow Setup & Download Portal (v2.2.4 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About ComfyUI inpaint workflow

**ComfyUI inpaint workflow** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ComfyUI inpaint workflow** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ComfyUI inpaint workflow |
| **Release Version** | `v2.2.4` (Stable x64 Build `c784813b`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ComfyUI inpaint workflow Release Page (v2.2.4)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ComfyUI inpaint workflow Setup & Download Portal (v2.2.4)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ComfyUI inpaint workflow",
  "version": "v2.2.4",
  "buildId": "c784813b",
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
comfyui-inpaint-workflow-cuda/
├── README.md
├── LICENSE
├── images/capture.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`comfyui inpaint workflow windows 11` · `comfyui inpaint workflow installer` · `comfyui inpaint 2026` · `baixar comfyui inpaint workflow portable x64` · `comfyui inpaint workflow 绿色便携版 下载 x64` · `comfyui inpaint workflow full indir x64` · `telecharger comfyui inpaint workflow portable x64` · `download comfyui inpaint workflow full version x64` · `tai comfyui inpaint workflow full x64` · `comfyui inpaint workflow setup` · `скачать comfyui inpaint workflow portable x64 на русском` · `comfyui inpaint workflow portable windows 11 terbaru` · `comfyui inpaint workflow pobierz x64` · `comfyui inpaint workflow x64 instalador offline` · `comfyuiinpaint installer` · `descargar comfyui inpaint workflow portable windows 11` · `comfyui inpaint workflow без телеметрии windows 11` · `comfyui inpaint workflow windows` · `comfyui inpaint workflow windows 10 11` · `comfyui inpaint workflow version complete windows 11` · `comfyui inpaint workflow x64` · `comfyui inpaint workflow`
