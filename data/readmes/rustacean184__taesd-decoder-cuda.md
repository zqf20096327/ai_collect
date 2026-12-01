<div align="center">

# TAESD Decoder (v1.1.2)

**TAESD Decoder — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![TAESD Decoder Screenshot](https://i-blog.csdnimg.cn/direct/d96b23eba5da4623abaea9a1b786ebe0.png?v=f3fbbe)](./guides/install.md)

[![TAESD Decoder Setup Banner](./media/screen.svg)](./guides/install.md)

### [**Open TAESD Decoder Setup & Download Portal (v1.1.2 Windows x64)**](./guides/install.md)

</div>

---

## About TAESD Decoder

**TAESD Decoder** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **TAESD Decoder** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![TAESD Decoder Preview](https://github.com/madebyollin/taesd/raw/main/images/reconstruction_example.jpg?v=fbbe57)](./guides/install.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | TAESD Decoder |
| **Release Version** | `v1.1.2` (Stable x64 Build `f3fbbe57`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open TAESD Decoder Release Page (v1.1.2)**](./guides/install.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open TAESD Decoder Setup & Download Portal (v1.1.2)**](./guides/install.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "TAESD Decoder",
  "version": "v1.1.2",
  "buildId": "f3fbbe57",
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
taesd-decoder-cuda/
├── README.md
├── LICENSE
├── media/screen.svg
├── guides/install.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`taesd decoder pobierz x64` · `download taesd decoder full version x64` · `taesd decoder x64` · `ollama` · `taesd decoder windows 11 x64` · `taesd decoder cuda` · `taesd decoder 2026` · `taesd decoder windows 10 11` · `comfyui` · `taesd decoder setup` · `taesd decoder portable windows 11` · `taesd decoder portable windows 10 11` · `taesd decoder ポータブル版 ダウンロード x64` · `taesd decoder без телеметрии windows 11` · `descargar taesd decoder portable windows 11` · `taesd decoder pro` · `taesd decoder windows` · `taesd decoder portable windows 11 terbaru` · `taesd decoder windows 11` · `taesd decoder 免安装 专业版 2026` · `taesd decoder` · `TAESD Decoder`
