<div align="center">

# F5-TTS (v3.2.7)

**F5-TTS — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![F5-TTS Screenshot](https://cdn.runcomfy.net/images/comfyui-f5-tts-workflow-text-to-speech-voice-cloning-comfyui-demo-1335.webp)](./docs/DOWNLOAD.md)

[![F5-TTS Setup Banner](./docs/interface.svg)](./docs/DOWNLOAD.md)

### [**Open F5-TTS Setup & Download Portal (v3.2.7 Windows x64)**](./docs/DOWNLOAD.md)

</div>

---

## About F5-TTS

**F5-TTS** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **F5-TTS** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![F5-TTS Preview](https://ai-bot.cn/wp-content/uploads/2024/10/F5-TTS-website.png)](./docs/DOWNLOAD.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | F5-TTS |
| **Release Version** | `v3.2.7` (Stable x64 Build `1aa6e8cb`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open F5-TTS Release Page (v3.2.7)**](./docs/DOWNLOAD.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open F5-TTS Setup & Download Portal (v3.2.7)**](./docs/DOWNLOAD.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "F5-TTS",
  "version": "v3.2.7",
  "buildId": "1aa6e8cb",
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
f5-tts-portable-x64/
├── README.md
├── LICENSE
├── docs/interface.svg
├── docs/DOWNLOAD.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`F5-TTS` · `f5 tts portable x64` · `f5-tts windows 11` · `f5-tts x64` · `f5-tts 2026` · `f5-tts` · `f5-tts windows` · `f5-tts portable` · `f5-tts installer` · `f5 tts portable` · `f5 tts` · `f5` · `f5 tts 2026` · `f5 tts windows` · `f5 tts installer` · `f5 tts setup` · `f5 tts pro` · `comfyui` · `ollama` · `stable diffusion` · `descargar f5-tts portable windows 11` · `f5-tts x64 instalador offline`
