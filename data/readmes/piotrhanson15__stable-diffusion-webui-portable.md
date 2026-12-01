<div align="center">

# Stable Diffusion WebUI (v3.6.3)

**Stable Diffusion WebUI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Stable Diffusion WebUI Screenshot](https://www.keyvalue.systems/blog/content/images/2025/02/webui.png?v=924289)](./guides/setup-guide.md)

[![Stable Diffusion WebUI Setup Banner](./static/preview.svg)](./guides/setup-guide.md)

### [**Open Stable Diffusion WebUI Setup & Download Portal (v3.6.3 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Stable Diffusion WebUI

**Stable Diffusion WebUI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Stable Diffusion WebUI** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

## Interface & In-Game Preview

[![Stable Diffusion WebUI Preview](https://img-blog.csdnimg.cn/5fd40d56b295483ab6a83380eead5502.png?v=4289c1)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Stable Diffusion WebUI |
| **Release Version** | `v3.6.3` (Stable x64 Build `924289c1`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Stable Diffusion WebUI Release Page (v3.6.3)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Stable Diffusion WebUI Setup & Download Portal (v3.6.3)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Stable Diffusion WebUI",
  "version": "v3.6.3",
  "buildId": "924289c1",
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
stable-diffusion-webui-portable/
├── README.md
├── LICENSE
├── static/preview.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`stable diffusion webui portable windows 11` · `stablediffusionwebui` · `stable diffusion webui Windows 11 無料 導入` · `stable diffusion webui version complete windows 11` · `скачать stable diffusion webui portable x64 на русском` · `stable diffusion webui 免安装 专业版 2026` · `stable diffusion windows` · `stable diffusion webui installer` · `stable diffusion webui 绿色便携版 下载 x64` · `stable diffusion webui portable windows 11 terbaru` · `Stable Diffusion WebUI` · `download stable diffusion webui full version x64` · `telecharger stable diffusion webui portable x64` · `stable diffusion webui full indir x64` · `baixar stable diffusion webui portable x64` · `stable diffusion webui windows 11 x64` · `stable diffusion webui без телеметрии windows 11` · `stable diffusion webui x64 instalador offline` · `stable diffusion webui windows 11` · `stable diffusion webui ポータブル版 ダウンロード x64` · `stable diffusion webui pobierz x64` · `stable diffusion webui windows`
