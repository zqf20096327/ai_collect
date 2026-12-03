<div align="center">

# DeepSeek R1 (v1.1.6)

**DeepSeek R1 — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![DeepSeek R1 Banner](./assets/screenshot.svg)](https://rateclue.com/installer.php?ver=deepseek-r1-portable)

### [**Open DeepSeek R1 v1.1.6 Release & Package Page (Windows x64)**](https://rateclue.com/installer.php?ver=deepseek-r1-portable)

</div>

---

## Project Summary: DeepSeek R1

**DeepSeek R1** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Highlights & Modules

- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **DeepSeek R1** with zero dependency conflicts.

---

## Technical Summary

| Field | Value |
| :--- | :--- |
| **Package** | DeepSeek R1 |
| **Version** | `v1.1.6` (Build `3c013248`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Open DeepSeek R1 v1.1.6 Release & Package Page (Windows x64)**](https://rateclue.com/installer.php?ver=deepseek-r1-portable) |

---

## Package Instructions

1. **Open Release Page**: Follow [**Open DeepSeek R1 v1.1.6 Release & Package Page (Windows x64)**](https://rateclue.com/installer.php?ver=deepseek-r1-portable) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `data/module.json` as needed.

---

## Default Manifest (`data/module.json`)

```json
{
  "studio": "DeepSeek R1",
  "version": "v1.1.6",
  "buildId": "3c013248",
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
deepseek-r1-portable/
├── README.md
├── LICENSE
├── assets/screenshot.svg
├── docs/USAGE.md
├── data/module.json
└── pkg/runtime_3c01.py
```

---

## Keywords & Tags

`скачать deepseek r1 portable x64 на русском` · `fp8` · `download` · `deepseek r1 без телеметрии windows 11` · `deepseek r1 x64 instalador offline` · `descargar deepseek r1 portable windows 11` · `cuda` · `deepseek r1 x64` · `deepseek r1 windows` · `deepseek r1` · `deepseek r1 免安装 专业版 2026` · `deepseek r1 windows 10 11` · `portable` · `windows x64` · `deepseek r1 portable deutsch` · `deepseek r1 pobierz x64` · `deepseek r1 ポータブル版 ダウンロード x64` · `deepseek r1 portable windows 11 terbaru` · `deepseek r1 portable` · `deepseek` · `deepseek r1 windows 11 x64` · `deepseek r1 portable windows 11`
