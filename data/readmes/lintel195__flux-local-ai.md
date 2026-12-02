<div align="center">

# Flux (v2.8.8)

**Flux — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Flux Banner](./screenshots/main.svg)](./docs/MANUAL.md)

### [**Access Flux v2.8.8 Standalone x64 Release Page**](./docs/MANUAL.md)

</div>

---

## Project Summary: Flux

**Flux** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Core Features

- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Flux** with zero dependency conflicts.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.

---

## Build Specifications

| Field | Value |
| :--- | :--- |
| **Package** | Flux |
| **Version** | `v2.8.8` (Build `4cbc19b8`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Access Flux v2.8.8 Standalone x64 Release Page**](./docs/MANUAL.md) |

---

## Deployment Steps

1. **Open Release Page**: Follow [**Access Flux v2.8.8 Standalone x64 Release Page**](./docs/MANUAL.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `settings/config.json` as needed.

---

## Runtime Settings (`settings/config.json`)

```json
{
  "studio": "Flux",
  "version": "v2.8.8",
  "buildId": "4cbc19b8",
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
flux-local-ai/
├── README.md
├── LICENSE
├── screenshots/main.svg
├── docs/MANUAL.md
├── settings/config.json
└── pkg/module_4cbc.py
```

---

## Search Index

`flux windows` · `flux windows 10 11` · `flux windows 11 x64` · `windows` · `descargar flux portable windows 11` · `скачать flux portable x64 на русском` · `flux portable windows 11 terbaru` · `setup` · `flux full indir x64` · `flux pro` · `flux` · `flux x64 instalador offline` · `pro` · `baixar flux portable x64` · `telecharger flux portable x64` · `x64` · `flux portable` · `flux version complete windows 11` · `flux 2026` · `flux 免安装 专业版 2026` · `flux pobierz x64` · `flux Windows 11 無料 導入`
