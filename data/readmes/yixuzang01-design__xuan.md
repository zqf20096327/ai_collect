# xuan (宣) — Native C++20 / HIP MiniMax-H3 Engine for RDNA4 (`gfx1201`)

**xuan** (*Xuan paper*, 宣纸 — traditional Chinese fine-art paper) is a standalone, zero-Python, pure native **C++20 / HIP** inference engine for **MiniMax-H3** built from scratch for single-GPU **AMD Radeon AI PRO R9700 32GB** (RDNA4 / `gfx1201`).

> **Architecture Note**: This is **not** a fork or CUDA-compatibility port. It contains zero `compat/rocm`, zero CUTLASS, zero CUDA macro wrappers, and zero BUSL-1.1 source code. All performance-critical GPU kernels are hand-written natively for RDNA4 Wave32 (`-mno-wavefrontsize64`) using `gfx1201` `v_wmma` intrinsics.

---

## Key Features

- **Zero Python Runtime**: Single native LTO binaries — `h3_cli` (~4.4 MB), `h3_server` (~4.4 MB HTTP FIFO queue server with optional `--resident-dit`), and `r9700_doctor` (environment & model self-check).
- **100% Lossless Pipeline (Zero INT4 / Zero AdaLN Pruning)**:
  - Runs the full unpruned 34.04 GB `minimax_h3_ref2va_int8_convrot` 50-layer DiT with precomputed exact BF16 AdaLN tables (`396.8 MiB` for 20 steps, `0.00 ms` AdaLN GEMV / PCIe H2D stall inside the denoising loop).
  - Hard-rejects `int4` / `w4a8` / `awq` / `gptq` and pruned `[96768, 8]` weights at discovery and validation time.
- **Native RDNA4 `gfx1201` Wave32 Assembly Gates**:
  - Every compiled `.co` kernel is audited against strict hardware invariants: `wavefront_size == 32`, `vgpr_spill_count == 0`, `sgpr_spill_count == 0`, `private_segment_fixed_size == 0`, `ds_bpermute == 0`, `global_inv == 0`.
  - Current `v0.3.1` LTO build (`ROCm 10.2.0 / AMD Clang 24`): **23 production `.co` files · 287 GPU kernels · 1,648 `v_wmma` instructions · 0 violations**.
- **Runtime BF16 Low-Rank LoRA Bypass & Spark Modality Hardening (`v0.3.1`)**:
  - Low-rank / non-Turbo LoRAs (`rank <= 32` and `!is_turbo`) execute via an exact **runtime BF16 low-rank bypass** (`y += sum_i scale_i * ((x @ A_i^T) @ B_i^T)`) on top of untouched offline INT8 ConvRot base weights, eliminating `4.95x–7.41x` INT8 stochastic-rounding fold noise (`blocks.0.out_proj`: `relL2 6.4253 -> 0.0023`, `cos 0.1523 -> 0.999997`; 50-layer 3-LoRA PyTorch parity `cos=0.999662, relL2=0.02602`) while keeping 128-rank Turbo LoRAs on the high-speed inplace INT8 fold path and preserving `VRAM-GATE delta_mib == 0` across Two-Pass `reconfigure_loras`.
  - Note on ComfyUI recipe scaling: ComfyUI's `LoraLoaderModelOnly` adds rank-16 deltas into BF16-dequantized weights (`weight += bf16(delta)`), which silently truncates ~50%–62% of small LoRA entries (`eff_gain ≈ 0.38–0.50`). Because `xuan v0.3.1` computes exact mathematical LoRA contributions (`eff_gain = 1.00`), aggressive multi-LoRA stacks tuned on ComfyUI should be scaled by `~0.4x–0.5x` when ported to `xuan`.
  - Hardened Spark sparse attention (`k_target` decoupled from conditioning sink blocks, non-64-aligned audio/video boundary split to prevent cross-modal sink mixing), restored RDNA4 Pass1→Pass2 global store sync (`s_wait_storecnt`) in `h3_lora_fold.hip`, fixed `token_refiner` `d_delta` zero-init & `hipBLASLt` `CachedAlgoEntry` keys, accelerated `K=16` GEMM fallback, and added `F16/I32/I64` `.alpha` + `.dora_scale` rejection + `convrot_groupsize` metadata detection.
