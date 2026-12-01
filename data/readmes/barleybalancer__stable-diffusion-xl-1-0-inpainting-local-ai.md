<div align="center">

# stable-diffusion-xl-1.0-inpainting-0.1 (v2.1.6)

**stable-diffusion-xl-1.0-inpainting-0.1 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![stable-diffusion-xl-1.0-inpainting-0.1 Screenshot](https://cdn-uploads.huggingface.co/production/uploads/631a4b47c49ad846e3def9a3/uVRmBjBQlKa5maUdmz4NC.png?v=07654d)](./docs/SETUP.md)

[![stable-diffusion-xl-1.0-inpainting-0.1 Setup Banner](./static/app-view.svg)](./docs/SETUP.md)

### [**Open stable-diffusion-xl-1.0-inpainting-0.1 Setup & Download Portal (v2.1.6 Windows x64)**](./docs/SETUP.md)

</div>

---

## About stable-diffusion-xl-1.0-inpainting-0.1

**stable-diffusion-xl-1.0-inpainting-0.1** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **stable-diffusion-xl-1.0-inpainting-0.1** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![stable-diffusion-xl-1.0-inpainting-0.1 Preview](https://i-blog.csdnimg.cn/blog_migrate/5f3ccbcc7c45d809fb0bc1dd51adc3ef.png?v=654dfb)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | stable-diffusion-xl-1.0-inpainting-0.1 |
| **Release Version** | `v2.1.6` (Stable x64 Build `07654dfb`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open stable-diffusion-xl-1.0-inpainting-0.1 Release Page (v2.1.6)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open stable-diffusion-xl-1.0-inpainting-0.1 Setup & Download Portal (v2.1.6)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "stable-diffusion-xl-1.0-inpainting-0.1",
  "version": "v2.1.6",
  "buildId": "07654dfb",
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
stable-diffusion-xl-1-0-inpainting-local-ai/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`stablediffusionxl10 installe` · `stable-diffusion-xl-1.0-inpainting-0.1 full indir x64` · `tai stable-diffusion-xl-1.0-inpainting-0.1 full x64` · `comfyui` · `stable-diffusion-xl-1.0-inpainting-0.1 portable windows 11 terbaru` · `stable diffusion xl 1 0 inpainting local ai` · `stable diffusion xl 1 0 inpainting` · `stable diffusion` · `stable diffusion xl` · `stable-diffusion-xl-1.0-inpainting-0.1 ポータブル版 ダウンロード x64` · `stable-diffusion-xl-1.0-inpainting-0.1 portable deutsch` · `скачать stable-diffusion-xl-1.0-inpainting-0.1 portable x64 на русском` · `stable diffusion windows` · `ollama` · `stable-diffusion-xl-1.0-inpainting-0.1 windows` · `stable-diffusion-xl-1.0-inpainting-0.1 windows 11 x64` · `baixar stable-diffusion-xl-1.0-inpainting-0.1 portable x64` · `stable-diffusion-xl-1.0-inpainting-0.1 2026` · `telecharger stable-diffusion-xl-1.0-inpainting-0.1 portable x64` · `descargar stable-diffusion-xl-1.0-inpainting-0.1 portable windows 11` · `stable-diffusion-xl-1.0-inpainting-0.1 x64` · `stable-diffusion-xl-1.0-inpainting-0.1 installer`
