<div align="center">

<a href="https://www.inclusion-ai.org/Uni-merge/">
  <img src="docs/assets/unimerge-banner.png" alt="Uni-merge: Standing on Open Giants. Zero Retraining." width="100%">
</a>

<br>

<h1>
  <img src="docs/assets/unimerge-logo.png" alt="Uni-merge Logo" width="44" align="absmiddle">&nbsp;&nbsp;Uni-merge
</h1>

<p>
  <strong>Standing on the Shoulders of Open Giants — Unified Training-Free Model Merging for LLMs and MLLMs</strong>
</p>

<p>
  <strong>🌐 English</strong> &nbsp;|&nbsp; <a href="README_ZH.md">简体中文</a>
</p>

<p>
  <a href="https://www.inclusion-ai.org/Uni-merge/"><img src="https://img.shields.io/badge/Project%20Page-Live%20Hub-1E4D9B?style=flat-square&logo=googlechrome&logoColor=white" alt="Project Page"></a>
  <a href="https://huggingface.co/collections/inclusionAI/uni-merge"><img src="https://img.shields.io/badge/HuggingFace-Models%20%26%20Bench-fbbf24?style=flat-square&logo=huggingface&logoColor=111827" alt="HuggingFace Collection"></a>
  <a href="#research-benchmark"><img src="https://img.shields.io/badge/Papers-arXiv-b91c1c?style=flat-square&logo=arxiv&logoColor=white" alt="Papers"></a>
  <a href="#contact"><img src="https://img.shields.io/badge/Contact-Team-0d9488?style=flat-square&logo=gmail&logoColor=white" alt="Contact"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache--2.0-475569?style=flat-square" alt="Apache-2.0 License"></a>
</p>

<p>
  <a href="#news"><strong>🔥 News</strong></a> ·
  <a href="#models"><strong>📦 Models</strong></a> ·
  <a href="#methods"><strong>🧰 Toolkit</strong></a> ·
  <a href="#research-benchmark"><strong>📚 Papers &amp; Benchmark</strong></a> ·
  <a href="#quick-start"><strong>⚡ Quick Start</strong></a> ·
  <a href="#contact"><strong>📬 Contact</strong></a>
</p>

</div>

---

**Standing on the shoulders of open-source giants**, **Uni-merge** is an open-source, training-free model merging toolkit that fuses top general and vertical **LLM & MLLM** specialists into one stronger, deployable model — **zero retraining, zero inference overhead**.

<a id="news"></a>
## 🔥 News & Releases