- **Native GPU Fun-ControlNet Union 2.0 (`v0.3.0`)**:
  - Directly loads the real 12.62 GiB (`124`-tensor) `MiniMax-H3-Fun-Controlnet-Union-2.0-comfy.safetensors` checkpoint with active-step AdaLN precomputation (`38.76 MiB`) and double-buffered 1-block PCIe Gen5 async streaming (`0.000 ms/block` exposed H2D stall), supporting `depth` / `canny` / `pose` / `tile` / `inpaint` and `--control-end 0.40` mid-schedule release.
- **Native Ultra-Long 1088p Two-Pass (Zero Layer Offload + DiT Residency)**:
  - Zero-copy `1.00×` Q-chunked QKV (`32,768` balanced chunks), 12-thread `PipelinedWeightStreamer`, `Qwen3VLPromptCache`, **Two-Pass `B1 → C → B2` `20.3 GiB` DiT residency** (zero DiT reload across Stage C), GPU-direct `u8` RGB + async `StreamingMp4Muxer`, and opt-in Track B sparse flags (`--spark-topk-schedule`, `--spark-layer-mask-reuse`, off by default).
  - Runs **10.1s (`243f`)** and **15.1s (`362f`)** 1920×1088 Two-Pass **100% resident in 32GB VRAM (`27.2–27.9 GiB` peak, zero OOM, zero offload, `vmm_post_free = 0 MiB`, `Swap = 0`, `PF_DELTA = 0`)**.

---

## Verified Benchmarks (Single R9700 32GB · 210W Silent Power Cap)

Measured on Ryzen 7 9700X + 64GB DDR5-6000 + AMD Radeon AI PRO R9700 32GB (locked at **210W** silent cap, vs 300W stock, `Swap = 0`), **Ubuntu 26.04.1 LTS (Linux 7.0)**, **ROCm 10.2.0 (HIP 7.17.26434, AMD Clang 24.0.0)**, `--offload-arch=gfx1201 -O3 -mno-wavefrontsize64 -std=c++20` (`-ffp-contract=off` scoped strictly to BF16-emulation reference TUs).

### Core Operator & Single-Stage Benchmarks

| Component / Workload | Weight Precision | v0.2 (`210W`) | **v0.3 (`210W`)** | Speedup / Delta | Parity / Gate |
|---|---|---|---|---|---|
| **4-GEMM INT8 WMMA (`S=21,504` / `77,824`)** | INT8 ConvRot | `73.68` / `268.60 ms` (`224.9` / `223.3 TOPS`) | **`71.25` / `258.79 ms`** (**`232.6` / `231.8 TOPS`**) | **+3.4%–3.8% TOPS** | `relL2 = 0.0` vs Exact I8 |
| **50L DiT · 544p (`S=21,504`, 20 steps: `4D+16S`)** | INT8 ConvRot (unpruned) | `131.87 s` (Spark `118.78 ms/L`) | **`125.44 s`** (est., Spark **`112.38 ms/L`**) | **`2.05×`** vs ComfyUI (`-5.4%` Spark) | `cos=0.99996`, `PF=0` |
| **50L DiT · 1088p (`S=77,824`, 4 steps: `1D+3S`)** | INT8 ConvRot (unpruned) | `163.92 s` (Spark `612.58 ms/L`) | **`158.80 s`** (est., Spark **`585.32 ms/L`**) | **`1.60×`** vs ComfyUI (`-4.5%` Spark) | `relL2 = 0` Graph==Eager |
| **Fun-ControlNet Union 2.0 (10-blk, `S=23,168`)** | BF16 streamed (`12.62 GiB`) | N/A | Dense **`307.29`** / Spark **`247.74 ms/blk`** | **`0.000 ms/blk`** exposed H2D stall | `VRAM 4.9 GiB`, `audio=0` |
| **3D Latent Upscaler (544p → 1088p 2×, 124f)** | BF16 | `2,282.2 ms` | **`2,226.7 ms`** | **`2.51×`** vs PyTorch `5.58 s` | `PSNR=59.71 dB`, `PF=0` |
| **ViT3D Video VAE Decode (544p / 1088p, 124f)** | INT8 ConvRot | `7.51 s` / `30.51 s` | **`7.33 s` / `29.47 s`** | **`-1.05 s`** on 1088p + async `u8` mux | `PSNR=55.82 / 57.41 dB` |
| **BigVGAN Audio VAE Decode (32kHz stereo)** | FP32 | `266.9 ms` | **`258.9 ms`** | **`-3.0%`** | `PSNR=125.69 dB`, `PF=0` |
| **Qwen3-VL 32B Stage A (3 refs, 4788×5120)** | INT8 ConvRot | `3,105 ms` | **`2,903 ms`** (`0.10 s` PromptCache hit) | **`-6.5%`** (`post_free +29.9 MiB`) | `cos=0.99923`, `relL2=0.0396` |

