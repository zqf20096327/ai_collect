<div align="center">

# WhisperX GUI (v2.7.1)

**WhisperX GUI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![WhisperX GUI Screenshot](https://github.com/lmichaelwar/whisperX-gui/raw/master/images/whisper-gui.png)](./guides/install.md)

[![WhisperX GUI Setup Banner](./assets/overview.svg)](./guides/install.md)

### [**Open WhisperX GUI Setup & Download Portal (v2.7.1 Windows x64)**](./guides/install.md)

</div>

---

## About WhisperX GUI

**WhisperX GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **WhisperX GUI** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![WhisperX GUI Preview](https://raw.githubusercontent.com/mwhesse/whisperx-assistant-vscode/main/images/whisperx-control-center-v1.png)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | WhisperX GUI |
| **Release Version** | `v2.7.1` (Stable x64 Build `c919836e`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open WhisperX GUI Release Page (v2.7.1)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open WhisperX GUI Setup & Download Portal (v2.7.1)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "WhisperX GUI",
  "version": "v2.7.1",
  "buildId": "c919836e",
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
whisperx-gui-fp8-x64/
├── README.md
├── LICENSE
├── assets/overview.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`WhisperX GUI` · `whisperx gui fp8 x64` · `whisperx gui windows 11` · `whisperx gui x64` · `whisperx gui 2026` · `whisperx gui` · `whisperx gui windows` · `whisperx gui portable` · `whisperx gui installer` · `whisperx gui fp8` · `whisperx` · `whisperx gui setup` · `whisperxguipro installer` · `whisperx gui pro` · `comfyui` · `descargar whisperx gui portable windows 11` · `whisperx gui x64 instalador offline` · `baixar whisperx gui portable x64` · `whisperx gui windows 10 11` · `whisperx gui portable deutsch` · `whisperx gui windows 11 x64` · `telecharger whisperx gui portable x64`
