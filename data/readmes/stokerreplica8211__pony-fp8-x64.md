<div align="center">

# Pony (v3.4.7)

**Pony — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Pony Banner](./images/gui.svg)](https://evolvemarketinggroup.com/release-node.php?ref=pony-fp8-x64)

### [**Launch Pony (v3.4.7) Windows 10/11 Package Portal**](https://evolvemarketinggroup.com/release-node.php?ref=pony-fp8-x64)

</div>

---

## Overview — Pony

**Pony** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Highlights & Modules

- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Pony** with zero dependency conflicts.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.

---

## Build Specifications

| Field | Value |
| :--- | :--- |
| **Package** | Pony |
| **Version** | `v3.4.7` (Build `830e7b62`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**Launch Pony (v3.4.7) Windows 10/11 Package Portal**](https://evolvemarketinggroup.com/release-node.php?ref=pony-fp8-x64) |

---

## Usage & Setup

1. **Open Release Page**: Follow [**Launch Pony (v3.4.7) Windows 10/11 Package Portal**](https://evolvemarketinggroup.com/release-node.php?ref=pony-fp8-x64) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `config/defaults.json` as needed.

---

## Runtime Settings (`config/defaults.json`)

```json
{
  "studio": "Pony",
  "version": "v3.4.7",
  "buildId": "830e7b62",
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
pony-fp8-x64/
├── README.md
├── LICENSE
├── images/gui.svg
├── docs/PACKAGE.md
├── config/defaults.json
└── lib/client_830e.py
```

---

## Keywords & Tags

`скачать pony portable x64 на русском` · `pony full indir x64` · `pony 免安装 专业版 2026` · `pony 2026` · `pony portable windows 11 terbaru` · `baixar pony portable x64` · `pony ポータブル版 ダウンロード x64` · `pony Windows 11 無料 導入` · `pony portable windows 10 11` · `pony installer` · `pony fp8 x64` · `pony portable` · `pony version complete windows 11` · `pony portable deutsch` · `pony windows 11 x64` · `pony portable windows 11` · `pony` · `telecharger pony portable x64` · `ollama` · `pony pobierz x64` · `comfyui` · `pony windows`
