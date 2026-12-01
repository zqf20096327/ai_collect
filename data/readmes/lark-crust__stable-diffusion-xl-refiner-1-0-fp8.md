<div align="center">

# stable-diffusion-xl-refiner-1.0 (v3.2.2)

**stable-diffusion-xl-refiner-1.0 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![stable-diffusion-xl-refiner-1.0 Screenshot](https://i-blog.csdnimg.cn/blog_migrate/35b01b1a46665e043df7b8b7cdf114fd.jpeg?v=59c0e2)](./guides/install.md)

[![stable-diffusion-xl-refiner-1.0 Setup Banner](./docs/img/screen.svg)](./guides/install.md)

### [**Open stable-diffusion-xl-refiner-1.0 Setup & Download Portal (v3.2.2 Windows x64)**](./guides/install.md)

</div>

---

## About stable-diffusion-xl-refiner-1.0

**stable-diffusion-xl-refiner-1.0** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **stable-diffusion-xl-refiner-1.0** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![stable-diffusion-xl-refiner-1.0 Preview](https://i.sstatic.net/8Cism.png?v=c0e294)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | stable-diffusion-xl-refiner-1.0 |
| **Release Version** | `v3.2.2` (Stable x64 Build `59c0e294`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open stable-diffusion-xl-refiner-1.0 Release Page (v3.2.2)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open stable-diffusion-xl-refiner-1.0 Setup & Download Portal (v3.2.2)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "stable-diffusion-xl-refiner-1.0",
  "version": "v3.2.2",
  "buildId": "59c0e294",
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
stable-diffusion-xl-refiner-1-0-fp8/
├── README.md
├── LICENSE
├── docs/img/screen.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`stable-diffusion-xl-refiner-1.0 windows 11` · `stable-diffusion-xl-refiner-1.0 2026` · `stable-diffusion-xl-refiner-1.0 pobierz x64` · `stable-diffusion-xl-refiner-1.0 portable windows 11 terbaru` · `stable-diffusion-xl-refiner-1.0 免安装 专业版 2026` · `stable-diffusion-xl-refiner-1.0 windows` · `stable diffusion xl` · `stable-diffusion-xl-refiner-1.0` · `download stable-diffusion-xl-refiner-1.0 full version x64` · `stable-diffusion-xl-refiner-1.0 без телеметрии windows 11` · `stable-diffusion-xl-refiner-1.0 full indir x64` · `stable-diffusion-xl-refiner-1.0 绿色便携版 下载 x64` · `stable-diffusion-xl-refiner-1.0 installer` · `stable` · `stable diffusion portable` · `stable-diffusion-xl-refiner-1.0 windows 11 x64` · `stable diffusion` · `stable-diffusion-xl-refiner-1.0 Windows 11 無料 導入` · `stable diffusion xl refiner 1 0 fp8` · `stable diffusion 2026` · `stable diffusion xl refiner 1 0` · `descargar stable-diffusion-xl-refiner-1.0 portable windows 11`
