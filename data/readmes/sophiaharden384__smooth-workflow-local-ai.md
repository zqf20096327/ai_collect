<div align="center">

# Smooth Workflow (v1.6.4)

**Smooth Workflow — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Smooth Workflow Screenshot](https://cdn.dribbble.com/userupload/47635477/file/7d51953d24b6ed213a97903dbd42776b.png?resize=752x&vertical=center&v=b4248a)](./docs/SETUP.md)

[![Smooth Workflow Setup Banner](./media/interface.svg)](./docs/SETUP.md)

### [**Open Smooth Workflow Setup & Download Portal (v1.6.4 Windows x64)**](./docs/SETUP.md)

</div>

---

## About Smooth Workflow

**Smooth Workflow** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Smooth Workflow** with zero dependency conflicts.

## Interface & In-Game Preview

[![Smooth Workflow Preview](https://cdn.dribbble.com/userupload/47743701/file/bff9bddf9b64db61eb0656ac455782b0.jpg?crop=0x0-11076x8307&resize=1600x1200&v=248ab3)](./docs/SETUP.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | Smooth Workflow |
| **Release Version** | `v1.6.4` (Stable x64 Build `b4248ab3`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open Smooth Workflow Release Page (v1.6.4)**](./docs/SETUP.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open Smooth Workflow Setup & Download Portal (v1.6.4)**](./docs/SETUP.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "Smooth Workflow",
  "version": "v1.6.4",
  "buildId": "b4248ab3",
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
smooth-workflow-local-ai/
├── README.md
├── LICENSE
├── media/interface.svg
├── docs/SETUP.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`smooth workflow x64 instalador offline` · `smooth workflow local ai` · `smooth workflow windows 11` · `smooth workflow x64` · `smooth workflow portable` · `smooth workflow portable deutsch` · `smooth workflow pro` · `smooth workflow ポータブル版 ダウンロード x64` · `smooth workflow portable windows 10 11` · `smooth workflow 免安装 专业版 2026` · `smooth workflow` · `tai smooth workflow full x64` · `smooth workflow version complete windows 11` · `smooth workflow setup` · `smoothworkflowpro` · `smooth workflow windows` · `smooth` · `smooth workflow Windows 11 無料 導入` · `скачать smooth workflow portable x64 на русском` · `download smooth workflow full version x64` · `smooth workflow windows 11 x64` · `smooth workflow 绿色便携版 下载 x64`
