<picture>
  <source media="(max-width: 640px)" srcset="./docs/assets/zeller-social.png">
  <img src="./docs/assets/zeller-banner.png" width="100%" alt="Zeller — Native training engine in Zig">
</picture>

# Zeller

[![Zig build](https://img.shields.io/badge/Zig-201C21?style=flat-square&logo=zig&logoColor=FFAF28)](./build.zig)
[![CUDA kernels](https://img.shields.io/badge/CUDA-201C21?style=flat-square&logo=nvidia&logoColor=76B900)](./kernels/cuda/)
[![Apache 2.0 license](https://img.shields.io/badge/Apache_2.0-201C21?style=flat-square&logo=apache&logoColor=FFFFFF)](./LICENSE)
[![OSAI Labs on Hugging Face](https://img.shields.io/badge/OSAI_Labs-201C21?style=flat-square&logo=huggingface&logoColor=FFCD44)](https://huggingface.co/OSAILABS)

Zeller is a transformer training & inference engine written in Zig by [OSAI Labs](https://huggingface.co/OSAILABS). It plans GPU memory before the first step and runs native CUDA/PTX and Tenstorrent TT-Metalium kernels with **zero Python** in the training, tokenization, inference, or OpenAI HTTP serving loops.

The CUDA backend targets NVIDIA Hopper (`sm_90a`, H200/H100) and Blackwell (`sm_100a`/`sm_120a`, B200/RTX 50-series) across BF16, FP8 E4M3, and FP4 (`BlockFP4`, `MXFP4`, `NVFP4`), with native zero-Python `Inkling-2-3.76B-Grafted` (`OSAI-Kernel-1`) 48-effective-layer training & CUDA-Graphed inference, FP8 E4M3FN KV-cache FlashDecoding (`2.56×` long-context decode, `-48.4%` KV VRAM), W8A16 FP8 decode GEMV, zero-scratch GPU speculative verification, pure-Zig 200K-vocab HuggingFace `tokenizer.json` BPE (`4.93×` faster load than HF `tokenizers`, 100% bit-for-bit token parity), a native pure-Zig HTTP/1.1 OpenAI-compatible server (`--serve`), dynamic `dlopen` NCCL 2.x multi-GPU collectives + live NVML telemetry, declarative JSON Architecture DSL + zero-GPU roofline planner, Aligned CCE, Hopper WGMMA (`HGMMA`/`QGMMA`) 3-GEMM FP8 & Blackwell `OMMA.SF.16864` FP4 Grouped Sparse Top-K MoE, Hopper WGMMA Flash-RPB-Sink Attention, and 2D-tiled PolarExpress NorMuon. An optional [Rust loader](./loaders/rust/) prefetches deterministic multi-rank sharded & fast-forward resumable token batches. Native zero-Python Zig + C++20 [TT-Metalium](./kernels/tt/) Looped Transformer training, bare-metal custom Tensix kernels, and DRAM-sharded `BF16`/`BFP8`/`BFP4` Metal-Trace KV-cache inference on Tenstorrent Blackhole (`p150a`) are live and verified on hardware.

[Quick start](#quick-start) · [Architecture](./docs/architecture.md) · [Benchmarks](./bench/parity_and_bench.py) · [ReiShI](https://github.com/osailabs/ReiShI) · [Brand assets](./docs/assets/)

## Why Bypass ML Frameworks?

Standard ML frameworks bake in silent structural assumptions that bottleneck frontier architecture & compute-multiplier research:

1. **Zero-Allocation Static Single-Slab HBM Planner (`src/core/arena.zig`):**
   - Replaces dynamic `CUDACachingAllocator` + autograd `TensorImpl` heap churn with ONE contiguous `256-byte` Hopper/TMA-aligned `cudaMalloc` slab computed deterministically before Step 0.
   - **Liveness-Interval Scratchpad Aliasing (`ScratchPlanner`):** Forward, backward, 3-GEMM FP8/FP4 quantization, NorMuon Newton-Schulz, and LM-head logit temporaries alias onto the exact same physical HBM bytes (zero runtime `cudaMalloc`/`cudaFree`, `20%–44%` scratch savings, `20%–30%` lower total VRAM than `torch.compile`).
2. **In-Place Layer-Wise Backward + Immediate Optimizer Update (`--fused-bwd-opt 1`):**
   - Breaks PyTorch's *"materialize all `L` layer gradients in HBM, then run a separate optimizer pass"* assumption.
   - Uses a **single shared 1-layer `dW` scratchpad** (`L×` smaller gradient HBM!) and applies `Stochastic-BF16 Cautious AdamW` or `PolarExpress NorMuon` immediately while `W` and `dW` are hot in L2 cache.
3. **Whole-Step CUDA Graph Capture (`--cuda-graph 1`, Zero Host Sync):**
   - Captures Forward + Online-Softmax Cross-Entropy + Full Backward + On-Device Step Counter + On-Device Grad-Norm Clipping + Optimizer into ONE static CUDA Graph (`~2 µs` total CPU overhead per step, zero steady-state FP8 bootstrap launches).
4. **Native PTX / Hopper WGMMA + `cuBLASLt` Hopper/Blackwell Kernels (`kernels/cuda/`):**
   - Native Hopper `sm_90a` Warp-Group `HGMMA`/`QGMMA` kernels (`osai_rpb_attn.cu` Flash-RPB-Sink + 64-partition `d_rel_proj` + `REDG.E.ADD.F32x2`; `osai_moe.cu` 3-GEMM FP8 Grouped MoE + fused gather-quant), inline PTX `mma.sync.aligned.m16n8k16` FlashAttention-2 (`osai_wmma_attn.cu`), 128-bit `uint4` 1-pass `rstd=NULL` RMSNorm / `HAS_WEIGHTS` `BlockAttnRes` / `MessageGate` / `SITU` / Aligned Strided CCE (`osai_fast_ops.cu`, `osai_inkling_ops.cu`, `osai_cce.cu`, `osai_arch.cu`), 3-GEMM delayed-scaling FP8 E4M3 (`osai_fp8_fast.cu`), native Blackwell/Hopper FP4 (`osai_fp4.cu`), and 2D-tiled PolarExpress NorMuon (`osai_normuon.cu`).
5. **Native Tenstorrent Blackhole (`p150a`) Zero-Python Zig Trainer, Inference Engine & C++20 `tt-metalium` HAL (`kernels/tt/`, `src/hal/tt*.zig`, `src/model/tt_*.zig`):**
   - Zero-Python `libosai_tt.so` + `build/zeller_tt_train` (`ldd` verified zero `libpython`) running end-to-end Looped & Standard GQA + RMSNorm + SoftSwiGLU Transformer training directly from pure Zig on all 110 Tensix cores (streaming raw `.bin` shards with cosine warmup/decay & on-device L2 grad-clipping), plus Metal Trace replay (`0.049 µs/op`) and 4 bare-metal custom RISC-V + SFPU/FPU Tensix kernels (`add_bf16` `454.2 GB/s`, `softcap_bf16` `427.4 GB/s`, `silu_mul_bf16` `376.0 GB/s` / `1.40×` vs `ttnn`, `rmsnorm_bf16` `314.7 GB/s` / `1.12×` vs `ttnn` with `16×` less weight DRAM traffic).
   - Zero-Python `libosai_tt_infer.so` + `build/zeller_tt_infer` (v0.8, `ZERO_LIBPYTHON_CONFIRMED`): DRAM `WIDTH_SHARDED` across all 8 GDDR6 banks in `BF16`/`BFP8_B`/`BFP4_B`, `paged_fused_update_cache` + `scaled_dot_product_attention_decode` + Metal Trace capture (`459.1 tok/s` `202M BFP4`, `238.6 tok/s` `338M BFP4`, `227.6 tok/s` `856M BFP4` / `229.2 GB/s` GDDR6 in BF16, `0.999998` real checkpoint parity).
6. **Zero-Python Frontier Inference, Pure-Zig BPE Tokenizer, OpenAI HTTP Server, Architecture DSL & Multi-GPU NCCL:**
   - **Native Zero-Python `Inkling-2-3.76B-Grafted` (`OSAI-Kernel-1`) Inference (`osai_inkling_infer.cu`, `src/model/inkling2_infer.zig`):** Exact 48-effective-layer prefill + CUDA-Graphed single-token decode (`cos = 0.99998515` BF16 / `0.99974739` W8A16 FP8 vs full prefill across all 200,058 logits), stateful 48×4 3-token static/dynamic `ShortConv`, `L2Clip + tau(pos)`, zero-HBM Split-K Fused-RPB + Attention-Sink FlashDecoding (`589.6 GB/s` / 87.7% peak on RTX 5070), stateful 5-slot `MultiScaleEngramBank`, and `2,258.9 tok/s` at `B=32` (`50.5k tok/s` prefill) on H200.
   - **FP8 KV-Cache FlashDecoding, W8A16 FP8 GEMV & GPU Speculative Verification (`osai_infer_fast.cu`, `src/model/infer.zig`):** Split-K GQA FlashDecoding with dynamic FP8 E4M3FN KV-cache (`9,695.5 tok/s` = **`2.56×` faster** long-context `B=32, P=2048` decode on H200 with `-48.4%` KV VRAM; `551.7 GB/s` / `2.18×` on RTX 5070), bandwidth-saturating W8A16 FP8 decode GEMV (`863.7 tok/s` = **`1.35×`** `B=1` on H200 `frontier1b`; `598.1 GB/s` / `89.0%` peak / `2.06×` on RTX 5070), and zero-scratchpad GPU exact greedy + stochastic Philox speculative verification (`osai_spec_verify_reject`).
   - **Pure-Zig HuggingFace `tokenizer.json` BPE & Native HTTP/1.1 OpenAI Server (`src/core/tokenizer.zig`, `src/serve/openai_http.zig`):** Zero-dependency streaming JSON BPE (`o200k_base`/`cl100k_base`/`gpt2`, v0.20+ array-pair merges) with **100% bit-for-bit parity** against HuggingFace `tokenizers` on the real 200,058-vocab `Inkling-2` tokenizer (`25,618/25,618` tokens across `osai_kernels.cu`, **`123.5 ms` load vs `609.3 ms` HF = `4.93×` faster**), paired with a native pure-Zig OpenAI HTTP/1.1 server (`GET /health`, `GET /v1/models`, `POST /v1/completions`, `POST /v1/chat/completions` with logprobs and dynamic CUDA-Graphed sampling).
   - **Declarative Architecture DSL, Multi-GPU NCCL & Resumable Checkpointing:** JSON Architecture DSL + zero-GPU static TMA-256B roofline dry-run (`src/core/arch_spec.zig`), dynamic `dlopen` NCCL 2.x collectives + `580.7 GB/s` scaling + live NVML (`osai_dist.cu`, `scripts/zeller_run.sh`), atomic `.safetensors` + optimizer resume (`0.0000` BPB delta on 3.76B `Inkling-2`), and deterministic multi-rank sharded Rust shard prefetcher (`loaders/rust/`).

## Verified Benchmarks & Parity (v0.8)

### Native Zero-Python `Inkling-2-3.76B-Grafted` on NVIDIA H200 NVL (`sm_90a`, 141 GB HBM3e)

Full 48-effective-layer 3-pass Looped Sparse MoE (`32E/Top-8`, `BlockAttnRes`, `MessageAttnRes`, 4× `MessageGate`, Hybrid SWA/Full `Flash-RPB-Sink`, `L2Clip`, Static/Dynamic `ShortConv`, `O_gate`, interleaved `SITU`, `SharedSwiGLUHub`, `MultiScaleEngram`, `PLE`, `X0`, `Backout`, `V=200,058` softcapped CCE, `18.573 GFLOPs/tok`, `32,768 tok/step`, `ldd` `ZERO_PYTHON_VERIFIED`):

| Optimization Stage (`B=16 × ga=2 × T=1024`, FP8 + NorMuon) | Step Time | Throughput | **MFU (BF16-eq)** | Speedup | Wave-2 Step-0 NLL / BPB |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **v0.6 Baseline** (`B=8×ga=4`, minimal acts, unaligned CCE) | `4,486 ms` | `7.30k tok/s` | `13.7%` | `1.00×` | `1.9419 / 0.8036` |
| **Round 1** (`V_stride=201024` CCE + Fused RPB + WGMMA MoE + `save_acts=full` + CUDA Graph) | `2,785 ms` | `11.77k tok/s` | `22.1%` | `1.61×` | `1.9421 / 0.8038` |
| **Round 2** (64-part `d_rel_proj` `REDG.F32x2` + 1-pass `rstd=NULL` RMSNorm + `HAS_WEIGHTS` BAR + fused gather+FP8 fwd) | `2,378 ms` | `13.78k tok/s` | `25.9%` | `1.89×` | `1.9420 / 0.8037` |
| **Round 3a** (Fused `gather+FP8 bwd_dw` + `PREFETCH=2` + 2-call grad-norm + 2D NorMuon + SWA `ar0` norm reuse) | `2,253 ms` | `14.54k tok/s` | `27.3%` | `1.99×` | `1.9420 / 0.8037` |
| **Round 3b** (**`+ Native Hopper sm_90a HGMMA Flash-RPB-Sink Fwd + Bwd dQ + Bwd dKdV`**) | **`2,171 ms`** | **`15.09k tok/s`** | **`28.3%`** | **`2.07×`** | **`1.9420 / 0.8037`** *(0.0000 vs PyTorch)* |

- **99.95% GPU Busy Efficiency (`2,169.9 ms` GPU busy / `2,171 ms` CUDA-Graphed wallclock, `1.1 ms` host overhead across ~15,000 kernels; `0` calls to standalone `k_moe_gather_vec8` in fwd or bwd).**
- **10M-Token Wave-2 CPT Verified (`EXP-0092`, 305 steps):** `mean_nll 1.9419 → 1.7113` (`mean_bpb 0.8036 → 0.7069`, `-96.7 mBPB`), `0.0000` Step-0 parity vs PyTorch `1.9420`.
- **Resumable Atomic Optimizer Checkpointing & Live NVML Verified (v0.7):** `save@2 -> resume@2..4` (`21.2 GB` atomic `model` + `osai_graft` + `optim.safetensors` + `trainer_state.json`) matches uninterrupted `1..4` to **`0.0000` BPB** (`0.7860` vs `0.7860`, `mean_nll 1.8995` vs `1.8994`, exact `gn 0.58/0.60`), at unchanged **`2,171 ms` / `28.3%` MFU** with live H200 NVML telemetry (`557 W, 73 °C, 1785 MHz`).

### Native Zero-Python Inference & OpenAI Serving (`--infer` / `--serve`) on NVIDIA H200 NVL (`sm_90a`)

Single static slab (`ZellerInferEngine` & `Inkling2InferEngine`), CUDA-Graphed Split-K GQA FlashDecoding (`BF16` & `FP8 E4M3FN` KV cache), W8A16 FP8 decode GEMV, zero-HBM Fused-RPB-Sink FlashDecoding, GPU speculative verification, pure-Zig 200K BPE tokenizer, and pure-Zig OpenAI HTTP/1.1 server (`ZERO_PYTHON_VERIFIED`):

| Model / Precision (`cuda_graph=1`) | Batch | Prompt / New | Prefill (`tok/s`) | **Decode (`tok/s`)** | KV Cache | Prefill vs Decode Parity (`cos`) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **`Inkling-2-3.76B-Grafted`** (`48L_eff`, BF16, real ckpt) | `1` | `11 / 64` | `660` (`16.7 ms`) | **`76.5`** (`13.06 ms/tok`) | `384 MB` | **`0.99998515`** (PASS) |
| **`Inkling-2-3.76B-Grafted`** (`48L_eff`, **`--weight-fp8 1`**) | `1` | `11 / 64` | `647` (`17.0 ms`) | **`87.7`** (`+14.6%`) | `384 MB` | **`0.99974739`** (PASS, identical text) |
| **`Inkling-2-3.76B-Grafted`** (`48L_eff`, BF16, real ckpt) | `8` / `32` | `128 / 64` | `31.8k` / **`50.5k`** | **`581.6`** / **`2,258.9`** | `768` / `3,072 MB` | Live OpenAI `--serve` verified |
| **`frontier1b`** (`1.35B`, `24L`, BF16) | `1` | `128 / 128` | `62,242` (`2.06 ms`) | `638.4` (`1,559 GB/s`) | `24.00 MB` | `0.99946814` · `SpecVerify 5/5` |
| **`frontier1b`** (`1.35B`, `24L`, **`--kv-fp8 1 --weight-fp8 1`**) | `1` | `128 / 128` | `60,767` (`2.11 ms`) | **`863.7`** (**`1.35×`**) | **`12.38 MB`** (`-48.4%`) | `0.9744` (FP8-KV only: `0.9943`) · `SpecVerify 5/5` |
| **`frontier1b`** (`1.35B`, `24L`, BF16, Long-Ctx) | `32` | `2048 / 64` | `190,499` (`344 ms`) | `3,787.0` (`532.3 ms`) | `3,456 MB` | — |
| **`frontier1b`** (`1.35B`, `24L`, **`--kv-fp8 1`**, Long-Ctx) | `32` | `2048 / 64` | `190,251` (`344 ms`) | **`9,695.5`** (**`2.56×`**, `207.9 ms`) | **`1,782 MB`** (`-48.4%`) | Bit-identical `first_tok` |
| **`frontier1b`** (`1.35B`, `24L`, BF16) | `8` / `32` | `128 / 64` | `191.6k` / **`218.8k`** | **`5,055.0`** / **`15,936.3`** | `192` / `768 MB` | — |
| **`frontier1b_loop3`** / **`frontier_moe_32e8`** (BF16) | `4` | `64 / 32` | `82.0k` / `103.4k` | **`2,010.4`** / **`2,709.3`** | — | `0.99961594` / `0.99920607` (PASS) |

- **RTX 5070 (`sm_120a`, `672 GB/s` GDDR7) v0.8 Inference Kernel Microbenchmarks (all 248 kernels `0` spills, `0` warnings):**
  - **W8A16 FP8 GEMV (`osai_infer_fast.cu`):** `N=65536, K=2048` hits **`598.1 GB/s` cold (`89.0%` peak, `2.00×` vs `cuBLASLt` BF16)** at `M=1` and **`2.06×`** (`629.7 GB/s` warm) at `M=4`.
  - **FP8 KV-Cache FlashDecoding (`osai_infer_fast.cu`):** `H=32, Hkv=8, Dh=128, B=32, kv_len=4096` hits **`551.7 GB/s` cold (`82.1%` peak, `2.18×` vs BF16)** (`579.7 GB/s` warm), `cos = 0.9993–0.9997` vs FP64.
  - **Inkling-2 Fused-RPB-Sink FlashDecoding (`osai_inkling_infer.cu`):** `H=24, Hkv=8, Dh=128, d_rel=16, rel_extent=1024` hits **`589.6 GB/s` (`87.7%` peak)** at `B=32, kv_len=2048` (`cos = 1.00000000` vs FP64).
- **Pure-Zig BPE Tokenizer (`src/core/tokenizer.zig`) on Real `Inkling-2` `tokenizer.json` (`200,058` vocab, `424,413` merges):** **`123.5 ms` load vs `609.3 ms` HuggingFace `tokenizers` (`4.93×` faster)**, **25/25** diverse prompts + **25,618/25,618** tokens across `osai_kernels.cu` **100% bit-for-bit identical**.

### Dense & Looped Transformers on NVIDIA H200 NVL (`sm_90a`) — vs `PyTorch torch.compile`

Measured on a clean `NVIDIA H200 NVL` against identical-math PyTorch (`bench/parity_and_bench.py`, exact `6N + 12·L_eff·H·d_h·S` FLOP accounting, 30 timed steps after 5 warmup, `--cce 1 --fused-bwd-opt 1 --cuda-graph 1`):

| Track (`Batch × Seq`, Vocab) | `PyTorch Eager` | `PyTorch torch.compile` | `Zeller v0.5 BF16` | **`Zeller v0.5 FP8 + CCE`** | Zeller vs `torch.compile` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`frontier350m`** (`405M`, `24L`, `16×1024`, `65K`) | `265.4 ms` (`14.5%` MFU, `57.0 GB`) | `93.66 ms` (`41.18%` MFU, `16.99 GB`) | `96.25 ms` (`40.07%` MFU, `12.48 GB`) | **`85.12 ms`** (**`45.31%`** BF16-eq MFU, `192.5k tok/s`, **`11.01 GB`**) | **`1.100×` faster · `-35.2%` VRAM** |
| **`frontier350m_loop3`** (`32L` Looped, `16×1024`, `65K`) | `340.1 ms` (`14.47%` MFU, `69.15 GB`) | `119.40 ms` (`41.21%` MFU, `20.58 GB`) | `125.49 ms` (`39.21%` MFU, `14.70 GB`) | **`108.26 ms`** (**`45.45%`** BF16-eq MFU, `151.3k tok/s`, **`13.18 GB`**) | **`1.103×` faster · `-36.0%` VRAM** |
| **`frontier1b`** (`1.35B`, `24L`, `8×1024`, `65K`) | `289.4 ms` (`22.62%` MFU, `54.18 GB`) | `133.78 ms` (`48.93%` MFU, `21.47 GB`) | `137.43 ms` (`47.63%` MFU, `17.17 GB`) | **`106.11 ms`** (**`61.69%`** BF16-eq MFU, **`610.1 TF`**, `77.2k tok/s`, **`16.59 GB`**) | **`1.261×` faster · `-22.7%` VRAM** |
| **`frontier350m` (`200K` OSAILABS vocab, `16×1024`)** | — | — | — | **`117.06 ms`** (`44.64%` MFU, **`13.06 GB`** vs `18.34 GB` legacy) | **`-5.28 GB` saved via CCE (`0` marginal logit VRAM)** |
| **`frontier_moe_32e8`** (`982M/311M`, `32E/Top-8`, `8×1024`) | — | — | `88.33 ms` (`92.7k tok/s`, **`8.25 GB`**) | **`88.36 ms`** (`191.6 TF`, **`8.36 GB`** — zero host sync in 1 CUDA Graph) | Dynamic Top-K routing + CCE + Fused-Bwd-Opt |

### Real-Data `M_FLOP` Compute-Multiplier Ablation (`OSAILABS/model1-openai-math-primer-v1`, 200K Vocab)

Matched 300-step (`4.92M` real math tokens, `rung0` 18L Looped, real `200,064`-vocab `OSAILABS` tokenizer, deterministic `--val-dir` held-out evaluation, Rust loader stall `0.000 ms`):

| Arm (`300` steps) | `val_loss` (`s=0 → s=300`) | Iso-Loss Step vs BF16 | **Est. `M_FLOP`** | Step (ms, H200) | Slab (MB) |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`FP8 + Fused NorMuon`** (`osai_normuon_step_fast`) | **`12.7020 → 3.1790`** | **`~212`** | **`~1.41×`** | **`88.52`** | **`7,861`** |
| **`BF16 + NorMuon`** | `12.7016 → 3.2033` | `219.5` | **`1.37×`** | `96.15` | `7,701` (`-144 MB`) |
| **`NVFP4 (+RHT+SR+2DW) + NorMuon`** | **`12.7179 → 3.2548`** | **`234.6`** | **`1.28×`** | `157.0` *(H200 emu)* | `7,893` |
| **`MXFP4 (+RHT+SR+2DW) + NorMuon`** | **`12.7070 → 3.2720`** | **`238.3`** | **`1.26×`** | `141.2` *(H200 emu)* | `7,893` |
| `FP8 + AdamW` | `12.7020 → 3.3923` | `283.0` | `1.06×` | **`80.92`** | `8,005` |
| `BlockFP4 (+SR) + AdamW` | `12.6955 → 3.4184` | `294.0` | `1.02×` | `127.7` *(H200 emu)* | `8,037` |
| `BF16 + AdamW` *(Control)* | `12.7016 → 3.4357` | `300.0` | `1.00×` | `84.10` | `7,845` |

### Native Blackwell FP4 (`sm_120a`, RTX 5070, CUDA 13.3) — `osai_fp4.cu` & `osai_moe.cu`

End-to-end quantized GEMM (`BF16 → packed E2M1 + 128×4 swizzled scales → cuBLASLt CUDA_R_4F_E2M1 Tensor Cores → BF16`):

| Shape (`M × N × K`) | `BF16 cuBLASLt` | `FP8 osai_fp8_fast` | **`MXFP4` e2e (native)** | **`NVFP4` e2e (native)** | `NVFP4` GEMM-only |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **`16384 × 5632 × 1024`** (`350m w_gu`) | `3.232 ms` (`58.5 TF`) | `1.150 ms` (`164.3 TF`) | **`0.743 ms` (`254.4 TF`, `4.35×`)** | **`0.707 ms` (`267.2 TF`, `4.57×`)** | `0.504 ms` (`374.9 TF`, `6.41×`) |
| **`4096 × 4096 × 4096`** | `2.372 ms` (`57.9 TF`) | `0.863 ms` (`159.3 TF`) | **`0.593 ms` (`231.9 TF`, `4.00×`)** | **`0.661 ms` (`208.0 TF`, `3.59×`)** | `0.320 ms` (`430.0 TF`, `7.42×`) |

- **Sparse Top-K MoE PTX Grouped GEMM (`osai_moe.cu`, `BT=4096, D=1024, FF_exp=512, E=32, K=8`, RTX 5070):** `W_down fwd` `50.71 TF` (**98.0%** of static uniform cuBLAS), `W_gu bwd_dw` `56.96 TF` (**95.6%** of static cuBLAS), single captured CUDA Graph replayed across shifting distributions (including `16/32` empty experts flipping sides) with all 5 fwd+bwd tensors `cos >= 0.9999914` vs FP64.
- **Native Blackwell `OMMA.SF.16864` 4-Bit Grouped Sparse MoE (`osai_moe_fp4.cu`, `E=32, 16,384` routed tokens, RTX 5070):** end-to-end quantized `MXFP4` hits **`95.3 TF`** on `w13 fwd` (`1.54×` vs BF16 `61.8 TF`) and **`99.1 TF`** on `w2 fwd` (`1.67×` vs BF16 `59.3 TF`, `NVFP4 71.0 TF = 1.20×`), with `15.8–17.4 dB` SQNR, `0.987–0.991` cosine, `0` spills across 47 kernels on both `sm_90a` & `sm_120a`, and CUDA-Graphed dynamic expert balancing.
- **RTX 5070 FlashDecoding & Vectorized Distributed Scaling (`672 GB/s` GDDR7 peak):** `osai_flash_decode_gqa` (`H=24, Hkv=8, Dh=128, kv_len=2048, B=32`) hits **`557.1 GB/s` cold (82.9% peak) / `591.6 GB/s` warm (88.0% peak)** with `worst_cos = 1.00000000`; `osai_dist_scale_{bf16,f32}` hits **`580.7 GB/s` (86.4% peak, beating `cudaMemcpy D2D` `580.1 GB/s`)**.

### Native Tenstorrent Blackhole `p150a` (`11×10` = `110` Tensix Cores, 32 GB GDDR6) — `kernels/tt/`

Zero-Python C++20 `libosai_tt.so` + pure-Zig `build/zeller_tt_train` (`0` failures across all live hardware parity checks, `ZERO_LIBPYTHON_CONFIRMED`):

| Benchmark (`p150a`, 1350 MHz) | Precision / Kernel | Throughput / Latency | Parity (`PCC` / `cos`) |
| :--- | :--- | :---: | :---: |
| **`4096³` GEMM** | `BF16 HiFi2` / `BFP8_B HiFi2` | **`143.3 TF`** / **`143.7 TF`** | `0.999999` / `0.999984` |
| **`4096³` GEMM** | `BFP8_B LoFi` / **`BFP4_B LoFi`** | **`219.7 TF`** / **`220.7 TF`** | `0.999984` / `0.990548` |
| **Bare-metal Tensix `add_bf16` / `softcap_bf16`** | Direct `tt-metalium` (FPU / SFPU) | **`454.2 GB/s`** (88.7%) / **`427.4 GB/s`** | `0.999999` / `0.999998` |
| **Bare-metal Tensix `silu_mul_bf16` (v0.7)** | Direct `tt-metalium` fused `silu_glu_tile` | **`376.0 GB/s`** (`1.40×` vs `ttnn`, **`1.26 µs`** = `26.7×` dispatch) | **`0.999999`** |
| **Bare-metal Tensix `rmsnorm_bf16` (v0.7)** | Direct `tt-metalium` row-0 weight slice (`16×` less W traffic) | **`314.7 GB/s`** (`1.12×` vs `ttnn`, **`1.27 µs`** = `5.7×` dispatch) | **`0.999996`** |
| **Pure-Zig Looped-2 Transformer Train (`L=4→6`, `10.5M`)** | `BF16 HiFi4` / `BFP8_B HiFi2` (20 steps, `grad_clip=1.0`) | **`42.21 ms` (`6,065 tok/s`)** · `7.01 → 0.1010` | **`min_cos = 0.999848`** / `0.997867` |
| **Zero-Python Metal Trace Replay** | 10-op trace replay | **`0.49 µs/replay`** (`0.049 µs/op` host enqueue) | `1.000000` (`MaxAbs=0`) |
| **Pure-Zig KV-Cache Decode (`10.5M` real ckpt, v0.8)** | DRAM-sharded `BF16` Metal Trace | **`1,608.4 tok/s`** (`899/899` sharded) | **`0.999998`** (`cpu_ref: 0.999997`) |
| **Pure-Zig KV-Cache Decode (`202M`, `d=1024, L=12`, v0.8)** | DRAM-sharded `BF16` / `BFP8` / **`BFP4`** Trace | `367.6` / `438.4` / **`459.1 tok/s`** (`4.47×` vs eager) | Exact Eager=Trace (`5440/0` sharded) |
| **Pure-Zig KV-Cache Decode (`338M`, `d=1024, L=24`, v0.8)** | DRAM-sharded `BF16` / `BFP8` / **`BFP4`** Trace | `194.4` / `230.2` / **`238.6 tok/s`** (`4.55×` vs eager) | Exact Eager=Trace (`10816/0` sharded) |
| **Pure-Zig KV-Cache Decode (`856M`, `d=2048, L=16`, v0.8)** | DRAM-sharded `BF16` / `BFP8` / **`BFP4`** Trace | `145.1` (`229.2 GB/s`) / `198.1` / **`227.6 tok/s`** (`3.13×`) | Exact Eager=Trace (`7232/0` sharded) |

- **Bit-Tight Parity Summary (`tiny_parity`, 6 looped layers):**
  - **BF16 + CCE (8 chunks):** `loss = 7.488138` vs PyTorch FP32 `7.488005` (`abs_diff = 1.33e-4`), `grad_norm = 11.203329` vs FP32 `11.200015` (`rel_diff = 2.95e-4`, `3e-6` agreement between `--cce 0` and `--cce 1 --cce-chunk 32`).
  - **FP4 (`bench/test_fp4_parity.py --mode parity-zeller`):** `BlockFP4` (`2.93%`), `MXFP4` (`1.05%`), `NVFP4` (`0.094%`), `NVFP4 + RHT + SR` (`2.13%`) — all PASS; native Blackwell `MXFP4` has `0 / 92,274,688` diff vs emulated.

## Repository Layout

```text
zeller/
├── src/
│   ├── main.zig              # CLI entrypoint (train, infer, --serve OpenAI HTTP, tokenize-test, dry-run roofline)
│   ├── core/                 # Pure-Zig CPU-testable arena, config, ArchSpec DSL/roofline, safetensors R/W, BPE tokenizer
│   ├── serve/                # Pure-Zig HTTP/1.1 OpenAI-compatible inference server (/health, /v1/models, /v1/[chat/]completions)
│   ├── model/                # Dense/Looped/MoE trainer, Inkling-2-3.76B trainer & infer, FlashDecoding infer, TT train & infer
│   └── hal/                  # Direct C-ABI bindings (CUDA, Distributed/NVML, Infer/Fast/InklingInfer, Tenstorrent p150a, Rust)
├── kernels/
│   ├── cuda/
│   │   ├── include/          # Public C-ABI headers (zero std::mutex, zero libstdc++ ABI coupling)
│   │   ├── core/             # Context, BF16 GEMM, 128B fast ops, CCE, WGMMA/FP8 MoE, BAR/ShortConv/Engram/Inkling ops
│   │   ├── attention/        # PTX FlashAttn-2, Hopper HGMMA Flash-RPB-Sink, FlashDecoding BF16/FP8 + W8A16 + SpecVerify + Inkling-2 Decode
│   │   ├── precision/        # Delayed-scaling 3-GEMM FP8, dense FP4 & Blackwell OMMA.SF.16864 FP4 Grouped MoE
│   │   ├── distributed/      # Dynamic dlopen NCCL 2.x collectives, dual-stream overlap, vectorized scale & NVML
│   │   └── optim/            # 2D-tiled zero-tiling PolarExpress NorMuon & 1x128 block quantizers
│   └── tt/                   # Live zero-Python Tenstorrent Blackhole (p150a) C++20 tt-metalium train & KV-cache infer HALs
├── loaders/rust/             # Pure-std Rust 128B-aligned multi-rank sharded & fast-forward resumable shard prefetcher
├── scripts/
│   ├── build_cuda.sh         # Parallel 16-object NVCC + Cargo + Zig ReleaseFast build script
│   ├── build_tt.sh           # Tenstorrent Blackhole p150a libosai_tt.so + bench + Zig trainer build script
│   ├── build_tt_infer.sh     # Tenstorrent Blackhole p150a libosai_tt_infer.so + Zig KV-cache Metal-Trace infer build script
│   ├── zeller_run.sh         # Zero-Python multi-GPU / multi-node SPMD launcher (replaces torchrun)
│   └── prepare_shards.py     # HF / local parquet / jsonl -> raw u32 .bin shard generator
├── bench/                    # PyTorch FP32/BF16/FP4 parity & MFU showdown suites
└── docs/                     # Architecture guide, declarative ArchSpec examples (`docs/examples/`) & brand assets
```

## Quick Start

```bash
# Pure CPU unit tests (arena, ArchSpec DSL/roofline, config, safetensors, dist/infer/TT ABI) — zero GPU required
zig build test

# Zero-GPU declarative Architecture DSL roofline & static TMA-256B slab dry-run (runs on any CPU!)
zig build run -- --dry-run-plan --arch-spec docs/examples/frontier_arch.json --batch 8 --seq 1024 --gpu-sku h200_sxm

# Build native ReleaseFast Zig + CUDA (+ Rust loader) binary (auto-detects sm_90a / sm_100a / sm_120a)
bash scripts/build_cuda.sh

# Train directly from a declarative ArchSpec JSON (NVFP4 + RHT + SR + 2DW + NorMuon + 15% BF16 cooldown + live NVML)
./zig-out/bin/zeller --arch-spec docs/examples/frontier_arch.json --batch 4 --seq 1024 --steps 100 --nvml 1

# Run multi-GPU data-parallel training with zero Python (dynamic dlopen NCCL 2.x + sharded Rust loader)
bash scripts/zeller_run.sh --nproc 8 -- ./zig-out/bin/zeller --preset frontier1b --precision fp8 --steps 1000 --nvml 1

# Run native zero-Python FP8 KV-cache + W8A16 FP8 FlashDecoding inference & GPU speculative verification
./zig-out/bin/zeller --preset frontier1b --infer-parity-check --spec-verify 4 --kv-fp8 1 --weight-fp8 1 --batch 1 --prompt-len 128 --max-new-tokens 128 --cuda-graph 1

# Run live zero-Python Inkling-2-3.76B-Grafted generation OR launch the native pure-Zig OpenAI HTTP server
./zig-out/bin/zeller --inkling2-dir ~/checkpoints/inkling2-3.6b-osai-graft-v1 --infer-parity-check --weight-fp8 1 --prompt "Write a fast CUDA kernel for RMSNorm:" --max-new-tokens 64
./zig-out/bin/zeller --inkling2-dir ~/checkpoints/inkling2-3.6b-osai-graft-v1 --serve --host 127.0.0.1 --port 8080 --batch 1 --max-seq 2048

# Build, benchmark, train & run DRAM-sharded BFP8/BFP4 Metal-Trace inference on Tenstorrent Blackhole (p150a)
bash scripts/build_tt.sh && ./build/zeller_tt_bench && ./build/zeller_tt_train --parity-check --loop-passes 2 --precision bf16 --steps 20
bash scripts/build_tt_infer.sh && ./build/zeller_tt_infer --preset tt_202m --weight-dtype bfp4 --kv-dtype bfp8 --trace 1 --prompt-len 32 --max-new-tokens 65
```

## About Zeller

Zeller takes its name from Zeller’s bolete and Zig. The mushroom’s gold rim forms the top stroke of the **Z** in our [logo](./docs/assets/).

[OSAI Labs](https://github.com/osailabs) develops Zeller under the [Apache 2.0 license](./LICENSE).
