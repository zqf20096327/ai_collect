<div align="center">

# Stability Matrix (v3.5.8)

**Stability Matrix — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Stability Matrix Banner](./static/app-view.svg)](./docs/OVERVIEW.md)

### [**Launch Stability Matrix (v3.5.8) Windows 10/11 Package Portal**](./docs/OVERVIEW.md)

</div>

---

## Overview — Stability Matrix

**Stability Matrix** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Included Capabilities

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Stability Matrix** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.

---

## Technical Summary

| Field | Value |
| :--- | :--- |
| **Package** | Stability Matrix |
| **Version** | `v3.5.8` (Build `aaafd63e`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Launch Stability Matrix (v3.5.8) Windows 10/11 Package Portal**](./docs/OVERVIEW.md) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**Launch Stability Matrix (v3.5.8) Windows 10/11 Package Portal**](./docs/OVERVIEW.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `data/preferences.json` as needed.

---

## Profile Schema (`data/preferences.json`)

```json
{
  "studio": "Stability Matrix",
  "version": "v3.5.8",
  "buildId": "aaafd63e",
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
stability-matrix-local-ai/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/OVERVIEW.md
├── data/preferences.json
└── core/engine_aaaf.py
```

---

## Related Topics

`stability matrix без телеметрии windows 11` · `stability matrix 2026` · `stability matrix portable deutsch` · `stability matrix 免安装 专业版 2026` · `stability matrix 绿色便携版 下载 x64` · `stability matrix x64 instalador offline` · `baixar stability matrix portable x64` · `stability matrix portable windows 10 11` · `stability matrix full indir x64` · `Stability Matrix` · `stability matrix setup` · `free` · `descargar stability matrix portable windows 11` · `windows` · `stability matrix x64` · `setup` · `stability matrix version complete windows 11` · `скачать stability matrix portable x64 на русском` · `download` · `stability matrix ポータブル版 ダウンロード x64` · `stability matrix installer` · `stability matrix local ai`
