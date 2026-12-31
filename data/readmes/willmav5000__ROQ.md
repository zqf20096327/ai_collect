# ROQ — ROCm-Optimal Quantization & Inference Engine

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

**ROQ** is a pure C++20/HIP quantization, calibration, and LLM inference engine engineered **exclusively for AMD ROCm/HIP hardware** (RDNA 4 `gfx1201`, Radeon AI PRO R9700). It provides custom sub-4-bit and mixed-precision weight/KV codecs, multi-GPU quantization and calibration tools, an interactive CLI, and a continuous-batching OpenAI-compatible HTTP/SSE server — with **zero CUDA dependencies and zero Python runtime required**.

---

## Overview

Modern large Mixture-of-Experts (MoE) and long-context models (30B–544B parameters, up to 1M context) are overwhelmingly memory-bandwidth and VRAM-capacity bound on workstation GPUs. ROQ co-designs the storage container (`.roq`), quantization codecs, and Wave32 HIP kernels specifically around AMD RDNA 4 silicon:

- **AMD RDNA 4 (`gfx1201`) Native Kernels (Zero-Spill `SCR=0B` Across All 8 Architectures)**:
  - Register-resident Wave32 **FWHT-128 / FWHT-256** Fast Walsh-Hadamard incoherence transforms, plus fused Wave32 **FWHT-128 + per-32 FP8 E4M3FN pre-quantization** feeding zero-spill `BK=64` FP8-in WMMA prefill GEMMs (`scr=0`), and native `gfx1201` **BF16 WMMA GEMM** (`bf16_linear_wmma_kernel`, `scr=0`) accelerating all BF16 projections, multimodal encoders, and `--bf16-ref` baselines.
  - **ROQ v4 Zero-LUT Algebraic Trellis** (`ROQ-FT15..FT60` + `ROQ-PLAIN8`) with **4-tile full-cache-line burst** pipelined loads and register-only `__shfl` decoding directly into `v_dot4_i32_iu8` Split-K fused-epilogue decode GEMV (`SwiGLU+FWHT+quant`, `postnorm+res+nextnorm+quant`, fused 3-projection `M=1` GEMV, and BF16-rounded soft-tanh `clamped_relu2`), cross-projection **input-FWHT/INT8 activation reuse** across all 8 architectures, single-weight-read batched `M=1..8` LM-head argmax, zero-LDS barrier-free `BM=16` Split-K `ROQ-FT` & `BF16` WMMA (`M=5..16`) + Cooperative-LDS zero-spill `v_wmma_i32_16x16x16_iu8` prefill GEMM, **`T=2..8` `ROQ-FT` MoE Expert Deduplication**, and **100% GPU-Resident 4-Tile Grouped INT8 WMMA MoE Prefill** (zero host sync).
  - **Zero-Spill Native WMMA FlashAttention-2, Indexer & MoE Engines**: Native `gfx1201` **WMMA FlashAttention-2 prefill** & power-of-2 ring-masked decode across all architectures — `LFM2.5/LFM3` BF16 WMMA GQA, `Inkling-2` FP16 WMMA FA2 (fusing 16D Toeplitz `rel_bias`, Attention Sink, and Sigmoid Gate), `Muse-Glimmer` BF16 WMMA FA2 + 8-warp cooperative vectorized batch decode, `Qwen4` / Pixtral / SigLIP2 / ViT-G/14 / LFM3-Omni **ViT BF16 WMMA FA2**, `Mistral-5` Chunk-16 WY-WMMA GDP + 32-Split NoPE DSA + adaptive `BM=32/64` coalesced-slab `ROQ-QT*` v2 / `ROQ-MXFP4` Grouped WMMA MoE & `T=2..5` MTP dedup, `DeepSeek-V4` bit-exact **BF16 WMMA Lightning Indexer** + **BF16 WMMA CSA2 Sparse Attention Prefill & Split-K Decode**, and `Hy4.1-flash` **BF16 WMMA Absorbed Gated MLA** (`12 DSA + 30 SWA-512`, `W_UK_T`/`W_UV` BF16 WMMA + `K=512` 16B-burst decode, 4-wave `128B`-burst decode attention, 64-CU Split-K `iHC`, parallel ratio-4 Compressed Lightning Indexer w/ `O(1)` rollback, `512E` LatentMoE, zero-VRAM mmap Engram, and native **DFly2.1 Block-8 Speculative Drafting** with Static HIP Graphs).
  - **Static HIP Graphs (including Dual-Parity DeepSeek-V4) & Fused Direct-VRAM PCIe P2P AllReduce**: Coherent `SCOPE_SYSTEM` P2P AllReduce with `2×` / `4×` BF16-packed transfer fused directly with Wide-Residual, RMSNorm, and Hyper-Connection epilogues across dual GPUs (`scr=0`), plus Static HIP Graphs for greedy, stochastic Top-K, and MTP single-stream decode (including even/odd dual-parity `ratio=2` compressor graphs on `DeepSeek-V4`).
  - **Cross-Architecture GPU Top-64 + Online SumExp Sampling**: All 8 architectures execute exact top-K/top-P stochastic sampling on-GPU (`520 B` D2H per rank instead of full-vocabulary logit transfers and CPU softmax), including Static HIP Graphs for stochastic (`temperature > 0`) single-stream decode.
- **Full Long-Context Support (`16K → 1,048,576` Tokens)**:
  - Dynamic KV cache growth (minimum `250K`–`1M` context preserved) using **ROQ-KV** (`BF16`, `FP8`, `ROQ-KV4`, `ROQ-KV3`, `ROQ-KV2`) and architecture-native sparse/sliding-window KV caches (DSA, SWA, CSA2).
