# triton-l4-benchmarks

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![CUDA](https://img.shields.io/badge/Target-NVIDIA%20L4%20%7C%20T4%20%7C%20A100-76b900.svg)](https://www.nvidia.com/)
[![PyTorch](https://img.shields.io/badge/PyTorch-2.14.1%2Bcu130-ee4c2c.svg)](https://pytorch.org/)
[![Triton](https://img.shields.io/badge/Triton-3.8.0-58a6ff.svg)](https://github.com/triton-lang/triton)

Production-style fused **OpenAI Triton** kernels for modern LLM workloads (Llama-3-8B, Qwen-2.5-7B, Mistral), benchmarked against **Eager PyTorch** and **`torch.compile`** with automated numerical parity gates, **cold-L2 Roofline GB/s** measurements, a **CUDA-Graph L2-cache cliff sweep**, **chunked Linear + Cross-Entropy** VRAM profiling, and an **end-to-end Llama-3-8B decoder layer** benchmark.

![Triton Fused LLM Kernels v2 — NVIDIA L4 Benchmark Results](assets/benchmark_l4.jpg)

---

## Highlights (`NVIDIA L4`, 58 SMs, 22.0 GB VRAM, 48 MB L2, `FP16`)

- **`20 / 20` numerical parity & backward gradchecks PASSED** — `Linear+CE` loss `9.537e-07`, `dH`/`dW` `3.815e-06`, bit-exact `0.000e+00` max error on 2D-tiled GQA RoPE (`Q` & `K`), `Add+RMSNorm` residual (both modes), and `Cross-Entropy` forward, plus End-to-End Llama-3-8B block parity.
- **Up to `11.44×` speedup vs Eager PyTorch** — **RMSNorm Fwd** hits **`273.0 GB/s` (`91.0%` DRAM roofline)**, **Row Softmax** hits **`276.1 GB/s` (`92.0%` DRAM roofline, `1.17×` vs `torch.compile`)**, and **2D Token-Tiled GQA RoPE** hits **`10.67×`** vs Eager (`1.04×` vs `torch.compile`).
- **`2,311.7 GB/s` (`2.31 TB/s`) peak L2-cache bandwidth** on CUDA-Graph SwiGLU — **`3.02×`** at `12 MB`, **`5.47×`** at `15.73 MB` right at the **48 MB L2-cache cliff**, beating Eager across every single size from `2 MB` to `36 MB`.
- **Flat `O(1)` Extra VRAM on Chunked Linear + Cross-Entropy (`D=4096, V=128,256`)** — **`1.12 GB → 1.13 GB → 1.15 GB`** across `M=1024..4096` vs Eager exploding `1.47 GB → 5.87 GB` (**`80.5%` VRAM saved, `4.72 GB` freed** AND **`1.02×` faster** at `M=4096`). Standalone 128K-vocab CE saves **`83.3%`** (`5.87 GB → 0.98 GB`).
- **End-to-End Llama-3-8B Decoder Layer (`B=2, S=1024`)** — **`1.14×` full-layer speedup** (`20.696 ms → 18.157 ms`), slashing non-GEMM memory-bound overhead by **`6.87×`** (`2.972 ms → 0.433 ms`, landing within **`2.4%`** of the `17.724 ms` GEMM+SDPA floor).

---

## Included Fused Kernels

| Kernel | File | Description | Passes |
| :--- | :--- | :--- | :--- |
| **Fused SwiGLU** | [`kernels/fused_swiglu.py`](kernels/fused_swiglu.py) | Autotuned `silu(a) * b` with FP32 accumulation and zero-autograd inference fast path | Fwd + Bwd |
| **Fused RMSNorm** | [`kernels/fused_rmsnorm.py`](kernels/fused_rmsnorm.py) | Single-pass RMSNorm with deterministic atomic-free `dw` reduction and inference-only kernel | Fwd + Bwd |
| **Fused Add + RMSNorm** | [`kernels/fused_rmsnorm.py`](kernels/fused_rmsnorm.py) | Fuses `residual + x` and `RMSNorm` into one SRAM pass (optional `inplace_residual=True`) | Fwd |
| **Fused Row Softmax** | [`kernels/fused_softmax.py`](kernels/fused_softmax.py) | Single-pass SRAM kernel (`N <= 8192`) + Milakov-Gimelshein online tiled kernel (`N > 8192`) | Fwd |
| **Fused RoPE Q+K (GQA)** | [`kernels/fused_rope.py`](kernels/fused_rope.py) | 2D token-tiled NeoX half-rotation RoPE reusing `cos`/`sin` in registers across Q and K heads | Fwd (optional `inplace`) |
| **Fused Cross-Entropy** | [`kernels/fused_cross_entropy.py`](kernels/fused_cross_entropy.py) | Liger-style chunked online-LSE Cross-Entropy avoiding `(M, V)` FP32 softmax allocation | Fwd + Bwd (optional `inplace`) |
| **Fused Linear + CE** | [`kernels/fused_linear_cross_entropy.py`](kernels/fused_linear_cross_entropy.py) | Chunked `H @ W.T + CrossEntropy` fwd+bwd with `_GRAD_SCALE = 32.0` FP16 stability and in-place `dW.mul_` | Fwd + Bwd |

---

## Verified `v2` Benchmark Results (`NVIDIA L4`)

**Environment:** `NVIDIA L4` (`58 SMs`, `22.0 GB VRAM`, `48 MB L2 cache`, `300 GB/s` DRAM roofline) · `PyTorch 2.14.1+cu130` · `Triton 3.8.0` · `FP16`.

### 1. Roofline Benchmark — `NVIDIA L4` (FP16, L2=48 MB, DRAM=300 GB/s)

| Kernel | Shape | Eager (ms) | `torch.compile` (ms) | Fused Triton (ms) | Speedup vs Eager | Speedup vs compile | Eff. GB/s (Triton) | % DRAM Roofline |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| SwiGLU Fwd | `(4096, 14336)` | 2.5567 | 1.5313 | **1.5258** | **1.68×** | 1.00× | 230.9 | 77.0% |
| SwiGLU Fwd+Bwd | `(2048, 14336)` | 3.5511 | — | **2.0473** | **1.73×** | — | 229.5 | 76.5% |
| RMSNorm Fwd | `(4096, 4096)` | 2.8136 | 0.2864 | **0.2459** | **11.44×** | 1.16× | 273.0 | 91.0% |
| Add + RMSNorm | `(4096, 4096)` | 3.1977 | 0.5841 | **0.5984** | **5.34×** | 0.98× | 224.3 | 74.8% |
| Add+RMS (inplace) | `(4096, 4096)` | 3.2335 | — | **0.5885** | **5.49×** | — | 228.1 | 76.0% |
| Row Softmax | `(4096, 4096)` | 0.3025 | 0.2851 | **0.2430** | **1.24×** | 1.17× | 276.1 | 92.0% |
| RoPE Q+K (GQA) | `(4,1024,32/8,128)` | 3.7240 | 0.3646 | **0.3489** | **10.67×** | 1.04× | 241.2 | 80.4% |
| Cross-Entropy Fwd | `(2048, 128256)` | 19.6460 | — | **2.1775** | **9.02×** | — | 241.3 | 80.4% |

### 2. L2-Cache Working-Set Cliff (SwiGLU, CUDA Graph, `NVIDIA L4`)

| Per-Tensor (MB) | Eager 4× Set (MB) | Triton 3× Set (MB) | Eager (ms) | Triton (ms) | Speedup | Triton Eff. GB/s |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 2.00 | 8.0 | 6.0 | 0.0074 | **0.0038** | **1.95×** | 1651.6 |
| 4.00 | 16.0 | 12.0 | 0.0118 | **0.0071** | **1.67×** | 1780.4 |
| 8.00 | 32.0 | 24.0 | 0.0222 | **0.0112** | **1.97×** | 2240.0 |
| 12.00 | 48.0 | 36.0 | 0.0494 | **0.0163** | **3.02×** | 2311.7 |
| 15.73 | 62.9 | 47.2 | 0.2158 | **0.0394** | **5.47×** | 1254.2 |
| 20.00 | 80.0 | 60.0 | 0.3400 | **0.2464** | **1.38×** | 255.4 |
| 28.00 | 112.0 | 84.0 | 0.5705 | **0.3550** | **1.61×** | 248.1 |
| 36.00 | 144.0 | 108.0 | 0.7968 | **0.4615** | **1.73×** | 245.4 |

> **Engineering Note (L2-Cache Physics):** Capturing SwiGLU inside **CUDA Graphs** eliminates Python dispatch overhead and exposes raw L4 memory hierarchy performance: **Fused Triton** peaks at **`2,311.7 GB/s` (`2.31 TB/s`)** inside L2 (`3.02×` faster than Eager at `12 MB/tensor`) and delivers a **`5.47×` cliff speedup** at `15.73 MB/tensor`, where Eager's `4×` working set (`62.9 MB`) spills to `300 GB/s` DRAM while Triton's `3×` set (`47.2 MB`) remains resident in the `48 MB` L2 cache.

### 3. Standalone 128K-Vocab Cross-Entropy Peak Extra VRAM (`V = 128,256`, `FP16`)

| Tokens (M) | Eager FP32 Softmax (GB) | Triton (GB) | Triton `inplace=True` (GB) | VRAM Saved (inplace) |
| :---: | :---: | :---: | :---: | :---: |
| 1024 | 1.47 | 0.24 | **0.24** | **83.4%** |
| 2048 | 2.94 | 0.49 | **0.49** | **83.3%** |
| 4096 | 5.87 | 0.98 | **0.98** | **83.3%** |

### 4. Fused Chunked Linear + Cross-Entropy (`H @ W.T + CE`, Fwd+Bwd, `D=4096, V=128,256`)

| Tokens (M) | Eager VRAM (GB) | Triton VRAM (GB) | VRAM Saved | Eager (ms) | Triton (ms) | Speedup |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1024 | 1.47 | **1.12** | **23.6%** | 69.9 | **72.1** | **0.97×** |
| 2048 | 2.94 | **1.13** | **61.4%** | 138.9 | **138.0** | **1.01×** |
| 4096 | 5.87 | **1.15** | **80.5%** | 275.1 | **268.9** | **1.02×** |

> **Engineering Note (`O(1)` Memory Scaling):** Because `fused_linear_cross_entropy` projects and differentiates `512` tokens at a time and scales gradients in place (`ctx.dW.mul_`), extra VRAM stays nearly constant (`~0.98 GiB` for `W.grad` + `~0.125 GiB` chunk logits = **`1.12–1.15 GB`**) regardless of batch size — saving **`4.72 GB` (`80.5%`)** at `M=4096` while also running **`1.02×` faster** than Eager.

### 5. End-to-End Llama-3-8B Decoder Layer (`B=2, S=1024`, `FP16`)

| Configuration | Latency (ms) | Speedup vs Eager | Non-GEMM Overhead (ms) |
| :--- | :---: | :---: | :---: |
| Eager PyTorch Layer | 20.696 | 1.00× | 2.972 |
| **Fused Triton Layer** | **18.157** | **1.14×** | **0.433 (6.87× lower)** |
| **Fused Triton + CUDA Graph** | **19.707** | **1.05×** | — |
| *GEMM + SDPA Floor Only* | *17.724* | — | *0.000* |

> **Engineering Note (Prefill vs Decode CUDA Graphs):** On a `~18 ms` Tensor-Core-bound prefill block (`B=2, S=1024`), Python launch overhead is tiny (`<0.3%`), and sustained back-to-back CUDA-Graph replays hit the L4's `72W` TDP power/clock cap (`19.707 ms` vs `18.157 ms`). CUDA Graphs provide their largest wins on microsecond-scale individual kernels (see Table 2: **`2.31 TB/s`**, **`5.47×`** cliff) and small-batch autoregressive token decode.

<details>
<summary><b>Numerical Parity & Backward Gradcheck Suite (20 / 20 PASS)</b></summary>

| Kernel Check | Max \|Err\| | Mean \|Err\| | Tol | Status |
| :--- | :---: | :---: | :---: | :---: |
| SwiGLU Fwd | `7.812e-03` | `5.598e-05` | `1.5e-02` | PASS |
| SwiGLU Bwd (da) | `7.812e-03` | `5.713e-05` | `1.5e-02` | PASS |
| SwiGLU Bwd (db) | `7.812e-03` | `5.608e-05` | `1.5e-02` | PASS |
| RMSNorm Fwd | `1.953e-03` | `1.366e-08` | `1.5e-02` | PASS |
| RMSNorm Bwd (dx) | `3.906e-03` | `3.143e-08` | `1.5e-02` | PASS |
| RMSNorm Bwd (dw) | `2.441e-04` | `8.941e-08` | `1.0e-01` | PASS |
| Add+RMSNorm (y) | `3.906e-03` | `1.189e-08` | `1.5e-02` | PASS |
| Add+RMSNorm (residual) | `0.000e+00` | `0.000e+00` | `1.5e-02` | PASS |
| Add+RMSNorm (inplace y) | `3.906e-03` | `1.189e-08` | `1.5e-02` | PASS |
| Add+RMSNorm (inplace res) | `0.000e+00` | `0.000e+00` | `1.5e-02` | PASS |
| Softmax SRAM (N=4096) | `3.815e-06` | `2.007e-11` | `5.0e-03` | PASS |
| Softmax Online (N=16384) | `4.768e-07` | `5.969e-12` | `5.0e-03` | PASS |
| RoPE Q (2D-Tiled GQA) | `0.000e+00` | `0.000e+00` | `1.0e-02` | PASS |
| RoPE K (2D-Tiled GQA) | `0.000e+00` | `0.000e+00` | `1.0e-02` | PASS |
| Cross-Entropy Fwd | `0.000e+00` | `0.000e+00` | `1.0e-02` | PASS |
| Cross-Entropy Bwd | `5.960e-08` | `5.275e-14` | `5.0e-03` | PASS |
| Linear+CE Fwd (loss) | `9.537e-07` | `9.537e-07` | `1.5e-02` | PASS |
| Linear+CE Bwd (dH) | `3.815e-06` | `4.601e-07` | `1.0e-02` | PASS |
| Linear+CE Bwd (dW) | `3.815e-06` | `6.136e-08` | `1.0e-02` | PASS |
| Llama-3-8B Block E2E | `1.562e-02` | `1.683e-03` | `2.0e-02` | PASS |

</details>

---

## Quickstart

### Option 1: 1-Click Google Colab (Recommended)
1. Upload [`triton_l4_benchmarks.ipynb`](triton_l4_benchmarks.ipynb) to [Google Colab](https://colab.research.google.com/).
2. Go to **Runtime → Change runtime type → L4 GPU** (also works on T4 / A100).
3. Click **Runtime → Run all** (~90–120 seconds). The notebook writes all 7 kernels, runs the full `20/20` parity suite, executes every benchmark, displays the 2×3 chart, and prints ready-to-paste Markdown tables.

### Option 2: CLI (Linux / CUDA)
```bash
git clone https://github.com/<coder12345>/triton-l4-benchmarks.git
cd triton-l4-benchmarks
pip install -r requirements.txt
python bench_all.py --dtype fp16 --save-plot assets/benchmark_l4.png
```

---

## Repository Layout

```text
triton-l4-benchmarks/
├── assets/
│   └── benchmark_l4.jpg
├── kernels/
│   ├── __init__.py
│   ├── fused_swiglu.py
│   ├── fused_rmsnorm.py
│   ├── fused_softmax.py
│   ├── fused_rope.py
│   ├── fused_cross_entropy.py
│   └── fused_linear_cross_entropy.py
├── bench_all.py
├── triton_l4_benchmarks.ipynb
├── requirements.txt
├── LICENSE
└── README.md
```

---

## Acknowledgments

Inspired by open technical discussions around L2-cache residency, roofline-aware kernel fusion, and hardware-first GPU profiling from `@cirnosad` (`evaccorp/MarsMV4`), as well as the chunked cross-entropy memory-reduction pattern popularized by Liger-Kernel and Apple Cut Cross-Entropy. All Triton kernels and benchmarks in this repository are an independent implementation targeting general-purpose LLM workloads.

## License

Released under the [MIT License](LICENSE).
