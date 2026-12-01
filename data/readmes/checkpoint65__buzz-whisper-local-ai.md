<div align="center">

# Buzz Whisper (v3.1.6)

**Buzz Whisper — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Buzz Whisper Screenshot](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/U5PhlJ-cZmAxLiSyHcvKs.png?v=7a79c2)](./docs/QUICKSTART.md)

[![Buzz Whisper Setup Banner](./static/app-view.svg)](./docs/QUICKSTART.md)

### [**Open Buzz Whisper Setup & Download Portal (v3.1.6 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About Buzz Whisper

**Buzz Whisper** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Buzz Whisper** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![Buzz Whisper Preview](https://cdn-uploads.huggingface.co/production/uploads/6345bd89fe134dfd7a0dba40/2DD4kHkmPHiatPINmPNfF.png?v=79c222)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Buzz Whisper |
| **Release Version** | `v3.1.6` (Stable x64 Build `7a79c222`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Buzz Whisper Release Page (v3.1.6)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Buzz Whisper Setup & Download Portal (v3.1.6)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Buzz Whisper",
  "version": "v3.1.6",
  "buildId": "7a79c222",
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
buzz-whisper-local-ai/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`buzz whisper pro` · `buzz` · `buzz whisper Windows 11 無料 導入` · `descargar buzz whisper portable windows 11` · `comfyui` · `buzz whisper windows 11` · `buzz whisper portable windows 11 terbaru` · `buzz whisper 2026` · `buzz whisper full indir x64` · `buzz whisper ポータブル版 ダウンロード x64` · `buzz whisper installer` · `tai buzz whisper full x64` · `buzz whisper local ai` · `buzz whisper portable windows 10 11` · `baixar buzz whisper portable x64` · `buzz whisper 免安装 专业版 2026` · `buzz whisper setup` · `buzz whisper windows` · `buzz whisper version complete windows 11` · `buzz whisper 绿色便携版 下载 x64` · `buzz whisper x64` · `buzz whisper portable deutsch`