- **3-Tier Memory Placement & Zero-Dependency Fast Weight Loader (`io_uring` + `O_DIRECT` + `cachestat`)**:
  - Automatic placement across **GPU VRAM**, **Zero-Copy Pinned Host GTT** (respecting Linux `amdgpu` GTT limits via a single contiguous `hipHostMallocMapped` slab per rank), and **Pinned-Bounce Host Staging** so 220B–544B models run smoothly on `2× 32 GB` GPUs without OOM or ROCm staging-pool deadlocks.
  - Pure Linux syscall **`io_uring` (`QD=64`, `O_DIRECT`) + `SYS_cachestat` warm-cache oracle + persistent `256 MiB` pinned DMA ring + Read-Once Multi-GPU fan-out** across all 8 architectures (`10–47×` faster cold/warm checkpoint startup with zero OS page-cache bloat on cold loads; override via `ROQ_IO_MODE=auto|uring|mmap|pread`).
- **Native Continuous-Batched Speculative Decoding (`B = 1..8`, Greedy & Stochastic), Full Omni-Modality (Vision, Video, Audio Input & 24 kHz Speech Output), Universal Media Auto-Conversion & Agent Tool-Calling**:
  - Lossless **continuous-batched speculative decoding (`B = 1..8`, greedy & stochastic rejection sampling)** across all 4 speculative architectures (`muse_glimmer` DFlash-2, `hy_v4_flash` DFly2.1, `mistral5` & `qwen4` MTP) with `O(1)` state rollback and adaptive draft depth (`ROQ_DFLASH_BATCH_V`, `ROQ_DFLY_BATCH_K`, `ROQ_M5_BATCH_K`), native **RDNA 4 `ROQ-FP8M` vision, video & audio encoding** across all multimodal architectures (`qwen4` 27L ViT, `mistral5` 30L Pixtral ViT, `muse_glimmer` 50L ViT-G/14 + native temporal-2 video, `deepseek_v4` 32L ViT + 3×3 aligner, `lfm3` 14L Hybrid Conv2d/Axial-RoPE ViT + 17L LFM2 Audio Encoder + 3L MaskGIT Depth Decoder + 8L LiquidCodec 24 kHz WAV speech output, `lfm2` 27L SigLIP2-SO400M/16 Vision Tower) with automatic SafeTensors runtime attachment, universal zero-Python **Image / Video / Audio decoding & automatic model-spec adaptation** (JPEG + EXIF auto-orient, PNG, WebP, GIF, HEIC/HEIF, AVIF, TIFF, BMP, TGA, PSD, HDR, PNM; MP4/WebM/MKV/MOV/AVI/Animated GIF uniform frame extraction; WAV/MP3/FLAC/OGG/Opus/M4A/AAC/AIFF auto-resampling & downmixing), continuous batching (`B = 1..64`), prefix KV caching, and native tool-calling / reasoning parsers per model family.
- **Clean Multi-Architecture Plug-In Registry (`ModelRegistry`)**:
  - Self-describing `.roq` containers auto-detect architecture, codec layout, and tokenizer format at load time.
- **Technical Architecture & RDNA 4 Notes**:
  - See [docs/architecture_and_rdna4_notes.md](docs/architecture_and_rdna4_notes.md) for why `.roq` vs. GGUF, ROQ v4 quantization design, multi-GPU `TP`/`PP` scaling, ROCm 7.x / 10.x support, and verified RDNA 4 (`gfx1201`) kernel findings.

---

## Supported Architectures

Run `./build/roq-cli --list-archs` to inspect all compiled plug-ins:

| Architecture ID | Supported Models | Architectural Features | Tokenizer & Tool Format |
|---|---|---|---|
| `qwen4` | `Qwen/Qwen4-35B-A3B` | Hybrid GDN + QSA + Hyper-Connections + 256E MoE + PLE n-gram table + ViT Vision + MTP | Qwen4 BPE · `<tool_call>` / `<think>` |
| `mistral5` | `mistralai/NemoChonk-Nano-95B-A7B-Preview` *(+ compatible fine-tunes / abliterated checkpoints)*<br>`mistralai/NemoChonk-Flash-422B-A24B-Preview` | 3-stream Wide Residual + Chunk-16 WY-WMMA GDP Householder-3 + 32-Split NoPE DSA + 512E Latent Shortcut MoE (`BM=32/64` Grouped WMMA + MTP Dedup) + 30L Pixtral ViT Vision + MTP + lossless dead-neuron compaction | Tekken v15 · `[TOOL_CALLS]` / `[THINK]` |
| `inkling2` | `thinkingmachines/Inkling-2-Mini` | 24-layer / 48-visit Looped MoE + Attention Residuals + ShortConv + NoPE RelBias/Sink + 128E SiTU MoE | `o200k_base` · `<\|content_invoke_tool_json\|>` / `<\|content_thinking\|>` |
| `muse_glimmer` | `meta-models/Muse-Glimmer-1.5-30B` | 52-layer Dense 3:1 SWA-2048 / Global NoPE GQA + Output-Gated Attention + QK-RMSNorm + 50L ViT-G/14 Vision & Native Temporal-2 Video + 5L **DFlash-2 Block-16 Speculative Drafting** (`k=15`, Static HIP Graphs) | `o200k_base` · `<atem:function_calls>` |
| `deepseek_v4` | `deepseek-ai/DeepSeek-V4.1-Flash-1214` | 544B · 40-layer 4-stream `mHC` + CSA2 w/ 512-top-k Lightning Indexer + 384E SwiGLU-clamped MoE + 384M-row Engram tables + 32L ViT Vision (`3×3` Aligner) | DeepSeek-V4.1 BPE · `<｜DSML｜ calls>` |
| `lfm3` | `LiquidAI/LFM3-Omni-2B` *(+ `LFM3-VL-2B`, `LFM3-Audio-2B`, `LFM3-1.7B`)* | 24-layer ShortConv `K=7` + SWA-256 / Global zero-tail partial-RoPE GQA + sandwich RMSNorm + per-head sigmoid gate + 14L Hybrid Vision/Temporal-2 Video + 17L Audio Encoder + 3L MaskGIT Depth Decoder + 8L LiquidCodec 24 kHz Speech Out | LFM3 ChatML BPE · `<tools>` / `<tool_call>` / `<think>` |
| `lfm2` | `LiquidAI/LFM2.5-1.2B-Instruct`, `LFM2.5-VL-3B`, `LFM2.5-8B-A1B` *(+ `2.6B`, `24B-A2B`, `VL-1.6B`)* | Hybrid ShortConv `K=3` + QK-RMSNorm GQA + Dense SwiGLU OR 32E/64E sigmoid+bias MoE + 27L SigLIP2-SO400M/16 Vision (`2×2` pixel unshuffle) + `1M` dynamic KV | LFM2 ChatML BPE · `<\|tool_call_start\|>` / `<think>` |
| `hy_v4_flash` | `tencent/Hy4.1-flash` (`220B-A12B`) | 42-layer 4-stream `iHC` + Hybrid BF16 WMMA Absorbed Gated MLA (`12 DSA` w/ ratio-4 FP32 Compressed Lightning Indexer + `30 SWA-512` + learnable sinks + Interleaved 3D MRoPE) + `512E` top-16 clamped-SwiGLU LatentMoE + 4× zero-VRAM mmap Engram tables + 5L **DFly2.1 Block-8 Speculative Drafting** (`k=7`, rank-128 SwiGLU logit correction, Static HIP Graphs) + 27L SigLIP2 ViT Vision/Video (`1M` dynamic KV) | Hy4.1 BPE · `<tool_calls:opensource>` / `<think:opensource>` |

