<div align="center">

# Automatic1111 (v1.6.1)

**Automatic1111 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Automatic1111 Screenshot](https://www.droptica.com/sites/droptica.com/files/inline-images/6-automatic1111.png?v=15c4d8)](./guides/install.md)

[![Automatic1111 Setup Banner](./images/capture.svg)](./guides/install.md)

### [**Open Automatic1111 Setup & Download Portal (v1.6.1 Windows x64)**](./guides/install.md)

</div>

---

## About Automatic1111

**Automatic1111** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Automatic1111** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

## Interface & In-Game Preview

[![Automatic1111 Preview](https://user-images.githubusercontent.com/39339941/197560013-51e535d6-7cef-4946-ab6b-747e1c76b007.png?v=c4d891)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Automatic1111 |
| **Release Version** | `v1.6.1` (Stable x64 Build `15c4d891`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Automatic1111 Release Page (v1.6.1)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Automatic1111 Setup & Download Portal (v1.6.1)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Automatic1111",
  "version": "v1.6.1",
  "buildId": "15c4d891",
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
automatic1111-local-ai/
├── README.md
├── LICENSE
├── images/capture.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`automatic1111 Windows 11 無料 導入` · `automatic1111 x64` · `automatic1111 portable deutsch` · `automatic1111pro installer` · `automatic1111 绿色便携版 下载 x64` · `automatic1111 pro` · `automatic1111 windows 11 x64` · `automatic1111 version complete windows 11` · `automatic1111 installer` · `Automatic1111` · `automatic1111` · `automatic1111 ポータブル版 ダウンロード x64` · `automatic1111 portable windows 11` · `descargar automatic1111 portable windows 11` · `скачать automatic1111 portable x64 на русском` · `automatic1111 windows 11` · `ollama` · `automatic1111 full indir x64` · `automatic1111 windows` · `automatic1111 免安装 专业版 2026` · `automatic1111 portable` · `automatic1111 без телеметрии windows 11`
