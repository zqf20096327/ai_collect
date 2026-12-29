<div align="center">

<h1>ShareDraft</h1>

<p><strong>Adapting a Shared Drafting Core to Heterogeneous Target LLMs via Linear Interfaces</strong></p>

<p>
  <img src="assets/hero.jpg" alt="ShareDraft Architecture Overview" width="94%">
</p>

<p>
  <a href="https://lazycat1119.github.io/posts/sharedraft/"><img src="https://img.shields.io/badge/Blog-中文-D4653F?style=flat-square&logo=readthedocs&logoColor=white" alt="Blog ZH"></a>
  <a href="https://lazycat1119.github.io/posts/sharedraft/en/"><img src="https://img.shields.io/badge/Blog-English-2A6F82?style=flat-square&logo=readthedocs&logoColor=white" alt="Blog EN"></a>
  <a href="#citation"><img src="https://img.shields.io/badge/arXiv-Coming%20Soon-7A7A7A?style=flat-square&logo=arxiv&logoColor=white" alt="arXiv"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-153944?style=flat-square" alt="License"></a>
  <a href="#quickstart"><img src="https://img.shields.io/badge/Training-SpecForge-153944?style=flat-square" alt="SpecForge"></a>
  <a href="#serving-in-sglang"><img src="https://img.shields.io/badge/Serving-SGLang-153944?style=flat-square" alt="SGLang"></a>
</p>

<p>
  <a href="#news">News</a> &nbsp;·&nbsp;
  <a href="#overview">Overview</a> &nbsp;·&nbsp;
  <a href="#quickstart">Quickstart</a> &nbsp;·&nbsp;
  <a href="#training-recipes">Recipes</a> &nbsp;·&nbsp;
  <a href="#serving-in-sglang">Serving</a> &nbsp;·&nbsp;
  <a href="#citation">Citation</a>
</p>

</div>

---

## News