---

## Custom Quantization System

ROQ implements two complementary quantization families plus a unified calibration and bit-allocation pipeline, all written in HIP/C++ and executed directly on AMD GPUs.

### Codec Families

1. **ROQ v4 — Zero-LUT Algebraic `16×16`-Tile Trellis (`ROQ-FT`)**
   - **Ladder**: `ROQ-FT15` (`1.50 bpw`), `ROQ-FT175` (`1.75 bpw`), `ROQ-FT20` (`2.00 bpw`), `ROQ-FT25` (`2.50 bpw`), `ROQ-FT30` (`3.00 bpw`), `ROQ-FT35` (`3.50 bpw`), `ROQ-FT40` (`4.00 bpw`), `ROQ-FT50` (`5.00 bpw`), `ROQ-FT60` (`6.00 bpw`), plus `ROQ-PLAIN8` (`8.00 bpw` lossless INT8).
   - **How it works**: Weights are rotated by **Two-Sided `FWHT-128` Rademacher transforms** to suppress outliers, then encoded with a zero-spill Wave32 Viterbi trellis (with optional **Block-16 Parallel LDLQ + Ledoit-Wolf shrinkage** when calibration data is provided) followed by an exact closed-form **L2 per-row gain refit** (`ft_refit_row_scales_kernel`). Decoding requires zero LDS lookup tables — tiles unpack straight in Wave32 registers into `v_dot4_i32_iu8` / `v_wmma_i32_16x16x16_iu8`.
2. **ROQ v3 — Vector, Lattice, Tail-Biting Trellis & Native Microscaling**
   - **`ROQ-QT10..QT30`**: Tail-biting trellis codecs (`1.0–3.0 bpw`) with `ROQ-QT v2` WAVA and `ReLU²` Cauchy-Schwarz protection for extreme sub-2-bit MoE compression (enabling 422B MoE models to fit purely in `64 GB` VRAM).
   - **`ROQ-L2 / ROQ-L3 / ROQ-L4-NF4`**: 4D spherical vector quantization (`2.0–3.0 bpw`) and SoA 4-bit NormalFloat (`4.25 bpw`) with Step-32 / Step-128 GPTQ error feedback.
   - **`ROQ-T158`**: `1.58 bpw` ternary (`{-1, 0, +1}`) codec.
   - **`ROQ-MXFP4 / ROQ-NVFP4 / ROQ-FP8M`**: Hardware-aligned 4-bit and 8-bit microscaling codecs preserving native FP4/FP8 checkpoints losslessly.
   - **`ROQ-NG2 / ROQ-NG3`**: Ultra-compact 2-bit and 3-bit row-indexed codecs for multi-billion-parameter n-gram / PLE embedding tables.
3. **ROQ-KV — Dynamic Long-Context KV Cache Codecs**
   - `BF16`, `FP8` (E4M3), `ROQ-KV4` (FWHT-rotated 4-bit), `ROQ-KV3` (FWHT-rotated 3-bit), and `ROQ-KV2` (FWHT-rotated 2-bit) for fitting `256K–1M` context in VRAM.
4. **Calibration, Bit Allocation & Structural Optimization (`roq-calib`)**
   - **Activation-Hessian & Self-Rollout Collection**: Captures layer-wise Hessians and teacher Top-64 logit distributions from the native model.
   - **KL Sensitivity Probing & Universal MCKP Allocator**: Measures per-layer / per-component exact KL sensitivity and solves a Multiple-Choice Knapsack Problem (`--budget-gb`) to assign more bits to the most sensitive tensors within any target disk/VRAM budget.
   - **Stage-2 Dynamic-KL Row-Scale Distillation**: Fine-tunes per-row scales against cached teacher Top-64 logits at zero extra model storage cost.
   - **Exact Bitwise Dead-Neuron Audit & Lossless Compaction**: Automatically audits every routed MoE neuron across `w1`/`w3`/`w2` and losslessly compacts verified dead neurons when present (e.g., `16.26%` lossless compaction on `NemoChonk-Flash-422B`; `0%` on `DeepSeek-V4.1-Flash-1214`).

### Quantization Tiers

ROQ organizes quantization recipes into named tiers spanning from near-lossless fidelity down to maximum compression. Exact checkpoint sizes and effective bit-widths per model:

