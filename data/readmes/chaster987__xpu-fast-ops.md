# xpu-fast-ops

**Image generation and LoKr training for Intel Arc GPUs, with a focus on integrated graphics and shared memory.**

[Windows download](https://github.com/chaster987/xpu-fast-ops/releases/tag/v0.5.0) · [中文快速上手](docs/zh.md) · [Quick start](#quick-start) · [MOSS samples](#moss-image-5b-benchmarks) · [LoKr training](docs/convrot_lokr.md) · [Changelog](docs/releases.md)

Run **MOSS-Image 5B** and **Krea 2 12B** from the command line, or use the INT8 backend in **ComfyUI**. The standalone MOSS trainer freezes the quantized base and trains a small LoKr adapter. Load it alongside an online LoRA at inference time.

![Krea 2 sample of a passenger with a soda by a seaside train window](docs/images/hero-seaside-train.jpg)

*Test platform · Intel Arc B390 integrated GPU (Xe3) · 32 GB shared system memory · Windows 11 · PyTorch XPU*

| Workload | B390 result | What the timer covers |
| --- | --- | --- |
| [MOSS-Image 5B](#moss-image-5b-benchmarks) · 1024×1024 · 6 steps · DMD LoRA 0.7 · CFG 1 | **7.67 s** | One example, 7.13 s denoising and 543 ms BF16 VAE. Loading, prompt encoding and file I/O excluded. |
| [Krea 2 12B](docs/P1-B390.md) · 1536×1024 · 6 steps · seed 682 | **48.29 s first / 27.04 s repeat** | First process start through PNG save, then a warm request with cached text. |
| [MOSS LoKr training](benchmarks/convrot_lokr_b390_colab.json) · 512×512 · BF16 · 10 steps | **6.05 GiB peak · 5.46 s/step** | Peak XPU allocation during training. Step 1 took 14.04 s. The rate covers steps 2–10. |

The Windows binary targets **B390 (ptl-h), CPython 3.11 x64 and PyTorch 2.16.0+xpu**. For other Arc devices, build for the correct target and [report your results](#report-a-result--acknowledgments). The table covers B390 only.

<a id="convrot-online-lora-on-intel-xpu"></a>

## ConvRot Online LoRA & LoKr on Intel XPU

**Which LoRA projections can safely use INT8?** [LoRA Precision Lab](https://github.com/chaster987/lora-precision-lab) provides an offline replay of a four-adapter Krea 2 experiment on Arc B390. Rebuild the precision choices with the Python standard library and compare the [six paired renders](https://github.com/chaster987/lora-precision-lab/blob/main/docs/pairs.md). The experiment leaves this backend’s defaults unchanged.

**[ConvRot online LoRA](src/xpu_fast_ops/convrot_lora.py)** shares the rotated INT8 input and its row scales between the backbone and the adapter. The [MOSS-Image implementation](src/xpu_fast_ops/moss/dit.py) runs the down-projection through oneDNN W8A8 and accumulates the BF16 up-projection in place with `addmm_`. This keeps the base weights unchanged and avoids a second full-width, unrotated BF16 input.

For an orthogonal block transform $H$, the unquantized update satisfies

$$X A^T B^T = (X H)(A H)^T B^T, \qquad H H^T = I.$$

We rotate $A$ once at load time and quantize its rows. Quantization and BF16 rounding still introduce error. MOSS packs Q/K/V and runs four down-projection GEMMs per block across 42 blocks. Other models need matching rotation groups, layouts and integration.

Related implementations include [RunningHub's H3 INT8 pipeline](https://github.com/RH-RunningHub/RH-H3-Infinite/blob/a277e845b2b7441b8648207495296f6715dd2298/kernels/h3_native/h3_int8_pipeline.cu#L95-L102), which also quantizes the rank-space projection, and [Unsloth Studio's expanded INT8 columns](https://github.com/unslothai/unsloth/pull/26434). Our Intel XPU path keeps the rank-space result and the up-projection in BF16 and preserves the backbone's matrix layout.

### ConvRot-aligned LoKr

[Online LoKr](src/xpu_fast_ops/convrot_lokr.py) applies a Kronecker adapter without materializing the full weight update. The [MOSS trainer](scripts/train_moss_lokr.py) uses PyTorch AdamW and activation checkpointing. It trains 2.79 million parameters with the default `convrot_f12` preset.

- **On B390**, a 42-layer adapter microbenchmark took 298.7 ms at factor 12 and 937.1 ms at factor 16. In a separate six-step, 1024×1024 run, denoising took 9.15 s with DMD LoRA alone, 11.91 s with LoKr f12 added and 16.39 s with LoKr f16 added.
- **On a Colab T4**, the 120-step f12 checkpoint gave 1.03% relative error on the isolated adapter update with online LoKr and 101.4% with INT8 merging. The B390 training run above is a ten-step smoke test.

[Method and comparisons](docs/convrot_lokr.md) · [Recorded measurements](benchmarks/convrot_lokr_b390_colab.json)

---

## Core Engineering Innovations

| Area | Problem in Existing XPU Stack | What `xpu-fast-ops` Builds & Proves |
| :--- | :--- | :--- |
| **1. Native SYCL 2020 + Intel oneDNN v3.11.2** | PyTorch XPU eager INT8/ConvRot suffers huge DRAM round-trips, `bfloat16` SPIR-V missing ops, and `4×` slower transposed-copy GEMMs. | **2 KB Ping-Pong SLM** fused SYCL kernels (`rht256_quant`, `rmsnorm_adaln_rht256`, `swiglu_rht256`, `situ_rht256`, zero-copy 4D `rht256_bhm_quant` & `sigmoid_gate_bhm`, `64×64` SLM `transpose_2d_i8`, NHWC BF16 VAE RMSNorm+SiLU) + cached `dnnl::stream` `s8→bf16` post-ops hitting **`104–107 TOPS` (87–89% of Arc B390's 120 TOPS peak)** and **`119×` faster AOT startup**. |
| **2. Triton-XPU Per-Block INT8 `SageAttention`** | oneDNN BF16 SDPA dominates long-sequence DiT steps (`1536×1024`, `M=6232`). | Custom Xe2/Xe3 `tl.make_tensor_descriptor` + `grf_mode="256"` INT8 `SageAttention` paired with fused SYCL `QK-Norm + 3/4-Axis RoPE + exact FP32 K-Mean Smooth + Per-Block INT8`, reaching **`44–50.4 TFLOPs` (`1.56×–1.88×` vs oneDNN SDPA)** with zero-sync outlier auto-guard (`34.74 dB` PSNR on Krea 2). |
| **3. ConvRot online LoRA** | Requantizing a merged adapter can obscure small updates. | Share the backbone’s rotated INT8 codes and scales, then accumulate the adapter with a BF16 up-projection. |
| **4. 32 GB UMA Systems Engineering** | Windows WDDM cold `mmap` stalls (`0.82 GB/s`) and 32 GB UMA commit pressure trigger pagefile thrashing and GPU clock throttling. | `FastPinnedSafetensorsReader` (**`52.5 GB/s`** pinned DMA, `3.17×` cold NVMe), dynamic resident/streaming `Krea2UMAEngine`, **layer-streaming `Qwen3.5-9B` hybrid GatedDeltaNet (`~0.3 GiB` peak XPU)** with subprocess RAM reclamation & permanent negative-prompt cache, Chebyshev **Spectrum** forecasting (`1.87×` on undistilled 25-step CFG=3), and **`16.7×` faster `channels_last` BF16 `FLUX.2` VAE** (`9.39 s → 0.56 s`, `48.05 dB` PSNR vs FP32). |

---

## Upstream and Ecosystem Impact

- **Upstream `Comfy-Org/comfy-kitchen` PR [#443](https://github.com/Comfy-Org/comfy-kitchen/pull/443)**: Proposed a fix for a `4.12×` INT8 GEMM layout regression (`qweight.t().contiguous()` vs zero-copy `qweight.t()` view) affecting both NVIDIA cuBLASLt IMMA (`35.4 vs 8.6 TOPS`) and Intel oneDNN `format_tag::ba`. Standalone 30-line reproducer in [`scripts/repro_4x_tn_layout_bug.py`](scripts/repro_4x_tn_layout_bug.py).
- **Drop-In ComfyUI / `comfy-kitchen` Backend**: Covers **100% of `comfy-kitchen`'s 5 `input_act` modes** (`none`, `gelu_tanh`, `swiglu`, `situ`, `rms_norm`) with version-resilient `FunctionConstraints`, clean fallback to `ComfyUI-OmniXPU` / `triton` / `eager`, and full backward compatibility with former `krea2_intel_xpu` imports & `KREA2_XPU_*` env vars.
- **Companion Xe3 ESIMD Hardware Lab**: [`chaster987/krea2-xe3-esimd`](https://github.com/chaster987/krea2-xe3-esimd) documents raw Xe3 register `dpas.s8` (`118.97 TOPS`), 2D copy (`125.58 GB/s`), and empirical proofs of where oneDNN / Triton-XPU beat hand-written ESIMD.

---

<a id="performance-at-a-glance"></a>

## Quick Start

### 1. Install and verify the Windows backend

Download `xpu-fast-ops-0.5.0-win-x64-py311-b390.zip` and `SHA256SUMS.txt` from the [v0.5.0 release](https://github.com/chaster987/xpu-fast-ops/releases/tag/v0.5.0). Compare the ZIP digest with `certutil -hashfile xpu-fast-ops-0.5.0-win-x64-py311-b390.zip SHA256`. The ZIP contains the native extension. The separate `.pyd` is for source checkouts.

Use a working **64-bit Python 3.11 + PyTorch 2.16.0+xpu** environment with Intel GPU drivers. The build uses oneDNN 3.11.2 (`dnnl.dll`) and the PyTorch XPU runtime. Set `XPU_FAST_OPS_ONEDNN_DIR` to the oneDNN DLL directory if it is outside the standard oneAPI location. For Triton-XPU, install the matching package (tested with 3.9.1) and VS 2022 C++ Build Tools. Model weights and runtimes are separate.

In **cmd.exe** at the extracted root, set `KREA2_VENV` to your own environment. The examples use a writable D: drive. Adjust the cache locations as needed.

```cmd
set "KREA2_VENV=D:\krea2-xpu-env"
set "KREA2_CACHE_DIR=D:\krea2-xpu-cache"
call scripts\activate_xpu_env.cmd
python -m pip install numpy Pillow safetensors einops "tokenizers>=1.0,<2" pytest
python -c "import torch,xpu_fast_ops as x; print(torch.__version__,torch.xpu.get_device_name()); print(x.get_xpu_bridge_config()); assert x.load_sycl_ext() is not None"
python -m pytest -q tests
```

For a source checkout, build with `scripts\build_sycl_ext_win.cmd` in a separate shell with VS 2022 and Intel oneAPI installed, or place the matching binary in `src\xpu_fast_ops\`. Run inference in a fresh shell to let PyTorch use its own SYCL runtime. The activation script and the plugin add `src` to the Python path. Other Python environments can use `python -m pip install -e . --no-deps`.

### 2. Run MOSS-Image 5B

The downloader fetches the DiT, text encoder and VAE. The [Qwen tokenizer](https://huggingface.co/Qwen/Qwen3.5-9B/blob/main/tokenizer.json) is required separately. Download the [DMD adapter](https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd/tree/main) only for distilled generation. Use a fresh cache or skip files you already have.

```cmd
set "MOSS_CACHE_DIR=D:\moss-image-cache"
python scripts\download_moss_weights.py --te int8
curl.exe -fL --create-dirs -o "%MOSS_CACHE_DIR%\models\qwen3.5_tokenizer\tokenizer.json" https://huggingface.co/Qwen/Qwen3.5-9B/resolve/main/tokenizer.json
python scripts\generate_moss_xpu.py --prompt "A red tram at sunset" --steps 25 --cfg 3 --out tram.png

:: Optional six-step DMD inference
set "DMD=%MOSS_CACHE_DIR%\models\loras\moss_8step_dmd_lora_latest.safetensors"
curl.exe -fL --create-dirs -o "%DMD%" https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd/resolve/main/lora_latest.safetensors
python scripts\generate_moss_xpu.py --prompt "A red tram at sunset" --steps 6 --cfg 1 --lora "%DMD%" --lora-strength 0.7 --out tram-6.png
```

**LoKr** · With the same base files, run a short test on synthetic training images, then use [your own data](docs/convrot_lokr.md#6-quick-commands). The synthetic test still needs the model files. Training and adapter stacking use the standalone scripts.

```cmd
python scripts\train_moss_lokr.py --device xpu --synthetic-smoke --size 512 --steps 10 --preset convrot_f12 --out "%MOSS_CACHE_DIR%\outputs\smoke-f12.safetensors"
```

### 3. Run Krea 2 12B End-to-End
```cmd
call scripts\activate_xpu_env.cmd
python scripts\download_krea2_weights.py --mode full
python scripts\download_krea2_weights.py --mode vae
python scripts\download_krea2_weights.py --mode te
python scripts\generate_krea2_b390.py --prompt "a red fox in snow, photo" --width 1536 --height 1024 --seed 42 --out fox.png
```
Launch [`scripts/Krea2-Session.cmd`](scripts/Krea2-Session.cmd) for a resident session
with prompt caching, a dynamic memory budget and asynchronous VAE preload.
If a shortcut expects the old path, copy the launcher to the repository root.
Paste this line into the session to reproduce [Rainy City](docs/images/rainy-city-682.png).

```json
{"prompt":"Atmospheric hand drawn anime key visual, rainy night in a steep hillside city, a young adult woman with a long black ponytail in a red raincoat carrying a transparent umbrella, seen from behind on wet stone steps, glowing amber lanterns and tiny storefronts, electric blue rooftops in mist, dramatic perspective, luminous reflections, exquisite line art, cel shaded character, painterly detail, no text","seed":682,"steps":6,"width":1536,"height":1024}
```

### 4. ComfyUI / `comfy-kitchen` Integration (General XPU INT8 Backend)
Copy or symlink this repo into `ComfyUI/custom_nodes/xpu-fast-ops` (no `COMFY_KITCHEN_ENABLE_TRITON_WINDOWS=1` needed), **or** `pip install -e . --no-build-isolation` and call `register_comfy_kitchen_backend()`.

**Upgrading to 0.5.0.** Close ComfyUI. For a ZIP install, move the old plugin outside `custom_nodes` as a backup and extract the new `xpu-fast-ops` folder into `custom_nodes`. For a Git install, update the checkout and rename `krea2-intel-xpu` to `xpu-fast-ops`. Keep a single copy. Check that `custom_nodes\xpu-fast-ops\__init__.py` exists.
Restart ComfyUI and look for `[xpu-fast-ops] Active` when the backend is enabled.
New code imports `xpu_fast_ops`. The old `krea2_intel_xpu` package forwards to the
same modules and caches. The comfy-kitchen backend ID stays `xpu_krea2`.

New builds write `_krea2_xpu_sycl.pyd` to `src/xpu_fast_ops/`. After a Git update,
the plugin can still load this file from the former top-level `xpu_fast_ops/` or
`krea2_intel_xpu/` directory. Keep the filename unchanged and use a binary built
for your GPU and Python/PyTorch environment.

Each explicit `XPU_FAST_OPS_*` option below takes precedence over its matching `KREA2_XPU_*` alias.

| Environment Switch | Values (Default) | Effect |
| :--- | :---: | :--- |
| `XPU_FAST_OPS_ENABLE` | `1` / `0` (`1`) | Master kill-switch without removing the plugin folder |
| `XPU_FAST_OPS_SCOPE` | `all` / `krea2` (`all`) | `all`: global ComfyUI XPU INT8/ConvRot acceleration; `krea2`: restrict to Krea 2 / Qwen3-VL shapes |
| `XPU_FAST_OPS_BACKEND` | `auto` / `sycl` / `sycl_only` / `triton` (`auto`) | `sycl_only` declines dispatch if `.pyd` fails to load; `triton` forces Triton-XPU for A/B tests |
| `XPU_FAST_OPS_PATCH_COMFY_CORE` | `auto` / `0` / `1` (`auto`) | `auto`: probe-first (no duplicate monkeypatches); `0`: pure `comfy_kitchen.registry` only |
| `XPU_FAST_OPS_SAGE_ATTN` | `auto` / `1` / `0` (`auto`) | Enable/disable Triton-XPU Per-Block INT8 `SageAttention` (auto-protects extreme QK-Norm outliers) |
| `XPU_FAST_OPS_ONEDNN_DIR` | directory | Optional oneDNN root or DLL directory on Windows |
| `XPU_FAST_OPS_TILE_MLP` | `auto` / `1` / `0` (`auto`) | Bounds transient MLP VRAM when `seq_len > 4096` on 32 GB UMA laptops |

> **Discrete Intel Arc GPUs (e.g., Arc B580 12 GB) + `ComfyUI-OmniXPU` Coexistence**:
> Keep `OMNIXPU_ENABLE=1` so `aimdo xpu` manages 12 GB VRAM offloading, and disable only overlapping OmniXPU operator flags (`OMNIXPU_ATTENTION=0`, `OMNIXPU_INT8_FFN=0`, `OMNIXPU_KREA2_RMSNORM=0`, `OMNIXPU_KREA2_SWIGLU=0`, etc.) when benchmarking `xpu-fast-ops`. For Xe2 (`bmg-g21`), rebuild with `set KREA2_AOT_DEVICE=bmg-g21` + `scripts\build_sycl_ext_win.cmd`.

---

<a id="moss-image-5b-sub-10s-end-to-end-benchmarks"></a>

## MOSS-Image 5B benchmarks

Measured on **Intel Arc B390 (32 GB UMA, Windows 11)** with real weights (`moss_image_sft_int8_convrot.safetensors` `5.41 GB` 42/42 resident in `5.08 GiB` XPU, `qwen3.5_9b_int8_convrot.safetensors` streaming at `~0.3 GiB` peak XPU, `flux2-vae_small.safetensors` `0.25 GB` in `channels_last` BF16):

<table>
  <tr>
    <td width="34%" align="center">
      <img src="docs/images/moss-conservatory-6step-1536x1024.jpg" alt="MOSS-Image 5B 1536x1024 6-step volumetric god rays" />
      <br />
      <b>1536×1024 · 6 steps · <code>13.58 s</code></b><br />
      <sub>5-step: <code>11.32 s</code> · Online ConvRot LoRA</sub>
    </td>
    <td width="34%" align="center">
      <img src="docs/images/moss-poster-8step-1536x1024.jpg" alt="MOSS-Image 5B 1536x1024 8-step bilingual poster" />
      <br />
      <b>1536×1024 · 8 steps · <code>16.96 s</code></b><br />
      <sub>Bilingual CN/EN · 100% zero typos</sub>
    </td>
    <td width="32%" align="center">
      <img src="docs/images/moss-note-7step-1024.jpg" alt="MOSS-Image 5B 1024x1024 7-step handwritten Chinese" />
      <br />
      <b>1024×1024 · 7 steps · <code>8.93 s</code></b><br />
      <sub>6-step: <code>7.67 s</code> · 27/27 CN chars exact</sub>
    </td>
  </tr>
</table>

### 1. Distilled modes (8-Step DMD LoRA `strength=0.7, shift=5.0, CFG=1.0`, Online ConvRot LoRA)

| Workload | Resolution | Steps | Denoise | BF16 VAE | **Denoise + VAE** | Sample notes (subjective) |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| Handwritten Chinese Sticky Note | `1024×1024` | 6 | `7.13 s` | `543 ms` | **`7.67 s`** | `8.0/10` · 27/27 Chinese chars exact |
| Bilingual Cyberpunk Poster | `1024×1024` | 6 | `7.30 s` | `534 ms` | **`7.83 s`** | `8.5/10` · 100% exact CN/EN typography |
| Handwritten Chinese Sticky Note (Default) | `1024×1024` | 7 | `8.37 s` | `561 ms` | **`8.93 s`** | `8.5/10` · 27/27 exact ([sample](docs/images/moss-note-7step-1024.jpg)) |
| Widescreen Anime Key Visual | `1536×1024` | 4 | `8.50 s` | `845 ms` | **`9.34 s`** | `9.0/10` · Clean `海风站 SEABREEZE` signage |
| Widescreen Volumetric Lighting Anime | `1536×1024` | 5 | `10.34 s` | `990 ms` | **`11.32 s`** | `9.0/10` · `9.5/10` god rays & caustics |
| Widescreen Volumetric Lighting Anime | `1536×1024` | 6 | `12.51 s` | `1072 ms` | **`13.58 s`** | `9.5/10` · Gallery-grade ([sample](docs/images/moss-conservatory-6step-1536x1024.jpg)) |
| Widescreen Bilingual Cyberpunk Poster | `1536×1024` | 8 | `16.10 s` | `854 ms` | **`16.96 s`** | `9.5/10` · 100% exact typography ([sample](docs/images/moss-poster-8step-1536x1024.jpg)) |

> **Timing scope.** MOSS totals include denoising and VAE decoding. They exclude model loading, text encoding and saving the PNG. Comparisons across step counts, CFG settings or VAE precision measure the combined pipeline. To isolate LoRA overhead, hold these settings fixed.

### 2. Undistilled Base SFT Modes (`1024×1024`, `CFG=3.0`, Official Layer-22 Uncond Skip)

| Mode | Denoise | Speedup vs BF16 | Branch Evals (`c+u`) | BF16 VAE | Verified Chinese Text |
| :--- | :---: | :---: | :---: | :---: | :--- |
| Exact 25-step BF16 SDPA (Golden Ref) | `55.37 s` | `1.00×` | `25 + 25` | `602 ms` | 27/27 exact |
| Exact 25-step SageV7 + Zero-Copy `rht256_bhm_quant` | `51.66 s` | `1.07×` | `25 + 25` | `659 ms` | 27/27 exact |
| Spectrum-25 (`consec=1`) + SageV7 | `39.69 s` | `1.40×` | `16 + 16` | `553 ms` | 27/27 exact |
| **Spectrum-25 Turbo (`consec=1, cfg_stop=0.88`) + SageV7** | **`29.66 s`** | **`1.87×`** (`~3.7×` vs 50s) | **`16 + 14`** | **`554 ms`** | **27/27 exact**, `0.989 s/branch` (`23.5 ms/blk`) |

---

## Krea 2 12B End-to-End and Operator Benchmarks

[Raw measurements](benchmarks) · [Benchmark script](scripts/bench_krea2_xpu.py) · [Real-weight checks](scripts/bench_real_weights_b390.py)

### 1. Real End-to-End `1536×1024` Text-to-Image (`Qwen3-VL-4B` → `Krea 2 12B` → `Qwen Image VAE 2D NHWC`)

| Workload (`1536×1024`, Real Prompts) | Cold First Image | Warm Repeat | Resident Blocks | Verification |
| :--- | :---: | :---: | :---: | :--- |
| **v7 4-Step Turbo (Fused SYCL + SageV7 + Block-0 Guard)** | — | **`15.37 s` best / `16.46 s` ABBA avg** (`3.28 s/it`) | `18 / 28` | **`cos = 0.999318`**, **`PSNR = 34.74 dB`**, `MAE = 2.80/255` vs exact BF16 |
| **v6/v7 4-Step Turbo (Exact BF16 oneDNN SDPA + Zero-Copy SYCL)** | — | **`16.37 s` best / `17.42 s` ABBA avg** (`3.56 s/it`) | `18 / 28` | Exact BF16 attention baseline (`-5.17 s` vs v5) |
| **v5 6-Step Anime Key Visual** (`seed 682`, [P1-B390.md](docs/P1-B390.md)) | `48.29 s` | **`27.04 s`** (`25.86 s` sample) | `23 → 19 / 28` | Identical PNG SHA-256 (`53AAD39F…`) |

### 2. Core SYCL + oneDNN + Triton-XPU Operator Timings on Arc B390 (`Xe3`, Real Random Tensors)

| Operator (`1536×1024`, `M=6232`, `H=48, Hkv=12, D=128`) | Baseline | **xpu-fast-ops (SYCL + Triton-XPU)** | Speedup / Throughput |
| :--- | :---: | :---: | :---: |
| **Per-Block INT8 `SageAttention` + Fused SYCL QK-Norm/RoPE/K-Smooth (`M=4096`)** | `16.87 ms` (BF16 prep + oneDNN SDPA) | **`10.16 ms`** (`8.18–8.81 ms` attn, **50.4 TFLOPs**) | **1.66×–1.88×** (`cos=0.999996`) |
| **Per-Block INT8 `SageAttention` + Fused SYCL QK-Norm/RoPE/K-Smooth (`M=6232`)** | `36.72 ms` (BF16 prep + oneDNN SDPA) | **`23.58 ms`** (`21.38 ms` attn, **44.0 TFLOPs**) | **1.56×–1.85×** (`cos=0.999996`) |
| **Zero-Copy 4D `sigmoid_gate_bhm_rht256_quant` / `rht256_bhm_quant`** | `4.32 ms` (transpose + gate + RHT) | **`2.13 ms`** (`-76 MB` peak VRAM) | **2.03×** (`max_i8_diff = 0`) |
| **`64×64` Bank-Conflict-Free SLM SYCL `transpose_2d_i8` (`6144×16384`)** | `7.69 ms` (`26.2 GB/s`, PyTorch XPU) | **`2.26 ms`** (**`89.0 GB/s`**) | **3.40×** (bit-exact `torch.equal`) |
| **Bit-Exact SYCL NHWC BF16 `vae_rmsnorm_silu` (`1536×1024` Qwen VAE)** | `851.8 ms` (PyTorch XPU) | **`535.6 ms`** (`1204 ms` @ `2048×1536`) | **1.59×–1.62×** (bit-exact `torch.equal`) |
| **oneDNN `s8→bf16` GEMMs + Cached `dnnl::stream` (`M=6232`)** | — | **`104–107 TOPS`** / `120 TOPS` peak | **87–89%** of Arc B390 INT8 ceiling |

### 3. Full 28-Block Krea 2 Linear + Norm + SwiGLU Scaling (`M = 64 .. 4096`)

| Tokens (`M`) | NVIDIA T4 `ck_eager` | NVIDIA T4 `FP16` | NVIDIA T4 `krea2 v4` | **Arc B390 `BF16`** | **Arc B390 `v4` (Triton-XPU)** | **Arc B390 `Hybrid v5` (SYCL+oneDNN)** | **v5 vs T4 v4** | **v5 vs B390 BF16** |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `64` | `818.0 ms` | `98.9 ms` | `72.8 ms` | `259.0 ms` | `139.8 ms` | **`122.6 ms`** (`12.7 TOPS`) | 0.59× | **2.11×** |
| `256` | `1273.6 ms` | `292.2 ms` | `185.2 ms` | `270.8 ms` | `171.1 ms` | **`145.6 ms`** (`42.7 TOPS`) | **1.27×** | **1.86×** |
| `512` | `2002.2 ms` | `635.0 ms` | `350.6 ms` | `360.0 ms` | `229.2 ms` | **`181.5 ms`** (`68.6 TOPS`) | **1.93×** | **1.98×** |
| **`1024`** | `3553.2 ms` | `1041.3 ms` | `690.6 ms` | `710.7 ms` | `411.7 ms` | **`326.4 ms`** (`76.3 TOPS`)\* | **2.12×** | **2.18×** |
| **`2048`** | `6815.9 ms` | `2256.6 ms` | `1345.4 ms` | `1543.3 ms` | `795.3 ms` | **`775.1 ms`** (`64.2 TOPS`) | **1.74×** | **1.99×** |
| **`4096`** | `13296.6 ms` | `5193.2 ms` | `2724.6 ms` | `3247.8 ms` | `1634.0 ms` | **`1735.6 ms`** (`57.4 TOPS`)\* | **1.57×** | **1.87×** |

*\*Cool standalone runs ([`benchmarks/b390_hybrid_v5_smoke.json`](benchmarks/b390_hybrid_v5_smoke.json)) reached **`309.4 ms` (`80.5 Eff TOPS`, `2.23×` vs T4)** at `M=1024` and **`1317.3 ms` (`75.6 Eff TOPS`, `2.07×` vs T4)** at `M=4096`.*

---

## Repository Architecture

[Source](src/xpu_fast_ops/) · [CLI tools](scripts/) · [Benchmark data](benchmarks/) · [Experiments and images](docs/) · [Colab notebook](docs/colab/krea2_intel_xpu_colab.ipynb) · [Contributor guide](AGENTS.md)

| Module | Purpose |
| :--- | :--- |
| `sycl/w8a8_convrot_xpu.cpp` & `torch_xpu_binding.cpp` | Native SYCL 2020 (2 KB Ping-Pong SLM RHT256 / RMSNorm+AdaLN / SwiGLU / SiTU / zero-copy 4D BHM / QK-Norm+3&4-Axis RoPE / `64×64` SLM `transpose_2d_i8` / NHWC BF16 VAE) + oneDNN v3.11.2 `s8→bf16` backend |
| `src/xpu_fast_ops/sage_attn_xpu.py` | Xe2/Xe3 Triton-XPU Per-Block INT8 `SageAttention` (`tl.make_tensor_descriptor`, `44–50.4 TFLOPs`) |
| `src/xpu_fast_ops/triton_kernels.py` | Atomic-free Split-K Kronecker-16×16 Triton fallback, v4 fused kernels, weak-ref ConvRot cache |
| `src/xpu_fast_ops/comfy_bridge.py` | Drop-in ComfyUI / `comfy_kitchen.registry` XPU backend (all 5 `input_act` modes, safe fallback) |
| `src/xpu_fast_ops/loader.py` | `FastPinnedSafetensorsReader` (`52.5 GB/s` DMA) + `Krea2UMAEngine` dynamic 32 GB UMA scheduler |
| `src/xpu_fast_ops/convrot_lokr.py` | Three-regime **ConvRot-Aligned LoKr** (`ConvRotOnlineLoKr`, `TrainableLoKr`, `convrot_aligned_factors`, `kronecker_gram_error_score`; [tech note](docs/convrot_lokr.md)) |
| `src/xpu_fast_ops/moss/` (`dit.py`, `text_encoder.py`, `vae.py`) | Complete **MOSS-Image 5B** XPU stack: 42/42 resident DiT, **ConvRot online LoRA + LoKr** dual stacking, Chebyshev **Spectrum** forecasting, streaming `Qwen3.5-9B` hybrid GatedDeltaNet, and `FLUX.2` small VAE encoder + `16.7×` BF16 decoder |
| `src/xpu_fast_ops/` (`krea2_model.py`, `text_encoder.py`, `vae_fast.py`) | Complete **Krea 2 12B** XPU stack (`Qwen3-VL-4B` streaming TE, 878-tensor DiT, 2D NHWC VAE) |
| `scripts/` | Turnkey CLIs (`train_moss_lokr.py`, `generate_moss_xpu.py`, `generate_krea2_b390.py`, `krea2_session.py`, `download_*_weights.py`, `build_sycl_ext_win.cmd`, `bench_krea2_xpu.py`, `smoke_krea2_b390.py`) |
| [tests/](tests/) | Operator parity, isolated adapter deltas, package aliases, ComfyUI dispatch and native extension loading |
| [docs/UPSTREAM_PR_COMFY_KITCHEN.md](docs/UPSTREAM_PR_COMFY_KITCHEN.md) | Upstream `Comfy-Org/comfy-kitchen` PR #443 and [TN layout reproducer](scripts/repro_4x_tn_layout_bug.py) |

---

## Report a Result & Acknowledgments

[Open an issue](https://github.com/chaster987/xpu-fast-ops/issues) with your GPU, driver, OS, PyTorch XPU version, commit, model, resolution, and steps to add community hardware data.

Built directly on top of the open-source ComfyUI, OpenMOSS, and Intel XPU ecosystem:
- [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) & [Comfy-Org/comfy-kitchen](https://github.com/Comfy-Org/comfy-kitchen)
- [OpenMOSS/MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) & [lodestones/MOSS-Image-SFT-8-steps-dmd](https://huggingface.co/lodestones/MOSS-Image-SFT-8-steps-dmd)
- [intel/torch-xpu-ops](https://github.com/intel/torch-xpu-ops) & [intel/llm-scaler](https://github.com/intel/llm-scaler)
- [Jianmiao/triton-xpu-windows-kitchen](https://github.com/Jianmiao/triton-xpu-windows-kitchen), [xiangyuT/comfy-kitchen-xpu](https://github.com/xiangyuT/comfy-kitchen-xpu), [Blackwood416/ComfyUI-OmniXPU](https://github.com/Blackwood416/ComfyUI-OmniXPU)