**📦 Models**
- `[2026-12-28]` **All-Scale Official `imatrix GGUF`** released in-repo across all 9 checkpoints (`Qwen4-35B-A3B` & `Qwen3.5 0.8B–9B`) — [HF Collection ↗](https://huggingface.co/collections/inclusionAI/uni-merge)
- `[2026-12-27]` **Qwen4-35B-A3B MoE 10-in-1** (3 Full + 7 LoRA): All-19 **`+2.51`** · SecEval **`+17.4`** · C-Eval **`+16.3`** — [Qwen4 MoE ↓](#qwen4-moe-10in1)
- `[2026-12-23]` **Domain-Mix 16-in-1 (0.8B–9B)** General + Vertical flagship: 9B MATH-500 **`+29.8`** · EmbSpatial **`+11.2`** — [Models ↓](#models)
- `[2026-12-22]` **General-10in1 (0.8B–9B)** Reasoning flagship: 9B MATH-500 **`+36.2`** · LiveCode **`+21.7`** — [Models ↓](#models)

**🔬 Methods**
- `[2026-12-30]` **`InvSpec` & `PythaFold`** released: quadruple-invariant single-Cholesky RDR-8 spectral solver + zero-Gram block-foldable nonlinear transport — [Toolkit ↓](#methods)
- `[2026-12-29]` **`ModuleFit`** paper released: FP64 4-stage hierarchical activation fitting for high-conflict **2B & 0.8B** merges — [arXiv:2612.44671 ↗](https://arxiv.org/abs/2612.44671)
- `[2026-12-24]` **`CalibFlow`** (incl. **`CADS-Flow`** & **`TR-CalibFlow-MoE`**) paper released: general anchor (`λ_gen`), 2-pass smooth IRLS & 3D sparse MoE slicing — [arXiv:2612.38977 ↗](https://arxiv.org/abs/2612.38977)

**🧰 Toolkit**
- `[2026-12-30]` **`19 Solvers`** (13 community + 6 in-house) with native **`Gemma-4` hybrid RoPE** & **`6 MoE Families`** support — [MoE Support ↓](#moe-support)
- `[2026-12-27]` Zero-copy **Full + 3D MoE LoRA** hybrid loading with **`60×+ SparseDelta`** lossless streaming — [Quick Start ↓](#quick-start)
- `[2026-12-23]` **`Auto-Merge Agent`** (`SKILL.md`): automated license audit & answer-free calibration builder across **9 domains** — [Agent Skill ↗](skills/unimerge-auto-merge/SKILL.md)

**🧪 Benchmark**
- `[2026-12-29]` **MergeBench-VL Validation Pack**: model-grouped `1k / 3k / 256` calibration & validation sets across **`34,269 shared images`** — [Validation Data ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/validation_dataset/README.md)
- `[2026-12-23]` **MergeBench-VL (12 Experts · 6 MLLM Domains)**: Qwen3.5-9B `69.22 → 81.48` (**`+12.26`**), Gemma-4-12B-IT `55.10 → 68.81` (**`+13.71`**), **25 reproducible evals** — [HF Hub ↗](https://huggingface.co/inclusionAI/MergeBench-VL)

<a id="models"></a>
## 📦 Released Checkpoints

> [!TIP]
> **Which series should I use?** Choose **[Domain-Mix 16-in-1](#domain-mix-16in1)** for broadest General + Vertical coverage (10 general + 6 medical/e-commerce/embodied/multilingual specialists), or **[General-10in1](#general-10in1)** for peak general & reasoning gains.
> Tables below mirror our [Project Page](https://www.inclusion-ai.org/Uni-merge/#models): each cell reports **category-level average gain vs Base** (`+Δ` across improved benchmarks) alongside top benchmark jumps. Full positive-gain breakdowns (`Category | Benchmark | Base | UniMerge | Δ vs Base`) live in each [HuggingFace model card](https://huggingface.co/collections/inclusionAI/uni-merge) and the interactive explorer.

<a id="qwen4-moe-10in1"></a>
### ⚡ UniMerge Qwen4-MoE 10-in-1 Series (Sparse-MoE Hybrid · 3 Full + 7 LoRA · Apache-2.0)

<table>
  <thead>
    <tr>
      <th rowspan="2" align="left">Model</th>
      <th rowspan="2" align="center">Avg Gain<br><sub>(vs Base)</sub></th>
      <th align="center">General Benchmarks</th>
      <th colspan="3" align="center">Specialist Benchmarks</th>
    </tr>
    <tr>
      <th align="center">General-9 (6 gains)</th>
      <th align="center">LLM Specialist</th>
      <th align="center">MLLM Specialist</th>
      <th align="center">Thinking Reasoning</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1"><strong>UniMerge Qwen4-35B-A3B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen4-35B-A3B-General-10in1/tree/main/gguf">GGUF</a><br><sub>Qwen4-35B-A3B · 3 Full + 7 LoRA · Base-Anchored CalibFlow<br>Retention <strong>103.59%</strong> · Strict Absorption <strong>99.09%</strong> (10/10 audited; gains <strong>101.95%</strong>)</sub></td>
      <td align="center"><strong>+4.7</strong><br><sub>14 gains (All-19 +2.5)</sub></td>
      <td align="center"><strong>+4.0</strong><br><sub>C-Eval 59.8→76.1, IFEval +5.4, MMMU +1.0</sub></td>
      <td align="center"><strong>+6.9</strong><br><sub>SecEval 60.6→78.0, CTI-MCQ +11.4, HE+ +3.1, BFCL +2.0</sub></td>
      <td align="center"><strong>+1.6</strong><br><sub>TVGBench-Halo 34.6→36.2</sub></td>
      <td align="center"><strong>+3.1</strong><br><sub>MATH-500 79.6→83.0, LiveCode +2.9</sub></td>
    </tr>
  </tbody>
</table>

<a id="domain-mix-16in1"></a>
### 🚀 UniMerge Domain-Mix 16-in-1 Series (Flagship · General + Vertical)

<table>
  <thead>
    <tr>
      <th rowspan="2" align="left">Model</th>
      <th rowspan="2" align="center">Avg Gain<br><sub>(vs Base)</sub></th>
      <th align="center">General Benchmarks</th>
      <th colspan="5" align="center">Specialist Benchmarks</th>
    </tr>
    <tr>
      <th align="center">Common-8</th>
      <th align="center">LLM General</th>
      <th align="center">LLM Vertical</th>
      <th align="center">MLLM General</th>
      <th align="center">MLLM Vertical</th>
      <th align="center">16K Thinking</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-9B-DomainMix-16in1"><strong>UniMerge 9B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-9B-DomainMix-16in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-9B</sub></td>
      <td align="center"><strong>+7.5</strong><br><sub>19 gains</sub></td>
      <td align="center"><strong>+1.6</strong><br><sub>MMStar +3.0</sub></td>
      <td align="center"><strong>+21.5</strong><br><sub>GSM8K 69.8→95.4</sub></td>
      <td align="center"><strong>+4.9</strong><br><sub>AfriMMLU +8.2</sub></td>
      <td align="center"><strong>+5.2</strong><br><sub>ScreenSpot +5.1, HR-4K +6.0</sub></td>
      <td align="center"><strong>+4.8</strong><br><sub>EmbSpatial 70.4→81.6</sub></td>
      <td align="center"><strong>+20.6</strong><br><sub>MATH-500 51.2→81.0</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-4B-DomainMix-16in1"><strong>UniMerge 4B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-4B-DomainMix-16in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-4B</sub></td>
      <td align="center"><strong>+8.0</strong><br><sub>22 gains</sub></td>
      <td align="center"><strong>+6.9</strong><br><sub>MMMU 40.4→56.3</sub></td>
      <td align="center"><strong>+18.1</strong><br><sub>MMLU 57.0→83.0</sub></td>
      <td align="center"><strong>+3.5</strong><br><sub>AfriMMLU +5.2, BLUEX +5.0</sub></td>
      <td align="center"><strong>+3.0</strong><br><sub>ZoomBench +4.4, OCR +3.4</sub></td>
      <td align="center"><strong>+6.5</strong><br><sub>EmbSpatial +11.0, EcomQA +6.9</sub></td>
      <td align="center"><strong>+15.7</strong><br><sub>MATH-500 50.4→79.0</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-2B-DomainMix-16in1"><strong>UniMerge 2B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-2B-DomainMix-16in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-2B</sub></td>
      <td align="center"><strong>+11.1</strong><br><sub>21 gains</sub></td>
      <td align="center"><strong>+3.2</strong><br><sub>MMMU 36.0→43.4</sub></td>
      <td align="center"><strong>+46.1</strong><br><sub>GSM8K 20.7→81.0</sub></td>
      <td align="center"><strong>+3.7</strong><br><sub>MedMCQA +3.7</sub></td>
      <td align="center"><strong>+4.7</strong><br><sub>ThaiOCR +14.1</sub></td>
      <td align="center"><strong>+5.2</strong><br><sub>VQA-RAD +6.6, PathVQA +6.5</sub></td>
      <td align="center"><strong>+24.8</strong><br><sub>MATH-500 12.0→57.8</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1"><strong>UniMerge 0.8B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-DomainMix-16in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-0.8B</sub></td>
      <td align="center"><strong>+12.1</strong><br><sub>20 gains</sub></td>
      <td align="center"><strong>+10.5</strong><br><sub>ARC-C 43.4→66.3, IFEval +4.8</sub></td>
      <td align="center"><strong>+49.0</strong><br><sub>MMLU 3.9→52.8, GSM8K +49.0</sub></td>
      <td align="center"><strong>+3.5</strong><br><sub>AfriMMLU +5.2, MedQA +3.3</sub></td>
      <td align="center"><strong>+1.7</strong><br><sub>Jev-Decisions +2.2, ScreenSpot +1.1</sub></td>
      <td align="center"><strong>+4.9</strong><br><sub>EmbSpatial 57.9→65.5, ThaiOCR +4.9</sub></td>
      <td align="center"><strong>+13.6</strong><br><sub>MATH-500 0.0→30.6, LiveCode +6.3</sub></td>
    </tr>
  </tbody>
</table>

<a id="general-10in1"></a>
### ✨ UniMerge General-10in1 Series (Recommended · General)

<table>
  <thead>
    <tr>
      <th rowspan="2" align="left">Model</th>
      <th rowspan="2" align="center">Avg Gain<br><sub>(vs Base)</sub></th>
      <th align="center">General Benchmarks</th>
      <th colspan="3" align="center">Specialist Benchmarks</th>
    </tr>
    <tr>
      <th align="center">Common-8</th>
      <th align="center">LLM General</th>
      <th align="center">MLLM General</th>
      <th align="center">16K Thinking</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-9B-General-10in1"><strong>UniMerge 9B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-9B-General-10in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-9B</sub></td>
      <td align="center"><strong>+8.4</strong><br><sub>18 gains</sub></td>
      <td align="center"><strong>+1.3</strong><br><sub>MMStar 67.5→70.8</sub></td>
      <td align="center"><strong>+22.8</strong><br><sub>GSM8K 69.8→96.1, MMLU +19.3</sub></td>
      <td align="center"><strong>+4.2</strong><br><sub>HR-4K +6.9, ScreenSpot +3.9</sub></td>
      <td align="center"><strong>+23.7</strong><br><sub>MATH-500 51.2→87.4, LiveCode +21.7</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-4B-General-10in1"><strong>UniMerge 4B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-4B-General-10in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-4B</sub></td>
      <td align="center"><strong>+10.4</strong><br><sub>16 gains</sub></td>
      <td align="center"><strong>+8.5</strong><br><sub>MMMU 40.4→60.7, BBH +18.5</sub></td>
      <td align="center"><strong>+19.0</strong><br><sub>MMLU 57.0→80.4, GSM8K +18.9</sub></td>
      <td align="center"><strong>+3.6</strong><br><sub>ZoomBench +6.4, OCR +4.4</sub></td>
      <td align="center"><strong>+17.9</strong><br><sub>MATH-500 50.4→80.4</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-2B-General-10in1"><strong>UniMerge 2B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-2B-General-10in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-2B</sub></td>
      <td align="center"><strong>+18.7</strong><br><sub>14 gains</sub></td>
      <td align="center"><strong>+4.5</strong><br><sub>MMMU 36.0→48.6</sub></td>
      <td align="center"><strong>+47.7</strong><br><sub>GSM8K 20.7→79.8, MMLU +36.4</sub></td>
      <td align="center"><strong>+12.5</strong><br><sub>ThaiOCR +21.4, TurkishOCR +14.0</sub></td>
      <td align="center"><strong>+34.0</strong><br><sub>MATH-500 12.0→65.8, GPQA +34.3</sub></td>
    </tr>
    <tr>
      <td align="left"><a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-General-10in1"><strong>UniMerge 0.8B</strong></a> · <a href="https://huggingface.co/inclusionAI/Uni-Merge-Qwen3.5-0.8B-General-10in1/tree/main/gguf">GGUF</a><br><sub>Qwen3.5-0.8B</sub></td>
      <td align="center"><strong>+16.1</strong><br><sub>14 gains</sub></td>
      <td align="center"><strong>+16.0</strong><br><sub>ARC-C 43.4→72.3, MMBench +18.8</sub></td>
      <td align="center"><strong>+39.9</strong><br><sub>GSM8K 0.0→46.1, MMLU +33.6</sub></td>
      <td align="center"><strong>+7.9</strong><br><sub>Jev-Decisions 35.0→60.0, HR-4K +3.6</sub></td>
      <td align="center"><strong>+11.1</strong><br><sub>GPQA 0.0→20.2, MATH-500 +12.0</sub></td>
    </tr>
  </tbody>
</table>

> Interactive category-level breakdowns (`Category | Benchmark | Base | UniMerge | Δ vs Base`), specialist rosters, and merging recipes (`9B` CalibFlow / `4B` CADS-Flow / `2B & 0.8B` ModuleFit for Domain-Mix; `9B/4B/2B` CADS-Flow / `0.8B` CalibFlow `λ_gen=1.0` for General-10in1) are on our [Project Page](https://www.inclusion-ai.org/Uni-merge/#models) and each [HuggingFace model card](https://huggingface.co/collections/inclusionAI/uni-merge). Under the unified default thinking protocol, `Qwen3.5-0.8B` Base loops without closing `</think>` on thinking benchmarks; merging restores normal `</think>` termination.

<a id="capabilities"></a>
<a id="merge-toolkit"></a>
<a id="methods"></a>
## 🧰 Merge Toolkit

- **19 merging methods** — Run InvSpec (RDR-8), PythaFold (0-GB Gram), CalibFlow (dense & Sparse-MoE), CADS-Flow, ModuleFit, and 14 baselines across PMB, SMB, and EMPP from one CLI.
- **Dense & Sparse-MoE LLM/MLLM merging** — Supports dense models (`Qwen3.5`, `Gemma-4`, etc.) and **6 Qwen Sparse-MoE families** with text-only vision isolation (see [Sparse-MoE Architecture Support](#moe-support)).
- **Zero-copy hybrid inputs** — Mix full BF16 weights, PEFT / 3D MoE LoRAs, and lossless streaming SparseDeltas without writing expanded intermediate checkpoints.
- **Auto-Merge Agent** — Discover experts, audit licenses, prepare answer-free calibration data (16–256 samples per expert for CADS-Flow, CalibFlow, InvSpec, and 24 for zero-Gram PythaFold), and plan the merge.

### Supported Merging Methods (19 Baselines)

Calibration budgets are per expert and configurable via `--samples-per-expert` (no upper limit on the number of experts, `K ≥ 2`). A dash indicates a data-free method. The optional general calibration budget for CalibFlow, InvSpec, and PythaFold is independent of the per-expert budget.

| Backend | Method (`--baseline`) | Aliases | Samples / expert | Description |
| :--- | :--- | :--- | ---: | :--- |
| PMB | `mean` | — | — | Equal-weight parameter averaging. |
| PMB | `ta` | `task-arithmetic` | — | Task Arithmetic over expert updates relative to the Base. |
| PMB | `ta-svc` | `svc` | — | Task Arithmetic followed by Singular Value Calibration. |
| PMB | `mean-svc` | — | — | Weight averaging followed by Singular Value Calibration. |
| PMB | `ta-csp` | `csp` | — | Task Arithmetic with Conflict Subspace Projection. |
| PMB | `mean-csp` | — | — | Averaging with Conflict Subspace Projection. |
| PMB | `optmerge` | — | — | Compact-SVD matrix optimization of expert updates. |
| PMB | `poe-ebm` | `poe` | — | Product-of-experts energy-based merging. |
| PMB | `wudi` | — | — | Data-free task-interference reduction with matrix-level optimization. |
| SMB | `regmean` | — | 256 | Activation-Gram regression with a closed-form solve. |
| SMB | `esm` | — | 32 | Essential Subspace Merging using activation displacement. |
| SMB | `regmean-plusplus` | `regmean++` | 256 | Sequential blockwise regression using the merged prefix. |
| SMB | **`modulefit`** | `module-fit` | 256 | Hierarchical linear, attention, FFN, and block fitting with an FP64 linear solve. [Paper](#research-benchmark) |
| SMB | **`cads-flow`** | `cads`, `cads-step1` | 16–256 (default 256) | Conflict-aware dual-subspace spectral flow with one solve. [Paper](#research-benchmark) |
| SMB | **`cads-flow-irls`** | `cads-irls` | 16–256 (default 256) | Two-pass spectral flow with functional-residual reweighting. |
| SMB | **`calibflow`** | `cads-flow-v2` | 16–256 (default 256) | General-anchor regularization (λ_gen) and two-pass smooth-tanh IRLS with a frozen Base carrier. [Paper](#research-benchmark) |
| SMB | **`invspec`** | `inv-spec`, `calibflow-v2`, `calibflow-inv` | 16–256 (default 256) | Quadruple-invariant single-Cholesky RDR-8 rational spectral flow + quadratic FP64 leverage projection + 0-FLOP `CoNorm` (23–35× faster than `eigh`, zero clone/noise drift). |
| SMB | **`pythafold`** | `pytha-fold`, `foldmerge`, `fold-merge`, `pd-fbt` | 16–48 (default 24) | **0-GB Gram** pollution-proof subspace-constrained foldable Pythagorean block transport (`L_PD+` + auto `κ_PD`), natively unlocking joint MoE Top-K router + 3D expert co-adaptation with 0 inference overhead. |
| EMPP | `expert-merging-plus` | `empp`, `em++`, `expert-merging++` | 10 | Two-stage teacher–student hidden-state and output alignment. |

CalibFlow extends CADS-Flow-IRLS with a general-domain Gram regularizer whose target update is zero relative to the Base. **InvSpec** upgrades the spectral flow with Marchenko–Pastur noise gating, quality-weighted clone deduplication, deadzone-log scale invariance, quadratic FP64 leverage projection, single-Cholesky RDR-8 solves (`23–35×` faster than `eigh`), and 0-FLOP anchored `CoNorm` 1D norms. **PythaFold** eliminates FP32 Gram caches completely (`0 GB` Gram), performing block-wise foldable nonlinear functional transport directly inside the clean expert subspace (unlocking MoE routers `mlp.gate` alongside 3D experts and 1D norms, then algebraically folding back to native BF16 weights).

#### Frontier Solver Selection: `InvSpec`, `PythaFold`, `CalibFlow / TR-CalibFlow`, & `ModuleFit`

| Regime | Recommended Solver | Key Flags | Rationale |
| :--- | :--- | :--- | :--- |
| **9B–12B+ Dense / Hybrid VLM** | **`InvSpec`** | `--baseline invspec --lambda-gen 1.0 --general-data ...` | #1 Pareto on 25-bench Qwen3.5-9B (`98.10%`) & Gemma-4-12B-IT (`98.93%`), `23–35×` faster than `eigh`, `0.0002%` drift under clones/noise. |
| **256E+ Sparse-MoE / 0-GB Gram Budget** | **`PythaFold`** | `--baseline pythafold --parameter-scope qwen4-moe --general-data ... --general-samples 72` | **0 GB Gram** (saves `>360 GB`), unlocks Top-K MoE routers (`40/40` layers co-adapted, `+3.27 pp` over frozen-router `CalibFlow` on 35B MoE) & #1 on cross-regime 4B (`67.44%`). |
| **0.8B–2B Dense (high `K`)** | **`ModuleFit`** | `--baseline modulefit` | Hierarchical linear → attention → FFN → block fitting prevents compact-model collapse (`K=16`). |
| **27B–31B Heterogeneous Dense** | **`TR-CalibFlow`** | `--baseline calibflow --calibflow-init-mode zero --calibflow-trust-cap 0.35 --lambda-gen 1.0` | Tames heterogeneous community update energies (up to `185×` spread) without hurting generalist stability. |
| **35B–125B+ Sparse-MoE (Gram-anchored)** | **`TR-CalibFlow-MoE`** | `--baseline calibflow --calibflow-init-mode zero --calibflow-trust-cap 0.025 --lambda-gen 1.0 --calibflow-moe-lambda-ratio 1.0` | Adds 3D unrouted-slice protection (`α_{k,e}=0`) + MoE-level safety anchoring with manual trust-region cap. |

> **5-Step Expert Curation Checklist** (full 10 battle-tested rules in [`skills/unimerge-auto-merge/SKILL.md`](skills/unimerge-auto-merge/SKILL.md)): **(1) Lineage & license audit** (same base/vocab, Apache-2.0/MIT, reject quantized shells & uncensored/abliterated variants) → **(2) Scale-aware pool size** (`K=8–10` dense, `K=5–8` high-SNR for 100B+ MoE) → **(3) One orthogonal champion per domain** (verified positive delta over Base; prefer Full BF16 over `r=4` LoRA) → **(4) Pair counter-balancers** (pair long-CoT with concise/anti-slop, balance Chart/OCR with GUI/Grounding, always keep a **Safety expert + zero-target General/Safety Anchor** `λ_gen>0`) → **(5) 1:1 benchmark binding** (track both Strict Specialist Absorption and Common-7/8 General Retention).

<a id="moe-support"></a>
### 🧩 Sparse-MoE Architecture Support

Uni-merge natively adapts our in-house **CalibFlow** solver and checkpoint pipeline to **Sparse-MoE** backbones across **6 Qwen MoE families** (verified by 207 unit tests):

| MoE Architecture (`model_type`) | Preset Scope Dir (`--parameter-scope`) | Representative Backbones |
| :--- | :--- | :--- |
| `qwen4_moe` | [`configs/qwen4-moe/`](configs/qwen4-moe/) | `Qwen/Qwen4-35B-A3B` (256-expert Top-8 MoE + PLE + Vision) |
| `qwen4_exp` | [`configs/qwen4-exp/`](configs/qwen4-exp/) | `Qwen/Qwen3.8-Flash-Next` (125B+ Sparse-MoE + PLE + Vision) |
| `qwen3_5_moe` | [`configs/qwen35-moe/`](configs/qwen35-moe/) | `Qwen3.5-MoE` hybrid linear-attention + MoE models |
| `qwen3_vl_moe` · `qwen3_moe` · `qwen2_moe` | [`configs/qwen-moe/`](configs/qwen-moe/) | `Qwen3-VL-MoE`, `Qwen3-30B-A3B`, `Qwen2-57B-A14B` |

- **In-House MoE Merging (`CalibFlow` / `TR-CalibFlow`)**: Per-expert-slice calibration for 3D fused routed experts (`gate_up_proj`, `down_proj`, with automatic `alpha=0` fallback on unrouted slices), Base-Anchored Zero-Init (`--calibflow-init-mode zero`) + relative-norm trust-region cap (`--calibflow-trust-cap`) to tame outlier full-SFT experts, Active-Only per-layer participation (preventing `1/K` dilution of surgical adapters), and automatic protection of MoE routers (`mlp.gate`), PLE / N-gram tables, `mtp.*`, and untouched vision layers.
- **Zero-Copy Hybrid Full + PEFT LoRA** ([`core/checkpoint_audit/lora.py`](core/checkpoint_audit/lora.py)): Materializes standard 2D LoRAs, non-prefixed text-backbone LoRAs, `modules_to_save`, and 3D MoE `ParamWrapper` LoRAs on-the-fly alongside full BF16 checkpoints.
- **Lossless SparseDelta Streaming** ([`scripts/extract_sparse_delta.py`](scripts/extract_sparse_delta.py) · [`core/checkpoint_audit/sparse_delta.py`](core/checkpoint_audit/sparse_delta.py)): Extracts and streams lossless sparse deltas for 100B+ MoE checkpoints (`60×+` disk compression) without staging full duplicate weights.

<details><summary><strong>🗂️ Repository Structure</strong></summary>

```text
Uni-merge/
|-- backends/
|   |-- pmb/                  # Parameter-space merging and WUDI
|   |-- smb/                  # Sample-dependent merging and RegMean
|   |   |-- smb/               # CADS-Flow, CalibFlow, InvSpec, PythaFold, ModuleFit, and others
|   |   |-- regmean/           # Layer-partitioned RegMean
|   |   `-- tests/
|   `-- empp/                 # Expert Merging++ and tests
|-- configs/
|   |-- launcher.json         # Default seed and calibration budgets
|   |-- with-vision/          # 19 full-modality scope presets
|   |-- without-vision/       # 19 language-only scope presets
|   |-- gemma4/               # 19 Gemma-4-12B-IT (gemma4_unified / gemma4) scope presets
|   |-- qwen4-moe/            # Qwen4-35B-A3B Sparse-MoE presets & expert rosters
|   |-- qwen4-exp/            # Qwen3.8-Flash-Next (125B+) Sparse-MoE presets
|   |-- qwen35-moe/           # Qwen3.5-MoE scope presets
|   `-- qwen-moe/             # Generalized Qwen3-MoE / Qwen3-VL-MoE / Qwen2-MoE presets
|-- core/
|   |-- baseline.py           # Planning and backend orchestration
|   |-- parameter_scope.py    # Declarative parameter selection (incl. 3D MoE & routers)
|   |-- resource_probe.py     # GPU/VRAM & memory probe (dense + MoE PLE-aware)
|   `-- checkpoint_audit/     # Safetensors, virtual PEFT LoRA, SparseDelta & tokenizer audits
|-- docs/
|   |-- CALIBRATION_DATA.md   # Public registry and private data guide
|   `-- index.html            # Bilingual project page and Expert Radar
|-- scripts/
|   |-- prepare_calib.py      # Build and validate answer-free packs
|   |-- extract_sparse_delta.py # Streaming lossless sparse-delta extractor for 100B+ MoE
|   |-- auto_merge.py         # Discover, audit, plan and run
|   |-- merge.py              # Unified command-line launcher
|   |-- check_dependencies.py # Structural and runtime checks
|   `-- run_tests.py          # Unified test runner (207 tests incl. MoE/LoRA/SparseDelta)
|-- skills/unimerge-auto-merge/SKILL.md  # Portable agent workflow
|-- tests/                    # Interface, solver, and integration tests
|-- LEGAL.md
`-- LICENSE
```

</details>

<details><summary><strong>🎛️ Parameter Scope Customization &amp; Output Artifacts</strong></summary>

**Parameter scope customization**

The 38 preset files under `configs/with-vision/` and `configs/without-vision/` specify tensor treatment independently for each method. Copy a preset to customize it, then pass its absolute path or a directory of per-method JSON files to `--parameter-scope`.

For example, a language-only CalibFlow scope can be declared as follows.

```json
{
  "schema_version": 1,
  "baseline": "calibflow",
  "include_regex": [".*"],
  "exclude_regex": ["^(?:model\\.)?visual\\..*"],
  "exclude_prefixes": ["mtp."],
  "solver_ndim": 2,
  "expert_mean_keys": [
    "model.language_model.embed_tokens.weight",
    "lm_head.weight"
  ],
  "non_solver_policy": "mean_delta",
  "excluded_policy": "base",
  "solve_external_tables": true,
  "cads_visual_policy": "exclude_text_only"
}
```

The include and exclude expressions select eligible tensors. `solver_ndim` specifies matrix-valued solver inputs. `expert_mean_keys` selects equal-weight averaging for designated tables. `non_solver_policy` defines the treatment of other selected tensors, while `excluded_policy` preserves excluded Base parameters. Additional method-specific settings include `modulefit_blocks`, `modulefit_stages`, and `compact_svd`.

Inspect the tensor manifest without loading model weights:

```bash
python core/parameter_scope.py \
  --base /abs/path/to/Base-Model \
  --baseline calibflow \
  --parameter-scope without-vision \
  --output /abs/path/to/scope-manifest.json
```

**Output Artifacts**

A successful merge produces a checkpoint directory compatible with Hugging Face containing `safetensors` weights, the shard index when applicable, and Base model, tokenizer, and processor configuration files. The checkpoint is ready for downstream inference and evaluation in compatible runtimes.

The launcher retains audit and execution records under `<output-parent>/records/merge-<baseline>-*/`, or under `MERGE_RECORDS_ROOT` when configured. Records include the request, resolved configuration, logs, calibration selection where applicable, delivery receipt, and completion marker. SMB methods with blockwise solvers also export `merge_manifest.json` with per-tensor actions, calibration role participation, numerical diagnostics, and file checksums. CalibFlow records general-anchor and reweighting diagnostics and Gram cache hit/miss counts.

</details>

<a id="research-benchmark"></a>
## 📚 Research & Merging Benchmark

### 📄 Research Papers

- **`[2026-12]` ModuleFit** — *ModuleFit: Preserving Module Composition in Model Merge* ([arXiv:2612.44671](https://arxiv.org/abs/2612.44671) · [PDF](https://arxiv.org/pdf/2612.44671) · `--baseline modulefit`): Hierarchical activation fitting for linear layers, attention, FFNs, and whole blocks with an FP64 solve, paired with MergeBench-VL.
- **`[2026-12]` CalibFlow** *(incl. CADS-Flow)* — *CalibFlow: Self-Calibrated Spectral Flow for Training-Free Model Merging* ([arXiv:2612.38977](https://arxiv.org/abs/2612.38977) · [PDF](https://arxiv.org/pdf/2612.38977) · `--baseline calibflow` / `cads-flow`): General-anchor spectral flow (`λ_gen`) and two-pass smooth-tanh IRLS with a frozen Base carrier for unified LLM and MLLM merging.

*All upcoming in-house model merging papers from our team will be listed here and natively integrated into Uni-merge.*

<a id="mergebench-vl"></a>
### 🧪 MergeBench-VL: Standardized Expert Suite & Validation Datasets for MLLM Merging

MergeBench-VL releases **12 task-specific specialist checkpoints** fine-tuned from two multimodal foundation backbones (**Qwen3.5-9B** and **Gemma-4-12B-IT**, 6 domains each), paired with **per-expert calibration/validation datasets** (`validation_dataset/`) and reproducible baselines across **18 domain benchmarks and 7 general benchmarks** so researchers can compare merging methods on identical experts and data.

| Foundation Backbone | 6-Domain Experts | 18-Bench Avg (`Base → Expert`) | Status & Links |
| :--- | :--- | ---: | :--- |
| **Qwen3.5-9B** | Grounding · Chart · VQA · OCR · GUI · Embodied | `69.22 → 81.48` (`+12.26`) | **Available Now** · [6 Experts ↗](https://huggingface.co/inclusionAI/MergeBench-VL/tree/main/experts/Qwen3.5-9B) · [Validation Data ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/validation_dataset/README.md) · [Per-Bench CSVs ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/results/README.md) |
| **Gemma-4-12B-IT** | Grounding · Chart · VQA · OCR · GUI · Embodied | `55.10 → 68.81` (`+13.71`) | **Available Now** · [6 Experts ↗](https://huggingface.co/inclusionAI/MergeBench-VL/tree/main/experts/Gemma-4-12B-IT) · [Validation Data ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/validation_dataset/README.md) · [Per-Bench CSVs ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/results/README.md) |

- **Model-Specific Validation / Calibration Datasets** ([`validation_dataset/` ↗](https://huggingface.co/inclusionAI/MergeBench-VL/blob/main/validation_dataset/README.md)): grouped per backbone (`validation_dataset/{Qwen3.5-9B,Gemma-4-12B-IT}/`) across all 6 domains with **34,269 shared images** (`image.zip`, ~7.23 GB) — **`1k/`** (`1,024`/domain · 6,144 per family, base-wrong & expert-right), **`3k/`** (`3,000`/domain · 18,000 per family, random training-pool calibration samples), and **`expert_responses_256/`** (`256`/domain · 1,536 per family, greedy expert-generated responses).
- [Import the calibration files](docs/CALIBRATION_DATA.md#import-mergebench-vl) to resolve relative image paths and remove reference answers (`python scripts/prepare_calib.py --import-mergebench ...`).
- **Native Gemma-4-12B-IT Support (`gemma4_unified` & `gemma4`)**: Pass `--parameter-scope gemma4` (see [`configs/gemma4/`](configs/gemma4/)) to run all 19 baselines (PMB & SMB, including `invspec`, `pythafold`, `calibflow`, `cads-flow`, and `modulefit`) directly on MergeBench-VL Gemma-4 experts — with automatic tied-`lm_head.weight` compatibility, hybrid sliding/full attention replay, and audio-branch protection.

Download the experts and matching validation data from [HF Hub: inclusionAI/MergeBench-VL](https://huggingface.co/inclusionAI/MergeBench-VL) (Apache-2.0) and run them directly with [Uni-merge’s 19 baselines](#methods) for fair, reproducible comparisons.

<a id="quick-start"></a>
## ⚡ Quick Start

<a id="installation"></a>
### 1. Environment & Installation

- **OS & Python**: Linux (Ubuntu 20.04/22.04+), **Python 3.10–3.12** (`3.12` recommended).
- **PyTorch & CUDA**: **PyTorch `>= 2.4`** with **CUDA 12.1 / 12.4** (install CUDA-matched `torch` first and preserve host `torch` when installing `requirements.txt`).
- **Core Runtime**: **`transformers==5.5.4`** (`requirements.txt`, verified by `check_dependencies.py`).
- **Optional Acceleration & Serving**: `flash-linear-attention` (`fla`, recommended for `ModuleFit`), `vllm>=0.18.0` for serving; `scripts/prepare_calib.py` needs only Python stdlib + `Pillow`.

```bash
# 1. Create a clean Python 3.12 environment (skip if reusing an existing CUDA PyTorch env)
conda create -n unimerge python=3.12 -y
conda activate unimerge

# 2. Install CUDA-enabled PyTorch matching your GPU driver (example: CUDA 12.4)
pip install torch --index-url https://download.pytorch.org/whl/cu124

# 3. Clone Uni-merge and install toolkit dependencies (preserving host torch)
git clone https://github.com/inclusionAI/Uni-merge.git
cd Uni-merge
pip install -r requirements.txt

# (Optional) Linear-attention acceleration (recommended for ModuleFit) & vLLM serving
# pip install flash-linear-attention
# pip install "vllm>=0.18.0"

# 4. Verify package integrity, runtime readiness, and unit tests
python core/baseline.py verify-package
python scripts/check_dependencies.py --strict-runtime
python scripts/run_tests.py
```

`check_dependencies.py` validates all 38 baseline/scope plans, Python syntax, and runtime imports (`--strict-runtime` enforces `transformers==5.5.4` and runtime model-class availability; omit it on CPU-only machines to run structural checks only). Use `--report /abs/path/report.json` to choose a custom report path, and `run_tests.py --require-full` for full runtime validation.

<details><summary><strong>💻 Hardware, VRAM &amp; Troubleshooting</strong></summary>

- **`WUDI` / `OptMerge`** *(Data-free)*: 1 × 24 GB GPU covers `2B / 4B / 9B`; reserve ~`(K + 2) × model_size` disk for `K` experts + Base + export.
- **`CADS-Flow` / `CalibFlow` / `InvSpec`** *(Spectral)*: 1 × 24 GB for `2B / 4B`; 1 × 40–80 GB or multi-GPU (`--gpus 0,1,2,3`) for `9B+`. When sweeping multiple `λ` values with `--cads-gram-cache`, point it to fast local scratch (`/tmp`) and clean it afterward.
- **`PythaFold`** *(Zero-Gram nonlinear)*: 0 GB Gram storage; runs block-by-block on a single 40–80 GB GPU (`9B / 27B / 35B-A3B`) or multi-GPU prefix capture.
- **`ModuleFit`** *(Hierarchical fitting)*: Higher activation & FP64 solve memory; multi-GPU 80 GB class recommended for `9B`, with `flash-linear-attention` installed.
- **Quick troubleshooting**: Verify `transformers==5.5.4` if native model-class import fails, and always run `--dry-run` first on a new expert pool to audit checkpoint compatibility, visual policies, and calibration counts before loading weights onto GPUs.

</details>

<a id="agent-auto-merge"></a>
### 2. Auto-Merge Agent (No Calibration Data Yet?)

> 🧩 **Portable Agent Skill**: [`skills/unimerge-auto-merge/SKILL.md`](skills/unimerge-auto-merge/SKILL.md) &nbsp;·&nbsp; 📊 **Calibration Data Guide**: [`docs/CALIBRATION_DATA.md`](docs/CALIBRATION_DATA.md)

- **Goal**: Automate the most tedious parts of multi-expert merging — discovering compatible same-base specialists, auditing upstream licenses, sourcing strictly answer-free calibration data, and assembling runnable merge commands.
- **Outcome**: Give any coding agent (Antigravity / Claude Code / Codex / OpenClaw) your target Base and specialist focus, and it outputs a verified **license audit**, validated **`train`-only calibration JSONLs** (for `CalibFlow`, `CADS-Flow`, `ModuleFit`, `RegMean++`, etc.), and a preflighted `--dry-run` merge plan ready to execute.

**1. Auto-build or validate answer-free calibration data.** Build from the 9 built-in domains + `general_anchor`, supply your own JSONLs (`--dataset ROLE=/abs/path.jsonl`), or let the Agent source tailored `train`-only datasets via our [6-angle protocol](docs/CALIBRATION_DATA.md#6-angle-expert-data-sourcing-protocol):

```bash
python scripts/prepare_calib.py --domains all --samples 256 --out ./calib_data
python scripts/prepare_calib.py --validate ./calib_data/*.jsonl --min-samples 256 --strict-answer-free
```

**2. Discover specialists & audit upstream licenses.** Review suggested methods, roles, license status, and download steps before running:

```bash
python scripts/auto_merge.py discover --base Qwen3.5-9B --license-allow apache-2.0,mit --limit 5
python scripts/auto_merge.py plan --base Qwen/Qwen3.5-9B \
  --expert ocr=OpenTensorLab/Qwen3.5-9B-Signature --expert code=Tesslate/OmniCoder-9B \
  --calib-dir ./calib_data --gpus 0,1,2,3 --output ./outputs/merged/model --write-plan plan.md
```

Replan with local paths after downloading (`--prepare-calib` auto-fills missing packs, `--run-dry-run` preflights with zero GPU load, and only `--execute` runs the real merge).

**3. Copy-and-run Agent prompt.** Hand [`skills/unimerge-auto-merge/SKILL.md`](skills/unimerge-auto-merge/SKILL.md) to your agent with the bracketed fields filled in:

```markdown
Follow `skills/unimerge-auto-merge/SKILL.md` and `docs/CALIBRATION_DATA.md` in Uni-merge.
- Shared Base: `[HF repo or /abs/path/to/base]`
- Specialists & Focus:
  1. `ocr` = `[HF repo or /abs/path]` (Focus: `[high-res document & table OCR]`)
  2. `gui` = `[HF repo or /abs/path]` (Focus: `[desktop & web UI element grounding]`)
  3. `code` = `[HF repo or /abs/path]` (Focus: `[Python/C++ coding]`)
- Data Mode: `[Auto-source public train splits / Use my local ROLE=/abs/path.jsonl + auto-source rest]`
- Method & GPUs: `[calibflow (--lambda-gen 1.0) / cads-flow]`, `[16-256, default 256]` samples/expert, GPUs `[0,1,2,3]`, output `[/abs/path/to/output/model]`

Profile each specialist & audit upstream licenses, source strictly answer-free `train`-only calibration JSONLs matching each expert's focus (plus `general_anchor.jsonl` for CalibFlow), show an Expert Data Selection & Anti-Leakage Table, validate with `--strict-answer-free`, and stop after `scripts/merge.py --dry-run` for review.
```

### 3. Direct CLI Examples (Examples 1–4)

Supply a shared Base checkpoint, at least two distinct expert checkpoint directories (`K ≥ 2`, unrestricted), and a new output directory using absolute paths. Append `--dry-run` to validate inputs and scope plans before loading model weights.

#### Command-line options

| Option | Purpose |
| :--- | :--- |
| `--baseline` | Required method name or alias from the 19-baseline table above. |
| `--base` | Required path to the shared Base checkpoint. |
| `--expert NAME=PATH` | Required at least twice (`K ≥ 2`). Associates a unique role with an expert checkpoint. |
| `--dataset NAME=PATH`, `--data` | Per-expert calibration JSONL for sample-dependent methods. |
| `--samples-per-expert N` | Override the default per-expert calibration budget (`16–256`, default `256` for CADS/CalibFlow). |
| `--parameter-scope` | **Whether vision modules are merged at all**: `with-vision` (default, merges vision + language), `without-vision` (locks Base vision tower untouched; language only), or a custom scope path. |
| `--visual-policy` | **Who updates vision modules** *(only active under `with-vision`)*: `exclude_text_only` (default — excludes text-only LLM experts from vision merging so they never degrade the vision tower), `include_all` (all experts merge vision), or `freeze_base` (keep Base vision). |
| `--lambda-gen FLOAT` | CalibFlow general-anchor strength (default `0`; recommended `1.0` with `--general-data`). |
| `--general-data PATH` | CalibFlow general-domain calibration JSONL. Required when `--lambda-gen > 0`. |
| `--general-samples N` | CalibFlow general-domain calibration budget (default `256`). |
| `--gpus` | Required comma-separated physical GPU IDs, e.g. `0,1,2,3`. |
| `--output` | Required new absolute directory for the merged checkpoint. |
| `--dry-run` | Print the validated input and scope plan without loading model weights. |

> **Scope vs. visual policy in one sentence**: `--parameter-scope` decides **whether to touch vision layers** (`with-vision` vs `without-vision`); `--visual-policy` decides **which experts may update vision layers** when merging mixed LLM + MLLM pools (`exclude_text_only` prevents text-only experts from polluting vision weights). Run `python scripts/merge.py --help` for advanced solver flags.

<a id="example-1-cads-flow-10-in-1-general-merge"></a>
#### Example 1. CADS-Flow *(Recommended · Lightweight Specialist-Only Merge)*

- **Models**: 1 shared Base + any K ≥ 2 compatible specialists (LLM / MLLM; 10-expert loop shown below).
- **Data**: Answer-free specialist JSONLs, 16–256 samples/expert (default 256; 192 for `General-10in1`).
- **Data Source**: Bring your own JSONLs, ask [Auto-Merge Agent](#agent-auto-merge) ([SKILL.md](skills/unimerge-auto-merge/SKILL.md)) to fetch and validate them, or run `python scripts/prepare_calib.py --domains ocr,gui,code,reasoning --samples 256 --out ./calib`.
- **Scope**: Full-parameter merging (vision + language, `with-vision`; vision layers use multimodal experts only via `exclude_text_only`).

```bash
# Bash: replace these role labels with your expert roles (any K >= 2).
roles=(expert01 expert02 expert03 expert04 expert05 expert06 expert07 expert08 expert09 expert10)
args=()
for role in "${roles[@]}"; do
  args+=(--expert "${role}=/abs/path/to/experts/${role}")
  args+=(--dataset "${role}=/abs/path/to/calibration/${role}.jsonl")
done

python scripts/merge.py \
  --baseline cads-flow \
  --parameter-scope with-vision \
  --visual-policy exclude_text_only \
  --base /abs/path/to/Base-Model \
  "${args[@]}" \
  --gpus 0,1,2,3,4,5,6,7 \
  --output /abs/path/to/outputs/cads-flow/model
```

<a id="example-2-calibflow-with-a-general-anchor"></a>
#### Example 2. CalibFlow *(Recommended Flagship · Specialist + General Anchor)*

- **Models**: 1 shared Base + any K ≥ 2 compatible specialists (LLM / MLLM).
- **Data**: ① Specialist answer-free JSONLs (16–256/expert, default 256) + ② General anchor `--general-data` (16–256, default 256, mixed text + multimodal).
- **Data Source**: Bring your own JSONLs, ask [Auto-Merge Agent](#agent-auto-merge) ([SKILL.md](skills/unimerge-auto-merge/SKILL.md)) to fetch and validate them, or run `python scripts/prepare_calib.py --domains ocr,reasoning,general_anchor --samples 256 --out ./calib`.
- **Scope**: Full-parameter merging (vision + language, `with-vision`; vision layers use multimodal experts only via `exclude_text_only`).

```bash
python scripts/merge.py \
  --baseline calibflow \
  --parameter-scope with-vision \
  --visual-policy exclude_text_only \
  --base /abs/path/to/Base-Model \
  --expert ocr=/abs/path/to/expert-ocr \
  --expert math=/abs/path/to/expert-math \
  --dataset ocr=/abs/path/to/ocr-calib.jsonl \
  --dataset math=/abs/path/to/math-calib.jsonl \
  --lambda-gen 1.0 \
  --general-data /abs/path/to/general-anchor.jsonl \
  --general-samples 256 \
  --gpus 0,1,2,3 \
  --output /abs/path/to/outputs/calibflow/model
```

> Uses frozen Base activation carrier + 2-pass `smooth_tanh` IRLS by default. For multi-`λ` sweeps on the same pool, pass `--cads-gram-cache /tmp/gram_cache` to reuse verified Gram matrices.

<a id="example-3-modulefit-baseline"></a>
#### Example 3. ModuleFit *(In-House · Hierarchical Activation Fitting)*

- **Models**: 1 shared Base + any K ≥ 2 compatible specialists (LLM / MLLM).
- **Data**: Answer-free specialist JSONLs, 256 samples/expert.
- **Data Source**: Bring your own JSONLs, ask [Auto-Merge Agent](#agent-auto-merge) ([SKILL.md](skills/unimerge-auto-merge/SKILL.md)) to fetch and validate them, or run `python scripts/prepare_calib.py --domains ocr,reasoning --samples 256 --out ./calib`.
- **Scope**: Full-parameter merging (vision + language, `with-vision`; vision layers use multimodal experts only via `exclude_text_only`).

```bash
python scripts/merge.py \
  --baseline modulefit \
  --parameter-scope with-vision \
  --visual-policy exclude_text_only \
  --base /abs/path/to/Base-Model \
  --expert ocr=/abs/path/to/expert-ocr \
  --expert math=/abs/path/to/expert-math \
  --dataset ocr=/abs/path/to/ocr-calib.jsonl \
  --dataset math=/abs/path/to/math-calib.jsonl \
  --gpus 0,1,2,3 \
  --output /abs/path/to/outputs/modulefit/model
```

> In-house hierarchical activation-fitting method (powers our Domain-Mix 16-in-1 2B checkpoint; higher VRAM & runtime than closed-form spectral flow — prefer **CADS-Flow** or **CalibFlow** first for fast multi-expert merges).

<a id="example-4-wudi-data-free"></a>
#### Example 4. WUDI *(Data-Free · Full-Parameter Vision + Language)*

- **Models**: 1 shared Base + any K ≥ 2 compatible specialists (LLM / MLLM).
- **Data**: None · Data-Free (0 calibration files required).
- **Data Source**: No data required (optionally call [Auto-Merge Agent](#agent-auto-merge) ([SKILL.md](skills/unimerge-auto-merge/SKILL.md)) to discover same-base experts & audit licenses).
- **Scope**: Full-parameter merging (vision + language, `with-vision`; switch to `without-vision` to lock Base vision for text-only pools).

```bash
python scripts/merge.py \
  --baseline wudi \
  --parameter-scope with-vision \
  --base /abs/path/to/Base-Model \
  --expert ocr=/abs/path/to/expert-ocr \
  --expert math=/abs/path/to/expert-math \
  --gpus 0,1,2,3 \
  --output /abs/path/to/outputs/wudi/model
```

> Merges full vision + language parameters (same `with-vision` scope used in our published benchmarks). For language-only experts (keeping Base vision untouched), switch to `--parameter-scope without-vision`; swap `--baseline optmerge` for OptMerge (also data-free).

<details><summary><strong>📄 Calibration JSONL Data Format</strong></summary>

Each calibration file is a UTF-8 JSONL file with one JSON object per line. Supported forms include text questions, multimodal questions with local absolute image paths, and chat records.

```jsonl
{"question": "Explain how binary search works.", "images": []}
{"question": "<image>\nWhat does this chart show?", "images": ["/abs/path/to/chart.png"]}
{"messages": [{"role": "system", "content": "You are a helpful assistant."}, {"role": "user", "content": "<image>\nRead the text in this image."}], "images": ["/abs/path/to/document.png"]}
```

The `query` field is also accepted for question-style records. If present, image placeholders must match the image list. The parser uses the optional system instruction, the first user prompt, and images. Assistant turns and reference fields such as `answer` and `response` are ignored. Supply at least the requested number of usable examples per expert and, for CalibFlow with a general source, the requested number of general examples. Calibration uses deterministic sampling without replacement with default seed 42.

</details>

<a id="citation"></a>
## 📝 Citation

If you use CalibFlow, Uni-merge, or the MergeBench-VL expert suite, please cite the corresponding entry below:

```bibtex
@article{hong2026calibflow,
  title   = {{CalibFlow}: Self-Calibrated Spectral Flow for Training-Free Model Merging},
  author  = {Yan Hong and Ziheng Peng and Yujie Zhou and Zhihao Chen and Jun Lan and Huijia Zhu and Weiqiang Wang and Jianfu Zhang},
  journal = {arXiv preprint arXiv:2612.38977},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.38977}
}
```

```bibtex
@misc{unimerge2026,
  title = {{Uni-merge}: Unified Training-Free Model Merging Toolkit for {LLMs} and {MLLMs}},
  year  = {2026},
  url   = {https://github.com/inclusionAI/Uni-merge}
}
```

```bibtex
@misc{mergebenchvl2026,
  title = {{MergeBench-VL}: Standardized Expert Suite for {MLLM} Merging Research},
  year  = {2026},
  url   = {https://huggingface.co/inclusionAI/MergeBench-VL}
}
```

```bibtex
@article{peng2026modulefit,
  title   = {{ModuleFit}: Preserving Module Composition in Model Merge},
  author  = {Ziheng Peng and Yan Hong and Jun Lan and Huijia Zhu and Weiqiang Wang and Xiting Wang},
  journal = {arXiv preprint arXiv:2612.44671},
  year    = {2026},
  url     = {https://arxiv.org/abs/2612.44671}
}
```

## 🙏 Acknowledgements

Uni-merge builds on the model merging literature and the open-source PyTorch, Hugging Face Transformers, Safetensors, Qwen, and Gemma ecosystems. We warmly thank the authors of the merging methods and community specialist checkpoints integrated here — including **[WePM: Hierarchical Conflict Reconciliation for Unified MLLMs](https://arxiv.org/abs/2611.27365)** (WePocketModel, WeChat AI, Tencent), which serves as a multimodal specialist in our 2B and 4B General-10in1 and DomainMix-16in1 suites. Original method references and implementation provenance are recorded in the backend `UPSTREAM.json` files.

<a id="contact"></a>
<a id="contact"></a>
## 📬 Contact

For questions, research collaboration, or new model/benchmark requests, please open a [GitHub Issue](https://github.com/inclusionAI/Uni-merge/issues) or contact **Jun Lan** ([yelan.lj@antgroup.com](mailto:yelan.lj@antgroup.com)) and **Yan Hong** ([yanhong.sjtu@gmail.com](mailto:yanhong.sjtu@gmail.com)).

## 📄 License

The Uni-merge toolkit is released under the [Apache License 2.0](LICENSE). See [LEGAL.md](LEGAL.md) for the accompanying legal notice.
