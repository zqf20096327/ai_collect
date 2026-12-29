# zLLM

<p align="center">
  <img alt="zLLM" src="docs/assets/zllm-banner.svg" width="100%" />
</p>

<div align="center">

**Fast local AI in C & CUDA — run 7B models on a 6 GB laptop GPU**

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![CI](https://github.com/MuhammadSadiyev/zllm/actions/workflows/ci.yml/badge.svg)](https://github.com/MuhammadSadiyev/zllm/actions/workflows/ci.yml)
[![Release](https://img.shields.io/github/v/release/MuhammadSadiyev/zllm?color=brightgreen)](https://github.com/MuhammadSadiyev/zllm/releases/latest)

[Quick start](#quick-start) / [Models](#models) / [Benchmarks](docs/BENCHMARKS.md)

</div>

## Quick start

Zero Python, zero PyTorch, no `nvcc` / CUDA Toolkit build needed *(Linux / Windows x86_64 CPU + NVIDIA GPU; `--gpu` loads the NVIDIA driver + `libnvrtc` at runtime, and `--draft` / chunk-8 prefill require Ampere `sm_80+`)*. Just compile one C file and run:

```bash
git clone https://github.com/MuhammadSadiyev/zllm.git && cd zllm
make build   # Windows: gcc -O3 -march=native -fopenmp csrc/zllm_runtime.c -o build/zllm-run.exe -lm

# Download Qwen2.5-7B (3.6 GB, fits in 6 GB VRAM)
curl -L -o qwen2.5-7b.zllm https://huggingface.co/xabarquti/Qwen2.5-7B-Instruct-zLLM/resolve/main/qwen2.5-7b-h128-gptq-bp3.zllm

# Chat on GPU (51 tok/s on RTX 4050) or CPU (omit --gpu)
./build/zllm-run qwen2.5-7b.zllm --gpu -i
```

Want up to **102 tok/s** on 7B with zero quality loss? Add the 0.5B draft model (`296 MB`):

```bash
curl -L -o qwen2.5-0.5b.zllm https://huggingface.co/xabarquti/Qwen2.5-0.5B-Instruct-zLLM/resolve/main/qwen2.5-0.5b-h128-gptq-bp3.zllm
./build/zllm-run qwen2.5-7b.zllm --gpu --draft qwen2.5-0.5b.zllm --chat --prompt "Explain what a CPU cache is."
```

## Models

Measured on a single laptop (**Intel i5-13420H** + **RTX 4050 6 GB**). See [`docs/BENCHMARKS.md`](docs/BENCHMARKS.md) for full `llama.cpp` (`Q3_K_M` / `Q4_K_M`) tables, PPL, and methodology.

| Model | Size | RTX 4050 GPU | GPU + 0.5B Draft | i5 CPU | Download |
| :--- | ---: | ---: | ---: | ---: | :--- |
| **Qwen2.5-0.5B** *(Draft)* | 296 MB | - | *(Draft)* | - | [Hugging Face](https://huggingface.co/xabarquti/Qwen2.5-0.5B-Instruct-zLLM) |
| **Qwen2.5-1.5B** | 775 MB | 190 tok/s | 131 – 207 tok/s | 51 tok/s | [Hugging Face](https://huggingface.co/xabarquti/Qwen2.5-1.5B-Instruct-zLLM) |
| **Qwen2.5-3B** | 1.4 GB | 106 tok/s | 99 – 140 tok/s | 25 tok/s | [Hugging Face](https://huggingface.co/xabarquti/Qwen2.5-3B-Instruct-zLLM) |
| **Qwen2.5-7B** | 3.6 GB | 51 tok/s | 65 – 102 tok/s | 15 tok/s | [Hugging Face](https://huggingface.co/xabarquti/Qwen2.5-7B-Instruct-zLLM) |

> *Draft speed varies by prompt acceptance rate (`EXACT=True`, lossless). vs `llama.cpp` `Q3_K_M`: `+7.7%` to `+15.8%` faster on GPU, `+32%` on 7B CPU (`7B ΔPPL = +0.74` vs BF16).*

## SSD Document Memory (15×–21× faster RAG)

*(Optional Python wrapper for PDF indexing & OpenAI server; the standalone C binary also supports SSD KV-cache via `--save-kv` / `--load-kv`.)*

Save a document's memory onto your SSD once and ask unlimited questions without re-reading it:

```bash
pip install -e ".[rag]"
zllm index ./docs --out ./idx                                  # Index .txt / .md / .pdf once
zllm ask ./idx "Where is Project Aegis-0000 headquartered?"    # Answer in ~0.27s
zllm serve ./idx --port 8000                                   # OpenAI API server
```

<p align="center">
  <img src="docs/assets/zllm_benchmark_race.gif" alt="zLLM (0.27s) vs llama.cpp (5.03s)" width="88%" />
  <br />
  <i>1x real-time document QA on a laptop CPU: <b>zLLM (0.27s)</b> vs llama.cpp re-prefill (5.03s)</i>
</p>

## Scope & Limitations

- `zllm` is an open-source systems research & inference primitives lab.
- `zllm-run` currently targets the `Qwen2.5` family (`0.5B`–`7B`, `.zllm` format) on x86_64 CPU (`AVX2` / `AVX-512`) and NVIDIA GPUs (`sm_70+` decode, `sm_80+` Tensor Core chunk-8 prefill & `--draft`; no Apple Silicon Metal / AMD backend).
- `--gpu` uses greedy (`argmax`) decoding and requires `libnvrtc` (`nvrtc64_120_0.dll` / `libnvrtc.so.12`, bundled with PyTorch CUDA or `pip install nvidia-cuda-nvrtc-cu12`, override via `ZLLM_NVRTC_PATH`).
- `lm_head` uses two-stage Plane-0 screening (`98.0%` Top-1 agree, `D_KL = 0.0436` vs exact BF16).
- SSD Document Memory (`zllm index` / `zllm ask` / `zllm serve`) is a Python prototype (`KVC2` INT4+sinks codec on PyTorch; `zstd`-packed `--slot-save-path` wrapper on `llama-server`); native C `KVR2` `--save-kv`/`--load-kv` runs on CPU mode.

## Docs

- [Benchmarks & `llama.cpp` comparison](docs/BENCHMARKS.md)
- [Architecture & `.zllm` format](docs/ARCHITECTURE.md)
- [Contributing & hardware benchmarks](CONTRIBUTING.md)

Apache License 2.0 ([LICENSE](LICENSE))