### 100% Identical-Contract Long-Duration E2E Benchmarks (`h3_cli` vs ComfyUI 0.49.0 Spark)

Strict apples-to-apples serial runs on the same **R9700 32GB (210W cap)** using identical weights (`minimax_h3_ref2va_int8_convrot` 34.04 GB unpruned + `minimax_h3_video_vae_int8_convrot` + `minimax_h3_audio_vae_fp32`), identical prompt, `seed=20261220` (`pass2_seed=20261220`), `euler / simple`, `cfg=1.0`, `shift_v=12.0`, `shift_a=3.0`, `spark_topk=0.20`, `reuse_kv=0`, and matched Dense/Spark step splits (`ComfyUI 0.49.0` + `torch 2.13.0+rocm10.0.0` + `comfy-kitchen 0.2.44` + `comfy-aimdo 0.6.2` + `SageAttention 2.2.0` + `BlockSparseAttention spark-attn 20%`).

| Case | Workload (`seed=20261220`) | ComfyUI 0.49.0 Spark | `xuan v0.2` | **`xuan v0.3`** | `v0.3` vs ComfyUI / `v0.2` | Peak VRAM / Post-Free / PF |
|---|---|---|---|---|---|---|
| **Case 0** | `960×544` · `39f` (`1.6s`) · `8` steps (`5D+3S`, Turbo) | `105.74 s` *(Sage NaN)* | `41.93 s` *(warm)* | **`36.95 s`** *(Hit; Cold `52.75 s`)* | **`-11.9%`** vs v0.2 (`A=0.10 s`) | `21.3 GiB` / `0 MiB` / `0` |
| **Case 1** | `960×544` · `243f` (`10.1s`) · `20` steps (`5D+15S`) | `576.27 s` (`9m 36s`) | `351.55 s` | **`333.78 s`** (`B1 302.2 s, D 16.9 s`) | **`1.73×`** / **`-5.1%`** | `25.4 GiB` / `0 MiB` / `0` |
| **Case 2** | `960×544` · `362f` (`15.1s`) · `20` steps (`5D+15S`) | `999.03 s` (`16m 39s`) | `585.44 s` | **`556.35 s`** (`B1 517.1 s, D 24.5 s`) | **`1.80×`** / **`-5.0%`** | `26.2 GiB` / `0 MiB` / `0` |
| **Case 3 (Two-Pass)** | `1920×1088` · `243f` (`10.1s`) · `20(5D+15S)+4(0D+4S)` | `1,447.32 s` (`24m 07s`) | `827.03 s` | **`713.03 s`** *(Track B: **`676.31 s`**)* | **`2.03×`** (`2.14×` B) / **`-13.8%`** | `27.2 GiB` / `0 MiB` / `0` |
| **Case 4 (Two-Pass)** | `1920×1088` · `362f` (`15.1s`) · `20(5D+15S)+4(0D+4S)` | `2,536.74 s` (`42m 17s`) | `1,418.14 s` | **`1,265.65 s`** (`B2 635.3 s, D 90.3 s`) | **`2.00×`** / **`-10.8%`** | `27.9 GiB` / `0 MiB` / `0` |
| **`S20R23` ControlNet** | `1920×1088` · `124f` · `25+4` · Union 2.0 Depth (`end=0.40`) | — | N/A | **`512.70 s`** (`8m 33s`, 2 LoRAs + 3 refs) | **New in v0.3** (`0 ms` H2D stall) | `28.2 GiB` / `0 MiB` / `0` |

---

## Feature Parity Status

