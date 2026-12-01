<div align="center">

# ComfyUI Image Workflows (v2.7.2)

**ComfyUI Image Workflows — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![ComfyUI Image Workflows Screenshot](https://www.tauceti.blog/images/turn-your-computer-into-ai-machine/comfyui-readhead-juggernaut-workflow.png?v=287f49)](./docs/DOWNLOAD.md)

[![ComfyUI Image Workflows Setup Banner](./images/gui.svg)](./docs/DOWNLOAD.md)

### [**Open ComfyUI Image Workflows Setup & Download Portal (v2.7.2 Windows x64)**](./docs/DOWNLOAD.md)

</div>

---

## About ComfyUI Image Workflows

**ComfyUI Image Workflows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **ComfyUI Image Workflows** with zero dependency conflicts.

## Interface & In-Game Preview

[![ComfyUI Image Workflows Preview](https://icedit.org/image/comfyui-workflow-with-image-input.webp?v=7f49b0)](./docs/DOWNLOAD.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | ComfyUI Image Workflows |
| **Release Version** | `v2.7.2` (Stable x64 Build `287f49b0`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open ComfyUI Image Workflows Release Page (v2.7.2)**](./docs/DOWNLOAD.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open ComfyUI Image Workflows Setup & Download Portal (v2.7.2)**](./docs/DOWNLOAD.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "ComfyUI Image Workflows",
  "version": "v2.7.2",
  "buildId": "287f49b0",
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
comfyui-image-workflows-local-ai/
├── README.md
├── LICENSE
├── images/gui.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`comfyui image workflows windows` · `comfyui image workflows Windows 11 無料 導入` · `comfyui image` · `baixar comfyui image workflows portable x64` · `comfyui image workflows 免安装 专业版 2026` · `comfyui image workflows installer` · `download comfyui image workflows full version x64` · `comfyui image workflows full indir x64` · `telecharger comfyui image workflows portable x64` · `comfyui image workflows windows 11 x64` · `comfyui image workflows windows 11` · `comfyui image workflows x64 instalador offline` · `comfyui image workflows 2026` · `comfyui image workflows ポータブル版 ダウンロード x64` · `descargar comfyui image workflows portable windows 11` · `comfyui image 2026` · `comfyui image workflows x64` · `comfyui image workflows setup` · `tai comfyui image workflows full x64` · `comfyui image portable` · `comfyuiimage installer` · `comfyui image workflows portable`