| Tier | Design Philosophy | Per-Model Checkpoint Footprint & Effective Precision |
|---|---|---|
| **`v4-pro`** | High-precision ROQ v4 algebraic trellis (`FT30`–`FT60` + `PLAIN8` KV) for near-lossless distribution fidelity on dense and large MoE models. | • **Muse-Glimmer-1.5-30B**: `14.20 GB` (`13.22 GiB`) · `4.08 bpw` *(vs `59.58 GB` BF16)*<br>• **LFM3-Omni-2B**: `1.66 GB` (`1.54 GiB`, all 4 modalities bundled; vs `4.48 GB` BF16)<br>• **LFM2.5-8B-A1B / VL-3B / 1.2B**: `4.38 GB` / `2.08 GB` / `0.68 GB` |
| **`v4-turbo`** | Recommended ROQ v4 quality/size sweet spot: MCKP-allocated `FT20`–`FT50` with L2 row-scale refit and protected edge/attention/head layers. | • **DeepSeek-V4.1-Flash-1214**: `250.14 GB` (`232.96 GiB`) · `2.11 bpw` active *(vs `510.29 GB` native)*<br>• **Tencent Hy4.1-flash (`220B-A12B`)**: `77.52 GB` (`72.20 GiB`) *(vs `440.54 GB` BF16; `45.04 GB` pure VRAM + `+0.91 GB` `ROQ-PLAIN8` DFly2.1 on `2× R9700` + `33.66 GB` zero-VRAM mmap FP4 Engram + 27L SigLIP2 ViT)*<br>• **NemoChonk-Flash-422B**: `87.92 GB` (`81.89 GiB`, `ROQ-QT20/15` routed + `ROQ-FT40/50` dense/shared/LM-head + 30L Pixtral ViT)<br>• **Muse-Glimmer-1.5-30B**: `10.49 GB` (`9.77 GiB`) · `3.01 bpw` *(vs `59.58 GB` BF16)*<br>• **LFM3-Omni-2B**: `1.50 GB` (`1.40 GiB`, all 4 modalities bundled)<br>• **LFM2.5-8B-A1B / VL-3B / 1.2B**: `3.80 GB` / `1.85 GB` / `0.57 GB` |
| **`v4-ultra`** | Maximum ROQ v4 compression & highest decode speed (`FT15`–`FT40`), sized to stay 100% resident in VRAM / zero-copy GTT with full 1M context. | • **DeepSeek-V4.1-Flash-1214**: `213.53 GB` (`198.86 GiB`) · `1.55 bpw` active *(100% VRAM+GTT, 0 staged)*<br>• **Muse-Glimmer-1.5-30B**: `8.65 GB` (`8.05 GiB`) · `2.48 bpw` *(fits 12 GB GPU + 1M ctx)*<br>• **LFM3-Omni-2B**: `1.32 GB` (`1.23 GiB`; `v4-nano`: `1.18 GB`)<br>• **LFM2.5-8B-A1B / VL-3B / 1.2B**: `2.29 GB` (`v4-nano`: `1.97 GB`) / `1.56 GB` / `0.45 GB` |
| **`max`** | Near-lossless ROQ v3 flagship tier: preserves native FP8/FP4 experts where applicable and keeps attention, routing, and LM head at `ROQ-FP8M`. | • **Qwen4-35B-A3B**: `29.94 GB` (`27.88 GiB`) · `4.21 bpw` *(vs `113.65 GB` BF16)*<br>• **NemoChonk-Nano-95B**: `54.87 GB` (`51.11 GiB`) · `4.45 bpw` *(vs `59.98 GB` native)*<br>• **Inkling-2-Mini**: `17.43 GB` (`16.23 GiB`) · `5.35 bpw` *(vs `18.85 GB` native)*<br>• **LFM3-Omni-2B / LFM2.5-8B-A1B / VL-3B / 1.2B**: `2.44 GB` / `4.88 GB` / `3.36 GB` / `1.21 GB` |
| **`pro`** | Balanced mixed-precision ROQ v3 tier combining Hessian-weighted asymmetric precision (`MXFP4`/`NVFP4`/`L3`/`L4-NF4`) with `FP8M` critical layers. | • **NemoChonk-Flash-422B**: `138.08 GB` (`128.60 GiB`) · `2.62 bpw` *(vs `258.26 GB` native)*<br>• **Qwen4-35B-A3B**: `25.88 GB` (`24.10 GiB`) · `3.64 bpw`<br>• **NemoChonk-Nano-95B**: `48.68 GB` (`45.34 GiB`) · `3.95 bpw`<br>• **Inkling-2-Mini**: `14.33 GB` (`13.35 GiB`) · `4.40 bpw` |
| **`turbo`** | Speed- and footprint-optimized ROQ v3 tier (`ROQ-L4-NF4` homogeneous SoA on Qwen4, asymmetric `L3`/`L2` or `QT` on MoE models). | • **NemoChonk-Flash-422B**: `87.65 GB` (`81.63 GiB`) · `1.66 bpw` *(0 host-staged, HIP Graph ON)*<br>• **Qwen4-35B-A3B**: `25.17 GB` (`23.44 GiB`) · `3.54 bpw`<br>• **NemoChonk-Nano-95B**: `37.24 GB` (`34.68 GiB`) · `3.02 bpw`<br>• **Inkling-2-Mini**: `10.95 GB` (`10.20 GiB`) · `3.36 bpw` |
| **`ultra`** | Extreme ROQ v3 compression (`ROQ-QT v2`, `ROQ-L2/L3`, `ROQ-NG2`) engineered to fit massive models into pure GPU VRAM or a single 32 GB R9700. | • **NemoChonk-Flash-422B**: `57.73 GB` (`53.77 GiB`) · `1.09 bpw` *(100% Pure VRAM on `2× R9700`, 0 GB RAM)*<br>• **Qwen4-35B-A3B**: `17.92 GB` (`16.69 GiB`) · `2.52 bpw` *(fits `1× R9700` + 1M ctx)*<br>• **NemoChonk-Nano-95B**: `31.21 GB` (`29.07 GiB`) · `2.53 bpw` *(fits `1× 32 GB R9700`)*<br>• **Inkling-2-Mini**: `8.85 GB` (`8.24 GiB`) · `2.72 bpw` *(sub-9 GB VRAM + 1M ctx)* |

