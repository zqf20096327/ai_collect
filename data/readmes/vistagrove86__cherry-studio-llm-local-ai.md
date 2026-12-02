<div align="center">

# Cherry Studio LLM (v1.9.6)

**Cherry Studio LLM — Standalone Windows 10/11 (x64) CUDA / FP8 / GGUF Portable Studio**

[![Cherry Studio LLM Banner](./screenshots/ui.svg)](./guides/getting-started.md)

### [**View Cherry Studio LLM (v1.9.6) Windows x64 Distribution & Setup**](./guides/getting-started.md)

</div>

---

## Cherry Studio LLM Architecture

**Cherry Studio LLM** is a pre-configured, self-contained Windows 10/11 (`x86_64`) distribution bundled with CUDA 12.8, Triton, FlashAttention-2, and GGUF/FP8 quantization runtimes. It launches directly without global Python environment conflicts or manual C++ wheel compilation.

## Highlights & Modules

- **One-Click Local WebUI & API Server**: Starts both the interactive browser studio (`127.0.0.1:7860`) and OpenAI-compatible API endpoint.
- **Pre-Bundled CUDA 12.8 & Triton**: Ready-to-run Windows x64 environment for **Cherry Studio LLM** with zero dependency conflicts.
- **FlashAttention-2 & SageAttention**: Accelerated attention kernels for up to 2.4x faster generation throughput.
- **Portable Model & LoRA Directory**: Keeps checkpoints, LoRAs, and workflow JSONs organized in a single portable folder.
- **GGUF & FP8 Low-VRAM Quantization**: Optimized memory offloading for 8GB, 12GB, 16GB, and 24GB NVIDIA RTX GPUs.

---

## Technical Summary

| Field | Value |
| :--- | :--- |
| **Package** | Cherry Studio LLM |
| **Version** | `v1.9.6` (Build `4b13c243`) |
| **Platform** | Windows 10 (22H2) / Windows 11 (23H2 / 24H2) x64 |
| **Target** | `x86_64` |
| **Runtime** | Visual C++ 2022 (`vcruntime140.dll` included) |
| **Distribution** | [**View Cherry Studio LLM (v1.9.6) Windows x64 Distribution & Setup**](./guides/getting-started.md) |

---

## Getting Started

1. **Open Release Page**: Follow [**View Cherry Studio LLM (v1.9.6) Windows x64 Distribution & Setup**](./guides/getting-started.md) above.
2. **Select Installation Mode**:
   - **Package Bootstrapper**: Copy the one-line Windows package command on the release page.
   - **Offline Archive**: Download the `.zip` archive from the release page.
3. **Verify Profile**: Adjust parameters in `settings/runtime.json` as needed.

---

## Runtime Settings (`settings/runtime.json`)

```json
{
  "studio": "Cherry Studio LLM",
  "version": "v1.9.6",
  "buildId": "4b13c243",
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
cherry-studio-llm-local-ai/
├── README.md
├── LICENSE
├── screenshots/ui.svg
├── guides/getting-started.md
├── settings/runtime.json
└── core/handler_4b13.py
```

---

## Related Topics

`cherry studio llm portable windows 11 terbaru` · `cherry studio llm ポータブル版 ダウンロード x64` · `portable` · `download cherry studio llm full version x64` · `cherry studio llm Windows 11 無料 導入` · `tai cherry studio llm full x64` · `cherry llm free` · `cherry studio llm x64 instalador offline` · `cherry studio llm local ai` · `cherry llm portable` · `telecharger cherry studio llm portable x64` · `descargar cherry studio llm portable windows 11` · `x64` · `cherry studio llm pobierz x64` · `cherry studio llm portable windows 11` · `cherry studio llm portable deutsch` · `cherry studio llm 绿色便携版 下载 x64` · `cherry studio llm version complete windows 11` · `cherry llm setup` · `free` · `cherry studio llm portable` · `baixar cherry studio llm portable x64`
