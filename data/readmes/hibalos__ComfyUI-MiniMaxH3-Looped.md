# ComfyUI-MiniMaxH3-Looped

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hibalos/ComfyUI-MiniMaxH3-Looped/blob/main/notebooks/colab_t4_l4_looped_h3.ipynb)

**[English](#english) | [日本語](#日本語)**

![AI-generated preview (MiniMax H3) — Colab T4 Pure Singularity V3 INT8: Looped OFF vs R=2 vs R=3](assets/colab_t4_3up_preview.jpg)
*AI-generated sample (Powered by MiniMax H3). Pure official `Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors` running on Google Colab Tesla T4 (`14.56 GiB` VRAM, High-RAM, `672×384`, 56f generated / 55f muxed, Seed 42).*

> **License & Regional Restriction Notice / ライセンス・地域制限について**: This repository contains Apache-2.0 code only (no model weights). Upstream MiniMax H3 weights, Looped-H3 adapters, and **generated Outputs** are subject to the [MiniMax H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), whose Sections I.5 & V.4 exclude **EU, UK, South Korea, and the United States** for model use, distribution, and display of Outputs, and whose Exhibit A.12 requires prominent AI-generated disclosure. Verify your region and cloud/Colab VM location before running or publishing outputs.

---

<a id="english"></a>
## English

Zero-dependency, low-VRAM ComfyUI custom nodes, ready-to-import workflows, and a Colab notebook for **[ModelsLab/MiniMax-H3-Looped](https://github.com/ModelsLab/MiniMax-H3-Looped) (Looped-H3 v2.1)**.

Whereas the upstream Diffusers pipeline estimates **~133 GiB VRAM** at `1344×768×124f` (keeping BF16 weights + text encoder + VAEs all resident ~83 GiB plus full-res BF16 Audio Tail KV ~50 GiB), this ComfyUI port leverages ComfyUI DynamicVRAM offloading, INT8-resident residual LoRAs, and Modality-Split `int8`/proxy KV caching to run on **16 GB consumer GPUs (live-verified at `1344×768×124f`, ~15.0 GiB measured peak on RTX 5070 Ti 16 GB with 384p proxy KV)** and **Google Colab Tesla T4 (live-verified at `672×384×56f` on `14.56 GiB` VRAM High-RAM with pure official Singularity V3 INT8)**.

### Key Features

- **Zero external dependencies**: Uses only stock ComfyUI + PyTorch + `safetensors` + `numpy`. No `ComfyUI-piFlow`, `lakonlab`, `diffusers`, or `flash_attn` required.
- **Minimal `0.55 GiB` adapter download (if you already have base H3 models)**: Reuses your existing MiniMax H3 / Singularity V3 INT8 DiT, Qwen3-VL text encoder, and VAEs instead of downloading the ~79.3 GiB upstream bundle. *(A fresh install downloading all base weights + adapters totals ~50.77 GiB.)*
- **Low-VRAM & wide GPU support (T4 SM75 to Blackwell SM120)**:
  - **Modality-Split Per-Head-Channel `int8` KV Cache**: Keeps Text/Reference tokens lossless in compute dtype while compressing only Video KV to 1 byte/element (`torch.int8`, ~40.9 dB SQNR on synthetic tensors), working natively on Colab T4 without FP8 hardware.
  - **Residual-Branch LoRA + 4096-row Chunked SwiGLU**: Preserves INT8 ConvRot base weights without re-quantization loss, prevents silent `fc2` forward-hook bypass on `comfy.ops.linear_input_act`, and reduces MLP peak activation buffer from ~1.01 GiB to ~224 MiB.
  - **FP32 Reductions Throughout**: Loop RMS normalizations, AnchorMix, per-head Gated XSA projections, and `carry_step1` Audio Tail scaling all accumulate in FP32 to help avoid FP16 overflow on Turing GPUs.
  - **Standalone Clean Audio Tail**: `MiniMaxH3CleanAudioTail` works with **0 B adapters** on any MiniMax H3 AV checkpoint (`carry_step1` rewind from Stage 1, or `v2a_fresh` to synthesize replacement 32 kHz stereo audio for an existing 24 fps clip).

### Install

Requires recent **ComfyUI** with native MiniMax H3 AV support (`comfy/ldm/minimax/model.py` + `LTXVSeparateAVLatent` / `LTXVConcatAVLatent`; tested on ComfyUI commit `42fcf290e` / 2026-12-25).

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/hibalos/ComfyUI-MiniMaxH3-Looped.git
```

Restart ComfyUI — no `pip install` needed.

#### Download only the `0.55 GiB` adapters

Run once from your `ComfyUI/` root directory (Python standard library only, skips existing files):

```bash
python -c "import pathlib,urllib.request as u; root=pathlib.Path('models/minimax_h3_looped'); files=['looped_adapter/looped_h3_adapter.safetensors','looped_adapter/looped_h3_config.json','pih3_step23_aligned/diffusion_pytorch_model.safetensors']; [(p.parent.mkdir(parents=True,exist_ok=True),u.urlretrieve('https://huggingface.co/ModelsLab/MiniMax-H3-Looped/resolve/ecce188ad9ad3c24bf31d79094a7b782ba6aa8c4/'+f,str(p)+'.part'),pathlib.Path(str(p)+'.part').replace(p)) for f in files if not (p:=root/f).exists()]"
```

Or with `hf` CLI (note: repeat `--include` for each pattern on `huggingface_hub >= 2.x`):

```bash
hf download ModelsLab/MiniMax-H3-Looped \
  --revision ecce188ad9ad3c24bf31d79094a7b782ba6aa8c4 \
  --include "looped_adapter/*" \
  --include "pih3_step23_aligned/*" \
  --local-dir models/minimax_h3_looped
```

Adapters are also auto-discovered under `models/loras/` and `models/diffusion_models/`.

#### Base Models (total ~50.2 GiB if downloading from scratch; ~50.77 GiB incl. adapters)

- **Base DiT**: [`Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors`](https://huggingface.co/ModelsLab/MiniMax-H3-Looped) (19.53 GiB, exact upstream Singularity V3 INT8 ConvRot).
  - **Important**: `looped_adapter` and `pih3_step23_aligned` are trained and aligned specifically for the pure official `Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors` (Stage 2 replaces `proj_out`, `norm_out`, and all 50 `adaln_proj` layers). Using a non-Singularity base or a merged checkpoint (such as `Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_int8_convrot.safetensors`) can introduce distribution mismatch between Stage 1 and Stage 2 and degrade fast-motion / Ref2VA fidelity. *(Standalone Clean Audio Tail works on any MiniMax H3 AV checkpoint such as `minimax_h3_ref2va_pruned_int8_convrot.safetensors`.)*
- **Text Encoder**: [`qwen3vl_32b_minimax_h3_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3) (25.28 GiB, works on all GPUs from T4 to Blackwell; Blackwell GPUs can also use `qwen3vl_32b_minimax_h3_nvfp4_awq.safetensors` 14.61 GiB).
- **VAEs**: `minimax_h3_video_vae_fp16.safetensors` (4.85 GiB) or `minimax_h3_video_vae_int8_convrot.safetensors` (2.62 GiB) + `minimax_h3_audio_vae_fp32.safetensors` (0.56 GiB).
- *Note*: GGUF / custom-quantized checkpoints require third-party loader nodes and are **unverified**.

### Workflows & Colab Notebook

Drop any JSON from [`workflows/`](workflows/) into ComfyUI (batch `1`, `24 fps`, frame count `17k+5` such as `39`/`56`/`124`, dimensions divisible by `32`):

| File | Adapters Required | Default Preset & Purpose |
|---|---|---|
| [`workflows/01_audio_tail_only_lowvram.json`](workflows/01_audio_tail_only_lowvram.json) | **None (0 B)** | Replace/synthesize clean 32 kHz stereo audio for an existing **24 fps** clip (`v2a_fresh`). Replace `input.mp4` in `LoadVideo` with your clip. |
| [`workflows/02_hybrid_pih3_audio_tail.json`](workflows/02_hybrid_pih3_audio_tail.json) | `pih3_step23_aligned` (0.47 GiB) | **Hybrid (Looped OFF)**: Stage 1 Base Singularity → Stage 2 pi-H3 → Clean Audio Tail. Ships with a fast `576×320`, `39f` preview preset (no Grain node). |
| [`workflows/03_looped_h3_full_lowvram.json`](workflows/03_looped_h3_full_lowvram.json) | Both (0.55 GiB) | **Full Looped-H3 v2.1**: Stage 1 Looped Core → Stage 2 pi-H3 → Clean Audio Tail → Grain Stabilize. Ships with `576×320`, `39f`, `loops=3` (upstream default); adjust resolution/frames and try `loops=2` for faster generation. |
| [`notebooks/colab_t4_l4_looped_h3.ipynb`](notebooks/colab_t4_l4_looped_h3.ipynb) | Auto-downloaded | Google Colab notebook (live-verified on T4 High-RAM at `672×384×56f`; L4 high-res proxy path wired via `KV_MODE="proxy_gpu_int8"`). |

### Verification & Real Hardware Benchmarks

#### 1. Gate 0 — Synthetic CPU FP32 Parity & Adapter Compatibility (`16/16 PASS`)

Run after downloading the `0.55 GiB` adapters (`python -B custom_nodes/ComfyUI-MiniMaxH3-Looped/tests/test_cpu_parity.py`; without downloaded adapters, `test_headers` is skipped and the suite reports `15 PASS / 1 SKIP`).

- Numerical checks compare our ComfyUI node implementations against **independent reference re-implementations** (`reference_loop` / `reference_audio` inside `test_cpu_parity.py`) on a **synthetic 6-layer, 64-dim random-weight CPU FP32 model** (direct full-weight numerical comparison against upstream Diffusers GPU outputs has not been executed).

| Check | Measured Result |
|---|---|
| Zero-adapter identity (`R=1`, synthetic CPU FP32) | Relative L2 `2.36e-8` (max abs `2.38e-7`) |
| Full Looped Core (`R=3`, synthetic CPU FP32 vs `reference_loop`) | Relative L2 **`1.24e-7`** |
| `pi-H3` Aligned (`residual_branch`, synthetic CPU FP32) | Relative L2 **`5.54e-8`** |
| Clean Audio Tail (4-step `carry_step1` `4/13` unscaling + frozen VT KV vs `reference_audio`) | Max Relative L2 **`1.06e-7`** |
| Modality-Split Per-Head-Channel `int8` KV (8,192 synthetic tokens) | **`40.92 dB` SQNR** (Text/Ref lossless) |
| Variable-step AB2 solver (ODE test) | Observed convergence order **`1.958`** |
| Simulated FP16 (synthetic CPU/FP16 test) | **0 NaN / 0 Inf** |
| Real official safetensors header & shape compatibility (`test_headers`) | **422 + 357 tensors** (57 replacements + 150 LoRAs), 0 errors |

#### 2. Real GPU Verification (Single-Seed, Single-Run Fixed-Order Case Study: Seed 42, `GrainStabilize=0.85`)

All times below are **inference-only** (excluding shared prompt encoding and VAE decode/mux).

- **RTX 5070 Ti 16 GB (`1344×768`, `124 frames` / 5.17s, checkpoint `Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_int8_convrot.safetensors`, NVML device peak VRAM)**:
  - `A0 (Traditional pi-H3 4-step, no Looped, no Tail)`: Phase 1 **`116.71s`** (Peak `15,311 MiB` / `14.95 GiB`).
  - `A3 / Looped OFF (Base → pi-H3 + Tail)`: Phase 1 **`127.85s`**, Tail (`proxy_gpu_int8`, explicit `proxy_short_edge=384`, 12-step Euler) **`48.14s`** *(cold first run; actual total `175.99s`; warm steady Tail in subsequent runs was `~36.2s`)*, Peak `15,319 MiB` (`14.96 GiB`).
  - `A4-R2 (Looped R=2 + Tail)`: Phase 1 **`133.11s`**, Tail **`36.32s`** (total **`169.43s`**), Peak `15,311 MiB` (`14.95 GiB`).
  - `A4-R3 (Looped R=3 + Tail)`: Phase 1 **`150.54s`**, Tail **`36.19s`** (total **`186.73s`**, `+60%` vs `A0`), Peak `15,301 MiB` (`14.94 GiB`).
  - *Low-res & AB2 reference on same RTX 5070 Ti (separate Bench 1/3 runs)*: at `672×384×56f`, `A0` was `6.18s` while `R=2 + 12-step Tail` was `31.91s` (`11.84s + 20.07s`, ~5.15× because Tail dominates at low res); at `1344×768×124f`, switching Tail from 12-step Euler (`36.3s`) to 8-step `ab2_variable` reduced Tail to `27.1s` *(audio quality tradeoff vs Euler should be checked per clip)*.
  - *Audio Tail band stats (R=2, 1 example, stereo FFT, pre-loudness-matching)*: 20–300 Hz band energy dropped **`28.58 dB`** (`-32.62 → -61.20 dBFS`), while overall RMS also dropped **`13.80 dB`** (`-30.34 → -44.14 dBFS`) → **~`14.78 dB` relative low-band reduction**; 300 Hz–12 kHz active-vs-quiet contrast improved **`+8.00 dB`** (`r = 0.89`).
- **Google Colab Tesla T4 (`14.56 GiB` VRAM, SM75, High-RAM 50 GiB, `672×384`, `56 frames` generated / `55 frames` muxed, pure official `Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors`, PyTorch peak allocated / reserved VRAM)**:
  - `A0 (cold first run)`: Phase 1 `127.91s`, Peak `13,851 MiB` alloc / `14,338 MiB` reserved.
  - `A3 / Looped OFF (Base → pi-H3 + Tail)`: Phase 1 **`96.81s`**, Tail (`gpu_int8`, 12-step Euler) **`49.05s`** (total `145.86s`), Peak `12,831 MiB` alloc / `14,484 MiB` reserved.
  - `A4-R2 (Looped R=2 + Tail)`: Phase 1 **`101.41s`**, Tail **`49.50s`** (total `150.91s`), Peak `13,240 MiB` alloc / `13,900 MiB` reserved.
  - `A4-R3 (Looped R=3 + Tail)`: Phase 1 **`115.44s`**, Tail **`49.35s`** (total `164.79s`), Peak `13,333 MiB` alloc / `13,900 MiB` reserved.
  - Completed with **0 OOM** and `nonfinite=0` on all decoded audio waveforms (`comfy_fp16=true` reflects ComfyUI's preference flag; individual internal tensors were not audited).
  - *Audio Tail on T4 (mono FFT, pre-loudness-matching)*: Low-band and overall RMS dropped by nearly the same amount (`R=2`: `-15.61 dB` vs `-14.92 dB`, relative `-0.69 dB`, largely because low-band dominated the clip; referenced to 3–12 kHz, low-band dropped ~15.2 dB), showing Audio Tail spectral metrics depend on clip content and baseline normalization.

> **Important Measurement Caveats**:
> - **Single-run fixed-order timing**: Although raw Phase 1 `OFF → R=2` grew only `+5.26s` (5070 Ti) / `+4.60s` (T4), `R=2 → R=3` (which adds the same 32 core block passes) grew **`+17.43s`** / **`+14.03s`**. Warmup/order bias in the `OFF` run cannot be ruled out; treat these as single-run observations rather than steady-state overhead percentages.
> - **Upstream B200 comparison**: Upstream README reports `pi-H3 4-step 18.0s`, `Looped R=3 + Tail 27.9s` (`+55%`), and `Teacher 28-step 90.0s` on 1×B200 (BF16 + Sol-Attn). Comparing `R=3 + Tail` vs `A0` at `1344×768×124f` gives `+60%` on our 16 GB RTX 5070 Ti run, though hardware, precision, attention backend, and measurement boundaries differ.
> - **Audio Tail re-synthesis**: Clean Audio Tail re-synthesizes stereo audio from Step 1 latents rather than post-hoc filtering; overall loudness is typically ~10–14 dB quieter, so apply pure linear gain matching (e.g. `-24.0 LUFS`) when comparing against non-Tail audio.

### Hardware & Low-VRAM Matrix

| Hardware | Verification Status | Recommended `kv_mode` | `proxy_short_edge` | Notes |
|---|---|---|---|---|
| **Colab T4** (14.56 GiB VRAM, **High-RAM 50 GiB**) | **Live-verified** (`672×384×56f`) | `gpu_int8` (≤384p) / `proxy_gpu_int8` | `0` (for `gpu_int8`) or `256–384` | Standard 12.7 GiB RAM T4 is not recommended (25.3 GiB TE + 19.5 GiB DiT); use High-RAM or L4. |
| **RTX 16 GB** | **Live-verified** (`1344×768×124f`) | `proxy_gpu_int8` (explicit) | **`384`** (`480` for speech) | Note: `proxy_short_edge=0` (`auto`) chooses `256`/`192` on 16 GB cards; set `384` explicitly to reproduce our benchmark. Prefer `proxy_gpu_*` over `cpu_*` on bandwidth-limited PCIe links. |
| **Colab L4 / RTX 24 GB** | *Recommended (unverified)* | `proxy_gpu_int8` | `384–480` | Proxy mode requires connecting **both** `video_vae` and `video_images` to `MiniMaxH3CleanAudioTail`. |
| **RTX 32–48 GB** | *Recommended (unverified)* | `gpu_int8` / `gpu_fp8` (explicit) | `0` (ignored by non-proxy modes) | Full-res 1-byte KV is ~24.9–25.4 GiB at 768p 124f; `auto` may fall back to proxy on 32 GB. |
| **80–96 GB (RTX PRO 6000 / H100 / B200)** | *Recommended (unverified)* | `gpu_bf16` + `precision_mode=w8a16` | `0` | Full-res BF16 KV (~50.4 GiB) + INT8-resident W8A16 DiT (~70.6 GiB estimated total). |

### Nodes Overview & Important Caveats

1. **`MiniMax H3 Looped 4-Step Sigmas`** (`MiniMaxH3LoopedSigmas`): Outputs exact `U_PIH3_4STEP = [1, 5/7, 3/7, 1/7, 0]` (`shift_video=12.0`) split into `stage1` and `stage2` sharing `u=3/7` (`sigma_v=0.9`). **Keep `shift_video=12.0`** unless you also match the model's video shift; Tail audio shift is fixed at `3.0` and `carry_step1` `4/13` assumes `12/3`.
2. **`MiniMax H3 pi-H3 Aligned Loader`** (`MiniMaxH3PiH3AlignedLoader`): Clones base MODEL, replaces 57 non-LoRA tensors, and applies 150 rank-64 LoRAs (`to_out`, half-swapped `fc1`, explicit chunked `fc2`) via `residual_branch` (default, quantization-safe) or `comfy_patch`. **Note**: Setting `strength=0` only zeroes the 150 LoRAs while keeping the 57 non-LoRA replacements — do not use `strength=0` to bypass pi-H3 (wire the base MODEL directly instead). `precision_mode="w8a16"` dequantizes INT8 weights to high-precision matmul (closer to upstream BF16 expansion, slower than `auto` W8A8).
3. **`MiniMax H3 Looped Core Apply`** (`MiniMaxH3LoopedApply`): Loops DiT blocks `[22..38)` `1–4×` (`loops=3` upstream default; `loops=2` faster alternative), with `core_lora`, `recur_lora`, RAM, Audio RAM, AnchorMix, FP32 RMS, per-head Video-Only Gated XSA, and DynamicVRAM prefetch preservation. **Note**: `loops=1` still applies `core_lora` (it is **not** identical to Looped OFF; wire the unpatched base MODEL for Looped OFF).
4. **`MiniMax H3 Clean Audio Tail`** (`MiniMaxH3CleanAudioTail`): Re-synthesizes clean 32 kHz stereo audio from Stage 1's **`output`** latent at `u=3/7` (`carry_step1`, automatic FP32 `4/13` unscaling) or from fresh noise (`v2a_fresh`, for adding/replacing audio on an existing 24 fps video). Proxy modes (`proxy_gpu_int8` / `proxy_gpu_fp8` / `proxy_recompute`) require connecting **both** `video_vae` and `video_images`, otherwise they fall back to full-res.
5. **`MiniMax H3 Grain Stabilize`** (`MiniMaxH3GrainStabilize`): Chunked zero-blur temporal high-frequency micro-grain stabilizer (`strength=0.85`).

### Practical Usage Notes & Limitations

- **Fixed 4-step schedule & `CFG = 1.0`**: `looped_adapter` is trained specifically for Steps 0–1 of the 4-step schedule (with `pih3_step23_aligned` on Steps 2–3) and is not intended for 25-step renders. The tested MiniMax-H3 / Singularity checkpoints are CFG-distilled and use **`CFG = 1.0`** (high CFG such as `4.5` can cause strong color cast / oversaturation on CFG-distilled weights).
- **Best fit vs. difficult scenes**: Looped-H3 is primarily aimed at **T2VA, dialogue / quiet ambient audio, and medium shots with moderate motion**. On **wide full-body shots with very fast motion** (small face area) or when **strict Ref2VA facial consistency** is the top priority, faces and small fast-moving subjects can soften; tighter framing helps face detail (though Ref2VA identity also depends heavily on base checkpoint/adapter choice, so official `minimax_h3_ref2va` base or Ref2VA-dedicated distillations may be preferable).
- **Static background shimmer (`loops=3` vs `loops=2`)**: Detailed static backgrounds (backlit windows, grids, slats) can exhibit frame-to-frame shimmer or brightness flicker under Looped / `pi-H3` even with `GrainStabilize=0.85` (which is clamped to fine micro-grain to avoid motion blur). Whether `loops=3` (upstream default) or `loops=2` flickers less depends on the scene, so test both if background shimmer is noticeable.
- **Ref2VA Audio Tail VRAM**: Because reference image tokens are kept lossless in compute dtype inside the Audio Tail KV cache, multi-reference inputs consume significantly more KV memory; reduce `proxy_short_edge` (e.g., `256` or `192`) on 12–16 GB GPUs if needed.

---

<a id="日本語"></a>
## 日本語

**[ModelsLab/MiniMax-H3-Looped](https://github.com/ModelsLab/MiniMax-H3-Looped)（Looped-H3 v2.1）** を ComfyUI で動かすための、**外部依存ゼロ・低 VRAM 対応カスタムノード、即導入ワークフロー、Colab ノートブック**です。

公式 Diffusers パイプラインは `1344×768・124f` で **推定約 133 GiB VRAM**（BF16 全常駐 約 83 GiB ＋ 原寸 BF16 KV 約 50 GiB）を見積もる構成ですが、本移植版は ComfyUI の DynamicVRAM オフロード・INT8 常駐の残差枝 LoRA・モダリティ分離 `int8`／プロキシ KV を組み合わせることで、**16GB コンシューマ GPU（RTX 5070 Ti 16GB で `1344×768・124f`・384p プロキシ KV・実測 Peak 約 15.0 GiB 完走）** および **Google Colab Tesla T4（14.56 GiB VRAM / High-RAM で純公式 Singularity V3 INT8 による `672×384・56f` 完走）** を実機確認しています。

### 主な特徴

- **外部依存ゼロ**: 標準の ComfyUI・PyTorch・`safetensors`・`numpy` のみで動作。`ComfyUI-piFlow` / `lakonlab` / `diffusers` / `flash_attn` は不要です。
- **既存ベースモデル所持時は差分 `0.55 GiB` のみ**: 手元の MiniMax H3 / Singularity V3 INT8 DiT・Qwen3-VL・VAE を流用でき、公式一式（約 79.3 GiB）の再取得は不要です。（※ベースモデルからすべて新規取得する場合は合計 **約 50.77 GiB**）
- **幅広い GPU・低 VRAM 対応（T4 SM75 〜 Blackwell SM120）**:
  - **モダリティ分離 Per-Head-Channel `int8` KV キャッシュ**: Text / 参照トークンは無圧縮保護し、映像 KV のみを 1 byte/要素（`torch.int8`, 乱数テンソルで SQNR 40.92 dB）へ圧縮。FP8 非対応の Colab T4 でもネイティブに動作します。
  - **残差枝 LoRA ＋ 4096 行固定チャンク SwiGLU**: INT8 ConvRot 重みを再量子化せずにそのまま活かし、`comfy.ops.linear_input_act` による `fc2` hook 不発を回避しつつ MLP ピーク活性バッファを約 1.01 GiB → 約 224 MiB へ削減します。
  - **全面 FP32 集計**: ループ内 RMS 正規化・AnchorMix・ヘッド別 Gated XSA 内積・`carry_step1` 変換をすべて FP32 集計し、Turing（Colab T4）での FP16 オーバーフローを抑えます。
  - **Clean Audio Tail 単体利用可能**: `MiniMaxH3CleanAudioTail` は **アダプタ 0 バイト** で既存の MiniMax H3 AV モデルに単体利用できます（Stage 1 引き継ぎの `carry_step1` と、既存 24 fps 動画の音声を新規再生成・差し替えする `v2a_fresh` の両対応）。

### 導入手順

MiniMax H3 AV ネイティブ対応（`comfy/ldm/minimax/model.py` ＆ `LTXVSeparateAVLatent` / `LTXVConcatAVLatent`、ComfyUI commit `42fcf290e` / 2026-12-25 で確認済）を含む ComfyUI へ導入して再起動してください（追加 `pip install` 不要）。

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/hibalos/ComfyUI-MiniMaxH3-Looped.git
```

#### 最小差分（`0.55 GiB`）のダウンロード

`ComfyUI/` ルートで一度だけ実行してください（Python 標準ライブラリのみ、既存ファイルはスキップ）：

```bash
python -c "import pathlib,urllib.request as u; root=pathlib.Path('models/minimax_h3_looped'); files=['looped_adapter/looped_h3_adapter.safetensors','looped_adapter/looped_h3_config.json','pih3_step23_aligned/diffusion_pytorch_model.safetensors']; [(p.parent.mkdir(parents=True,exist_ok=True),u.urlretrieve('https://huggingface.co/ModelsLab/MiniMax-H3-Looped/resolve/ecce188ad9ad3c24bf31d79094a7b782ba6aa8c4/'+f,str(p)+'.part'),pathlib.Path(str(p)+'.part').replace(p)) for f in files if not (p:=root/f).exists()]"
```

`hf` CLI の場合（`huggingface_hub >= 2.x` ではパターンごとに `--include` を繰り返してください）：

```bash
hf download ModelsLab/MiniMax-H3-Looped \
  --revision ecce188ad9ad3c24bf31d79094a7b782ba6aa8c4 \
  --include "looped_adapter/*" \
  --include "pih3_step23_aligned/*" \
  --local-dir models/minimax_h3_looped
```

`models/loras/` や `models/diffusion_models/` に置いた場合も自動検出されます。

#### ベースモデル（新規取得時は差分込み合計 約 50.77 GiB）

- **ベース DiT**: [`Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors`](https://huggingface.co/ModelsLab/MiniMax-H3-Looped)（19.53 GiB、公式 Singularity V3 INT8 ConvRot 単体版）
  - **重要（モデル互換性の注意点）**: `looped_adapter` と `pih3_step23_aligned` は **純正の `Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors` 専用** に学習・整合されています（後半の Stage 2 で `proj_out`・`norm_out`・全 50 層の `adaln_proj` を丸ごと差し替えます）。純正 Singularity V3 以外のベースやマージモデル（例：`Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_int8_convrot.safetensors`）で使うと Stage 1 と Stage 2 の間で分布ズレが生じ、激しい動きや Ref2VA で輪郭の溶け・崩れが出やすくなります。（※Audio Tail 単体機能は `minimax_h3_ref2va_pruned_int8_convrot.safetensors` など他の MiniMax H3 AV モデルでも利用できます）
- **テキストエンコーダ**: [`qwen3vl_32b_minimax_h3_int8_convrot.safetensors`](https://huggingface.co/Comfy-Org/MiniMax-H3)（25.28 GiB、T4〜Blackwell 全 GPU 共通。Blackwell 世代は `nvfp4_awq` 14.61 GiB も利用可）
- **VAE**: `minimax_h3_video_vae_fp16.safetensors`（4.85 GiB）または `minimax_h3_video_vae_int8_convrot.safetensors`（2.62 GiB）＋ `minimax_h3_audio_vae_fp32.safetensors`（0.56 GiB）
- ※GGUF 等の外部量子化形式は別途ローダーが必要かつ **未検証** です。

### 同梱ワークフロー＆Colab ノートブック

[`workflows/`](workflows/) の JSON を ComfyUI へドロップして使用します（推奨：バッチ `1`、24 fps、フレーム数 `17k+5` [`39`/`56`/`124` 等]、幅・高さ 32 の倍数）：

| ファイル | 必要な差分 | 既定プリセット・内容 |
|---|---|---|
| [`workflows/01_audio_tail_only_lowvram.json`](workflows/01_audio_tail_only_lowvram.json) | **不要（0 B）** | 既存の **24 fps 動画** の音声を 32 kHz ステレオで新規生成・差し替え（`v2a_fresh`）。`LoadVideo` の `input.mp4` を手元の動画へ差し替えて使用してください。 |
| [`workflows/02_hybrid_pih3_audio_tail.json`](workflows/02_hybrid_pih3_audio_tail.json) | `pih3_step23_aligned` (0.47 GiB) | **Hybrid（Looped OFF）**：前半 Base Singularity → 後半 pi-H3 → Clean Audio Tail。軽量試作用に `576×320・39f` 既定（Grain なし）。 |
| [`workflows/03_looped_h3_full_lowvram.json`](workflows/03_looped_h3_full_lowvram.json) | 両方 (0.55 GiB) | **Looped-H3 v2.1 フル構成**：前半 Looped → 後半 pi-H3 → Audio Tail → Grain Stabilize。`576×320・39f・loops=3`（公式既定）設定。速度重視なら `loops=2` も試せます。 |
| [`notebooks/colab_t4_l4_looped_h3.ipynb`](notebooks/colab_t4_l4_looped_h3.ipynb) | 自動取得 | Google Colab ノートブック（T4 High-RAM `672×384×56f` 実機確認済、L4 高解像度プロキシ経路も実装済）。 |

### 移植検証と実機ベンチマーク

#### 1. Gate 0 — 小型乱数モデル CPU FP32 一致 ＆ 実アダプタ形状互換テスト（`16/16 PASS`）

0.55 GiB アダプタ取得後に `python -B custom_nodes/ComfyUI-MiniMaxH3-Looped/tests/test_cpu_parity.py` を実行して検証します（アダプタ未取得環境では `test_headers` のみ自動スキップされ `15 PASS / 1 SKIP`）。

- 数値一致テストは、公式 Python コードの直接実行ではなく、**公式アルゴリズムをテスト内で独立再実装した参照計算**（`reference_loop` / `reference_audio`）に対する **6 層・64 次元の小型乱数モデル（CPU FP32）での一致検証** です（実重みでの公式 Diffusers 出力との数値比較は未実施）。

| テスト項目 | 実測結果 |
|---|---|
| ゼロアダプタ恒等性（`R=1`、小型乱数モデル CPU FP32） | 相対 L2 `2.36e-8`（最大絶対誤差 `2.38e-7`） |
| Looped Core フル実行（`R=3`、vs `reference_loop`） | 相対 L2 **`1.24e-7`** |
| `pi-H3` Aligned（`residual_branch`、小型乱数モデル） | 相対 L2 **`5.54e-8`** |
| Clean Audio Tail（4-step `carry_step1` `4/13` 復元＋凍結 VT KV vs `reference_audio`） | 最大相対 L2 **`1.06e-7`** |
| モダリティ分離 Per-Head-Channel `int8` KV（8,192 乱数トークン） | **`40.92 dB` SQNR**（Text/Ref 無劣化） |
| 可変刻み AB2 ソルバー（ODE テスト） | 観測収束次数 **`1.958`** |
| FP16 模擬テスト | **NaN / Inf 0件** |
| 公式配布 safetensors ヘッダー＆形状互換性（`test_headers`） | **422＋357 テンソル**（57 置換＋150 LoRA）、誤差・未処理 0 件 |

#### 2. 実機 GPU 検証（単一 Seed 42・固定実行順・単発計測、`GrainStabilize=0.85`）

秒数はすべて **テキストエンコード・VAE デコード除く純推論時間** です。

- **RTX 5070 Ti 16 GB（`1344×768・124f` / 5.17 秒、使用チェックポイント `Minimax-h3_SingularityV3_x_10ErosMaxRaw_ref2va_pruned_int8_convrot.safetensors`、NVML デバイス Peak VRAM）**:
  - `A0（従来 pi-H3 4-step・Looped なし・Tail なし）`: Phase 1 **`116.71秒`**（Peak `15,311 MiB` / `14.95 GiB`）
  - `A3 / Looped OFF（Base → pi-H3 ＋ Tail）`: Phase 1 **`127.85秒`**、Tail（`proxy_gpu_int8`・`proxy_short_edge=384` 明示・12-step Euler）初回コールド **`48.14秒`**（実測合計 `175.99秒`。後続の定常 Tail は `~36.2秒`）、Peak `15,319 MiB`（`14.96 GiB`）
  - `A4-R2（Looped R=2 ＋ Tail）`: Phase 1 **`133.11秒`**、Tail **`36.32秒`**（合計 **`169.43秒`**）、Peak `15,311 MiB`（`14.95 GiB`）
  - `A4-R3（Looped R=3 ＋ Tail）`: Phase 1 **`150.54秒`**、Tail **`36.19秒`**（合計 **`186.73秒`**、`A0` 比 `+60%`）、Peak `15,301 MiB`（`14.94 GiB`）
  - *同 5070 Ti の別ベンチ参考*: `672×384・56f` では `A0 6.18秒` に対し `R=2＋12-step Tail` は `31.91秒`（`11.84s + 20.07s`、低解像度では Tail 比率が大きく約 5.15 倍）。また `1344×768・124f` で Tail を 12-step Euler（`36.3秒`）→ 8-step `ab2_variable` にすると `27.1秒` へ短縮（※音質差は個別確認推奨）。
  - *Audio Tail 帯域測定（R=2、1 例、ステレオ FFT、音量整合前）*: 20–300 Hz 帯域エネルギーが **`28.58 dB` 低下**（`-32.62 → -61.20 dBFS`）する一方、全体 RMS も **`13.80 dB` 低下**（`-30.34 → -44.14 dBFS`）しており、RMS 基準の相対低域低下は **約 `14.78 dB`**。300 Hz–12 kHz の有音／静音コントラストは **`+8.00 dB`** 改善（相関 `0.89`）。
- **Google Colab Tesla T4（`14.56 GiB` VRAM / SM75 / High-RAM 50 GiB、`672×384・56f` 生成 / `55f` 収録、純正公式 `Minimax-h3_Singularity_ref2va_v3_pruned_int8.safetensors`、PyTorch Peak Alloc / Reserved）**:
  - `A0（初回コールド）`: Phase 1 `127.91秒`、Peak `13,851 MiB` alloc / `14,338 MiB` reserved
  - `A3 / Looped OFF（Base → pi-H3 ＋ Tail）`: Phase 1 **`96.81秒`**、Tail（`gpu_int8`・12-step Euler）**`49.05秒`**（合計 `145.86秒`）、Peak `12,831 MiB` alloc / `14,484 MiB` reserved
  - `A4-R2（Looped R=2 ＋ Tail）`: Phase 1 **`101.41秒`**、Tail **`49.50秒`**（合計 `150.91秒`）、Peak `13,240 MiB` alloc / `13,900 MiB` reserved
  - `A4-R3（Looped R=3 ＋ Tail）`: Phase 1 **`115.44秒`**、Tail **`49.35秒`**（合計 `164.79秒`）、Peak `13,333 MiB` alloc / `13,900 MiB` reserved
  - **OOM 0 件**・全復号音声波形で `nonfinite=0` を確認（`comfy_fp16=true` は ComfyUI の利用推奨フラグであり全中間テンソル監査ではない）。
  - *T4 の Audio Tail（モノラル FFT、音量整合前）*: 低域と全体 RMS がほぼ同程度低下（`R=2`: `-15.61 dB` vs `-14.92 dB`、相対 `-0.69 dB`。元音の多くを低域が占めるためで、3–12 kHz 基準では低域が約 15.2 dB 低下）しており、帯域変化の見え方は素材と基準指標に依存します。

> **実測に関する重要な注意点**:
> - **単発・固定順計測の偏り**: Phase 1 の実測差は `OFF → R=2` が `+5.26秒`（5070 Ti）/ `+4.60秒`（T4）であるのに対し、同じ 32 ブロック追加の `R=2 → R=3` は **`+17.43秒` / `+14.03秒`** 増加しています。OFF 実行に初回ロード等の偏りが含まれる可能性を否定できないため、定常的な増加率として一般化せず単発観測値としてご覧ください。
> - **公式 B200 値との前提差**: 公式 README（1×B200・BF16・Sol-Attn）は `pi-H3 4-step 18.0秒` → `Looped R=3+Tail 27.9秒（+55%）` / `Teacher 28-step 90.0秒`。本 5070 Ti 16 GB 実測でも `R=3+Tail` vs `A0` は `+60%` ですが、GPU・精度・アテンション方式・計測範囲が異なります。
> - **Clean Audio Tail の仕組み**: 後掛けのノイズ除去フィルタではなく Step 1 音声潜在からの再生成です。全体音圧も約 10〜14 dB 控えめになるため、非適用音声と聴き比べる際は線形ゲインのみのラウドネス整合（例：`-24.0 LUFS`）を推奨します。

### 環境別・設定マトリクス

| 環境 | 検証状況 | 推奨 `kv_mode` | `proxy_short_edge` | 備考 |
|---|---|---|---|---|
| **Colab T4**（14.56 GiB VRAM / **High-RAM 50 GiB**） | **実機確認済**（`672×384×56f`） | `gpu_int8`（≤384p） / `proxy_gpu_int8` | `0`（`gpu_int8`時）または `256–384` | 標準 12.7 GiB RAM 版 T4 は TE 25.3 GiB＋DiT 19.5 GiB 読込に非推奨。High-RAM または L4 推奨。 |
| **RTX 16 GB** | **実機確認済**（`1344×768×124f`） | `proxy_gpu_int8`（明示指定） | **`384`**（台詞重視は `480`） | ※`proxy_short_edge=0`（`auto`）は 16 GB 機では `256`/`192` を選ぶため、ベンチ再現には `384` を明示してください。PCIe 帯域が狭い環境では `cpu_*` より `proxy_gpu_*` 推奨。 |
| **Colab L4 / RTX 24 GB** | *推奨（未検証）* | `proxy_gpu_int8` | `384–480` | プロキシ利用時は `video_vae` と `video_images` の**両方**の接続が必須です。 |
| **RTX 32–48 GB** | *推奨（未検証）* | `gpu_int8` / `gpu_fp8`（明示） | `0`（非プロキシでは無視） | 768p 124f の原寸 1 バイト KV は約 24.9〜25.4 GiB。32 GB では `auto` がプロキシへ落ちる場合があります。 |
| **80–96 GB（RTX PRO 6000 / H100 / B200）** | *推奨（未検証）* | `gpu_bf16` ＋ `precision_mode=w8a16` | `0` | 原寸 BF16 KV（約 50.4 GiB）＋ INT8 常駐 W8A16 DiT（推定計約 70.6 GiB）。 |

### 全 5 ノード概要・利用時の注意点

1. **`MiniMax H3 Looped 4-Step Sigmas`**（`MiniMaxH3LoopedSigmas`）：公式 `U_PIH3_4STEP = [1, 5/7, 3/7, 1/7, 0]`（`shift_video=12.0`）を前半・後半（境界 `u=3/7`, `sigma_v=0.9`）に分割。**通常は `shift_video=12.0` のまま**使用してください（Tail の音声 shift は 3.0 固定で、`4/13` 復元は 12/3 前提です）。
2. **`MiniMax H3 pi-H3 Aligned Loader`**（`MiniMaxH3PiH3AlignedLoader`）：ベース MODEL を複製し、非 LoRA 57 テンソル置換＋rank-64 LoRA 150 組（`to_out`・前後半入替 `fc1`・明示チャンク `fc2`）を `residual_branch`（既定・量子化安全）または `comfy_patch` で適用。**注意**: `strength=0` にしても非 LoRA 57 置換は残るためバイパス用途には使えません（無効化したい場合はベース MODEL を直結）。`precision_mode="w8a16"` は INT8 重みを高精度展開して乗算します（公式 BF16 展開に近く、`auto` の W8A8 より低速）。
3. **`MiniMax H3 Looped Core Apply`**（`MiniMaxH3LoopedApply`）：DiT ブロック `[22..38)` を `1〜4周`（公式既定 `loops=3`、高速案 `loops=2`）反復。**注意**: `loops=1` でも `core_lora` が効くため Looped OFF とは別物です（OFF 比較は未適用ベース MODEL を直結）。
4. **`MiniMax H3 Clean Audio Tail`**（`MiniMaxH3CleanAudioTail`）：Stage 1 の **`output`** 潜在（`u=3/7`、`carry_step1` で FP32 `4/13` 自動復元）または純ノイズ（`v2a_fresh`、既存 24 fps 動画への音声新規生成・差し替え）から 32 kHz ステレオ音声を再生成。プロキシモードは `video_vae` と `video_images` の**両方**の接続が必須です（片方でも未接続時は原寸へフォールバック）。
5. **`MiniMax H3 Grain Stabilize`**（`MiniMaxH3GrainStabilize`）：チャンク処理のゼロブラー時間高周波マイクログレイン安定化（`strength=0.85`）。

### 実用上の注意事項・向き不向き

- **4 ステップ専用 ＆ `CFG = 1.0` 前提**: `looped_adapter` は 4 ステップ構成の前半 2 ステップ専用（後半 2 ステップは `pih3_step23_aligned` 専用）で学習されているため、25 ステップ生成にはそのまま適用できません。検証した MiniMax-H3 / Singularity 系チェックポイントは CFG 蒸留済みのため **`CFG = 1.0`** を採用しています（CFG 蒸留済み重みで `CFG = 4.5` 等に上げると色かぶり・過飽和が出やすくなります）。
- **得意なシーン・苦手なシーン**: 主に **T2VA（音付き動画全般）・会話や静かな環境音・中速モーション** に向いています。一方、**全身引きの小顔＋非常に速い動き** や、**Ref2VA で本人一致を最優先したいシーン** では顔や小動物が柔らかくなりやすいため、カメラを寄せて顔の面積を稼ぎつつ（ただし Ref2VA の本人一致はベース／アダプタ選びにも大きく依存します）、公式 `minimax_h3_ref2va` ベースや Ref2VA 専用蒸留との使い分けを推奨します。
- **静止背景のチラつき（`loops=3` vs `loops=2`）**: 逆光の窓や細かい格子・壁面などでは、Looped / `pi-H3` 構成で微細な背景チラつきや明るさ揺れが出ることがあります（`GrainStabilize=0.85` は動きボケ防止のため極細ノイズに限定されており、中低周波の揺れまでは完全に消せません）。`loops=3`（公式既定）と `loops=2` のどちらが静かになるかはシーン依存のため、気になる場合は両方試してください。
- **Ref2VA 時の Audio Tail VRAM**: 参照画像トークンは Audio Tail の KV キャッシュ内で無圧縮保持されるため、複数参照を使うと KV 容量が大きく増えます。12〜16 GB GPU では必要に応じて `proxy_short_edge` を `256` や `192` へ下げてください。

---

## Credits & License / クレジット・ライセンス

- **Code / コード**: Apache License 2.0 ([`LICENSE`](LICENSE), [`NOTICE`](NOTICE)). Adapted for ComfyUI from [ModelsLab/MiniMax-H3-Looped](https://github.com/ModelsLab/MiniMax-H3-Looped) (Copyright 2026 ModelsLab & MStudio, Apache 2.0).
- **Upstream / 上流プロジェクト**: [MiniMaxAI/MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3), [DataifyResearch/Minimax-h3_Singularity_V3](https://huggingface.co/DataifyResearch/Minimax-h3_Singularity_V3), [Lakonik/pi-H3](https://huggingface.co/Lakonik/pi-H3), [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI).
- **Model Weights & Outputs / モデル重みおよび生成物**: No model weights are distributed in this repository. Upstream weights and generated Outputs remain subject to the [MiniMax H3 Community License](https://huggingface.co/MiniMaxAI/MiniMax-H3/blob/main/LICENSE), including Sections I.5 & V.4 (excluding **EU, UK, South Korea, and United States** from model use, distribution, and Output display) and Exhibit A.12 (prominent AI-generated disclosure / "Powered by MiniMax H3"). / 本リポジトリにモデル重みは含まれません。上流の重みおよび生成物は同ライセンス（I.5・V.4 条の **EU・英国・韓国・米国** 対象外条項、Exhibit A.12 の AI 生成物明示義務を含む）に従います。
