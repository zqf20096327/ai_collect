<div align="center">

# Hunyuan AllInOne (v2.5.9)

**Hunyuan AllInOne — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Hunyuan AllInOne Screenshot](https://mimicpc-application-data.mimicpc.com/user-assets/6dae4e7b-5cd7-49a4-9877-1e46826bcf26/11ef108c9eab4344bf6d6643a92306f3/image-00f3cb8a-8fc9-4dea-a7b9-139e811770d9.png?v=70ffd7)](./guides/setup-guide.md)

[![Hunyuan AllInOne Setup Banner](./images/capture.svg)](./guides/setup-guide.md)

### [**Open Hunyuan AllInOne Setup & Download Portal (v2.5.9 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Hunyuan AllInOne

**Hunyuan AllInOne** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Hunyuan AllInOne** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Hunyuan AllInOne Preview](https://image.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/72e4598b-3452-47ca-9d22-1e57ee673459/original=true/60618829.jpeg?v=ffd713)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Hunyuan AllInOne |
| **Release Version** | `v2.5.9` (Stable x64 Build `70ffd713`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Hunyuan AllInOne Release Page (v2.5.9)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Hunyuan AllInOne Setup & Download Portal (v2.5.9)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Hunyuan AllInOne",
  "version": "v2.5.9",
  "buildId": "70ffd713",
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
hunyuan-allinone-local-ai/
├── README.md
├── LICENSE
├── images/capture.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`hunyuan allinone setup` · `hunyuan allinone portable windows 11` · `comfyui` · `hunyuan allinone portable` · `hunyuan allinone full indir x64` · `hunyuan allinone pobierz x64` · `hunyuan allinone pro` · `hunyuan allinone без телеметрии windows 11` · `hunyuan allinone x64` · `hunyuan` · `hunyuan allinone portable deutsch` · `hunyuan allinone ポータブル版 ダウンロード x64` · `hunyuan allinone 绿色便携版 下载 x64` · `hunyuan allinone installer` · `hunyuanallinonepro installer` · `hunyuanallinonepro` · `hunyuan allinone version complete windows 11` · `descargar hunyuan allinone portable windows 11` · `hunyuan allinone Windows 11 無料 導入` · `hunyuan allinone portable windows 11 terbaru` · `telecharger hunyuan allinone portable x64` · `hunyuan allinone local ai`
