<div align="center">

# GonzaLomo SDXL Workflows (v2.6.9)

**GonzaLomo SDXL Workflows — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![GonzaLomo SDXL Workflows Banner](./resources/window.svg)](./docs/RELEASE.md)

### [**Launch GonzaLomo SDXL Workflows (v2.6.9) Windows 10/11 Package Portal**](./docs/RELEASE.md)

</div>

---

## Project Summary: GonzaLomo SDXL Workflows

**GonzaLomo SDXL Workflows** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Core Features

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **GonzaLomo SDXL Workflows** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## Release Matrix

| Field | Value |
| :--- | :--- |
| **Package** | GonzaLomo SDXL Workflows |
| **Version** | `v2.6.9` (Build `2ed85909`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Launch GonzaLomo SDXL Workflows (v2.6.9) Windows 10/11 Package Portal**](./docs/RELEASE.md) |

---

## Package Instructions

1. **Open Release Page**: Follow [**Launch GonzaLomo SDXL Workflows (v2.6.9) Windows 10/11 Package Portal**](./docs/RELEASE.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `settings/config.json` as needed.

---

## Default Manifest (`settings/config.json`)

```json
{
  "studio": "GonzaLomo SDXL Workflows",
  "version": "v2.6.9",
  "buildId": "2ed85909",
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

## Source Tree

```text
gonzalomo-sdxl-workflows-local-ai/
├── README.md
├── LICENSE
├── resources/window.svg
├── docs/RELEASE.md
├── settings/config.json
└── src/launcher_2ed8.py
```

---

## Keywords & Tags

`local` · `baixar gonzalomo sdxl workflows portable x64` · `gonzalomo sdxl workflows portable` · `pro` · `gonzalomo sdxl workflows portable windows 10 11` · `telecharger gonzalomo sdxl workflows portable x64` · `gonzalomo sdxl workflows 免安装 专业版 2026` · `gonzalomo sdxl workflows windows 11` · `workflows` · `ai` · `gonzalomo sdxl workflows 2026` · `descargar gonzalomo sdxl workflows portable windows 11` · `portable` · `gonzalomo sdxl workflows x64 instalador offline` · `gonzalomo sdxl workflows portable deutsch` · `gonzalomo sdxl workflows installer` · `gonzalomo sdxl workflows windows` · `download` · `gonzalomo sdxl workflows x64` · `gonzalomo sdxl workflows` · `x64` · `GonzaLomo SDXL Workflows`
