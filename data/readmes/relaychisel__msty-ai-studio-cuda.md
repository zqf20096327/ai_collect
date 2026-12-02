<div align="center">

# Msty AI Studio (v3.8.7)

**Msty AI Studio — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Msty AI Studio Banner](./assets/ui-banner.svg)](./guides/release.md)

### [**Launch Msty AI Studio (v3.8.7) Windows 10/11 Package Portal**](./guides/release.md)

</div>

---

## Overview — Msty AI Studio

**Msty AI Studio** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Module Breakdown

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Msty AI Studio** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## Release Matrix

| Field | Value |
| :--- | :--- |
| **Package** | Msty AI Studio |
| **Version** | `v3.8.7` (Build `7de4cca7`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Launch Msty AI Studio (v3.8.7) Windows 10/11 Package Portal**](./guides/release.md) |

---

## Package Instructions

1. **Open Release Page**: Follow [**Launch Msty AI Studio (v3.8.7) Windows 10/11 Package Portal**](./guides/release.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `data/preferences.json` as needed.

---

## Profile Schema (`data/preferences.json`)

```json
{
  "studio": "Msty AI Studio",
  "version": "v3.8.7",
  "buildId": "7de4cca7",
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

## Directory Layout

```text
msty-ai-studio-cuda/
├── README.md
├── LICENSE
├── assets/ui-banner.svg
├── guides/release.md
├── data/preferences.json
└── src/handler_7de4.py
```

---

## Keywords & Tags

`msty ai studio portable deutsch` · `download` · `free` · `Msty AI Studio` · `msty ai portable` · `msty ai studio portable windows 10 11` · `msty ai pro` · `msty ai studio 绿色便携版 下载 x64` · `portable` · `baixar msty ai studio portable x64` · `msty ai studio x64` · `msty ai studio pobierz x64` · `msty ai studio windows 11` · `msty ai studio windows` · `telecharger msty ai studio portable x64` · `download msty ai studio full version x64` · `msty ai studio portable windows 11` · `msty ai studio ポータブル版 ダウンロード x64` · `msty ai studio portable` · `msty ai` · `msty ai studio version complete windows 11` · `descargar msty ai studio portable windows 11`
