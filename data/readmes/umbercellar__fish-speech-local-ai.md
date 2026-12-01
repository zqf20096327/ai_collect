<div align="center">

# Fish Speech (v3.1.9)

**Fish Speech — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Fish Speech Screenshot](https://weel.co.jp/wp-content/uploads/2024/09/スクリーンショット-2024-09-12-23.56.09-768x369.png?v=dab523)](./guides/install.md)

[![Fish Speech Setup Banner](./resources/window.svg)](./guides/install.md)

### [**Open Fish Speech Setup & Download Portal (v3.1.9 Windows x64)**](./guides/install.md)

</div>

---

## About Fish Speech

**Fish Speech** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Fish Speech** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![Fish Speech Preview](https://tiorai.com/wp-content/uploads/2026/01/tiora-fish-speech-screenshot.png?v=b5230f)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Fish Speech |
| **Release Version** | `v3.1.9` (Stable x64 Build `dab5230f`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Fish Speech Release Page (v3.1.9)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Fish Speech Setup & Download Portal (v3.1.9)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Fish Speech",
  "version": "v3.1.9",
  "buildId": "dab5230f",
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
fish-speech-local-ai/
├── README.md
├── LICENSE
├── resources/window.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`fish speech version complete windows 11` · `fish speech full indir x64` · `fish speech ポータブル版 ダウンロード x64` · `comfyui` · `baixar fish speech portable x64` · `fish speech Windows 11 無料 導入` · `fish speech portable` · `ollama` · `telecharger fish speech portable x64` · `fish speech windows` · `fish speech portable windows 11` · `fish speech 免安装 专业版 2026` · `fish speech installer` · `fish speech 2026` · `fish speech windows 11 x64` · `fish` · `fish speech pro` · `fish speech 绿色便携版 下载 x64` · `fish speech portable deutsch` · `Fish Speech` · `descargar fish speech portable windows 11` · `fish speech setup`
