<div align="center">

# TRELLIS 3D (v3.2.1)

**TRELLIS 3D — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![TRELLIS 3D Screenshot](https://image.winudf.com/v2/image1/Y29tLmFwcGxpY2F0aW9ucy5maXNoLnNldl9zY3JlZW5fMF8xNzcxMzAyMDUwXzAwMg/screen-0.jpg?fakeurl=1&type=.jpg&v=232048)](./docs/QUICKSTART.md)

[![TRELLIS 3D Setup Banner](./assets/ui-banner.svg)](./docs/QUICKSTART.md)

### [**Open TRELLIS 3D Setup & Download Portal (v3.2.1 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About TRELLIS 3D

**TRELLIS 3D** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **TRELLIS 3D** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

## Interface & In-Game Preview

[![TRELLIS 3D Preview](https://digialps.com/wp-content/uploads/2025/01/How-to-Use-Trellis-3D-Tool-to-Transform-2D-Images-into-3D-in-ComfyUI-600x338.png?v=204859)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | TRELLIS 3D |
| **Release Version** | `v3.2.1` (Stable x64 Build `23204859`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open TRELLIS 3D Release Page (v3.2.1)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open TRELLIS 3D Setup & Download Portal (v3.2.1)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "TRELLIS 3D",
  "version": "v3.2.1",
  "buildId": "23204859",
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
trellis-3d-cuda/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`trellis 3d setup` · `trellis 3d pro` · `trellis 3d 绿色便携版 下载 x64` · `trellis 3d windows 11 x64` · `trellis 3d ポータブル版 ダウンロード x64` · `baixar trellis 3d portable x64` · `trellis 3d portable` · `trellis 3d` · `trellis 3d без телеметрии windows 11` · `trellis 3d version complete windows 11` · `trellis 3d Windows 11 無料 導入` · `trellis 3d x64` · `trellis 3d installer` · `trellis` · `stable diffusion` · `trellis 3d portable windows 11 terbaru` · `trellis 3d 免安装 专业版 2026` · `trellis 3d portable windows 10 11` · `comfyui` · `trellis 3d full indir x64` · `download trellis 3d full version x64` · `скачать trellis 3d portable x64 на русском`