---

## Building from Source

### Prerequisites

- **OS**: Linux (x86_64) with `amdgpu` kernel driver
- **GPU**: 1×, 2×, 3×, or N× AMD RDNA 4 (`gfx1201`, e.g., Radeon AI PRO R9700 — `TP=1/2` or `PP=2..8` layer splitting)
- **Toolchain**: **ROCm 7.x or ROCm 10.x** (TheRock layout auto-detected) with HIP/Clang (`clang++`), CMake ≥ 3.24, Ninja (recommended), C++20 standard library, `zlib` (`zlib1g-dev`)
- **Optional**: `rccl` (auto-detected if installed; ROQ also includes built-in direct-VRAM P2P AllReduce and multi-GPU pipeline handoff)

### Configure, Build & Test

```bash
git clone https://github.com/willmav5000/ROQ.git
cd ROQ

# Auto-detects ROCm 7.x / 10.x clang++ (respects ROCM_PATH or explicit -DCMAKE_HIP_COMPILER=...)
cmake -B build -S . -G Ninja

# Build all binaries and unit tests
cmake --build build -j$(nproc)

# Verify kernels, codecs, fast I/O loader, media auto-conversion, multimodal vision, all 8 architecture ops, P2P AllReduce, and multi-arch registry (14 tests)
ctest --test-dir build --output-on-failure
```

### Turnkey Quickstart (One-Command Run or Docker)

```bash
# 1. One-command launcher: downloads a pre-quantized HF repo (or uses a local dir) and starts roq-serve
TP=1 DRAFT_REPO=meta-models/Muse-Glimmer-1.5-30B-assistant \
  ./scripts/roq-run.sh willmav5000/Muse-Glimmer-1.5-30B-ROQ --mtp 15

# 2. Run any downloaded folder directly via --model-dir (auto-detects .roq, tokenizer, and sibling *-assistant drafter)
./build/roq-serve --model-dir ./muse-glimmer-roq --tp 1 --mtp 15 --port 8080

# 3. Run 422B Flash 100% in pure VRAM across 3x R9700 (96 GB) via pipeline layer splitting (--pp 3)
./build/roq-serve --model-dir ./nemochonk-flash-422b-roq --pp 3 --mtp 3 --port 8080

# 4. Docker (works with ROCm 7.14 or ROCm 10.x via --build-arg ROCM_BASE=...)
docker build -t roq:gfx1201 .
# Or ROCm 10.x:
# docker build --build-arg ROCM_BASE=rocm/dev-ubuntu-24.04:10.1.0-full -t roq:rocm10-gfx1201 .
docker run --rm -it --device=/dev/kfd --device=/dev/dri --group-add video \
  --ipc=host --shm-size=16g -p 8080:8080 -v /path/to/models:/models \
  roq:gfx1201 --model-dir /models/muse-glimmer-roq --host 0.0.0.0 --port 8080 --tp 1
```

### Built Executables

| Binary | Purpose |
|---|---|
| `build/roq-quantize` | Multi-GPU model quantizer (auto-detects architecture from HuggingFace `config.json` / `params.json` and emits self-contained `.roq` files) |
| `build/roq-calib` | Calibration utility for activation-Hessian collection, self-rollout Top-64 teacher caching, KL sensitivity probing, and Stage-2 row-scale distillation |
| `build/roq-cli` | Standalone interactive/one-shot CLI for text and multimodal generation with live prefill/decode/cache/MTP metrics |
| `build/roq-serve` | Continuous-batching OpenAI-compatible HTTP/SSE API server (`/v1/chat/completions`, `/v1/completions`, `/v1/models`, `/health`, `/metrics`) |
| `build/roq-bench` | Exact full-vocabulary multi-domain KL / Top-1 / Top-5 / PPL evaluator, throughput profiler, and live `256K → 1M` context stress tester |
| `build/roq-microbench` | Low-level `gfx1201` bandwidth and WMMA/dot4 kernel microbenchmark |

---

## Quantizing Models

`roq-quantize` automatically detects the model architecture from the input HuggingFace directory (`config.json` or `params.json`) and distributes quantization across available `gfx1201` GPUs. All multimodal architectures (`qwen4`, `mistral5`, `muse_glimmer`, `deepseek_v4`) pack their `ROQ-FP8M` vision encoder into the `.roq` container by default (pass `--no-vision` to omit; older `.roq` files without embedded vision weights automatically attach vision weights at runtime from `--vision-from` or the `--tokenizer` SafeTensors directory).

### 1. Direct Single-Command Quantization

