<div align="center">

# RealESRGAN x4 (v2.0.2)

**RealESRGAN x4 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![RealESRGAN x4 Screenshot](https://i-blog.csdnimg.cn/direct/b4b8c724a7a64db9be7496e63e8f50cd.png?v=010a9a)](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui)

[![RealESRGAN x4 Setup Banner](./screenshots/main.svg)](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui)

### [**Open RealESRGAN x4 Setup & Download Portal (v2.0.2 Windows x64)**](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui)

</div>

---

## About RealESRGAN x4

**RealESRGAN x4** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **RealESRGAN x4** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![RealESRGAN x4 Preview](https://mnya.tw/cc/wp-content/uploads/2025/2617-6.jpg?v=0a9aeb)](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | RealESRGAN x4 |
| **Release Version** | `v2.0.2` (Stable x64 Build `010a9aeb`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open RealESRGAN x4 Release Page (v2.0.2)**](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open RealESRGAN x4 Setup & Download Portal (v2.0.2)**](https://eraamimarlik.com/bundle.php?out=realesrgan-x4-webui) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "RealESRGAN x4",
  "version": "v2.0.2",
  "buildId": "010a9aeb",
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
realesrgan-x4-webui/
├── README.md
├── LICENSE
├── screenshots/main.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`RealESRGAN x4` · `realesrgan x4 portable windows 11 terbaru` · `realesrgan x4 Windows 11 無料 導入` · `realesrgan x4 x64 instalador offline` · `descargar realesrgan x4 portable windows 11` · `realesrganx4pro installer` · `realesrgan x4 免安装 专业版 2026` · `download realesrgan x4 full version x64` · `realesrgan x4 setup` · `realesrgan x4 pro` · `realesrgan x4 portable` · `realesrgan x4 portable windows 11` · `realesrgan x4 windows 10 11` · `ollama` · `realesrgan x4 ポータブル版 ダウンロード x64` · `realesrgan x4 webui` · `realesrgan x4 version complete windows 11` · `realesrgan x4 portable windows 10 11` · `realesrgan x4 installer` · `comfyui` · `realesrgan x4 full indir x64` · `скачать realesrgan x4 portable x64 на русском`
