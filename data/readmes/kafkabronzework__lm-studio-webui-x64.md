<div align="center">

# LM Studio (v2.1.5)

**LM Studio — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![LM Studio Screenshot](https://github.com/learninjavagithub/assets/raw/master/articles/ai/lm-studio-developer.png)](./guides/install.md)

[![LM Studio Setup Banner](./assets/ui-banner.svg)](./guides/install.md)

### [**Open LM Studio Setup & Download Portal (v2.1.5 Windows x64)**](./guides/install.md)

</div>

---

## About LM Studio

**LM Studio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **LM Studio** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![LM Studio Preview](https://i-blog.csdnimg.cn/img_convert/476a7a2de514af23259d9de48e735c2e.png)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | LM Studio |
| **Release Version** | `v2.1.5` (Stable x64 Build `dc43ee62`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open LM Studio Release Page (v2.1.5)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open LM Studio Setup & Download Portal (v2.1.5)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "LM Studio",
  "version": "v2.1.5",
  "buildId": "dc43ee62",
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
lm-studio-webui-x64/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`LM Studio` · `lm studio webui x64` · `lm studio windows 11` · `lm studio x64` · `lm studio 2026` · `lm studio` · `lm studio windows` · `lm studio portable` · `lm studio installer` · `lm studio webui` · `lm` · `lm studio setup` · `lmstudiocudagguf installer` · `lmstudiocudagguf` · `lm studio cuda` · `descargar lm studio portable windows 11` · `lm studio x64 instalador offline` · `baixar lm studio portable x64` · `lm studio windows 10 11` · `lm studio portable deutsch` · `lm studio windows 11 x64` · `telecharger lm studio portable x64`
