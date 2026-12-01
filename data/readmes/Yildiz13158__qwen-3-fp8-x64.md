<div align="center">

# Qwen 3 (v1.2.1)

**Qwen 3 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Qwen 3 Screenshot](https://mintcdn.com/dripart/SIDaLac8vBogzwm7/images/tutorial/image/qwen/image_qwen_image-guide.jpg?fit=max&auto=format&n=SIDaLac8vBogzwm7&q=85&s=123e11f9be1c31a9e3a3c0ff1df299da)](./docs/INSTALL.md)

[![Qwen 3 Setup Banner](./assets/screenshot.svg)](./docs/INSTALL.md)

### [**Open Qwen 3 Setup & Download Portal (v1.2.1 Windows x64)**](./docs/INSTALL.md)

</div>

---

## About Qwen 3

**Qwen 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Qwen 3** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Qwen 3 Preview](https://media.beehiiv.com/cdn-cgi/image/fit=scale-down,format=auto,onerror=redirect,quality=80/uploads/asset/file/6e593d12-ba1d-47a9-92cd-eb49030345d5/image.png?t=1745936656)](./docs/INSTALL.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Qwen 3 |
| **Release Version** | `v1.2.1` (Stable x64 Build `965044e9`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Qwen 3 Release Page (v1.2.1)**](./docs/INSTALL.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Qwen 3 Setup & Download Portal (v1.2.1)**](./docs/INSTALL.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Qwen 3",
  "version": "v1.2.1",
  "buildId": "965044e9",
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
qwen-3-fp8-x64/
├── README.md
├── LICENSE
├── assets/screenshot.svg
├── docs/INSTALL.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Qwen 3` · `qwen 3 fp8 x64` · `qwen 3 windows 11` · `qwen 3 x64` · `qwen 3 2026` · `qwen 3` · `qwen 3 windows` · `qwen 3 portable` · `qwen 3 installer` · `qwen 3 fp8` · `qwen` · `qwen 3 setup` · `qwen pro` · `comfyui` · `cuda` · `descargar qwen 3 portable windows 11` · `qwen 3 x64 instalador offline` · `baixar qwen 3 portable x64` · `qwen 3 windows 10 11` · `qwen 3 portable deutsch` · `qwen 3 windows 11 x64` · `telecharger qwen 3 portable x64`
