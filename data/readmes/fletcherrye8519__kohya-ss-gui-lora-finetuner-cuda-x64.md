<div align="center">

# Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 (v3.7.8)

**Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Screenshot](https://mimicpc-application-data.mimicpc.com/public/official/learn/content/kohya-ss-lora-training-guide/273-1725274461164.png)](./guides/setup-guide.md)

[![Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Setup Banner](./static/ui.svg)](./guides/setup-guide.md)

### [**Open Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Setup & Download Portal (v3.7.8 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About Kohya SS GUI LoRA Fine-Tuner CUDA 12.8

**Kohya SS GUI LoRA Fine-Tuner CUDA 12.8** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Kohya SS GUI LoRA Fine-Tuner CUDA 12.8** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Preview](https://www.kix.in/images/2023/kohya_ss_config.jpg)](./guides/setup-guide.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 |
| **Release Version** | `v3.7.8` (Stable x64 Build `35c26fe7`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Release Page (v3.7.8)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Kohya SS GUI LoRA Fine-Tuner CUDA 12.8 Setup & Download Portal (v3.7.8)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Kohya SS GUI LoRA Fine-Tuner CUDA 12.8",
  "version": "v3.7.8",
  "buildId": "35c26fe7",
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
kohya-ss-gui-lora-finetuner-cuda-x64/
├── README.md
├── LICENSE
├── static/ui.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`Kohya SS GUI LoRA Fine-Tuner CUDA 12.8` · `kohya ss gui lora finetuner cuda x64` · `kohya ss gui lora fine-tuner cuda 12.8 windows 11` · `kohya ss gui lora fine-tuner cuda 12.8 x64` · `kohya ss gui lora fine-tuner cuda 12.8 2026` · `kohya ss gui lora trainer cuda 12.8` · `kohya ss gui lora trainer cuda 12.8 windows` · `kohya ss gui lora trainer cuda 12.8 portable` · `kohya ss gui lora trainer cuda 12.8 installer` · `kohya ss gui lora finetuner cuda x6` · `kohya ss` · `kohya ss gui` · `lora finetuner` · `sdxl lora` · `flux lora` · `cuda 12` · `kohya ss gui lora trainer cuda 12 8` · `descargar kohya ss gui lora fine-tuner cuda 12.8 portable windows 11` · `kohya ss gui lora fine-tuner cuda 12.8 x64 instalador offline` · `baixar kohya ss gui lora fine-tuner cuda 12.8 portable x64` · `kohya ss gui lora fine-tuner cuda 12.8 windows 10 11` · `kohya ss gui lora fine-tuner cuda 12.8 portable deutsch`
