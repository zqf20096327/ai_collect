<div align="center">

# FaceFusion 3 (v3.7.2)

**FaceFusion 3 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![FaceFusion 3 Screenshot](https://scrapbox.io/files/64f1f676fb5e23001db4b665.webp?type=thumbnail)](./guides/setup-guide.md)

[![FaceFusion 3 Setup Banner](./media/screen.svg)](./guides/setup-guide.md)

### [**Open FaceFusion 3 Setup & Download Portal (v3.7.2 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About FaceFusion 3

**FaceFusion 3** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **FaceFusion 3** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![FaceFusion 3 Preview](https://wangzhifeng.vip/images/ai-demo.jpg)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | FaceFusion 3 |
| **Release Version** | `v3.7.2` (Stable x64 Build `e88e318a`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open FaceFusion 3 Release Page (v3.7.2)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open FaceFusion 3 Setup & Download Portal (v3.7.2)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "FaceFusion 3",
  "version": "v3.7.2",
  "buildId": "e88e318a",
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
facefusion-3-cuda-x64/
├── README.md
├── LICENSE
├── media/screen.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`FaceFusion 3` · `facefusion 3 cuda x64` · `facefusion 3 windows 11` · `facefusion 3 x64` · `facefusion 3 2026` · `facefusion 3` · `facefusion 3 windows` · `facefusion 3 portable` · `facefusion 3 installer` · `facefusion 3 cuda` · `facefusion` · `facefusion 3 setup` · `facefusion3pro installer` · `facefusion pro` · `comfyui` · `descargar facefusion 3 portable windows 11` · `facefusion 3 x64 instalador offline` · `baixar facefusion 3 portable x64` · `facefusion 3 windows 10 11` · `facefusion 3 portable deutsch` · `facefusion 3 windows 11 x64` · `telecharger facefusion 3 portable x64`