```bash
# Tencent Hy4.1-flash (220B-A12B: Wave32 ROQ v4 trellis + absorbed MLA FP8 + 27L ViT + O(1)-RAM Engram streaming)
./build/roq-quantize \
  --input /mnt/models/Hy4.1-flash \
  --output-dir /mnt/models/roq \
  --tiers v4-turbo

# DeepSeek-V4.1-Flash-1214 (ROQ v4 Wave32 trellis + L2 row-scale refit + Engram FP4 + dead-neuron audit)
./build/roq-quantize \
  --input /mnt/models/DeepSeek-V4.1-Flash-1214 \
  --output-dir /mnt/models/roq \
  --tiers v4-turbo,v4-ultra

# Muse-Glimmer-1.5-30B (ROQ v4 tiers)
./build/roq-quantize \
  --input /mnt/models/Muse-Glimmer-1.5-30B \
  --output-dir /mnt/models/roq \
  --tiers v4-pro,v4-turbo,v4-ultra

# Mistral-5 / NemoChonk (95B Nano or 422B Flash — auto-detected via params.json)
./build/roq-quantize \
  --input /mnt/models/NemoChonk-Flash-422B-A24B-Preview \
  --output-dir /mnt/models/roq \
  --tiers pro,turbo,ultra

# Inkling-2-Mini
./build/roq-quantize \
  --input /mnt/models/tensorfold/inkling-2-mini \
  --output-dir /mnt/models/roq \
  --tiers max,pro,turbo,ultra

# Qwen4-35B-A3B (includes ROQ-FP8M vision encoder by default; pass --no-vision to omit)
./build/roq-quantize \
  --input /mnt/models/Qwen4-35B-A3B-BF16 \
  --output-dir /mnt/models/roq \
  --tiers max,pro,turbo,ultra

# LiquidAI LFM3-Omni-2B (bundles 14L Vision/Video + 17L Audio Encoder + Depth Decoder + 24 kHz LiquidCodec)
./build/roq-quantize \
  --input /mnt/models/LFM3-Omni-2B \
  --output-dir /mnt/models/roq \
  --tiers max,v4-pro,v4-turbo,v4-ultra,v4-nano

# LiquidAI LFM2 / LFM2.5 (Dense 1.2B/2.6B, SigLIP2 VL 1.6B/3B, or Sparse MoE 8B-A1B/24B-A2B)
./build/roq-quantize \
  --input /mnt/models/LFM2.5-8B-A1B \
  --output-dir /mnt/models/roq \
  --tiers max,v4-pro,v4-turbo,v4-ultra
```

### 2. Calibrated Quantization (Hessians, KL Sensitivity, MCKP Budget & Distillation)

For maximum quality at aggressive bit budgets (`2.0–3.5 bpw`), run `roq-calib` prior to quantization and optionally follow with Stage-2 row-scale distillation:

```bash
# Step A: Self-rollout teacher logit cache + per-component KL sensitivity probing
./build/roq-calib \
  --arch muse_glimmer \
  --bf16 /mnt/models/Muse-Glimmer-1.5-30B \
  --self-rollout --sensitivity \
  --rollout /mnt/models/roq/muse_rollout.bin \
  --sens-out /mnt/models/roq/muse_sens.bin \
  --tp 2

# Step B: Quantize with calibrated rollout + KL sensitivity (optionally targeting an exact --budget-gb)
./build/roq-quantize \
  --input /mnt/models/Muse-Glimmer-1.5-30B \
  --output-dir /mnt/models/roq \
  --tiers v4-turbo \
  --rollout /mnt/models/roq/muse_rollout.bin \
  --sens /mnt/models/roq/muse_sens.bin \
  --budget-gb 10.5

# Step C (Optional): Zero-byte Stage-2 Dynamic-KL Row-Scale Distillation
./build/roq-calib \
  --distill \
  --roq /mnt/models/roq/muse-glimmer-30b-v4-turbo.roq \
  --rollout /mnt/models/roq/muse_rollout.bin \
  --epochs 3 --lr 2.5e-3
```

For activation-Hessian GPTQ calibration on `qwen4` or `mistral5`:

```bash
./build/roq-calib --arch qwen4 --bf16 /mnt/models/Qwen4-35B-A3B-BF16 \
  --corpus calib_corpus.txt --out /mnt/models/roq/qwen4_hessians.bin --tp 2

./build/roq-quantize --input /mnt/models/Qwen4-35B-A3B-BF16 \
  --output-dir /mnt/models/roq --tiers max,pro,turbo,ultra \
  --calib /mnt/models/roq/qwen4_hessians.bin
```

---

## Running Inference

### 1. Command-Line Interface (`roq-cli`)

```bash
# List supported architectures
./build/roq-cli --list-archs

# Text generation (2x R9700, 1M dynamic context, MTP-3 speculative decoding)
./build/roq-cli \
  --model /mnt/models/roq/qwen4-35b-a3b-max.roq \
  --tokenizer /mnt/models/Qwen4-35B-A3B-BF16/tokenizer-compat/tokenizer.json \
  --tp 2 --ctx 1048576 --mtp 3 \
  --prompt "Write a concurrent WebSocket chat server in Go with graceful shutdown."

# Multimodal image + video inference (supported on qwen4, mistral5, muse_glimmer, deepseek_v4)
./build/roq-cli \
  --model /mnt/models/roq/nemochonk-nano-95b-max.roq \
  --tokenizer /mnt/models/NemoChonk-Nano-95B-A7B-Preview \
  --image /path/to/diagram.jpg \
  --prompt "Explain the architecture shown in this diagram."

# Single-GPU (TP=1) 1M context with automatic ROQ-KV4 compression
./build/roq-cli \
  --model /mnt/models/roq/muse-glimmer-30b-v4-turbo.roq \
  --tokenizer /mnt/models/Muse-Glimmer-1.5-30B \
  --tp 1 --ctx 1048576 --kv kv4 \
  --prompt "Summarize the differences between Walsh-Hadamard and Givens rotations."

# Run an official unquantized SafeTensors checkpoint directly for side-by-side comparison
./build/roq-cli \
  --bf16-ref /mnt/models/Muse-Glimmer-1.5-30B \
  --tokenizer /mnt/models/Muse-Glimmer-1.5-30B \
  --tp 2 --ctx 8192 \
  --prompt "Prove that there are infinitely many primes."

# LiquidAI LFM3-Omni-2B: image/video/audio input + 24 kHz synthesized speech WAV output
./build/roq-cli \
  --model /mnt/models/roq/lfm3-omni-2b-v4-pro.roq \
  --tokenizer /mnt/models/LFM3-Omni-2B --tp 1 \
  --audio /path/to/question.wav --audio-out /tmp/reply.wav \
  --prompt "Listen to the clip and answer concisely."
```

Key `roq-cli` flags: `--model <file.roq>`, `--bf16-ref <dir>`, `--tokenizer <path>`, `--arch <name>`, `--tp <1|2>`, `--ctx <tokens>`, `--kv <bf16|fp8|kv4|kv3|kv2>`, `--mtp [1..31]` / `--draft-from <dir>` / `--no-mtp`, `--thinking`, `--temp <float>`, `--max-tokens <n>`, `--image <path|url|data-uri>`, `--video <path|url|data-uri>`, `--audio <path|url|data-uri>`, `--audio-out <path.wav>`, `--vision-from <safetensors-dir>`, `--no-vision`.

