<div align="center">

# LDSR (v2.4.8)

**LDSR — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![LDSR Screenshot](https://user-images.githubusercontent.com/7735301/197294278-c6dc04dc-6b10-4475-8252-1e6d3f4947e8.png?v=406873)](./guides/setup-guide.md)

[![LDSR Setup Banner](./images/capture.svg)](./guides/setup-guide.md)

### [**Open LDSR Setup & Download Portal (v2.4.8 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About LDSR

**LDSR** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **LDSR** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

## Interface & In-Game Preview

[![LDSR Preview](https://user-images.githubusercontent.com/22056619/194760754-2f68f806-0e1a-49ce-9229-a32f10a6ade2.png?v=6873d5)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | LDSR |
| **Release Version** | `v2.4.8` (Stable x64 Build `406873d5`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open LDSR Release Page (v2.4.8)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open LDSR Setup & Download Portal (v2.4.8)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "LDSR",
  "version": "v2.4.8",
  "buildId": "406873d5",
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
ldsr-portable/
├── README.md
├── LICENSE
├── images/capture.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`ldsr windows 11 x64` · `ldsr portable deutsch` · `ldsr 2026` · `ldsr x64` · `ldsr 绿色便携版 下载 x64` · `baixar ldsr portable x64` · `ldsr` · `ldsr 免安装 专业版 2026` · `ldsr portable` · `ldsr ポータブル版 ダウンロード x64` · `descargar ldsr portable windows 11` · `ldsr version complete windows 11` · `ldsr portable windows 11 terbaru` · `tai ldsr full x64` · `ollama` · `download ldsr full version x64` · `ldsr installer` · `ldsr x64 instalador offline` · `ldsr full indir x64` · `LDSR` · `ldsr setup` · `llm`
