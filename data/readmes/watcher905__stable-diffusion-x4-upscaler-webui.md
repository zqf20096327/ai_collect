<div align="center">

# stable-diffusion-x4-upscaler (v2.5.5)

**stable-diffusion-x4-upscaler — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![stable-diffusion-x4-upscaler Screenshot](https://ik.imagekit.io/cglvd7jll/wp-content/uploads/2026/01/7.-Stability-AI-x4-Upscaler.png?tr=w-1599,h-844&v=0d2daf)](./docs/QUICKSTART.md)

[![stable-diffusion-x4-upscaler Setup Banner](./docs/img/screen.svg)](./docs/QUICKSTART.md)

### [**Open stable-diffusion-x4-upscaler Setup & Download Portal (v2.5.5 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About stable-diffusion-x4-upscaler

**stable-diffusion-x4-upscaler** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **stable-diffusion-x4-upscaler** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![stable-diffusion-x4-upscaler Preview](https://pic1.zhimg.com/v2-b7ef688e2db5f87022731c18fb05c1ea_r.jpg?v=2daf06)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | stable-diffusion-x4-upscaler |
| **Release Version** | `v2.5.5` (Stable x64 Build `0d2daf06`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open stable-diffusion-x4-upscaler Release Page (v2.5.5)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open stable-diffusion-x4-upscaler Setup & Download Portal (v2.5.5)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "stable-diffusion-x4-upscaler",
  "version": "v2.5.5",
  "buildId": "0d2daf06",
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
stable-diffusion-x4-upscaler-webui/
├── README.md
├── LICENSE
├── docs/img/screen.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`stable diffusion x4 upscaler` · `stable-diffusion-x4-upscaler 2026` · `stable-diffusion-x4-upscaler portable windows 11` · `скачать stable-diffusion-x4-upscaler portable x64 на русском` · `stable diffusion x4` · `descargar stable-diffusion-x4-upscaler portable windows 11` · `stable-diffusion-x4-upscaler pobierz x64` · `stable-diffusion-x4-upscaler 绿色便携版 下载 x64` · `stable-diffusion-x4-upscaler x64` · `telecharger stable-diffusion-x4-upscaler portable x64` · `stable-diffusion-x4-upscaler без телеметрии windows 11` · `tai stable-diffusion-x4-upscaler full x64` · `stable diffusion x4 upscaler window` · `stable-diffusion-x4-upscaler` · `stable diffusion x4 setup` · `stable-diffusion-x4-upscaler ポータブル版 ダウンロード x64` · `stable-diffusion-x4-upscaler portable deutsch` · `stable diffusion x4 upscaler portab` · `download stable-diffusion-x4-upscaler full version x64` · `stable-diffusion-x4-upscaler Windows 11 無料 導入` · `stable-diffusion-x4-upscaler windows 11 x64` · `stable-diffusion-x4-upscaler windows`