### 2. OpenAI-Compatible API Server (`roq-serve`)

`roq-serve` exposes `/v1/chat/completions` (streaming SSE and non-streaming, including `tool_calls` and `reasoning_content`), `/v1/completions`, `/v1/models`, `/health`, and `/metrics`. Before opening the listening socket, the server automatically pre-warms `T=64` prefill scratch buffers and greedy, stochastic, and MTP Static HIP Graphs so even the very first client request achieves warm TTFT. Live prefill/decode throughput, prefix cache hit rates, and MTP acceptance statistics are reported both in server logs and inside response `usage` objects (as well as `/health` and `/metrics`).

```bash
./build/roq-serve \
  --model /mnt/models/roq/deepseek-v4.1-flash-v4-turbo.roq \
  --tokenizer /mnt/models/DeepSeek-V4.1-Flash-1214 \
  --name roq-deepseek-v4.1-flash-v4-turbo \
  --host 0.0.0.0 --port 8080 \
  --tp 2 --ctx 1048576 --max-batch 16 \
  --api-key "sk-your-local-key"
```

Query the running server with any OpenAI SDK or `curl`:

```bash
curl http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-your-local-key" \
  -d '{
    "model": "roq-deepseek-v4.1-flash-v4-turbo",
    "messages": [{"role": "user", "content": "Write a minimal HTTP health-check server in Rust."}],
    "max_tokens": 512,
    "temperature": 0.0
  }'

# Live server metrics & VRAM/cache/MTP telemetry
curl http://127.0.0.1:8080/health
```

Key `roq-serve` flags: `--model <file.roq>`, `--bf16-ref <dir>`, `--tokenizer <path>`, `--name <served-id>`, `--host <ip>`, `--port <port>`, `--tp <1|2>`, `--ctx <tokens>`, `--kv <bf16|fp8|kv4|kv3|kv2>`, `--max-batch <1..64>`, `--max-tokens <default>`, `--mtp [1..31]` / `--mtp-steps <k>` / `--draft-from <dir>` / `--no-mtp`, `--prefix-cache-slots <n>` / `--no-prefix-cache`, `--vision-from <safetensors-dir>`, `--no-vision`, `--thinking`, `--api-key <key>` / `--api-key-file <path>`. When a `.roq` file does not embed vision weights, `roq-serve` automatically attaches `ROQ-FP8M` vision weights from `--vision-from` or the `--tokenizer` SafeTensors directory (unless `--no-vision` is passed) and reports `"has_vision"`, `"has_audio"`, and `"has_audio_out"` in `/health` and `/metrics`. On `LFM3-Omni-2B`, passing `"modalities": ["text", "audio"]` returns a synthesized 24 kHz base64 WAV inside `choices[0].message.audio` alongside the transcript, and `input_audio` content parts feed directly into the 17L audio encoder. Press `Ctrl+C` (or send `SIGTERM`) for clean shutdown and immediate GPU VRAM release.

### 3. Turnkey Launcher Scripts (`scripts/`)

Ready-to-use launcher scripts automatically resolve `build/roq-serve` relative to the repository root (with zero hardcoded local paths; override with `BIN`, `ROQ_DIR`, `MODEL`, or `TOKENIZER`) and wrap `roq-serve` with per-model defaults (full `1,048,576` context, optimal KV codec, and model IDs):

```bash
# Tencent Hy4.1-flash (220B-A12B · 100% Pure VRAM on 2x R9700 + zero-VRAM mmap Engram + 27L ViT · 1M ctx)
./scripts/run-roq-hy4.1-flash.sh [v4-turbo|v4-pro|v4-ultra]

# DeepSeek-V4.1-Flash-1214 (544B · VRAM + Zero-Copy Pinned GTT · 1M ctx)
./scripts/run-roq-deepseek-v4-flash.sh --tier v4-turbo --port 8080   # recommended quality (250.14 GB)
./scripts/run-roq-deepseek-v4-flash.sh --tier v4-ultra --port 8080   # fastest, 100% VRAM+GTT (213.53 GB)

# Mistral-5 Flash 422B-A24B (defaults to Pure-VRAM ROQ-Ultra: 57.73 GB, 0 GB RAM, 1M ctx)
./scripts/run-roq-mistral5-422b.sh [ultra|turbo|pro] [256k|512k|1m]

# Muse-Glimmer-1.5-30B (ROQ v4 defaults to v4-turbo + DFlash-2 Block-16 k=15 if assistant dir exists; supports tp1 & tp2)
./scripts/run-roq-muse-glimmer-30b.sh [v4-ultra|v4-turbo|v4-pro] [256k|512k|1m] [tp1|tp2]

# Mistral-5 Nano 95B-A7B (defaults to max, MTP_STEPS=2; set MTP_STEPS=3 for peak greedy speed)
./scripts/run-roq-mistral5-95b.sh [ultra|turbo|pro|max|v4-ultra|v4-turbo|v4-pro] [256k|512k|1m] [tp1|tp2]

# Inkling-2-Mini (26B Looped MoE — all 4 tiers support tp1 & tp2)
./scripts/run-roq-inkling2-mini.sh [ultra|turbo|pro|max] [256k|512k|1m] [tp1|tp2]

# Qwen4-35B-A3B (with MTP-3 & Vision)
./scripts/run-roq-qwen4-35b.sh [ultra|turbo|pro|max] [256k|512k|1m] [tp1|tp2]

# LiquidAI LFM3-Omni-2B (Vision + Video + Audio-In + 24 kHz Speech-Out, 1.66 GB v4-pro)
./scripts/run-roq-lfm3-omni.sh [v4-pro|v4-turbo|v4-ultra|v4-nano|max|turbo] [256k|512k|1m] [tp1|tp2]

# LiquidAI LFM2 / LFM2.5 (Dense 1.2B/2.6B, SigLIP2 VL 3B, or 32E/64E MoE 8B-A1B/24B-A2B)
./scripts/run-roq-lfm2.sh [v4-pro|v4-turbo|v4-ultra|v4-nano|max] [256k|512k|1m] [tp1|tp2]
```

