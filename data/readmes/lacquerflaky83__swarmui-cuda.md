<div align="center">

# SwarmUI (v3.6.1)

**SwarmUI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![SwarmUI Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/swarmui-image-generator/1573-1729496528157.jpeg?v=262e87)](./docs/QUICKSTART.md)

[![SwarmUI Setup Banner](./assets/screenshot.svg)](./docs/QUICKSTART.md)

### [**Open SwarmUI Setup & Download Portal (v3.6.1 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About SwarmUI

**SwarmUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **SwarmUI** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![SwarmUI Preview](https://tom-doerr.github.io/repo_posts/assets/20250908T194830995--mcmonkeyprojects--SwarmUI--20250908T195016294--cropped.png?v=2e8754)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | SwarmUI |
| **Release Version** | `v3.6.1` (Stable x64 Build `262e8754`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open SwarmUI Release Page (v3.6.1)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open SwarmUI Setup & Download Portal (v3.6.1)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "SwarmUI",
  "version": "v3.6.1",
  "buildId": "262e8754",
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
swarmui-cuda/
├── README.md
├── LICENSE
├── assets/screenshot.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`swarmui` · `descargar swarmui portable windows 11` · `comfyui` · `tai swarmui full x64` · `swarmui x64` · `swarmui 免安装 专业版 2026` · `swarmui setup` · `swarmui pobierz x64` · `swarmui windows 11 x64` · `скачать swarmui portable x64 на русском` · `swarmui windows 10 11` · `swarmui pro` · `swarmui portable windows 10 11` · `swarmui cuda` · `telecharger swarmui portable x64` · `swarmui windows` · `stable diffusion` · `swarmui x64 instalador offline` · `swarmui ポータブル版 ダウンロード x64` · `swarmui Windows 11 無料 導入` · `swarmui 绿色便携版 下载 x64` · `swarmui full indir x64`
