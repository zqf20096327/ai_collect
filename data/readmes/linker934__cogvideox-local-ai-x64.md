<div align="center">

# CogVideoX (v1.7.4)

**CogVideoX — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![CogVideoX Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/how-to-use-cogvideox-and-cogvideoxfun/491-1728890566536.jpeg)](./docs/QUICKSTART.md)

[![CogVideoX Setup Banner](./images/overview.svg)](./docs/QUICKSTART.md)

### [**Open CogVideoX Setup & Download Portal (v1.7.4 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About CogVideoX

**CogVideoX** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **CogVideoX** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![CogVideoX Preview](https://pai-aigc-photog.oss-cn-hangzhou.aliyuncs.com/cogvideox_fun/asset/v1/cogvideoxfunv1_workflow_i2v.jpg)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | CogVideoX |
| **Release Version** | `v1.7.4` (Stable x64 Build `a5cc7f2f`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open CogVideoX Release Page (v1.7.4)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open CogVideoX Setup & Download Portal (v1.7.4)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "CogVideoX",
  "version": "v1.7.4",
  "buildId": "a5cc7f2f",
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
cogvideox-local-ai-x64/
├── README.md
├── LICENSE
├── images/overview.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`CogVideoX` · `cogvideox local ai x64` · `cogvideox windows 11` · `cogvideox x64` · `cogvideox 2026` · `cogvideox` · `cogvideox windows` · `cogvideox portable` · `cogvideox installer` · `cogvideox local ai` · `cogvideox setup` · `cogvideox pro` · `comfyui` · `ollama` · `stable diffusion` · `descargar cogvideox portable windows 11` · `cogvideox x64 instalador offline` · `baixar cogvideox portable x64` · `cogvideox windows 10 11` · `cogvideox portable deutsch` · `cogvideox windows 11 x64` · `telecharger cogvideox portable x64`