Pass `--help` to any script to view all supported environment variables (`BIN`, `ROQ_DIR`, `MODEL`, `TOKENIZER`, `PORT`, `HOST`, `KV`, `MTP_STEPS`, `API_KEY`, etc.).

---

## Benchmarks

All head-to-head benchmark tables, raw evaluation logs, per-task JSON results, and visual SVG charts comparing every ROQ tier directly against official unquantized/native checkpoints — covering **HumanEval, GSM8K, MMLU-Pro, GPQA-Diamond, AIME 2025, Agent Tool-Calling, exact full-vocabulary multi-domain KL / Top-1 / Top-5 / `%ΔPPL`, batched throughput, and live `256K → 1,048,576` (1M) context verification** — are maintained in the **`benchmarks/`** directory:

- **[Benchmarks Index & Visual Graphs](benchmarks/README.md)**
- **[Continuous-Batched Speculative Decoding Report (`B = 1..8`, Greedy & Stochastic)](benchmarks/batched_speculative.md)**
- **[Fast Weight Loader Report (`io_uring` `O_DIRECT` + `cachestat` Cold/Warm Load Speedups)](benchmarks/fast_io_loader.md)**
- **[LiquidAI LFM3-Omni-2B Report (Text + Vision/Video + Audio In/Out)](benchmarks/lfm3_omni_2b_results.md)**
- **[LiquidAI LFM2 / LFM2.5 Family Report (1.2B Dense, 3B SigLIP2 VL, 8B-A1B 32E MoE)](benchmarks/lfm2_results.md)**
- **[DeepSeek-V4.1-Flash-1214 Report (`544B`)](benchmarks/deepseek_v41_flash_results.md)**
- **[Mistral-5 Flash 422B-A24B Report](benchmarks/mistral5_flash_422b_results.md)**
- **[Muse-Glimmer-1.5-30B Report (ROQ v4)](benchmarks/muse_glimmer_30b_results.md)** · **[DFlash-2 Block-16 Speculative Decoding Report](benchmarks/muse_glimmer_dflash2.md)**
- **[Mistral-5 Nano 95B-A7B Report](benchmarks/mistral5_nano_95b_results.md)**
- **[Inkling-2-Mini Report (`26B` Looped MoE)](benchmarks/inkling2_mini_results.md)**
- **[Qwen4-35B-A3B Report](benchmarks/qwen4_35b_a3b_results.md)**

To reproduce benchmarks locally on your own hardware, see the commands in [benchmarks/README.md](benchmarks/README.md) (`./build/roq-bench` and `python3 tools/eval_suite.py`).

---

## Repository Layout

```text
├── CMakeLists.txt             # C++20 / HIP gfx1201 build & CTest configuration
├── include/roq/               # Public headers: codecs, .roq container, kernels, runtime, registry
├── src/
│   ├── common/                # .roq I/O, io_uring/cachestat fast loader, SafeTensors reader, codebooks, model config parsers
│   ├── kernels/               # AMD RDNA 4 Wave32 HIP kernels (FWHT, ROQ-FT/QT/L2-L4, WMMA, MoE, P2P)
│   ├── quantizer/             # Multi-GPU quantizers, Wave32 trellis/LDLQ encoders, Hessian/KL calibrator
│   ├── engine/                # ModelRegistry, per-architecture loaders & executors, tokenizers, CLI & server
│   └── bench/                 # roq-bench (KL/PPL, 1M context stress, batching) & kernel microbenchmarks
├── scripts/                   # Turnkey OpenAI API server launcher scripts per model family
├── tools/                     # Capability benchmark runner (eval_suite.py) & SVG chart generator
├── tests/                     # 14 CTest GPU/CPU unit tests (codecs, fast I/O, media, multimodal vision, all 8 architecture ops, P2P, registry)
├── third_party/               # Vendored third-party headers (with original licenses preserved)
├── benchmarks/                # Full per-model benchmark reports, raw logs, JSONs, and SVG charts
├── LICENSE                    # Apache License, Version 2.0
├── NOTICE                     # Copyright & third-party attribution notices
├── CONTRIBUTING.md            # Contribution guidelines & gfx1201 SCR=0B kernel checklist
├── SECURITY.md                # Vulnerability disclosure policy & deployment hardening
├── CHANGELOG.md               # Release and development milestone history
├── AGENTS.md                  # Engineering & verification reference for coding agents
└── CODE_OF_CONDUCT.md         # Contributor Covenant Code of Conduct
```

---

## Contributing & Project Policies

- **[Contributing Guide](CONTRIBUTING.md)** — Build setup, AMD `gfx1201` zero-spill (`SCR=0B`) kernel audit workflow, and how to add new model plug-ins.
- **[Security Policy](SECURITY.md)** — Private vulnerability reporting channels, security scope, and `roq-serve` hardening recommendations.
- **[Changelog](CHANGELOG.md)** — Full history of features, architectures, codecs, and kernel optimizations.
- **[Agent Guide](AGENTS.md)** — Quick-reference commands, repository layout, and invariants for automated coding agents.
- **[Code of Conduct](CODE_OF_CONDUCT.md)** — Community standards and enforcement.

---

## License

Copyright © 2026 Will Mather.

ROQ (ROCm-Optimal Quantization & Inference Engine) is licensed under the Apache License, Version 2.0.

See the [LICENSE](LICENSE) and [NOTICE](NOTICE) files for full details.

Third-party components retain their respective licenses and copyright notices. Models and model weights used with ROQ remain subject to their original licensing terms.

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
