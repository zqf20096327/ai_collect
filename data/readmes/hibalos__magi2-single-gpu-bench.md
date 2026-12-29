# MAGI-2 (482B) Single-GPU Optimization & Reproducible Benchmark Suite

**[English](#english) | [日本語](#日本語)**

![RTX PRO 6000 (96GB) vs Physical RTX 5070 Ti (16GB Windows) 2x2 Comparison](comparisons/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.png)
*Cross-GPU 2×2 comparison ([▶ Download / Watch MP4](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4) · [Repo file](comparisons/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4), 44.1 kHz stereo audio included): RTX PRO 6000 (96GB Linux, BF16 text encoder) vs Physical RTX 5070 Ti (16GB Windows 11, Q4_K_M text encoder) on the same prompt & seed (`SSIM 0.925` 16-step / `SSIM 0.920, 25.81 dB` 12-step AB2). All comparison MP4s are downscaled/re-encoded for multi-panel viewing; individual standalone MAGI-2 renders (`cmp_01`–`cmp_10`) are raw model outputs with no RIFE interpolation, no upscaling, and no post-dubbed audio, while `cmp_11`–`cmp_12` additionally evaluate an optional 2-stage MAGI-2 → MiniMax H3 hybrid pipeline.*

---

<a id="english"></a>
## English

### Overview
Sand AI's **482B** joint video+audio model **MAGI-2** officially specifies **8× ~240GB GPUs** for BF16 inference. Using `mesmerlord/ComfyUI-MAGI2Wrapper` (`MAGI-2-INT4-ConvRot`, 244.85 GB / 228.04 GiB), this repository documents, packages, and reproduces single-GPU optimizations across two physical hardware tiers:

- **NVIDIA RTX PRO 6000 (96GB, `sm_120`, Linux — compute-bound)**: native 25fps (`896×512`, 5.20s with audio) from **`12m11s` → `10m11s`** (upstream `d175746` + 227 GiB cache, `1.20×`) → **`9m30s`** (+12-LOC non-approx compute pack, `1.07×` incremental / `1.28×` cumulative) → **`8m02s–8m06s`** (+SageAttention 2++, `1.51×`) → **`6m06s`** (+12-step Damped AB2, `1.32×` matched vs 16-step / `2.00×` cross-scene vs stock `12m11s`).
- **Physical NVIDIA GeForce RTX 5070 Ti (16GB, `sm_120`, Windows 11, PCIe Gen4 ×4, 64 GiB RAM — I/O + PCIe-bound)**: `848×480 / 12.5fps` non-approximate weight streaming from **`306.49s` (initial portable Step 1 with missing `Python.h` / Triton fallback)** → **`220.13s/step` (Triton-fixed stock `d24a32a` Step 2)** → **`50.84s/step` (`v4 K=28`) → `48.86–49.01s/step` (`v4 K=48`) → `48.17–48.27s/step` (`v5` runtime; `48.00s` single-step min, cross-layer on/off within `n=1` noise)** (`4.49–4.59×` Step-2 gain over Triton-fixed stock), plus sequential 16 MiB GGUF preloading (`75.49s → 54.06–58.47s` cold text encode):
  - **MAGI-2 Solo Non-Approx (16-step)**: `33m29s` (Ph2) → `22m02s` (Ph3) → `16m31s` cold / `15m03s` warm (`v4 K=28`) → **`14m12s` warm (`13m07s` DiT, `49.01s/st`, `v4 K=48` + GGUF preload)**
  - **MAGI-2 Solo 10-Step Paired-`u` (`p=1.25`, Euler Video + AB2 Audio, `v1.1.0`)**:
    - **Stage 2 (`S4`, `v4 K=48`, `jumprope_side_jp`)**: **`9m15s` warm (`8m12s` DiT, `48.94s/st`, `30.8 Wh`, `11.93 GiB` VRAM)** — beats uniform 12-step (`S2`) by **`+1.01 dB` PSNR (`SSIM 0.9231 / 24.66 dB` vs 16-step `S1`)** while saving **`1m38s`** (`1.60×` DiT / `1.54×` E2E vs `S1`).
    - **Stage 3A (`F1`, `v5`, `jumprope_side_fem_jp`, different prompt, no 16-step ref)**: **`9m28s` warm (`8m27s` DiT, `48.27s/st` med / `48.00s` min, `31.1 Wh`, `12.23 GiB` VRAM)**.
  - **2-Stage Hybrid (Stage 3B: MAGI-2 6-step `F2` → MiniMax H3 Path A Canvas V2V via `tela 0.6.1`, `v1.1.0`)**: **`7m44s`\* summed (`6m40s` MAGI-2 6-step + `1m04s`\* H3, `21.9 Wh`)** outputting **`960×544 / 24fps`** (`1.3×` resolution, `1.92×` framerate) + native **MAGI-2 44.1 kHz audio** at **`SSIM 0.9604 / 32.06 dB`** vs Lanczos-resampled 544p `F2`.

### Headline Results (Verified Single-GPU Full Renders)

| GPU / OS | Resolution / FPS | Baseline (Stock) | **Non-Approx Best (16-step)**\* | **Fastest MAGI-2 Solo** | **2-Stage Hybrid (`v1.1.0`)** |
|---|---|---:|---:|---:|---|
| **RTX PRO 6000 (96GB)** / Linux | `896×512 / 25fps` (5.20s) | `12m11s–12m16s` (`96.0 Wh`) | **`9m30s–9m32s`** (`1.28×` cumul.; `83.4 Wh`) | **`6m06s`** (12st AB2 + Sage2++, `51.5 Wh`†) | — *(10st `p=1.25` on 25fps planned)* |
| **RTX PRO 6000 (96GB)** / Linux | `848×480 / 12.5fps` (5.20s) | `5m34s` (`19.41s/st`) | **`4m14s–4m15s`** (`1.31×`) | **`3m01s`** (12st AB2 + Sage2++, `21.5 Wh`†) | — |
| **RTX 5070 Ti (16GB)** / Windows 11 | `848×480 / 12.5fps` → **`960×544 / 24fps`** | `306.49s` S1 (broken Triton)<br>`220.13s` S2 (`d24a32a`) | **`14m12s` warm** (`13m07s` DiT, `49.01s/st`, `v4 K=48`)<br>`16m31s` cold (`v4 K=28`, `11.1 GiB` VRAM) | **`9m15s` warm** (`v4 K=48` `S4`: DiT `8m12s`, `10st p=1.25` EulerV+AB2A, **`SSIM 0.9231 / 24.66 dB`**)<br>`9m28s` warm (`v5` `F1`: FEM prompt, `48.27s/st` med, no 16st ref) | **`7m44s`\* summed (`21.9 Wh`)** (`6st` `F2` → H3 Path A Canvas V2V, **`960×544 / 24fps`**, MAGI-2 44.1 kHz audio, **`SSIM 0.9604`** vs `F2 544p`) |

*\* "Non-Approx" means 100% byte-identical weight transport with no added quantization or attention approximation; outputs are not bit-identical across runs due to standard CUDA non-determinism (identical-config `R1 vs R2` scored `SSIM 0.898 / 25.47 dB`). For Stage 3B `H3` (`7m44s*` summed `F2 + H3`, excluding ~1–2s separate FFmpeg resample/mux), the `1m04s` H3 step hit an already-encoded H3 prompt cache (`prompt_ms=7.9 ms`); without a pre-cached H3 prompt, estimated summed time is `~8m06s` (warm OS) to `~9m02s` (cold OS; uncached energy unmeasured) — see [docs/BENCHMARKS.md §6B](docs/BENCHMARKS.md#6b-stage-3b). Primary NVMe speed fell `3.18 → 3.03 → 2.71 GB/s` during late Stage 3A (`F1`/`F2`; cause unmeasured).*
*† PRO 6000 `T`-series energy (`Wh`) covers DiT + VAE + mux and excludes shared `16.1s` text encoding (`~1 Wh`); mean GPU power rose `473 W → 529 W`, while total energy (`Wh`) fell ~45% via shorter runtime.*

### Quickstart (Reproducible CLI)
1. **Verify AB2/paired-`u` solver, Win32 `v1`–`v5` guards, prompt hashes & CPU test suite** (no GPU required, <2 seconds):
   ```bash
   PYTHONDONTWRITEBYTECODE=1 python3 -m unittest discover -s tests -v
   ```
2. **Clone upstream wrapper at exact tested commit** (do NOT leave unpinned):
   ```bash
   git clone https://github.com/mesmerlord/ComfyUI-MAGI2Wrapper
   # Linux 96GB tested revision:
   git -C ComfyUI-MAGI2Wrapper checkout --detach d175746d8b1dec6df2771ec699d4556c76f9d61e
   # Windows 16GB tested revision:
   git -C ComfyUI-MAGI2Wrapper checkout --detach d24a32aa1eb78e134819a9fda1929795a2cef6a9
   ```
3. **Download weights** (`--text-encoder bf16` ~301.5 GB for 96GB Linux, or `--text-encoder q4_k_m` ~262.6 GB for 16GB Windows):
   ```bash
   python ComfyUI-MAGI2Wrapper/download.py --format int4 --text-encoder bf16 --models-dir ./magi2_models
   ```
4. **Run benchmark** (use `--warmup` or `--repeat 2` to measure warm `WeightSession` reuse; a single cold run adds ~60–88s on Step 1):
   - **Linux 96GB** (see [docs/LINUX_96GB_GUIDE.md](docs/LINUX_96GB_GUIDE.md) for SageAttention 2++ `sm_120` build):
     ```bash
     # Non-approx 16-step (Warm ~9m30s on 25fps):
     python scripts/run_benchmark.py --wrapper-dir ./ComfyUI-MAGI2Wrapper --models-dir ./magi2_models \
       --preset taiko --mode 25fps --steps 16 --solver euler --pro-opt --warmup \
       --ram-gib 146 --vram-gib 82 --experts 128 --chunk 4096
     ```
   - **Windows 16GB (`v1.1.0` Stage 2 `S4` Headline: `v4 K=48` + GGUF preload + 10-step `p=1.25` Euler Video / AB2 Audio)** (first restore embedded Python 3.13 `Python.h`/`python313.lib` and build the 25% Zstd sidecar — full steps including `v5` `F1` and the optional MiniMax H3 Path A hybrid in [docs/WINDOWS_16GB_GUIDE.md](docs/WINDOWS_16GB_GUIDE.md)):
     ```powershell
     & $Python scripts\run_benchmark.py `
       --wrapper-dir .\ComfyUI-MAGI2Wrapper --models-dir .\magi2_models `
       --text-encoder .\magi2_models\Qwen3.5-27B-Q4_K_M.gguf `
       --preset jumprope_side_jp --mode 480p `
       --steps 10 --schedule-power 1.25 --video-solver euler --audio-solver ab2 --audio-r-clamp 1.2 `
       --win-io v4 --attn-overlap 48 --preload-gguf `
       --sidecar-dir D:\magi2_d_sidecar --verified-sidecar `
       --ram-gib 32 --vram-gib 5.25 --experts 32 --chunk 1024 --tile-size 512 --warmup
     ```
   - *GUI vs CLI*: `scripts/run_benchmark.py` runs standalone headless via the wrapper backend. To use inside a live ComfyUI GUI server, call `install(...)` once at startup and launch ComfyUI with `--cache-classic` + `keep_cache=True`.

### Comparison Video Gallery (All 12 MP4s with 44.1 kHz Audio)

Click any preview thumbnail below (or the Release links in the table) to open/download the full comparison MP4 directly from [Release `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/tag/v1.1.0) / [Release `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/tag/v1.0.0).

| Preview (Click to Open MP4) | Preview (Click to Open MP4) |
|---|---|
| [![cmp_10 5070 Ti 16st vs 10st p=1.25 + 2.2x Zoom](comparisons/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.mp4)<br>**`cmp_10` (`v1.1.0`)**: 5070 Ti `v4 K=48` `16st (14m12s)` vs **`10st p=1.25 (9m15s, SSIM 0.9231)`** + 2.2× Profile Face | [![cmp_12 H3 Solo vs MAGI-2 vs Hybrids](comparisons/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.mp4)<br>**`cmp_12` (`v1.1.0`)**: H3 Solo vs MAGI-2 10st vs Path B vs **Path A Canvas (`7m44s` H3 p-hit, `544p 24fps` + MAGI audio)** |
| [![cmp_02 Water Whale 25fps](comparisons/cmp_02_PRO6000_25fps_whale_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_02_PRO6000_25fps_whale_2x2.mp4)<br>**`cmp_02`**: PRO 6000 25fps Water Whale `12m16s → 9m32s → 8m06s` + 480p 12-step | [![cmp_05 Cross-GPU 96GB vs 16GB](comparisons/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4)<br>**`cmp_05`**: PRO 6000 (96GB) vs Physical RTX 5070 Ti (16GB) — `SSIM 0.925 / 0.920` |

| # | Comparison Video | Layout | Content Summary | Direct MP4 | Repo File |
|---|---|---|---|---|---|
| 1 | `cmp_01_PRO6000_25fps_taiko_2x2.mp4` | `2×2` (`1282×860`) | PRO 6000 Taiko 25fps 4-stage (`12m11s → 10m11s → 9m30s → 8m04s`) | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_01_PRO6000_25fps_taiko_2x2.mp4) | [blob](comparisons/cmp_01_PRO6000_25fps_taiko_2x2.mp4) |
| 2 | `cmp_02_PRO6000_25fps_whale_2x2.mp4` | `2×2` (`1282×860`) | PRO 6000 Water Whale 25fps (`12m16s → 9m32s → 8m06s`) + 480p 12-step | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_02_PRO6000_25fps_whale_2x2.mp4) | [blob](comparisons/cmp_02_PRO6000_25fps_whale_2x2.mp4) |
| 3 | `cmp_03_PRO6000_25fps_jumprope_16vs12_2x2.mp4` | `2×2` (`1282×860`) | PRO 6000 Jump Rope 25fps (`8m02s` vs `6m06s` AB2/Euler) + 2.3× face zoom | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_03_PRO6000_25fps_jumprope_16vs12_2x2.mp4) | [blob](comparisons/cmp_03_PRO6000_25fps_jumprope_16vs12_2x2.mp4) |
| 4 | `cmp_04_PRO6000_480p_jumprope_2x2.mp4` | `2×2` (`1282×852`) | PRO 6000 Jump Rope 480p (`T1` Non-Approx / `T2` Sage2++ / `T3` AB2 / `T4` Euler) | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_04_PRO6000_480p_jumprope_2x2.mp4) | [blob](comparisons/cmp_04_PRO6000_480p_jumprope_2x2.mp4) |
| 5 | `cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4` | `2×2` (`1282×852`) | **Cross-GPU**: PRO 6000 (96GB) vs Physical 5070 Ti (16GB) 16st & 12st AB2 | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4) | [blob](comparisons/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4) |
| 6 | `cmp_06_5070Ti_480p_jumprope_16vs12_2x2.mp4` | `2×2` (`1282×852`) | Physical 5070 Ti G3 (`16st` vs `12st` AB2/Euler) + 2.3× face zoom | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_06_5070Ti_480p_jumprope_16vs12_2x2.mp4) | [blob](comparisons/cmp_06_5070Ti_480p_jumprope_16vs12_2x2.mp4) |
| 7 | `cmp_07_5070Ti_whale_progression_2x2.mp4` | `2×2` (`1282×852`) | Physical 5070 Ti Whale (`33m29s → 22m02s → 11m35s warm*`) + PRO 6000 Ref | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_07_5070Ti_whale_progression_2x2.mp4) | [blob](comparisons/cmp_07_5070Ti_whale_progression_2x2.mp4) |
| 8 | `cmp_08_PRO6000_vs_5070Ti_whale_480p_vstack.mp4` | `vstack` (`848×1088`) | Native-width vertical Whale comparison: PRO 6000 vs Physical 5070 Ti | [▶ `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_08_PRO6000_vs_5070Ti_whale_480p_vstack.mp4) | [blob](comparisons/cmp_08_PRO6000_vs_5070Ti_whale_480p_vstack.mp4) |
| 9 | `cmp_09_5070Ti_side_jumprope_16vs12vs10_2x2.mp4` | `2×2` (`1282×852`) | **Stage 2 (`v1.1.0`)**: 5070 Ti `K*=48` 16st vs 12st vs 10st `p=1.25` (4-way) | [▶ `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_09_5070Ti_side_jumprope_16vs12vs10_2x2.mp4) | [blob](comparisons/cmp_09_5070Ti_side_jumprope_16vs12vs10_2x2.mp4) |
| 10 | `cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.mp4` | `2×2` (`1282×852`) | **Stage 2 (`v1.1.0`)**: 5070 Ti 16st vs 10st `p=1.25` + 2.2× profile zoom | [▶ `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.mp4) | [blob](comparisons/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.mp4) |
| 11 | `cmp_11_5070Ti_FEM_MAGI2_vs_H3_Hybrid_2x2.mp4` | `2×2` (`1282×852`, 24fps) | **Stage 3 (`v1.1.0`)**: FEM MAGI-2 6st vs 10st vs H3 Path B vs Path A Canvas | [▶ `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_11_5070Ti_FEM_MAGI2_vs_H3_Hybrid_2x2.mp4) | [blob](comparisons/cmp_11_5070Ti_FEM_MAGI2_vs_H3_Hybrid_2x2.mp4) |
| 12 | `cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.mp4` | `2×2` (`1282×852`, 24fps) | **Stage 3 (`v1.1.0`)**: H3 Solo vs MAGI-2 10st vs Path B vs Path A Canvas | [▶ `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.mp4) | [blob](comparisons/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.mp4) |

### Repository Structure, Raw Data & License
- [docs/BENCHMARKS.md](docs/BENCHMARKS.md) — Complete empirical tables (PRO 6000 + RTX 5070 Ti Phases 0–4 & Stages 1–3), layer breakdowns, SSIM/PSNR, audio sync, and storage probes
- [docs/LINUX_96GB_GUIDE.md](docs/LINUX_96GB_GUIDE.md) — Linux 96GB + SageAttention 2++ (`sm_120`) build & reproduction guide
- [docs/WINDOWS_16GB_GUIDE.md](docs/WINDOWS_16GB_GUIDE.md) — Windows 16GB + Python 3.13 Triton fix + Zstd sidecar + `v4`/`v5` + 10-step `p=1.25` + MiniMax H3 Path A hybrid guide
- [docs/LIMITATIONS_AND_ROADMAP.md](docs/LIMITATIONS_AND_ROADMAP.md) — Unverified items, rejected hypotheses, roadmap, and caveats
- [docs/SNS_POST_DRAFTS.md](docs/SNS_POST_DRAFTS.md) — X Premium post drafts (`v1.0.0` + `v1.1.0`) & X-compliant `2×2` comparison video specs
- `results/` — Sanitized raw numeric telemetry (`rtx5070ti_phase4_summary.json`, `rtx5070ti_stage12_summary.json`, `rtx5070ti_stage3_summary.json`, `rtx5070ti_c_4pattern_bench.json`, `rtx5070ti_prediction_errors.csv`, `rtx5070ti_router_summary.json`)
- `comparisons/` — 12 X-compliant comparison MP4s (`cmp_01`–`cmp_12`) + poster PNGs + relative-path `manifest.json`
- **Licensing ([LICENSE](LICENSE))**: Independently authored scripts, docs, and Win32 I/O modules (`magi2_win_io.py`, `v2`, `v3`, `build_d_sidecar.py`) are **MIT**. For terms applicable to adapted upstream modules (`magi2_pro6000_opt.py`, `magi2_damped_ab2.py`, `magi2_win_io_v4.py`, `magi2_win_io_v5.py`), MAGI-2 model weights, generated outputs, or optional Stage 3B components, this repository does not offer legal interpretations — please review each official upstream license directly: [Sand AI MAGI-2 LICENSE](https://github.com/SandAI-org/MAGI-2/blob/main/LICENSE) (local copy: [THIRD_PARTY_LICENSES/MAGI_MODEL_COMMUNITY_LICENSE_v1.0.txt](THIRD_PARTY_LICENSES/MAGI_MODEL_COMMUNITY_LICENSE_v1.0.txt)), [MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3), [`sfumato-ai/tela`](https://github.com/sfumato-ai/tela), [`ComfyUI-Mie-Tela`](https://github.com/MieMieeeee/ComfyUI-Mie-Tela), and [`Qwen`](https://huggingface.co/Qwen).

---

<a id="日本語"></a>
## 日本語

### 概要
公式 BF16 推論で「約 240GB 級 GPU × 8 枚」を要求する 482B 動画＋音声モデル **MAGI-2**（量子化版 `MAGI-2-INT4-ConvRot`, 244.85 GB / 228.04 GiB）を、`mesmerlord/ComfyUI-MAGI2Wrapper` ベースで **単一 GPU（96GB Linux / 16GB Windows 実機）** の両環境で極限最適化・完全完走・再現パッケージ化したリポジトリです。`v1.1.0` では物理 RTX 5070 Ti 16GB 向けに **動的リング `K=48`（`48.86–49.01s/st`）・`v5` ランタイム（`48.17–48.27s/st`・単一最小 `48.00s`）・GGUF 連続プリロード・10-step ペアード `u` (`p=1.25`)・MAGI-2 6-step → MiniMax H3 2 段階ハイブリッド（`960×544 / 24fps`）** を追加しました。

### 実測ハイライト（全単体 MAGI-2 出力：5.20 秒・44.1 kHz ステレオ音つき・補間/アップスケール/後付け音なし）

| GPU / OS | 解像度・FPS | ベースライン（素） | **非近似 16-step 最速**\* | **MAGI-2 単体最速** | **2 段階ハイブリッド（`v1.1.0`）** |
|---|---|---:|---:|---:|---|
| **RTX PRO 6000 (96GB)** / Linux | `896×512 / 25fps` | `12m11s–12m16s` (`96.0 Wh`) | **`9m30s–9m32s`**（累計 `1.28×` / `83.4 Wh`） | **`6m06s`**（12st AB2+Sage2++ / `51.5 Wh`†） | — |
| **RTX PRO 6000 (96GB)** / Linux | `848×480 / 12.5fps` | `5m34s` (`19.41s/st`) | **`4m14s–4m15s`**（`1.31×`） | **`3m01s`**（12st AB2+Sage2++ / `21.5 Wh`†） | — |
| **RTX 5070 Ti (16GB)** / Windows 11 | `848×480 / 12.5fps`<br>→ **`960×544 / 24fps`** | `306.49s` S1（Triton未復旧）<br>`220.13s` S2（素 `d24a32a`） | **`14m12s` Warm**（`v4 K=48` / `49.01s/st`）<br>`16m31s` Cold（`v4 K=28` / `11.1 GiB`） | **`9m15s` Warm**（`v4 K=48` `S4`: DiT `8m12s` / `10st p=1.25` 映像Euler+音声AB2 / **`SSIM 0.9231`**）<br>`9m28s` Warm（`v5` `F1`: 別FEM題材 / `48.27s/st` 中央値 / 16st基準なし） | **`7m44s`\* 合算（`21.9 Wh`）**（`6st` `F2` → H3 経路A Canvas V2V / **`960×544 24fps`**＋MAGI-2 44.1 kHz 音声 / `SSIM 0.9604` vs `F2 544p`） |

*\*「非近似」は重み転送 100% バイト一致・追加量子化や Attention 近似なしを意味します（通常の CUDA 非決定性により同一構成再実行 `R1 vs R2` でも `SSIM 0.898 / 25.47 dB` の揺らぎが生じます）。Stage 3B `H3` の `7m44s*`（`F2 + H3` 合算・別工程の FFmpeg リサンプル/Mux 約 1–2 秒除外、H3 単体 `1m04s`）は H3 プロンプトキャッシュヒット時（`prompt_ms=7.9 ms`）の実測であり、未キャッシュ時は推定合算 `~8m06s`（Warm OS）〜`~9m02s`（Cold OS、未キャッシュ時 Wh 未実測）となります（詳細は [docs/BENCHMARKS.md §6B](docs/BENCHMARKS.md#6b-stage-3b) 参照）。Stage 3A 後半（`F1`/`F2`）では主 NVMe 実効速度が `3.18 → 3.03 → 2.71 GB/s` へ低下しました（原因未計測）。*
*† PRO 6000 `T` 系の消費電力量（Wh）は DiT＋VAE＋Mux 合計（共通テキスト処理 `16.1s` ≈ `~1 Wh` 別）。平均電力は `473 W → 529 W` へ上昇しつつ、時間短縮で総消費電力量（Wh）が約 45% 削減されました。*

### 両機のボトルネック対比とブレイクスルー
1. **RTX PRO 6000（96GB・計算律速）**：
   - 上流 `d175746`＋`227.0 GiB` 常駐（Step 3〜16 ディスク読込中央値 `0.000 GB`）で `12m11s → 10m11s`（`1.20×`）。
   - 12 行非近似計算パック（Attention Unchunking・`ConvRot` `swiglu7_rotate`/`pre_rotated`・`BM=128/8-warp` Grouped GEMM）で **`9m30s`**（`+1.07×` / 累計 `1.28×`）。
   - **`SageAttention 2++`（`sm_120`, 自然対数 LSE 自己検証誤差 `0.00021`）** で **`8m02s–8m06s`**（`1.51×`）。
   - **`12-step Damped AB2`（`lower_order_final=True`, `r<=1.2`, 映像 `shift=7` / 音声 `shift=3` 独立）** で **`6m06s`**（25fps では素の 12-step Euler より SSIM/PSNR・目視とも良好）。
2. **物理 RTX 5070 Ti（16GB・Windows 11・I/O＋PCIe Gen4 ×4 律速）**：
   - 埋め込み Python 3.13 に欠落していた `Python.h` / `python313.lib` を公式開発ファイルから補完して Triton 5 カーネルを復旧（`306.49s S1 → 220.13s S2`）。
   - Win32 `FILE_FLAG_NO_BUFFERING | FILE_FLAG_OVERLAPPED` 直接 I/O＋第 2 SSD の 25% Zstd 無劣化サイドカー＋`v4`（`K=28` `50.84s/step`）から、`v1.1.0` では **動的リング `v4 K=48`（`48.86–49.01s/step`）**・**`v5` ランタイム（`48.17–48.27s/step`、単一最小 `48.00s`、クロスレイヤー ON/OFF 差は `n=1` 誤差内、直接読込ミス `0.000 GB`）**・**GGUF 16 MiB 連続プリロード（`75.49s → 54.06–58.47s`）** を達成。
   - **MAGI-2 単体 10-step（Stage 2 `S4`・`v4 K=48`）**：終盤重視のペアード `u` スケジュール（`u_i = (1 - i/10)^1.25`）＋映像 Euler＋音声 AB2（`r_aud=1.20`）により、**10-step（DiT `8m12s` / E2E `9m15s`）で 12-step 均等より `+1.01 dB` 高画質（`SSIM 0.9231 / 24.66 dB`）かつ `1m38s` 短縮（16-step 比 `1.60×` DiT / `1.54×` E2E）**（`cmp_09`, `cmp_10`）。別 FEM 題材の Stage 3A `F1`（`v5`）は DiT `8m27s` / E2E `9m28s`。
   - **2 段階ハイブリッド（Stage 3B `H3`）**：482B MAGI-2 の `6-step` ドラフト（`F1` 比 `SSIM 0.9420 / 26.47 dB`）に MiniMax H3 経路A Canvas V2V（`tela 0.6.1`, `--denoise 0.58`, **`+1m04s` H3 プロンプトキャッシュヒット時 / `2.51 Wh`**）＋ MAGI-2 ネイティブ 44.1 kHz 音声を組み合わせ、**ステージ合算 `7m44s`（`21.9 Wh`）で `960×544 / 24fps`（解像度 1.3 倍・FPS 1.92 倍）・`F2(544p Lanczos)` 比 `SSIM 0.9604 / 32.06 dB`** を達成（`cmp_11`, `cmp_12`）。

### 比較動画ギャラリー（全 12 本・44.1 kHz ステレオ音つき）

各サムネイルをクリックすると [Release `v1.1.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/tag/v1.1.0) / [Release `v1.0.0`](https://github.com/hibalos/magi2-single-gpu-bench/releases/tag/v1.0.0) の比較動画 MP4 を直接開けます。

| プレビュー（クリックで MP4 を開く） | プレビュー（クリックで MP4 を開く） |
|---|---|
| [![cmp_10 5070 Ti 16st vs 10st p=1.25 ＋ 2.2倍拡大](comparisons/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_10_5070Ti_side_jumprope_16vs10_zoom_2x2.mp4)<br>**`cmp_10`（`v1.1.0`）**：5070 Ti `v4 K=48` `16-step (14m12s)` vs **`10-step p=1.25 (9m15s, SSIM 0.9231)`** ＋ 2.2 倍横顔並列比較 | [![cmp_12 H3 単体 vs MAGI-2 vs ハイブリッド](comparisons/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.1.0/cmp_12_5070Ti_FEM_H1Solo_vs_MAGI2_vs_Hybrids_2x2.mp4)<br>**`cmp_12`（`v1.1.0`）**：H3 単体 vs MAGI-2 10st vs 経路B vs **経路A Canvas（`7m44s` H3 p-hit・`544p 24fps`＋MAGI 音声）** |
| [![cmp_02 水のクジラ 25fps](comparisons/cmp_02_PRO6000_25fps_whale_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_02_PRO6000_25fps_whale_2x2.mp4)<br>**`cmp_02`**：PRO 6000 25fps 水のクジラ `12m16s → 9m32s → 8m06s` ＋ 480p 12-step | [![cmp_05 96GB vs 16GB 直接比較](comparisons/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.png)](https://github.com/hibalos/magi2-single-gpu-bench/releases/download/v1.0.0/cmp_05_PRO6000_vs_5070Ti_480p_jumprope_2x2.mp4)<br>**`cmp_05`**：PRO 6000 (96GB) vs 物理 RTX 5070 Ti (16GB) — `SSIM 0.925 / 0.920` |

- 全 12 本の一覧・直接リンク：上部の [Comparison Video Gallery](#comparison-video-gallery-all-12-mp4s-with-441-khz-audio) または [Releases](https://github.com/hibalos/magi2-single-gpu-bench/releases) 参照。

### ドキュメント・実測データ・ライセンス
- Linux 96GB 再現ガイド：[docs/LINUX_96GB_GUIDE.md](docs/LINUX_96GB_GUIDE.md)
- Windows 16GB 再現ガイド（`v4`/`v5`・10-step `p=1.25`・MiniMax H3 ハイブリッド手順）：[docs/WINDOWS_16GB_GUIDE.md](docs/WINDOWS_16GB_GUIDE.md)
- 全実測データ：[docs/BENCHMARKS.md](docs/BENCHMARKS.md) · 監査用サニタイズ済生ログ：`results/`
- 未検証事項・不採用知見・今後のロードマップ・注意点：[docs/LIMITATIONS_AND_ROADMAP.md](docs/LIMITATIONS_AND_ROADMAP.md)
- SNS 投稿案（`v1.0.0` / `v1.1.0`）：[docs/SNS_POST_DRAFTS.md](docs/SNS_POST_DRAFTS.md)
- **ライセンスについて（リンク先を直接ご確認ください）**：独自スクリプトおよび Win32 I/O 基盤（`magi2_win_io.py`, `v2`, `v3`, `build_d_sidecar.py`）は MIT ライセンスです。上流ラッパー改変ファイル（`magi2_pro6000_opt.py`, `magi2_damped_ab2.py`, `magi2_win_io_v4.py`, `magi2_win_io_v5.py`）・MAGI-2 のモデル重み・生成物、および任意の 2 段階ハイブリッド構成で使用した外部コンポーネントの利用条件については、当方での解釈を行わないため、各リンク先の公式ライセンス本文を直接ご確認ください：[Sand AI MAGI-2 LICENSE](https://github.com/SandAI-org/MAGI-2/blob/main/LICENSE)（同梱写し：[THIRD_PARTY_LICENSES/MAGI_MODEL_COMMUNITY_LICENSE_v1.0.txt](THIRD_PARTY_LICENSES/MAGI_MODEL_COMMUNITY_LICENSE_v1.0.txt)）、[MiniMax-H3](https://huggingface.co/MiniMaxAI/MiniMax-H3)、[`sfumato-ai/tela`](https://github.com/sfumato-ai/tela)、[`ComfyUI-Mie-Tela`](https://github.com/MieMieeeee/ComfyUI-Mie-Tela)、[`Qwen`](https://huggingface.co/Qwen)。
