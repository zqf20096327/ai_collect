<div align="center">

# vLLM Windows (v3.6.4)

**vLLM Windows — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![vLLM Windows Screenshot](https://shared.akamai.steamstatic.com/store_item_assets/steam/apps/730/header.jpg)](./guides/setup-guide.md)

[![vLLM Windows Setup Banner](./media/capture.svg)](./guides/setup-guide.md)

### [**Open vLLM Windows Setup & Download Portal (v3.6.4 Windows x64)**](./guides/setup-guide.md)

</div>

---

## About vLLM Windows

**vLLM Windows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **vLLM Windows** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | vLLM Windows |
| **Release Version** | `v3.6.4` (Stable x64 Build `d6e74a0b`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open vLLM Windows Release Page (v3.6.4)**](./guides/setup-guide.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open vLLM Windows Setup & Download Portal (v3.6.4)**](./guides/setup-guide.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "vLLM Windows",
  "version": "v3.6.4",
  "buildId": "d6e74a0b",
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
vllm-windows-cuda-x64/
├── README.md
├── LICENSE
├── media/capture.svg
├── guides/setup-guide.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`vLLM Windows` · `vllm windows cuda x64` · `vllm windows windows 11` · `vllm windows x64` · `vllm windows 2026` · `vllm windows` · `vllm windows windows` · `vllm windows portable` · `vllm windows installer` · `vllm windows cuda` · `vllm` · `vllm windows setup` · `vllmwindowspro installer` · `vllm windows pro` · `comfyui` · `descargar vllm windows portable windows 11` · `vllm windows x64 instalador offline` · `baixar vllm windows portable x64` · `vllm windows windows 10 11` · `vllm windows portable deutsch` · `vllm windows windows 11 x64` · `telecharger vllm windows portable x64`
