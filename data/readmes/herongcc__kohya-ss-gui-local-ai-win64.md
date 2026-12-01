<div align="center">

# Kohya SS GUI (v2.2.6)

**Kohya SS GUI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Kohya SS GUI Screenshot](https://creatixai.com/wp-content/uploads/2023/07/Screenshot-2023-07-12-175933-1024x503.webp?v=d00c5f)](./guides/setup-guide.md)

[![Kohya SS GUI Setup Banner](./static/app-view.svg)](./guides/setup-guide.md)

### [**Open Kohya SS GUI Setup & Download Portal (v2.2.6 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Kohya SS GUI

**Kohya SS GUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Kohya SS GUI** with zero dependency conflicts.

## Interface & In-Game Preview

[![Kohya SS GUI Preview](https://goldeyes.net/wpmedia/andyhtu/uploads/2024/01/kohya-GUI-for-LoRa-Training-1.jpg?v=0c5fe7)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Kohya SS GUI |
| **Release Version** | `v2.2.6` (Stable x64 Build `d00c5fe7`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Kohya SS GUI Release Page (v2.2.6)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Kohya SS GUI Setup & Download Portal (v2.2.6)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Kohya SS GUI",
  "version": "v2.2.6",
  "buildId": "d00c5fe7",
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
kohya-ss-gui-local-ai-win64/
├── README.md
├── LICENSE
├── static/app-view.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`download kohya ss gui full version x64` · `kohya` · `baixar kohya ss gui portable x64` · `kohya ss gui Windows 11 無料 導入` · `kohya ss gui portable` · `kohya ss gui ポータブル版 ダウンロード x64` · `kohya ss gui portable windows 11` · `kohya ss gui windows 10 11` · `kohya ss windows` · `Kohya SS GUI` · `kohya ss 2026` · `kohya ss gui local ai win64` · `kohya ss gui pobierz x64` · `kohya ss gui` · `kohya ss portable` · `kohya ss gui 2026` · `kohya ss gui full indir x64` · `kohya ss` · `kohya ss gui portable windows 11 terbaru` · `скачать kohya ss gui portable x64 на русском` · `kohya ss gui 绿色便携版 下载 x64` · `kohya ss gui version complete windows 11`