- **Verified E2E on R9700 (7 / 7 Production Capabilities)**:
  - `T2VA` (text-to-video+audio, verified up to `362f` / `15.1s`)
  - `Ref2VA` (multi-image character/scene reference)
  - `Two-Pass 544p → 3D Upscaler → 1088p` (4-step Turbo LoRA + `--lock-audio`, **`20.3 GiB` DiT zero-reload residency**, verified up to **`362f` / `15.1s` 1920×1088** zero-offload)
  - `FL2VA` (first/last frame + keyframe guides)
  - `RV2V` (multi-frame reference video + `--ref-video-audio {auto,0,1}` — unbiased stochastic rounding in `h3_lora_fold.hip` + Spark conditioning sinks)
  - `Audio-Anchored Lipsync` (external 32kHz voiceover + `--lock-audio`)
  - `Fun-ControlNet Union 2.0` (`src/models/h3/h3_controlnet_gpu.*`, `h3_controlnet_prep.*`): Native GPU 12.62 GiB checkpoint streaming (`depth`/`canny`/`pose`/`tile`/`inpaint`, `--control-start`/`--control-end`), E2E verified on 1088p 124f Blender-depth 2P combat (`512.70 s`, `PF_DELTA=0`, `vmm_post_free=0 MiB`).
- **Opt-In Track B Sparse Options (Off by Default)**:
  - `--spark-topk-schedule`, `--pass2-spark-topk-schedule`, `--spark-layer-mask-reuse {1,2}`: Pure sparse attention acceleration (`2.14×` vs ComfyUI on Case 3, `25.96 dB` PSNR vs Track A); never uses step-skipping caches.
  - `--reuse-kv`: Experimental approximate static-prefix KV reuse (disabled by default; automatically disabled when `cfg > 1.0`).
- **Early Experimental / Unmerged Tier-2 Module**:
  - `MiniMax-H3-Image` (`src/codecs/image_vae/h3_image_vae*`): **Early experimental standalone VAE** (15 native `gfx1201` kernels 0-spill; VMM & CPU reference patched, pending DiT `adaln_t_table`/`_pdd_head` wiring and GPU E2E verification).
- **Known Notes**:
  - **`test_qwen3vl_gpu` legacy `relL2 < 0.03` threshold on ROCm 10.2.0**: Upgrading to ROCm 10.2.0 speeds up Qwen3-VL 32B by `2.72×` (`8.46 s → 3.10 s`, vision `5.4×`) with `4786 / 4788` tokens at `cos = 0.99976 / relL2 = 0.0218`, while 2 extreme vision attention-sink tokens (`tok=73, 1403` channel `731`) lift aggregate `relL2` to `0.0435` (`cos = 0.99907`, `PSNR = 94.77 dB`), tripping the legacy ROCm 7.2 `< 0.03` unit-test threshold without affecting E2E visual quality.

---

## Build & Quick Start

### Prerequisites
- AMD Radeon RDNA4 (`gfx1201`, e.g., Radeon AI PRO R9700 32GB)
- ROCm 7.2+ or **ROCm 10.2.0** (recommended, `${ROCM_PATH}/bin/hipcc` & `${ROCM_PATH}/llvm/bin/clang++`)
- CMake >= 3.24, Ninja, `ffmpeg` / `ffprobe`
- MiniMax-H3 safetensors weights & Qwen2.5 BPE tokenizer files

### Environment Variables
All default paths are configurable via environment variables (`include/r9700/paths.hpp`). When unset, they fall back to standard `~/ComfyUI/...` locations (or `./models`, `./tokenizer/qwen25_tokenizer`, `./input` if `HOME` is unset):

```bash
export ROCM_PATH=/opt/rocm                            # ROCm toolchain root (default: /opt/rocm)
export H3_MODELS_DIR=/path/to/models                  # fallback: ~/ComfyUI/models
export H3_TOKENIZER_DIR=/path/to/qwen25_tokenizer     # fallback: <models_dir>/tokenizer or ~/ComfyUI/comfy/text_encoders/qwen25_tokenizer
export H3_INPUT_DIR=/path/to/input                    # allowed media root for h3_server & ref tests (fallback: ~/ComfyUI/input)
export H3_SCRATCH_DIR=/tmp/xuan_scratch               # temporary test/cond scratch root (fallback: $TMPDIR or /tmp)
export H3_PYTHON=python3                              # optional Python executable for offline PyTorch parity oracle tests
```

