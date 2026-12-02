<div align="center">

# DeepFaceLab (v3.8.5)

**DeepFaceLab — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![DeepFaceLab Banner](./static/app-view.svg)](./docs/GETTING_STARTED.md)

### [**Access DeepFaceLab v3.8.5 Standalone x64 Release Page**](./docs/GETTING_STARTED.md)

</div>

---

## Overview — DeepFaceLab

**DeepFaceLab** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Module Breakdown

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **DeepFaceLab** with zero dependency conflicts.

---

## Technical Summary

| Field | Value |
| :--- | :--- |
| **Package** | DeepFaceLab |
| **Version** | `v3.8.5` (Build `fe30d3e1`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Access DeepFaceLab v3.8.5 Standalone x64 Release Page**](./docs/GETTING_STARTED.md) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**Access DeepFaceLab v3.8.5 Standalone x64 Release Page**](./docs/GETTING_STARTED.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/app.json` as needed.

---

## Profile Schema (`config/app.json`)

```json
{
  "studio": "DeepFaceLab",
  "version": "v3.8.5",
  "buildId": "fe30d3e1",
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
deepfacelab-local-ai/
├── README.md
├── LICENSE
├── static/app-view.svg
├── docs/GETTING_STARTED.md
├── config/app.json
└── pkg/session_fe30.py
```

---

## Index Terms

`deepfacelab без телеметрии windows 11` · `free` · `pro` · `deepfacelab windows 11 x64` · `deepfacelab ポータブル版 ダウンロード x64` · `portable` · `deepfacelab 2026` · `deepfacelab x64` · `deepfacelab setup` · `deepfacelab full indir x64` · `download` · `deepfacelab` · `скачать deepfacelab portable x64 на русском` · `windows` · `deepfacelab 免安装 专业版 2026` · `deepfacelab pro` · `deepfacelab 绿色便携版 下载 x64` · `deepfacelab local ai` · `x64` · `telecharger deepfacelab portable x64` · `download deepfacelab full version x64` · `deepfacelab free`