- **[2026.12.29]** Released the **ShareDraft** codebase and technical blog ([中文](https://lazycat1119.github.io/posts/sharedraft/) | [English](https://lazycat1119.github.io/posts/sharedraft/en/)).
- **[Coming Soon]** Technical report on **arXiv** — stay tuned!
<!--
- **[2026.12.XX]** Our paper *"ShareDraft: Adapting a Shared Drafting Core to Heterogeneous Target LLMs via Linear Interfaces"* is now live on [arXiv](https://arxiv.org/abs/XXXX.XXXXX).
-->

---

## Overview

**ShareDraft** lets you reuse a single pretrained speculative drafter across new target LLMs—without retraining from scratch on 800K samples. By decoupling **local next-token drafting** (a bit-exact frozen drafting core) from **hidden-space coordinate conversion** (three linear interfaces: `emb_proj`, `fc`, `out_proj`, plus `hidden_norm`), ShareDraft initializes alignment in closed form via Generalized Least Squares (GLS) and adapts in hours on a fraction of the data.

| Metric | What ShareDraft Delivers |
| :--- | :--- |
| **0-Step Quantization** | Plug BF16 drafters directly into FP8 / AWQ targets with **zero training** (`2.83×–2.91×` speedup) |
| **`<2%` Data & `<10%` Params** | Train only **`7.2%–9.1%`** of native drafter params on **2K–12K** samples (`~1.2h` on 2×H200 for 2K) |
| **Higher Concurrency TPS** | Compact 4B core (`582M`, ~1/3 of native 27B) surpasses the 800K native drafter at `BS = 1 / 8 / 16` |
| **Universal & Shared-Core** | Works across **4B → 397B**, MoE, **Qwen / Llama / GLM-4 / Gemma-3**, and **DFlash / EAGLE-3 / DSpark** |

- **Closed-Form GLS Alignment**: Initializes `emb_proj`, `fc` (with Frobenius-norm matching $`\lVert \mathbf{W}_{\mathrm{fc}} \rVert_F = \lVert \mathbf{W}_{\mathrm{fc}}^{\mathrm{src}} \rVert_F`$), and frequency-weighted adjoint `out_proj` on 512 disjoint calibration prompts.
- **Bit-Exact Frozen Core**: Keeps every core tensor bit-for-bit identical (`max_abs_diff = 0.0`), allowing multiple target models to share one GPU-resident drafting core (**80.9% less draft VRAM** across 8 targets).

<p align="center">
  <img src="assets/overview.png" alt="Cross-Axis Speedup Panorama" width="96%">
</p>

<details>
<summary><b>Data Scaling, Serving Efficiency, Training Regimes & Causal Diagnostics</b></summary>
<br>
<p align="center">
  <img src="assets/scaling_concurrency.png" alt="Data Scaling and Multi-Concurrency Crossover" width="96%">
</p>
<p align="center">
  <img src="assets/efficiency_serving.png" alt="Training Efficiency and Shared-Core Multi-Target Serving" width="96%">
</p>
<p align="center">
  <img src="assets/attribution_regimes.png" alt="Component Attribution and Training Regimes" width="96%">
</p>
<p align="center">
  <img src="assets/theory_causality.png" alt="Gradual Core Unfreezing and Causal Verification" width="96%">
</p>
</details>

---

## Quickstart

### Try in 30 Seconds: 0-Step Quantization Reuse (No Training Required)

Already serving a quantized FP8 / AWQ / INT4 target in **SGLang**? Pass the corresponding BF16 drafter directly—no patches, no calibration, and no training required:

```bash
python3 -m sglang.launch_server \
  --model-path Qwen/Qwen3.5-4B-FP8 \
  --speculative-algorithm DFLASH \
  --speculative-draft-model-path z-lab/Qwen3.5-4B-DFlash \
  --speculative-dflash-block-size 16 \
  --dtype bfloat16 --attention-backend triton
```

### 1. Install & Patch SGLang + SpecForge

ShareDraft builds on **SGLang** (`>=0.5.14`) and **SpecForge** (`v0.2.x`, with `specforge/modeling/draft/dflash.py` and native `loss_type: dpace` support):

```bash
git clone https://github.com/Lazycat1119/ShareDraft.git && cd ShareDraft
pip install -e .

# Verify and apply lightweight patches to SGLang & SpecForge
bash scripts/apply_patches.sh --specforge-dir /path/to/SpecForge --dry-run
bash scripts/apply_patches.sh --specforge-dir /path/to/SpecForge
```

<details>
<summary><b>What the two patches modify</b></summary>

- [`patches/specforge_sharedraft.patch`](patches/specforge_sharedraft.patch) (5 files):
  - `specforge/modeling/draft/dflash.py`: Adds optional `emb_proj` and `out_proj` linear I/O interfaces (`use_io_adapters`, `target_hidden_size`) inherited by both DFlash and DSpark.
  - `specforge/training/assembly.py`: Adds prefix-based selective freezing (`SPECFORGE_TRAINABLE_PREFIXES`) and optional core-layer LoRA wrapping (`SPECFORGE_DRAFTER_LORA_RANK`).
  - `specforge/optimizer.py`: Adds configurable Adam $`\beta_2`$ (`SPECFORGE_ADAM_BETA2`), cosine floor (`SPECFORGE_COSINE_MIN_LR_RATIO`), and optional interface/body differential learning rates (`SPECFORGE_BODY_LR_SCALE`).
  - `specforge/data/template.py`: Registers the `glm4` chat template.
  - `specforge/modeling/target/target_utils.py`: Fixes VLM/Gemma-3 tied-weight resolution and applies $`\sqrt{d_T}`$ input-embedding scaling for Gemma-3 parity while keeping `lm_head` unscaled.
- [`patches/sglang_sharedraft.patch`](patches/sglang_sharedraft.patch):
  - Adds `emb_proj` / `out_proj`, pinned source mask-token embedding (`src_mask_embed.pt`), and auxiliary hidden-state capture support for Gemma-3 and GLM-4 in SGLang.

</details>

### 2. Prepare Calibration & On-Policy Data

```bash
# Build strictly decontaminated calibration (512) and training (12K) prompts
python3 -m sharedraft.build_prompts --out-dir ./work/prompts

# Generate 2K on-policy target responses via SGLang (use --limit 12000 for 12K budget)
CUDA_VISIBLE_DEVICES=0,1 python3 -m sharedraft.generate_data \
  --model-path Qwen/Qwen3.5-27B \
  --prompts-path ./work/prompts/train_12k.jsonl \
  --out-path ./work/data/qwen35_27b_2k.jsonl \
  --limit 2048 --tp-size 2 --thinking-mode mixed_50_50
```

> [!TIP]
> Match `--thinking-mode` to your target model: `mixed_50_50` for dual-mode targets (`Qwen3.5`), `thinking` for thinking-only models (`Qwen3-4B-Thinking-2507`), or `none` for standard instruct models (`Llama-3`, `GLM-4`, `Gemma-3`, `Qwen3-4B-Instruct-2507`). Add `--no-mamba` for non-hybrid targets without Mamba layers.

### 3. One-Command Preset Training (`Qwen3.5-4B → Qwen3.5-27B`)

Every preset in [`configs/presets.yaml`](configs/presets.yaml) auto-fills source/target models, capture layers, chat templates, and block sizes (and downloads HuggingFace Hub models automatically, or accepts local `/models/...` overrides):

```bash
# List all 15 built-in presets (DFlash, EAGLE-3, DSpark)
python3 -m sharedraft.presets --list

# Run full 4-stage pipeline: GLS alignment -> HS extraction -> interface training -> export
PRESET=qwen3_5_27b \
CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_27b_2k.jsonl \
GPUS=0,1 STEPS=600 \
bash scripts/run_dflash.sh
```

Upon completion, the ready-to-serve checkpoint is exported to `./work/exports/qwen3_5_27b_sharedraft/` and verified bit-exact on every frozen core tensor (`[Core Check PASS] ... max_abs_diff=0.0`).

<details>
<summary><b>Custom models or explicit local paths (without <code>PRESET</code>)</b></summary>

Any preset field can be overridden via environment variables, or specified explicitly for custom targets:

```bash
TAG=qwen35_4b_to_27b \
SRC_MODEL=/models/Qwen3.5-4B \
SRC_DRAFT=/models/Qwen3.5-4B-DFlash \
SRC_LAYERS="1,5,9,13,17,21,25,29" \
TARGET_MODEL=/models/Qwen3.5-27B \
TARGET_LAYERS="1,10,19,28,37,46,55,62" \
CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_27b_2k.jsonl \
CHAT_TEMPLATE=qwen3.5 \
GPUS=0,1 STEPS=600 \
bash scripts/run_dflash.sh
```

</details>

---

## Training Recipes

### Built-in Presets at a Glance

| Preset (`PRESET=...`) | Reuse Axis | Source Drafter → Target LLM | Entrypoint & Extra Flags |
| :--- | :--- | :--- | :--- |
| `qwen3_5_27b` / `qwen3_5_9b` | Scale (Dense) | `Qwen3.5-4B-DFlash` → `Qwen3.5-27B / 9B` | `scripts/run_dflash.sh` (`STEPS=2400` for 12K) |
| `qwen3_5_35b_moe` | Dense → MoE | `Qwen3.5-4B-DFlash` → `Qwen3.5-35B-A3B` | `scripts/run_dflash.sh` |
| `qwen3_5_397b_fp8` | 100× Scale + MoE | `Qwen3.5-4B-DFlash` → `Qwen3.5-397B-A17B-FP8` | SGLang TP capture + `SKIP_EXTRACT=1` (below) |
| `qwen3_to_qwen3_5_4b_cross_attn` | Full → Linear Attn | `Qwen3-4B-DFlash` → `Qwen3.5-4B` | `scripts/run_dflash.sh` (auto `LORA_RANK=64`) |
| `qwen3_instruct_2507` / `qwen3_thinking_2507` | Post-Training | `Qwen3-4B-DFlash` → `Instruct / Thinking-2507` | `scripts/run_dflash.sh` |
| `llama3_3_70b` | Scale (70B) | `LLaMA3.1-8B-DFlash` → `Llama-3.3-70B-Instruct` | `DEVICE_MAP_AUTO=1 bash scripts/run_dflash.sh` |
| `cross_family_{llama8b,glm4_32b,gemma3_27b}` | Cross-Family | `Qwen3-4B-DFlash` → `Llama-3.1 / GLM-4 / Gemma-3` | `scripts/run_dflash.sh` (`LORA_RANK=64` optional) |
| `qwen3_8b` / `llama3_3_70b` | **EAGLE-3** | `4B/8B-EAGLE3` → `Qwen3-8B / Llama-3.3-70B` | `scripts/run_eagle3.sh` |
| `qwen3_5_27b` | **DSpark** | `Qwen3.8-27B-DSpark` → `Qwen3.5-27B` | `scripts/run_dspark.sh` |

### 1. Data Scaling (12K) & Vanilla CE Ablation

```bash
# 12K budget (generate with --limit 12000 first)
PRESET=qwen3_5_27b STEPS=2400 CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_27b_12k.jsonl bash scripts/run_dflash.sh

# Vanilla CE without D-PACE (also works on SpecForge builds without D-PACE)
PRESET=qwen3_5_27b LOSS_TYPE=dflash STEPS=600 CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_27b_2k.jsonl bash scripts/run_dflash.sh
```

### 2. Cross-Attention & Cross-Family Transfer ($`\Delta_{\mathrm{op}} > 0`$)

When the attention operator changes (Full Attention → Hybrid Linear) or across model families (`Llama-3.1`, `GLM-4`, `Gemma-3`), pure linear interfaces already recover 70–85% of native acceptance length. To further close $`\Delta_{\mathrm{op}}`$, lightly adapt core layers with **LoRA** (folded cleanly back into standard weights at export), **gradual unfreezing**, or **differential LR**:

```bash
# Option A: Interface + Core LoRA (rank=64, alpha=128; auto-merged at export)
PRESET=qwen3_to_qwen3_5_4b_cross_attn LORA_RANK=64 \
CAL_PROMPTS=./work/prompts/cal_512.jsonl TRAIN_DATA=./work/data/qwen35_4b_2k.jsonl \
bash scripts/run_dflash.sh

# Option B: Interface + unfreeze first k core layers (k=1..3)
UNFREEZE_LAYERS=3 bash scripts/run_dflash.sh

# Option C: Full-core differential LR (interfaces at 1.0x LR, core at 0.1x LR)
BODY_LR_SCALE=0.1 bash scripts/run_dflash.sh
```

### 3. Giant FP8 MoE Targets (`Qwen3.5-397B-A17B-FP8` on 4 GPUs)

For models too large for single-process HuggingFace loading, extract both calibration and training hidden states in a single lockstep SGLang TP=4 pass via [`sharedraft/extract_hidden_states_sglang.py`](sharedraft/extract_hidden_states_sglang.py):

```bash
# 1) Lockstep SGLang TP=4 capture for calibration + training hidden states
CUDA_VISIBLE_DEVICES=0,1,2,3 torchrun --nproc_per_node=4 \
  -m sharedraft.extract_hidden_states_sglang \
  --model-path Qwen/Qwen3.5-397B-A17B-FP8 \
  --data-path ./work/data/qwen35_397b_2k.jsonl \
  --output-path ./work/hidden_states/qwen3_5_397b_fp8 \
  --target-layer-ids "1,9,17,25,33,41,49,57" \
  --cal-prompts-path ./work/prompts/cal_512.jsonl \
  --cal-output-path ./work/cal_hs/qwen35_397b \
  --tp-size 4 --trust-remote-code

# 2) GLS alignment (from pre-captured cal_*.ckpt) + 4-GPU training + export
PRESET=qwen3_5_397b_fp8 \
CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_397b_2k.jsonl \
TARGET_CAL_HS_DIR=./work/cal_hs/qwen35_397b \
SKIP_EXTRACT=1 GPUS=0,1,2,3 STEPS=600 \
bash scripts/run_dflash.sh
```

### 4. Other Drafter Families: EAGLE-3 & DSpark

```bash
# EAGLE-3 (midlayer.* core reuse)
PRESET=qwen3_8b CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen3_8b_2k.jsonl bash scripts/run_eagle3.sh

# DSpark (layers.* core reuse)
PRESET=qwen3_5_27b CAL_PROMPTS=./work/prompts/cal_512.jsonl \
TRAIN_DATA=./work/data/qwen35_27b_2k.jsonl bash scripts/run_dspark.sh
```

<details>
<summary><b>Fault Tolerance, Pipeline Stages & Complete Environment Variable Reference</b></summary>

#### Four-Stage Resumable Pipeline

| Stage | Module | Artifact Written to `./work/` | Resumable? |
| :---: | :--- | :--- | :---: |
| **0** | `sharedraft.build_prompts` + `generate_data` | `prompts/{cal_512,train_12k}.jsonl`, `data/<tag>.jsonl` | Auto-skips completed `id`s |
| **1** | `sharedraft.align_{dflash,eagle3,dspark}` | `init_<tag>_cf/`, `configs/<tag>_sharedraft.yaml` | Reuses init & syncs overrides (`FORCE_ALIGN=1` to rebuild) |
| **2** | `sharedraft.extract_hidden_states` *(or `_sglang`)* | `hidden_states/<tag>/rows_*/data_*.ckpt` | Per-rank atomic `.ckpt.r*.tmp` → auto-skips existing |
| **3** | `specforge train` + `sharedraft.export_checkpoint` | `exports/<tag>_sharedraft/` (+ `max_abs_diff = 0.0` check) | Checkpoints saved every `STEPS / 2` |

- **Cross-Family Numerical Parity**: `align_dflash.py` automatically detects Gemma-3 (`model_type in {gemma3, gemma3_text}`) to match SGLang's $`\sqrt{d_T}`$ input-embedding scaling and pins `src_mask_embed.pt` so reserved mask tokens preserve source-core geometry.

#### Environment Variables (`scripts/run_dflash.sh`)

| Variable | Default | Description |
| :--- | :---: | :--- |
| `PRESET` | `""` | Preset key in [`configs/presets.yaml`](configs/presets.yaml) (auto-fills model/layer/template defaults) |
| `GPUS` / `NPROC` | `0,1` / auto | Visible CUDA devices (`NPROC` auto-inferred from `GPUS` count unless set) |
| `STEPS` | `600` | Optimization steps (`600` for 2K, `2400` for 12K at `EFF_BS=32`) |
| `LR` | `6e-4` | Peak AdamW learning rate ($`\beta_2 = 0.95`$, cosine decay to $`0.1\times`$ LR) |
| `MICRO_BS` / `EFF_BS` | `2` / `32` | Per-GPU micro-batch size (lower to `1` on tighter VRAM) and global batch size |
| `BLOCK_SIZE` | `16` | Speculative draft block size (`16` for Qwen/GLM/Gemma, `10` for Llama-3) |
| `LOSS_TYPE` / `DPACE_ALPHA` | `dpace` / `0.5` | Training objective (`dpace` or vanilla CE `dflash`) |
| `LORA_RANK` | `0` | Core LoRA rank (`0` = frozen core; `64` recommended when $`\Delta_{\mathrm{op}} > 0`$) |
| `UNFREEZE_LAYERS` | `0` | Number of leading core layers to unfreeze alongside interfaces (`0..3`) |
| `BODY_LR_SCALE` | `""` | Differential LR multiplier for full-core adaptation (e.g., `0.1`) |
| `DEVICE_MAP_AUTO` | `0` | Set `1` to shard 70B+ targets across GPUs during alignment & extraction |
| `TARGET_CAL_HS_DIR` / `SKIP_EXTRACT` | `""` / `0` | Use pre-captured SGLang TP hidden states (e.g., 397B FP8 MoE) |
| `FORCE_ALIGN` | `0` | Set `1` to recompute closed-form GLS initialization even if cached |
| `MASTER_PORT` | `29891` | Distributed rendezvous port (override when running concurrent jobs) |

</details>

---

## Serving in SGLang

Load any exported ShareDraft checkpoint directly with SGLang—no custom serving wrapper required:

```bash
python3 -m sglang.launch_server \
  --model-path Qwen/Qwen3.5-27B \
  --speculative-algorithm DFLASH \
  --speculative-draft-model-path ./work/exports/qwen3_5_27b_sharedraft \
  --speculative-dflash-block-size 16 \
  --tp-size 2 --dtype bfloat16 --attention-backend triton
```

*(For EAGLE-3 or DSpark checkpoints, switch `--speculative-algorithm` to `EAGLE3` or `DSPARK` accordingly.)*

<details>
<summary><b>Repository Structure</b></summary>

```text
ShareDraft/
├── configs/
│   └── presets.yaml                        # Canonical model pairs, layer IDs, and chat templates
├── patches/
│   ├── sglang_sharedraft.patch             # SGLang linear I/O interfaces, pinned mask & aux capture
│   └── specforge_sharedraft.patch          # SpecForge linear I/O interfaces, freezing, LoRA & diff-LR
├── sharedraft/
│   ├── __init__.py
│   ├── utils.py                            # Hub model resolution, ridge CV, hooks & YAML builders
│   ├── presets.py                          # Preset CLI lister, shell exporter & YAML override sync
│   ├── build_prompts.py                    # Decontaminated 512 calibration + 12K training prompt builder
│   ├── generate_data.py                    # Resumable SGLang on-policy target response generator
│   ├── align_dflash.py                     # Closed-form GLS 3-end alignment + ||fc||_F rescaling
│   ├── align_eagle3.py                     # Closed-form alignment for EAGLE-3 (midlayer.* reuse)
│   ├── align_dspark.py                     # Closed-form alignment for DSpark (layers.* reuse)
│   ├── extract_hidden_states.py            # Multi-GPU / sharded HF offline hidden-state extractor
│   ├── extract_hidden_states_sglang.py     # Lockstep SGLang TP extractor for 397B+ FP8 MoE targets
│   └── export_checkpoint.py                # SGLang HF exporter, LoRA merge & bit-exact core check
└── scripts/
    ├── apply_patches.sh                    # Patch verifier & installer for SGLang and SpecForge
    ├── run_dflash.sh                       # End-to-end resumable DFlash training & export entrypoint
    ├── run_eagle3.sh                       # End-to-end resumable EAGLE-3 training & export entrypoint
    └── run_dspark.sh                       # End-to-end resumable DSpark training & export entrypoint
```

</details>

---

## Acknowledgements

ShareDraft builds upon [DFlash](https://github.com/z-lab/dflash), [SpecForge](https://github.com/sgl-project/SpecForge), [SGLang](https://github.com/sgl-project/sglang), [EAGLE-3](https://github.com/SafeAILab/EAGLE), and [DSpark](https://arxiv.org/abs/2607.05147). We thank the authors for releasing open-source code and draft checkpoints.

## Citation

If you find ShareDraft useful in your research or engineering, please cite:

```bibtex
@misc{hua2026sharedraft,
  title        = {ShareDraft: Adapting a Shared Drafting Core to Heterogeneous Target LLMs via Linear Interfaces},
  author       = {Hua, Zhixiu and Sun, Bohan and Shen, Yuhao and Su, Zunhai and Chen, Zhijin},
  year         = {2026},
  howpublished = {\url{https://lazycat1119.github.io/posts/sharedraft/}}
}
```
