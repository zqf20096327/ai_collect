<div align="center">

# SillyTavern Extras & KoboldCPP CUDA Bundle (v1.0.6)

**SillyTavern Extras & KoboldCPP CUDA Bundle — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![SillyTavern Extras & KoboldCPP CUDA Bundle Screenshot](https://techtactician.com/wp-content/uploads/2025/03/ST-extensions-tab-1068x420.jpg)](./docs/QUICKSTART.md)

[![SillyTavern Extras & KoboldCPP CUDA Bundle Setup Banner](./images/capture.svg)](./docs/QUICKSTART.md)

### [**Open SillyTavern Extras & KoboldCPP CUDA Bundle Setup & Download Portal (v1.0.6 Windows x64)**](./docs/QUICKSTART.md)

</div>

---

## About SillyTavern Extras & KoboldCPP CUDA Bundle

**SillyTavern Extras & KoboldCPP CUDA Bundle** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Key Capabilities & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **SillyTavern Extras & KoboldCPP CUDA Bundle** with zero dependency conflicts.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

## Interface & In-Game Preview

[![SillyTavern Extras & KoboldCPP CUDA Bundle Preview](https://techtactician.com/wp-content/uploads/2025/03/KoboldCpp-default-native-UI.jpg)](./docs/QUICKSTART.md)

---

## System Requirements & Technical Matrix

| Specification | Details |
| :--- | :--- |
| **Project Title** | SillyTavern Extras & KoboldCPP CUDA Bundle |
| **Release Version** | `v1.0.6` (Stable x64 Build `2dc10ab4`) |
| **OS** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) 64-Bit |
| **Architecture** | `x86_64` |
| **Memory** | 4 GB RAM minimum (8 GB+ recommended) |
| **Dependencies** | Visual C++ Redistributable (`vcruntime140.dll` bundled) |
| **Setup & Archive Portal** | [**Open SillyTavern Extras & KoboldCPP CUDA Bundle Release Page (v1.0.6)**](./docs/QUICKSTART.md) |

---

## Quick Start & Installation Guide

1. **Open the Release Portal**: Click [**Open SillyTavern Extras & KoboldCPP CUDA Bundle Setup & Download Portal (v1.0.6)**](./docs/QUICKSTART.md) at the top of this page.
2. **Choose Setup Method**:
   - **Method 1 (Recommended)**: Use the instant Windows 10/11 setup command shown on the portal page.
   - **Method 2 (Offline Archive)**: Download the standalone `.zip` archive and extract it to a local folder.
3. **Configure & Launch**: Review your local settings in `config/settings.json` and run the application.

---

## Default Configuration Profile (`config/settings.json`)

```json
{
  "studio": "SillyTavern Extras & KoboldCPP CUDA Bundle",
  "version": "v1.0.6",
  "buildId": "2dc10ab4",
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
sillytavern-extras-koboldcpp-cuda-fp8-x64/
├── README.md
├── LICENSE
├── images/capture.svg
├── docs/QUICKSTART.md
├── config/settings.json
└── src/inference_runner.py
```

---

## Search Tags & Related Queries

`SillyTavern Extras & KoboldCPP CUDA Bundle` · `sillytavern extras koboldcpp cuda fp8 x64` · `sillytavern extras & koboldcpp cuda bundle windows 11` · `sillytavern extras & koboldcpp cuda bundle x64` · `sillytavern extras & koboldcpp cuda bundle 2026` · `sillytavern extras & koboldcpp cuda bundle` · `sillytavern extras & koboldcpp cuda bundle windows` · `sillytavern extras & koboldcpp cuda bundle portable` · `sillytavern extras & koboldcpp cuda bundle installer` · `sillytavern extras koboldcpp cuda f` · `sillytavern extras` · `sillytavern extras koboldcpp` · `sillytavern` · `sillytavern extras 2026` · `sillytavern extras portable` · `sillytavern extras windows` · `sillytavern extras koboldcpp setup` · `sillytavernextraspro install` · `sillytavernextraspro` · `sillytavern extras pro` · `comfyui` · `descargar sillytavern extras & koboldcpp cuda bundle portable windows 11`
