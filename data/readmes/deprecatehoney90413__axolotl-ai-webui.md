<div align="center">

# Axolotl AI (v2.9.9)

**Axolotl AI — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Axolotl AI Banner](./resources/window.svg)](./guides/package.md)

### [**Open Axolotl AI v2.9.9 Release & Package Page (Windows x64)**](./guides/package.md)

</div>

---

## Overview — Axolotl AI

**Axolotl AI** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Module Breakdown

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Axolotl AI** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

---

## Build Specifications

| Field | Value |
| :--- | :--- |
| **Package** | Axolotl AI |
| **Version** | `v2.9.9` (Build `d69f8fba`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Open Axolotl AI v2.9.9 Release & Package Page (Windows x64)**](./guides/package.md) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**Open Axolotl AI v2.9.9 Release & Package Page (Windows x64)**](./guides/package.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/app.json` as needed.

---

## Profile Schema (`config/app.json`)

```json
{
  "studio": "Axolotl AI",
  "version": "v2.9.9",
  "buildId": "d69f8fba",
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

## File Index

```text
axolotl-ai-webui/
├── README.md
├── LICENSE
├── resources/window.svg
├── guides/package.md
├── config/app.json
└── core/client_d69f.py
```

---

## Index Terms

`axolotl ai без телеметрии windows 11` · `download axolotl ai full version x64` · `axolotl ai windows 10 11` · `axolotl ai 绿色便携版 下载 x64` · `download` · `setup` · `pro` · `free` · `axolotl ai pro` · `axolotl ai free` · `telecharger axolotl ai portable x64` · `baixar axolotl ai portable x64` · `axolotl ai installer` · `axolotl ai Windows 11 無料 導入` · `axolotl ai portable windows 11 terbaru` · `axolotl ai portable windows 11` · `descargar axolotl ai portable windows 11` · `axolotl ai x64` · `axolotl ai webui` · `axolotl ai windows 11 x64` · `x64` · `Axolotl AI`
