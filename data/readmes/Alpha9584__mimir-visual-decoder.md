# Mimir: Reading What the Brain Sees (from fMRI)

I built this because I wanted to know if one person with a single consumer GPU could actually get close to [MindEye2](https://arxiv.org/abs/2403.11207) on brain-to-image retrieval, without an 8x A100 cluster or a massive generative stack.

Everything here was built from scratch on the [Natural Scenes Dataset](https://naturalscenesdataset.org/) (NSD). I started with a blank notebook, hand-derived ridge regression, and a 21.6% baseline. Testing one idea at a time on validation data first turned it into a small MLP decoder (v1: one linear adapter per subject plus a 2-layer shared head, ~27-30M active parameters per subject, ~3.6 min per run on one RTX 5070), and then into **v2 (`Mimir-BIT` + Synthetic 7T fMRI)**, which replaces flat voxel projections with a Brain-Interaction Transformer over shared functional voxel clusters.

- **Single model (no ensemble):** A single v1 MLP run hits **98.49% / 98.71%** on 300-way retrieval, right alongside MindEye2's **98.3% / 98.8%**. A single **v2 `Mimir-BIT + Synth`** model (1 seed) reaches **98.88% image / 99.01% brain** (+0.58pp image / +0.21pp brain vs MindEye2, single-seed) on one 12 GB GPU.
- **v2 Hybrid Ensemble (plain cosine, zero test tuning):** Combining the 10-run MLP with 2 `Mimir-BIT` runs (`w_bit = 0.45`, selected on validation) pushes 300-way to **99.45% / 99.56%**, 1,000-way to **98.62% / 98.88%**, and **73,000-way retrieval (all 73,000 NSD scenes at once)** from **82.53% -> 86.65%** (`+4.12pp`, 95% CI `[+3.38, +4.92]`, **95.20%** on Subject 1 with Mean Rank **1.26 out of 73,000**).

---

## Results

Top-1 retrieval among **300 random test images** (200 draws, matching the MindEye2 protocol), averaged across subjects 1, 2, 5, and 7 on the 1,000 shared NSD test images (`new_test`, 3 repeats averaged).
- **Image retrieval:** brain scan in -> find the exact image the person saw.
- **Brain retrieval:** image in -> find the exact brain scan it evoked.

| Model | Image / Brain (300-way) | Image / Brain (1,000-way) | **73,000-way Top-1 (All NSD)** | Mean Rank (73k) | Hardware & training |
|---|---|---|---|---|---|
| MindEye2 *(single model, no ensemble)* | 98.3% / 98.8% | - | - | - | 8x A100 80 GB, 150 epochs |
| v1 MLP, 1 run *(mean of 10, +/-0.10 / +/-0.07; run0 @73k)* | 98.49% / 98.71% | 96.80% / 97.30% | 74.37% | 6.96 | 1x RTX 5070 12 GB, ~3.6 min |
| **v2 `Mimir-BIT + Synth`, 1 run *(single seed)*** | **98.88% / 99.01%** | **97.33% / 97.68%** | **77.88%** *(+3.50pp)* | **5.33** | 1x RTX 5070 12 GB, ~20 min |
| 2-run Hybrid *(1r MLP+Syn + 1r BIT+Syn, ablation)* | 99.38% / 99.39% | 98.55% / 98.48% | 84.00% *(beats 10r MLP)* | 3.67 | 1x RTX 5070 12 GB, 2 models |
| v1 MLP, 10 runs averaged *(plain cosine)* | 99.20% / 99.37% | 97.90% / 98.50% | 82.53% | 3.98 | 1x RTX 5070 12 GB, ~37 min |
| v1 MLP, 10 runs + CSLS *(separate scoring)* | 99.39% / 99.62% | - | - | - | inductive hubness post-processing |
| **v2 Hybrid (10r MLP + 1r BIT-Real + 1r BIT-Synth)** | **99.45% / 99.56%** | **98.62% / 98.88%** | **86.65%** *(+4.12pp)* | **2.95** | VAL-selected `w_bit = 0.45`, plain cosine |

### Per-subject breakdown (v2 Hybrid, plain cosine)

| Subject | Voxels (`nsdgeneral`) | 300-way Image / Brain | 1,000-way Image / Brain | **73,000-way Top-1 (v1 -> v2)** | **73k Top-5 / Mean Rank** |
|---|---|---|---|---|---|
| 1 | 15,724 | 99.84% / 99.95% | 99.50% / 99.90% | 91.50% -> **95.20%** *(+3.70pp)* | 99.40% / **1.26** |
| 2 | 14,278 | 99.89% / 99.93% | 99.60% / 99.80% | 89.20% -> **93.00%** *(+3.80pp)* | 99.10% / **1.17** |
| 5 | 13,039 | 99.33% / 99.60% | 98.40% / 98.70% | 77.00% -> **80.60%** *(+3.60pp)* | 96.30% / **2.35** |
| 7 | 12,682 | 98.74% / 98.75% | 97.00% / 97.10% | 72.40% -> **77.80%** *(+5.40pp)* | 92.70% / **7.03** |
| **Mean** | - | **99.45% / 99.56%** | **98.62% / 98.88%** | 82.53% -> **86.65%** *(+4.12pp)* | **96.88% / 2.95** |

Even when searching across **all 73,000 MS-COCO scenes in NSD at once** (73x larger than the full test set, 243x larger than the standard 300-way benchmark), Subject 1 finds the exact scene at **Rank #1 95.20% of the time** (Mean Rank **1.26**), and Subject 2 reaches **93.00%** (Mean Rank **1.17**). Subject 7, the hardest and noisiest subject, gets the largest jump (**+5.40pp** at 73,000-way).

---

## Strict Gallery-Scaling Stress Test (1,000-way to 73,000-way)

Standard 300-way retrieval saturates above 99%, leaving almost no room to tell whether a new architecture is genuinely better. To stress-test the decoder without ceiling effects, I evaluated the exact same 1,000 held-out test scans against progressively larger galleries up to all **73,000 NSD scenes**, comparing a **64,000-way gallery (unseen by the target subject in real scans)** vs. **73,000-way (including that subject's ~9,000 seen training/val scenes)** to test whether the subject's own real training scans act as memorization attractors (note: images unseen by one subject were still viewed by other NSD subjects during shared-head training, and the synthetic `Mimir-BIT` arm also sampled synthetic 7T fMRI across those non-val/test scenes):

![Gallery Scaling Stress Test 1k to 73,000-way](assets/scaling_73k.png)

| Gallery Size | v1 10-run MLP Top-1 | **v2 Hybrid Top-1** | Gain | v2 Top-5 | v2 Mean Rank |
|---|---:|---:|---:|---:|---:|
| 1,000-way (all test) | 97.93%* | **98.62%** | +0.70pp | 99.90% | 1.03 |
| 5,000-way | 95.32% | **96.62%** | +1.30pp | 99.65% | 1.13 |
| 10,000-way | 93.17% | **95.15%** | +1.98pp | 99.23% | 1.25 |
| 30,000-way | 88.22% | **91.45%** | +3.23pp | 98.37% | 1.79 |
| 64,000-way *(unseen by target subject)* | 83.30% | **87.28%** | +3.98pp | 97.20% | 2.72 |
| **73,000-way *(all NSD incl. own train)*** | 82.53% | **86.65%** | **+4.12pp** | **96.88%** | **2.95** |

*\*`rebuild.ipynb` scores `v1 10-run MLP` at `97.90%` in pure `fp32`; `eval_73k_scaling.py` scores saved `fp16` predictions with `fp64` means at `97.93%` (1 query difference out of 4,000).*

- **Cluster paired bootstrap 95% CI (resampling the 1,000 shared test images across all 4 subjects at 73,000-way):**
  - `v2 Hybrid` vs `v1 10-run MLP`: **+4.12pp `[+3.38, +4.92]`** (MRR `0.8800 -> 0.9107`, true cosine `0.2167 -> 0.2614`).
  - `2-run Hybrid (1r MLP+Syn + 1r BIT+Syn)` vs `v1 10-run MLP`: **+1.48pp `[+0.50, +2.47]`**.
  - `1-run Mimir-BIT + Synth (1 seed)` vs `1-run MLP`: **+3.50pp `[+2.15, +4.90]`**.
- **Low subject-memorization drop:** Adding each subject's ~9,000 seen training images into the 64,000-way gallery lowers Top-1 by only **-0.63pp** (`87.28% -> 86.65%`), matching ordinary distractor scaling rather than pulling test scans toward that subject's memorized training photos.

### Downstream Effect in `mimir-reconstructor` (Frozen Reconstructor Weights)

To check whether the `+4.12pp` 73,000-way retrieval gain carries over into pixel reconstruction, I kept every weight in [mimir-reconstructor](https://github.com/Alpha9584/mimir-reconstructor) frozen and swapped only `SynCLR v1 (91.5% @73k)` for `SynCLR v2 (95.2% @73k)` on the held-out Subject 1 test set (`N = 100`, `step = 10`):

- **Reranking the exact same 400 saved `v3.5 Tile` candidates** produced small, consistent improvements across all scored metrics (`PixCorr 0.409 -> 0.413`, `LPIPS 0.562 -> 0.559`, `Eff 0.584 -> 0.578`, `100-way CLIP 57.0% -> 57.5%`, `CLIP Cos 0.727 -> 0.730`, `100-way DreamSim 94.0% -> 95.5%`, `DreamSim Cos 0.721 -> 0.724`). Note that individual deltas at `N = 100` are modest (e.g., `+0.5%` on 100-way CLIP is 1 extra match out of 200 bidirectional queries), and DreamSim metrics are partly coupled to the reranker because `SynCLR 4x4` carries weight `1.0` in candidate selection.
- **End-to-end `v3 + Qwen-Image-2.1-Turbo`** also edged higher on semantic metrics (`Incep 98.9% -> 99.0%`, `CLIP2 96.3% -> 96.4%`, `Eff 0.572 -> 0.570`, `CLIP Cos 0.730 -> 0.732`, `100-way CLIP 55.0% -> 56.0%`, `100-way DreamSim 96.5% -> 97.0%`). Full details and grids are in [mimir-reconstructor](https://github.com/Alpha9584/mimir-reconstructor).

![Mimir 1,000-way retrieval from fMRI](assets/retrieval_grid.png)

---

## How It Works

The core multi-subject setup (per-subject linear adapters, a shared head trained across all 8 subjects, and BiMixCo contrastive training) follows [MindEye2](https://arxiv.org/abs/2403.11207). What differs here is keeping the head small (2 layers, no residual trunk or diffusion prior) and targeting 4x4 DreamSim-SynCLR patch tokens with `tau = 0.02` and retrieval-based early stopping.

```mermaid
flowchart LR
    A["fMRI Trial<br/>12.7k-15.7k visual-cortex voxels<br/>(train-mean centered, dropout 0.3)"] --> B["Per-Subject Linear Adapter<br/>Linear(n_voxels -> 1024)<br/>(1 adapter per subject, 8 total)"]
    B --> C["Shared Head (all 8 subjects)<br/>Linear(1024 -> 1024) -> ReLU<br/>-> Linear(1024 -> 12,288)"]
    C --> D["Predicted Patch Vector<br/>(12,288-d, L2-normalized)"]

    I["Stimulus Image<br/>224x224 RGB"] --> E["Frozen DreamSim-SynCLR<br/>ViT-B/16 (block 11 patch tokens)<br/>14x14 -> avg pool 4x4 -> L2-norm/token"]
    E --> F["Target Patch Vector<br/>(16 x 768 = 12,288-d,<br/>train-mean centered)"]

    D <--> G["Symmetric BiMixCo Contrastive Loss<br/>tau = 0.02, batch = 256<br/>30-ep cosine LR + 8-ep per-subj FT"]
    F <--> G
```

1. **Brain input:** Visual-cortex GLMsingle betas (`nsdgeneral` ROI, 12,682 to 15,724 voxels for subjects 1, 2, 5, and 7). All 8 NSD subjects help train the shared head. Training uses single trials (25,500 per scored subject), while validation (500 held-out train images per subject) and test (1,000 shared images) average the 3 repeats per image.
2. **Train-mean centering:** Both fMRI betas and target embeddings are centered using each subject's training mean only. Val and test subtract those exact same train means so there is no test-distribution leakage.
3. **Target space:** Frozen [DreamSim](https://dreamsim-nights.github.io/) (`synclr_vitb16`, LoRA-tuned on human perceptual similarity judgments). Instead of collapsing an image to one 768-d `[CLS]` vector, I keep the 14x14 block-11 patch grid, average-pool it to 4x4, L2-normalize each of the 16 spatial tokens, and flatten them into 12,288 numbers.
4. **Model:** One linear adapter per subject (`n_voxels -> 1024`) followed by a shared 2-layer head (`1024 -> 1024 -> ReLU -> 12,288`). Keeping the path from the adapter into the first shared layer purely linear lets each brain align into a common subspace before hitting the ReLU.
5. **Training:** Bidirectional contrastive loss with **BiMixCo** (`lambda ~ Beta(0.15, 0.15)` blends two scans in a batch and blends the soft match labels `T` the same way, while target vectors stay unblended). Temperature `tau = 0.02`, voxel dropout `0.3`, AdamW (`lr 1e-3 -> 1e-5` over a 30-epoch cosine schedule, `wd = 0.01`), batch size `256`, `bf16` autocast.
6. **Early stopping & fine-tuning:** Base training early-stops on the mean 500-way symmetric validation retrieval accuracy across subjects 1, 2, 5, and 7. Each scored subject is then fine-tuned for up to 8 epochs at `lr = 1e-4` (updating its own adapter plus the shared head), early-stopped on its own 500-way val retrieval.
7. **v2 Upgrade (`Mimir-BIT` + Synthetic 7T fMRI):** Inspired by [Brain-IT](https://arxiv.org/abs/2510.25976) (ICLR 2026), v2 groups voxels from all 8 subjects into `K = 128` shared functional clusters (`V2C`, `M = 384` voxels/cluster covering 97% to 100% of visual cortex, built strictly on train splits) and runs a 4-layer Cross-Attention Brain-Interaction Transformer (`D = 384, heads = 6, ff_mult = 3, drop = 0.1`, 24 epochs at `lr = 5e-4`, `grad_clip = 1.0`, plus 8-epoch per-subject fine-tuning at `lr = 1e-4`) outputting the 16 spatial patch tokens (`16 x 768 = 12,288-d`). A fast per-voxel SVD-Ridge Forward 7T Brain Encoder (`Image -> fMRI`) trained on train splits synthesizes calibrated noisy 7T fMRI on-the-fly (`noise_scale ~ U(1.10, 1.65)` matching single-trial variance; 1 synthetic batch per real batch at loss weight 0.5) drawn from all ~70,000 non-val/test NSD scenes (~8x larger than one subject's ~8,500 training scenes). Blending the 10-run MLP with 1 Real-Only `Mimir-BIT` + 1 Real+Synth `Mimir-BIT` (both `seed = 0`, `w_bit = 0.45` selected automatically via `VAL-72K` sweep in `scripts/train_mimir_bit.py`; note `val_u` is reused for ES and `w_bit` selection) yields the +4.12pp jump at 73,000-way.
8. **Optional CSLS (reported separately):** Cross-domain similarity local scaling (`k = 3`, strictly inductive using each subject's val predictions and Subject 1's train image bank) penalizes "hub" images and predictions that sit close to everything. Because it changes the scoring compared to MindEye2, it stays on its own line.

---

## From 21.6% to 99.45%

I built this step by step, trying to understand why each version failed before moving to the next one:

![Progression from 21.6% ridge baseline to 99.20% (v1 MLP) and 99.45% (v2 Hybrid)](assets/progression.png)

| Stage | Milestone | Eval Split | Image / Brain (300-way) | What changed |
|---|---|---|---|---|
| 1 | Ridge regression -> OpenCLIP ViT-H/14 | Subj 1 test | 21.6% / 37.3% | First working decoder, heavy hubness (16pt gap between directions) |
| 2 | + Mean centering + lambda re-tune | Subj 1 test | 46.4% / 48.6% | Subtracting the mean direction fixed most of the hubs (+25pt) |
| 3 | + Human-aligned target (`DreamSim-SynCLR` CLS) | Subj 1 test | 69.6% / 77.5% | Swapping CLIP for DreamSim added +23pt on the exact same ridge |
| 4 | + Contrastive loss (still a linear decoder) | Subj 1 test | 91.0% / 87.6% | Training directly for cosine ranking instead of MSE (+21pt) |
| 5 | + 8-subject shared MLP + MixCo (10 runs) | Subj 1 test | 94.3% / 94.6% | Multi-subject data + MixCo stopped the MLP from overfitting |
| 6 | + 4x4 patch tokens + 4-subj ES + per-subj FT | 4-subj test | 97.81% / 97.97% | Spatial patch grid broke the single-vector ceiling (+3.3 val) |
| 7 | + `tau = 0.02` + 30-ep cosine LR + retrieval ES | 4-subj test | 99.20% / 99.37% | Re-tuning `tau` and early stopping for 12,288-d targets (+1.4 test, +3.0 on s7) |
| 8 | + `Mimir-BIT` (`V2C K=128`) + Synth 7T fMRI | **4-subj test** | **99.45% / 99.56%** | Single BIT (1 seed: 98.88/99.01%); hybrid jumps 73k 82.53% -> **86.65%** |

---

## What I Actually Learned

1. **Human-aligned vision models beat standard backbones by a huge margin.**
   When I tested 13 vision models with ridge regression on Subject 1 validation (mean of image + brain 300-way), `DreamSim-SynCLR` (**81.4%**) and `DreamSim` (**79.6%**) crushed `OpenCLIP ViT-H/14` (**55.0%**), `SigLIP2` (**55.2%**), `CLIP ViT-L/14` (**46.2%**), `DINOv2` (**27.4%**), and `MAE` (**15.9%**). The clearest proof was `DINO` (**63.4%**) vs `DreamSim-DINO` (**74.1%**): +10.7 points on the exact same network, purely from human-similarity LoRA tuning.
2. **Spatial resolution peaks right at 4x4.**
   Moving from one 768-d `[CLS]` vector to a 4x4 patch grid was the biggest single jump (+3.29pp on val). When I tested other grid sizes, 2x2 dropped -3.27pp and 7x7 flattened out (-0.05pp). Early visual cortex is laid out spatially like a map of the visual field (retinotopy), so a 4x4 grid may line up well with what 1.8 mm fMRI can actually resolve, though higher target capacity could also play a part.
3. **Old contrastive temperatures break when target dimension jumps 16x.**
   I originally tuned `tau = 0.05` on 768-d `[CLS]` vectors and forgot to revisit it after switching to 12,288-d patches. In 12,288 dimensions, cosines between random vectors sit much closer to zero, so `0.05` kept the softmax too flat and wasted gradient on easy negatives. Dropping `tau` to **0.02** focused the loss on the hard confusable negatives, cut off-diagonal cosine std from `0.079` down to `0.051`, and added **+2.72pp** on `Val-Hard` (+4.20pp on 2,500-way image retrieval).
4. **Cross-entropy `val_loss` stops training ~10 epochs too early.**
   At `tau = 0.02`, validation cross-entropy hit its minimum around epoch 12 and started rising from logit overconfidence, even while actual 500-way retrieval kept climbing through epochs 24 to 28. Early-stopping directly on 500-way retrieval with a 30-epoch cosine LR schedule added another **+0.60pp** on `Val-Hard` (+1.15pp on 2,500-way distractors that early stopping never saw, so it was real generalization and not val overfitting).
5. **Simpler architecture beat the "obvious" upgrades.**
   - Adding `GELU` right after the subject adapter dropped `Val-Hard` by **-2.47pp**, and dropping the shared linear layer + adding `LayerNorm` dropped it by **~-3.5pp**. Each subject seems to need a clean linear alignment into a shared subspace before any nonlinearity.
   - Normalizing each of the 16 predicted patches separately (`token_norm`) hurt slightly (-0.57pp on 1-run 2,500-way). Keeping one global L2 norm lets sharper, higher-SNR center patches carry more weight than noisy corners.

---

## Full Ablation Log (Validation Only)

Every decision was judged on validation data using a **paired bootstrap over images (95% CI)**, keeping a change only when the full interval stayed above 0. Once 300-way val got close to the ceiling (~98.3%, leaving only 5 to 10 misses per subject), later ablations used a harder unsaturated metric: **`Val-Hard`** = mean of **2,500-way image retrieval** (500 val images + 2,000 distractors from other subjects' train sets) and **500-way brain retrieval**, pooled across all 4 subjects (2,000 items).

<details>
<summary>Show all 21 validation ablations</summary>

| Change | Val gain (95% CI) | Kept? |
|---|---|---|
| Ridge regression -> contrastive linear -> 8-subject MLP | 81.4 -> 90.3 -> 95.9 | yes |
| **Patch tokens (4x4) instead of one `[CLS]` vector** | **+3.29 [+2.22, +4.55]** | **yes** |
| **Temperature `tau = 0.02` instead of `0.05`** (`Val-Hard`, 3 runs) | **+2.72 [+2.13, +3.38]** | **yes** |
| **Early-stop on 500-way retrieval + 30-ep cosine LR** (on top of `tau = 0.02`) | **+0.60 [+0.22, +0.98]** | **yes** |
| CSLS, `k = 3` (inductive hubness fix) | +1.80 [+1.18, +2.49] | yes, separate line |
| Per-subject fine-tune (pooled over 4 subjects) | +0.30 [+0.14, +0.46] | yes |
| LR schedule (OneCycle, 12 epochs, `tau = 0.05`) | +0.10 [-0.51, +0.80] | no |
| SoftCLIP phase after MixCo | -0.88 [-1.58, -0.15] | no |
| Same-image repeat mixup | -0.32 [-0.84, +0.23] | no |
| Extra negatives from all train images | -0.35 [-1.07, +0.45] | no |
| + DreamSim fusion on top of patch tokens | +0.11 [-0.19, +0.48] | no |
| + CLIP ViT-H/14 patch tokens fusion | +0.13 [-0.16, +0.43] | no |
| Residual trunk (2 blocks, `H = 1024`) | +0.14 [-0.10, +0.37] | no |
| Unique-image batches (no repeat negatives, `Val-Hard`) | +0.22 [-0.22, +0.72] | no |
| Per-token L2 normalization (`Val-Hard`) | -0.08 [-0.50, +0.35] | no |
| Weight EMA (`Val-Hard`) | -0.40 [-0.90, +0.05] | no |
| Grid 2x2 / 7x7 vs 4x4 (`Val-Hard`) | -3.27 [-4.02, -2.50] / -0.05 [-0.58, +0.45] | no (4x4 is peak) |
| Multi-layer `[block 8, block 11]` + unique-image batches (`Val-Hard`) | +0.22 [-0.15, +0.63] | no (kept simpler b11) |
| GELU right after adapter (`Val-Hard`) | -2.47 [-3.15, -1.80] | no |
| Wider 1-layer head (`H = 2048`, LayerNorm + GELU, shared linear dropped) | ~-3.5 (2 seeds) | no |
| Direct cosine loss (`aux_cos`, `tau = 0.05`) / SigLIP loss | -0.33 [-0.72, +0.08] / collapsed | no |

</details>

---

## Honest Notes & Limitations

- **Test set usage:** Every choice was gated on validation data, but the test set was not untouched across the whole project. I scored test at milestones along the way, including a mid-project 4-subject check where subjects 2, 5, and 7 lagged (which motivated 4-subject early stopping and per-subject fine-tuning) and an earlier `tau = 0.05` checkpoint (97.81% / 97.97%). All final ablations ran strictly on validation (`Val-Hard`), and the final recipe was frozen before its test score (99.20% / 99.37%).
- **One rule changed late:** For per-subject fine-tuning, I first judged each subject alone. After seeing the per-subject numbers, I switched to one pooled test across all 4 subjects so I wouldn't cherry-pick from small differences. The pooled gain was clearly above 0.
- **Single model vs. ensemble:** MindEye2's Table 1 score (98.3% / 98.8%) is a single model with no ensembling, so the **1-run v1 MLP (98.49% / 98.71%, mean of 10)** and **1-run v2 `Mimir-BIT + Synth` (98.88% / 99.01%, single seed)** rows are the direct comparisons (the +0.21pp brain-retrieval margin on v2 is from 1 seed). The blend weight `w_bit` is swept strictly on `VAL-72K` in `scripts/train_mimir_bit.py`; the synthetic noise range `U(1.10, 1.65)` was chosen from earlier validation tuning and is fixed in code.
- **Shared vs. standalone V2C / Forward Encoder cache:** The published v2 numbers reused the multi-scale `V2C` (VAE + SynCLR) and 1152-d Forward Encoder caches generated by `mimir-reconstructor` in `data/models/reconstruct_v3_bit/`. Running `scripts/train_mimir_bit.py` standalone (without `mimir-reconstructor`, or with `--standalone`) builds SynCLR-only V2C clusters and 512-d Forward Encoders from scratch, so exact numbers may differ slightly from the shared-cache run. The `2-run Hybrid (1r MLP+Syn + 1r BIT+Syn)` row above was an ablation arm from the v2 study and is not trained by default in `train_mimir_bit.py`.
- **Different target space & task scope:** MindEye2 maps fMRI to OpenCLIP ViT-bigG/14 because it also has to reconstruct images through a diffusion model. This model is **retrieval-only** and uses DreamSim-SynCLR patch space picked specifically for retrieval. The 300-way task and NSD split are identical, so the comparison is close, not exact.
- **Subject 7 is the hardest** (v1: 98.39% / 98.48%; v2: 98.74% / 98.75% on 300-way and 77.80% on 73,000-way), matching MindEye2 and NSD's lower SNR for Subject 7.
- **Image reconstruction:** Implemented separately in [mimir-reconstructor](https://github.com/Alpha9584/mimir-reconstructor) (Mimir-BIT + synthetic 7T fMRI + FlowPrior v4 + ControlNet-Tile + Qwen-Image-2.1-Turbo on the same RTX 5070).

---

## Reproduce

1. **Get access to NSD:** Accept the [NSD terms of use](https://naturalscenesdataset.org/). The raw data is not in this repo.
2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```
   *(Install CUDA PyTorch first from the PyTorch index, see [requirements.txt](requirements.txt).)*
3. **Download the MindEye2 NSD packaging** (betas, trial tars, and 224x224 COCO images; needs roughly 60 to 100 GB of disk including caches):
   ```bash
   python scripts/download_subjects.py
   ```
4. **Build the trial tables** (`data/subjects/subj0X/trials.csv`):
   ```bash
   python scripts/build_trials.py
   ```
5. **Train the v1 10-run MLP core:** Run [rebuild.ipynb](rebuild.ipynb) from the repo root with `TRAIN = True`. The first run extracts the 4x4 DreamSim-SynCLR patch features (~1.8 GB), then trains 10 seeded runs (~37 min total) and saves weights to `data/models/final_ft/`. Set `TRAIN = False` afterwards to load saved weights and score in about 20 seconds.
6. **Train the v2 `Mimir-BIT` + Synthetic 7T fMRI upgrade** (builds `V2C K=128` clusters + 8-subject Forward Encoders on train splits, trains Real and Real + Synthetic `Mimir-BIT`, sweeps `w_bit` on `VAL-72K`, and saves both `synclr_v1_10run_preds.pt` and `synclr_v2_hybrid_preds.pt`; pass `--standalone` to force SynCLR-only caches):
   ```bash
   python scripts/train_mimir_bit.py --data-dir data
   ```
7. **Run the strict `300-way -> 73,000-way` gallery-scaling stress test** (with paired bootstrap 95% CI against the v1 10-run baseline):
   ```bash
   python scripts/eval_73k_scaling.py --data-dir data \
     --preds data/models/decoder_v2_ablation/synclr_v2_hybrid_preds.pt \
     --baseline data/models/decoder_v2_ablation/synclr_v1_10run_preds.pt
   ```

All paths are relative to the repo root. Tested on one RTX 5070 (12 GB VRAM).

## Repo Layout

```
rebuild.ipynb                  end-to-end v1 MLP pipeline (data -> features -> 10-run training -> results)
scripts/
  download_subjects.py         NSD subject betas, trials, and 224x224 COCO download
  build_trials.py              per-subject trial table builder
  train_mimir_bit.py           v2 Mimir-BIT (V2C K=128 + 8x synthetic 7T fMRI) + VAL-locked hybrid
  eval_73k_scaling.py          300-way, 1,000-way, and strict 73,000-way gallery-scaling benchmark
assets/                        progression chart, 73k scaling chart, and 1,000-way retrieval gallery
requirements.txt               minimal dependencies
```

## Credits

- **Data:** [Natural Scenes Dataset](https://naturalscenesdataset.org/) (Allen et al., 2022), packaged by [MindEye2](https://github.com/MedARC-AI/MindEyeV2) (Scotti et al., 2024).
- **Image features:** [DreamSim](https://github.com/ssundaram21/dreamsim) (Fu et al., 2023).
- **Stimulus images:** [MS-COCO](https://cocodataset.org/).

*El Psy Kongroo.*
