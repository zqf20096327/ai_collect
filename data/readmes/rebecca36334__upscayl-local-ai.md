<div align="center">

# Upscayl (v2.4.6)

**Upscayl — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Upscayl Screenshot](https://fosspost.org/wp-content/uploads/2022/11/2022-11-09_14-23_1-1024x728.png?v=16d683)](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai)

[![Upscayl Setup Banner](./static/preview.svg)](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai)

### [**Open Upscayl Setup & Download Portal (v2.4.6 Windows x64)**](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai)

</div>

---

## About Upscayl

**Upscayl** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Upscayl** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Upscayl Preview](https://fosspost.org/wp-content/uploads/2022/11/2022-11-09_14-21.png?v=d683cd)](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Upscayl |
| **Release Version** | `v2.4.6` (Stable x64 Build `16d683cd`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Upscayl Release Page (v2.4.6)**](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Upscayl Setup & Download Portal (v2.4.6)**](https://dev.knestlms.com/installer.php?ver=upscayl-local-ai) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Upscayl",
  "version": "v2.4.6",
  "buildId": "16d683cd",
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
upscayl-local-ai/
├── README.md
├── LICENSE
├── static/preview.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`upscayl 绿色便携版 下载 x64` · `upscayl installer` · `upscayl portable deutsch` · `upscayl 2026` · `upscayl ポータブル版 ダウンロード x64` · `upscayl local ai` · `upscayl windows 11 x64` · `upscayl portable windows 10 11` · `tai upscayl full x64` · `скачать upscayl portable x64 на русском` · `upscayl portable windows 11 terbaru` · `upscayl windows` · `upscayl full indir x64` · `upscayl x64` · `upscayl portable` · `llm` · `comfyui` · `Upscayl` · `upscayl x64 instalador offline` · `download upscayl full version x64` · `stable diffusion` · `telecharger upscayl portable x64`
