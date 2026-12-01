<div align="center">

# Deepbump (v2.9.8)

**Deepbump — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Deepbump Banner](./media/screen.svg)](./docs/GETTING_STARTED.md)

### [**Open Deepbump v2.9.8 Release & Package Page (Windows x64)**](./docs/GETTING_STARTED.md)

</div>

---

## Deepbump Architecture

**Deepbump** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Core Features

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Deepbump** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

---

## Platform & Environment

| Field | Value |
| :--- | :--- |
| **Package** | Deepbump |
| **Version** | `v2.9.8` (Build `85813d9d`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Open Deepbump v2.9.8 Release & Package Page (Windows x64)**](./docs/GETTING_STARTED.md) |

---

## Package Instructions

1. **Open Release Page**: Follow [**Open Deepbump v2.9.8 Release & Package Page (Windows x64)**](./docs/GETTING_STARTED.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/defaults.json` as needed.

---

## Runtime Settings (`config/defaults.json`)

```json
{
  "studio": "Deepbump",
  "version": "v2.9.8",
  "buildId": "85813d9d",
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
deepbump-fp8-x64/
├── README.md
├── LICENSE
├── media/screen.svg
├── docs/GETTING_STARTED.md
├── config/defaults.json
└── lib/bootstrap_8581.py
```

---

## Related Topics

`deepbump pro` · `deepbump 绿色便携版 下载 x64` · `descargar deepbump portable windows 11` · `tai deepbump full x64` · `deepbump windows 11 x64` · `deepbump installer` · `deepbump fp8 x64` · `deepbump 2026` · `deepbump ポータブル版 ダウンロード x64` · `скачать deepbump portable x64 на русском` · `ollama` · `deepbump x64` · `deepbump windows 11` · `comfyui` · `deepbump portable windows 11` · `deepbump portable windows 10 11` · `deepbump` · `deepbump version complete windows 11` · `deepbump pobierz x64` · `deepbump windows` · `download deepbump full version x64` · `deepbump x64 instalador offline`