### Configure & Build
```bash
# Fast development build (LTO off)
cmake -S . -B build -G Ninja -DR9700_ENABLE_LTO=OFF
ninja -C build -j14 h3_cli h3_server r9700_doctor

# Release LTO build
cmake -S . -B build_lto -G Ninja -DR9700_ENABLE_LTO=ON
ninja -C build_lto -j14 h3_cli h3_server r9700_doctor

# Verify toolchain, GPU sysfs, and lossless model headers
HIP_VISIBLE_DEVICES=0 ROCR_VISIBLE_DEVICES=0 ./build_lto/r9700_doctor
```

### Run `h3_cli` & `h3_server`
```bash
# Dry-run execution plan (pure CPU, no GPU required)
HIP_VISIBLE_DEVICES= ROCR_VISIBLE_DEVICES= CUDA_VISIBLE_DEVICES= \
  ./build_lto/h3_cli render --mode t2va --width 960 --height 544 --frames 39 --plan-only --json \
  --prompt "A traditional wooden warship cutting through golden ocean mist at sunrise."

# Live render on R9700 (writes out_t2va.mp4 and out_t2va.mp4.manifest.json)
HIP_VISIBLE_DEVICES=0 ROCR_VISIBLE_DEVICES=0 ./build_lto/h3_cli render \
  --mode t2va --width 960 --height 544 --frames 39 --steps 8 --dense-steps 2 --seed 42 \
  --models-dir "$H3_MODELS_DIR" --tokenizer-dir "$H3_TOKENIZER_DIR" \
  --lora "$H3_MODELS_DIR/loras/minimax_h3_ref2v_turbo_8step_v1.1_768p_comfyui_bf16.safetensors:1.0" \
  --prompt "A traditional wooden warship cutting through golden ocean mist at sunrise." \
  --out out_t2va.mp4

# Standalone HTTP single-queue server
HIP_VISIBLE_DEVICES=0 ROCR_VISIBLE_DEVICES=0 ./build_lto/h3_server \
  --host 127.0.0.1 --port 8799 --models-dir "$H3_MODELS_DIR" --tokenizer-dir "$H3_TOKENIZER_DIR"
```

### Run Pure-CPU Unit Tests
Pure-CPU tests run without `/dev/kfd` or GPU access. Real-checkpoint (~80 GB) and optional PyTorch oracle checks automatically `[SKIP]` on clean clones unless `H3_REQUIRE_REAL_MODELS=1` is set:

```bash
ninja -C build -j14
for t in build/test_*_cpu; do
  HIP_VISIBLE_DEVICES= ROCR_VISIBLE_DEVICES= CUDA_VISIBLE_DEVICES= "$t"
done
HIP_VISIBLE_DEVICES= ROCR_VISIBLE_DEVICES= CUDA_VISIBLE_DEVICES= ./build/h3_server --self-test
```

---

## Repository Layout

- `include/r9700/` — Runtime types, safetensors mmap/writer, arenas, HIP VMM pool, kernel interfaces, portable path helpers (`paths.hpp`)
- `src/kernels/` — Native `gfx1201` Wave32 WMMA kernels (INT8 GEMM/GEMV, ConvRot/Hadamard, Dense & Spark Attention, RMSNorm+RoPE, hipBLASLt wrapper)
- `src/models/h3/` — MiniMax-H3 50L DiT, precomputed AdaLN, Turbo LoRA fold, full-mode planner/runtime, native GPU Fun-ControlNet Union 2.0 (`h3_controlnet_gpu`, `h3_controlnet_prep`)
- `src/codecs/` — Qwen3-VL 32B INT8 encoder + BPE tokenizer, ViT3D Video VAE (encode/decode), BigVGAN Audio VAE (encode/decode), 3D Latent Upscaler, early experimental H3-Image VAE (`h3_image_vae`)
- `src/app/` — `h3_cli`, `h3_server`, `r9700_doctor`, two-pass orchestrator, release manifest
- `benches/` — Operator & single-layer HIP Graph microbenchmarks
- `tests/` — Pure-CPU unit tests, GPU parity/VRAM gates, PyTorch reference oracle scripts

---

## License

Licensed under the **Apache License, Version 2.0**. See [LICENSE](LICENSE) for the full text.
