# `nagi-quant`

**Near-Lossless 4.49 bpw (`Nagi-v3-Omega`, `3×–5.7×` Lower KL), Compact 3.095 bpw (`Nagi-v2-SOTA`), Sub-8 GiB `Nagi-VCQ` (`7.72 GiB` / `2.38 bpw`), & `Nagi-E27` 3-Tier `Qwen4-35B-A3B` MoE (`11.55 / 15.05 / 19.11 GiB`, HF LIVE) — 24 Lean 4 Proof Pillars (`315` Theorems, `0 sorry`) & 35 Empirical Boundary Laws**

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25729028.svg)](https://doi.org/10.5281/zenodo.25729028)
[![License: Apache-2.0](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Lean 4.37.1](https://img.shields.io/badge/Lean%204.37.1-315%20Theorems%20%7C%200%20sorry-1D4ED8.svg)](formal/verify_all.sh)
[![Tests](https://img.shields.io/badge/pytest-PASS-1D4ED8.svg)](tests/)

**[Cite NAGI v3](https://doi.org/10.5281/zenodo.25729028)** · [Research paper](https://nagisanzenin.github.io/research/nagi-quant/) · [BibTeX](https://nagisanzenin.github.io/research/nagi-quant/citation.bib) · [Indexed in OpenAlex](https://openalex.org/W7254317737)

**[Cite Nagi-VCQ](https://doi.org/10.5281/zenodo.25777247)** · [Preprint](https://nagisanzenin.github.io/research/vcq/) · [BibTeX](https://nagisanzenin.github.io/research/vcq/citation.bib) · [ORCID](https://orcid.org/0009-0008-1214-1528)

**Author:** Duong Quan (`nagisanzenin`)  
**Quick Links:** [**Hugging Face `Qwen4-35B-A3B` 3-Tier MoE Flagships (`E27`: `11.55 / 15.05 / 19.11 GiB`)**](https://huggingface.co/nagisanzeninz/Qwen4-35B-A3B-Nagi-GGUF) · [`Qwen4` model card source](docs/model-card-qwen4/) · [**Hugging Face `Muse-Glimmer-1.5-30B` 3-Tier Flagships (`v3 Omega 4.49 bpw` · `v2 3.095 bpw` · `Nagi-VCQ 7.72 GiB`)**](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF) · [Glimmer model card source](docs/model-card/) · [**Nagi-VCQ Standalone Paper PDF (arXiv, 12 pp.)**](paper/vcq_virtual_constant_paper.pdf) · [**arXiv VCQ Source Bundle**](paper/arxiv_vcq_submission.tar.gz) · [**VCQ Monograph (`E24–E25`, Pillars XXI–XXII)**](theory/07_NAGI_SBDWR_VARIANCE_DECOMPOSITION_AND_TAIL_SAFETY.md) · [**`Nagi-MoE × Qwen4-35B-A3B` Monograph & `E26–E27` Closure (`Pillars XXIII–XXIV`)**](theory/08_NAGI_MOE_QWEN4_ROUTER_NULLSPACE_AND_PLAN.md) · [**Technical Report `v3.0` PDF (arXiv `v3`, 10 pp.)**](paper/nagi_quant_theory_v3.pdf) · [**arXiv `v3` Source Bundle**](paper/arxiv_v3_submission.tar.gz) · [**`E23` Empirical Closure & Laws #25–#26**](theory/06_NAGI_V3_OMEGA_EMPIRICAL_CLOSURE.md) · [**Crown-Jewel Master `v2` PDF**](paper/crown_jewel_master_v2.pdf) · [**Predictive Bridge (`Pillar XVIII`)**](theory/04_PREDICTIVE_BRIDGE_AND_IDENTIFIABILITY.md) · [**`llama.cpp` Discussion #35799**](https://github.com/ggml-org/llama.cpp/discussions/35799) · [**`llama.cpp` PR #35810**](https://github.com/ggml-org/llama.cpp/pull/35810) · [**Companion `Qwen3-8B` GGUF**](https://huggingface.co/nagisanzeninz/Qwen3-8B-Nagi-GGUF)

![NAGI v3 Omega Near-Lossless 4.49 bpw Cover](docs/figures/omega45_cover.png)

![NAGI v3 Omega 4.49 bpw vs Unsloth UD-Q4_K_XL Paired Overview](docs/figures/omega45_paired.png)

> **Why this repository is open:** Most extreme GGUF quantization pipelines publish only cherry-picked weights without disclosing the mathematical theory, calibration recipe, failure modes, or negative results. This repository publishes the complete scientific record under Apache-2.0 — **24 self-contained pure Lean 4.37.1 proof pillars (`315` axiom-audited headline theorems / `3,158` declarations, `0 sorry`, core axioms only, `QField` non-vacuity witnesses)**, **all 29 experiment suites (`E01–E27`, including `E18a/b/c`, the 6-architecture `Nagi-VCQ` campaign `E24`, the sub-8 GiB `30B` stock-GGUF flagship `E25`, the `E26` `Nagi-MoE × Qwen4-35B-A3B` canary, and the live `E27` 3-Tier `Qwen4-35B-A3B` release) and `35` Empirical Boundary Laws**, the **bit-exact GPU GGML `Nagi-CDQ` + `G_stock^eco` Bilinear Gauge + Softcap-Fisher `Nagi-v3-Omega` + `Nagi-VCQ` + `Nagi-E27` MoE compiler**, and the **Pillar XVIII Formal Surrogate-Identifiability & 4-Tier Verification Cascade engine ([`src/predictive_bridge.py`](src/predictive_bridge.py))**.

---

## 0A. Flagship Sparse-MoE `Nagi-E27` (`Qwen4-35B-A3B`, 3 Tiers LIVE on Hugging Face, `0` OPKL)

Compiled from `Qwen/Qwen4-35B-A3B` (`256`-expert MoE + Gated DeltaNet + Hyper-Connections + shared `10.73 GiB` Q4 Per-Layer Embedding Shard-2) in a single shared 40-layer BF16 harvest under **Pillar XXIV** Imatrix-Anchored Correlation Transport + Exact 40-Layer KKT Allocation + **`Boundary Law #35`** bitrate-adaptive OOD shrinkage (`η_floor = 0.30 / 0.50 / 0.62`, `0` custom kernels, `0` OPKL; [**Hugging Face `nagisanzeninz/Qwen4-35B-A3B-Nagi-GGUF`**](https://huggingface.co/nagisanzeninz/Qwen4-35B-A3B-Nagi-GGUF), model card source [`docs/model-card-qwen4/`](docs/model-card-qwen4/), raw receipts [`experiments/receipts/e27_qwen4_3tier/`](experiments/receipts/e27_qwen4_3tier/)):

| `Qwen4-35B-A3B` Build (`+ 10.73 GiB` Shared Q4 PLE) | Shard-1 Core (`Δ` vs Unsloth) | 40L Guard (`Δ` Loss) | Stock WT2 PPL (`Nagi` vs `Unsloth`) | Paired Downstream / Key Result |
|---|---:|---:|---:|---|
| **`Nagi-E27-IQ2_XXS`** *(2-Bit Flagship)* | **`11.55 GiB`** (`+0 B`) | `39/40` (`−29.10%`) | **`7.8577`** vs `8.2221` (**`−4.43%`, `>4.5σ`**) | **Google `IFEval` `4/4` sweep (`+6.43 pp` prompt loose `p = 0.029`, `+38.3%` throughput, `−26.2%` tok, `0` loops)**; **`EvalPlus+` `87.28% vs 86.90%` (`−22.7%` tok, `−33.9%` errs)**; 6L Canary KL **`−6.85%` (`5/5` domains)** |
| **`Nagi-E27-Q2_K_XL`** *(Daily-Driver SOTA)* | **`15.05 GiB`** (`−1.00 MiB`) | `29/40` (`−12.62%`) | **`7.5509`** vs `7.6569` (**`−1.38%`**) | `120 shexp → Q8_0`; **beats `19.11 GiB` Unsloth `UD-IQ4_XS` (`7.6934`) by `−0.1425 PPL` in `4.06 GiB` LESS VRAM!** |
| **`Nagi-E27-IQ4_XS`** *(4-Bit Archival)* | **`19.11 GiB`** (`−1.25 MiB`) | `40/40` (`−13.35%`) | `7.7014` vs `7.6934` (`+0.10%`, `0.1σ` tie) | `80 hc_up → Q8_0`; honest statistical tie at 4.53 bpw (recommend `15.05 GiB Q2_K_XL` or `11.55 GiB IQ2_XXS`) |

---

## 0. Flagship `Nagi-v3-Omega` Near-Lossless `4.492 bpw` (`E23`, `14.5655 GiB`) vs. `Unsloth UD-Q4_K_XL` (`14.6090 GiB`)

Auditing the GGUF tensor headers revealed that `Unsloth UD-Q4_K_XL` (`15,686,273,120 B`) quantizes **all `418/418` linear tensors uniformly as `Q4_K`** (`0` `Q8_0` KV, `0` `Q6_K`, no gauges, no CDQ). In **`44.52 MiB` less space** (`15,639,589,152 B`, `file_type = 15`, `0` OPKL distillation, `0` custom kernels, bit-identical `mmproj` & `DFlash-2`), **`Nagi-v3-Omega` (`E23`)** packs **`104/104` `Q8_0` K/V + `21` `Q6_K` (`output.weight`, early/NoPE) + `9 Q5_K` + `156 Q4_K` + `127 IQ4_XS`** with ecosystem-safe bilinear gauges (`G_stock^eco`) and 6-cluster Softcap-Fisher Schur-CDQ (`374/417` matrix wins over v2, `1.53M` zero-leak tokens):

| Paired Metric (Unmodified `llama.cpp`, Identical Prompts & Seeds) | `Nagi-v3-Omega 4.49` (`14.5655 GiB`) | `Unsloth UD-Q4_K_XL` (`14.6090 GiB`) | Delta / Ratio | Verdict |
|---|---:|---:|---:|---|
| **WikiText-2 Full PPL (`BF16 = 6.7090`)** | **`6.7686`** (`+0.89%` vs BF16) | `6.8984` (`+2.82%` vs BF16) | **`−0.1298`** (**`3.18×` closer**, `−68.5%` gap) | **CRUSH** |
| **WikiText-2 / C4 KLD (`64` chunks) & Top-1** | **`0.01927` (`94.34%`)** / **`0.01753` (`94.45%`)** | `0.05309` (`90.88%`) / `0.05379` (`89.80%`) | **`−63.7%` / `−67.4%` KL**, **`+3.46` / `+4.65 pp`** | **CRUSH (`3×`)** |
| **`val_128` BF16 KL (`131K` tok, `β = 0.995–1.002`)** | **`0.01897`** (Math **`0.01826`**, STEM `0.00646`) | `0.06479` (Math `0.10361`, STEM `0.02617`) | **`−70.7%` (`3.42×`)**, **Math `−82.4%` (`5.67×`!)** | **CRUSH (`3–5.7×`)** |
| **Official `LiveCodeBench` (`201` paired, `1,500s` cap)** | **`88.56%`** (Hard **`77.78%`**; `284/335`, `341 tok/s`) | `84.08%` (Hard `66.67%`; `204/335`, `248 tok/s`) | **`+4.48 pp`** (`18–9`, Hard **`+11.11 pp`**) | **WIN** |
| **Official Google `IFEval` (`539` paired)** | **`91.47%` strict / `94.25%` inst** (`0` loops) | `90.72%` strict / `93.94%` inst (`2` loops) | **`+0.74 pp`** (**`4/4` sweep**, `20–16`) | **WIN** |
| **Official `EvalPlus` (`541` paired, `n=3`)** | **`84.47%` `avg@3`** / `87.43%` `pass@3` (`HE+ 92.78%`) | `84.10%` `avg@3` / `87.80%` `pass@3` (`HE+ 92.07%`) | **`+0.37 pp` `avg@3`** (`HE+ +0.71 pp`; `pass@3 −0.37 pp`) | **WIN (`avg@3`)** |
| **Held-Out OOD (`192/192` incl. `64` probes)** | `80.47%` (`103/128`: **Math `46/64`**, Code `57/64`) | `81.25%` (`104/128`: Math `45/64`, Code `59/64`) | `−0.78 pp` (**Math `+1.56 pp`, `−7.9%` tok, `3 vs 5` trunc**) | **Tie (`0` loops)** |
| **Total Repetition Loops (`2,635` gens)** | **`0`** | `3` (`2` IFEval + `1` LCB) | **`−100%` loops** | **WIN** |

> **Honest 2-Bit Ablation (`Boundary Law #26`, withheld):** Compiling the same Softcap-Fisher weights at `3.095 bpw` (`10.0346 GiB`) set a new 2-bit **WT2 PPL record (`7.1359` vs `v2 7.1419`)** and beat Unsloth on **IFEval (`91.48%`, `+0.37 pp`)**, but triggered `domain_0` (FineWeb) guard rejections on all `6/6` early attention layers (`L0..L5`), raised prose KLD (`+8.8%`), and dropped EvalPlus `avg@3` (`83.61%` vs `v2 85.41%`) and LiveCodeBench (`−3.10 pp`). We withheld `omega_3p095` and keep **`Nagi-v2-SOTA` (`E22-S2`)** as the flagship 2-bit release — full mathematical forensics in [`theory/06_NAGI_V3_OMEGA_EMPIRICAL_CLOSURE.md`](theory/06_NAGI_V3_OMEGA_EMPIRICAL_CLOSURE.md) and receipts in [`experiments/receipts/omega_v3/`](experiments/receipts/omega_v3/).

![NAGI v3 Omega 4.49 bpw BF16 Fidelity Comparison](docs/figures/omega45_fidelity.png)

---

## 0B. `Nagi-VCQ` (`E24–E25` — Standalone arXiv Paper & Sub-8 GiB 30B Stock-GGUF Flagship): Virtual-Constant & Sink-Isolated 2-Bit Quantization

Across **`2,333,696` audited real channels** (`1,905,664` FFN neurons + `428,032` `attn_out` channels) spanning **6 model families (`1B → 30B`)** — `Muse-Glimmer-1.5-30B` (`48L` SwiGLU), `Qwen3-1.7B`, `OLMo-2-0425-1B`, `Qwen2.5-1.5B`, `SmolLM2-1.7B` (Llama-3), and `OPT-1.3B` (ReLU control) — **`E24–E25`** + **Lean 4 Pillars XXI–XXII (`29` theorems)** establish four universal laws and deploy them end-to-end into our **open-source, Lean-4-verified sub-8 GiB stock-GGUF flagship of `Muse-Glimmer-1.5-30B`** ([`Muse-Glimmer-1.5-30B-Nagi-VCQ-2p38bpw.gguf`](https://huggingface.co/nagisanzeninz/Muse-Glimmer-1.5-30B-Nagi-GGUF/resolve/main/Muse-Glimmer-1.5-30B-Nagi-VCQ-2p38bpw.gguf), **`7.7195 GiB`**, `2.3806 bpw`, `file_type = 19`; standalone paper: [`paper/vcq_virtual_constant_paper.pdf`](paper/vcq_virtual_constant_paper.pdf), arXiv bundle: [`paper/arxiv_vcq_submission.tar.gz`](paper/arxiv_vcq_submission.tar.gz), receipts: [`experiments/receipts/sbdwr_e24/`](experiments/receipts/sbdwr_e24/) & [`experiments/receipts/e25_nagi_vcq_2p38/`](experiments/receipts/e25_nagi_vcq_2p38/)):

| `E24` Cross-Architecture Axis (Held-Out 5-Domain Paired Tests) | Scope | Result (`95% CI` / Paired $t$) | Scientific Law / Product Impact |
|---|---:|---:|---|
| **SwiGLU vs. ReLU Dead-Neuron Census** | `1,905,664` FFN | **`0.000%` solid-0** (`5/5` SwiGLU) vs **`6.091%`** (`90.1%` `exact0>90%`, OPT ReLU) | **Law #27:** Zero-death pruning is strictly a ReLU artifact; SwiGLU has `0` dead zeros |
| **Universal Internal Virtual Constant `1.000`** | `6/6` archs | `ffn_val_mean = 0.9912–1.0002`, `val_alpha_256 = 21.4 → 12,870.7` | Closed-form Sherman–Morrison absorber `c_S* = H_SS^-1 mu_S` (`T22a`) synthesizes exact `0`-bias DC cancellation inside stock GGUF! |
| **Zero-Bias Stock Pruning (`VCQ-Core`)** | `n = 10` layers | **Beats `Wanda` `10/10` (`-11.64%`, up to `-40.8%`)** & **beats non-stock `FLAP-ExactBias` `9/10` (`-3.04%`, up to `11.1×` Glimmer L00!)** | `0` bias tensors, `100%` stock `llama.cpp`; Naive Median loses **`0/18`** (`+1.14%`, **Law #28**) |
| **2-Bit Real GGML `IQ2_XXS` (`Q3c` Block-Schur)** | `n = 18` `attn_out` | **Wins `16/18` (`-14.35%` geomean, `CI95 [0.773, 0.949]`, `t=+2.96`)** — `-61.2%` OPT, `-29.4%` SmolLM2, `-21.4%` Qwen3, `-10.9%` Glimmer | Mechanism isolation (`Q3d 4/14`, `Q3e 4/10`) proves scattered within-head sinks corrupt 32-col superblocks (`-21.65%` real `IQ2_XXS` drop under `(S_128)^H ∈ G_stock^eco`, **`0` extra bytes**)! `Q4_PermPack` loses `0/18` (`+15.5%`, **Law #29**) |

### `E25` End-to-End 30B Production Deployment: **`Nagi-VCQ` (`7.7195 GiB`, `2.381 bpw`)**

![NAGI-VCQ 2.38 bpw (7.72 GiB) at a glance vs AtomicChat GSQ-RCO-7950M (7.40 GiB) and Unsloth UD-IQ2_XXS (10.00 GiB)](docs/figures/vcq238_paired.png)

Compiling all `52/52` `attn_output` & `ffn_down` tensors in genuine 2-bit (`IQ2_XXS/XS/S`) with Within-Head 32-Col Sink Isolation (`44/52` MSE wins, `35/52` accepted by 5-domain + `p99.9` + `L_max` guard, best `-6.44%` on `L03 NoPE`) and Law-#30-gated `Q3c` Block-Schur (`13/23` MSE wins, `8/23` accepted, best `-7.47%` on `L04`) ships a `30B` model **`2.28 GiB` smaller** than `Unsloth UD-IQ2_XXS` (`10.0029 GiB`) that **sweeps `AtomicChat GSQ-RCO-7950M` (`7.4039 GiB`, `+323 MiB` smaller) across all 15 primary fidelity metrics (`1.9×–2.0×` lower Harmony Math/Code/Sci-Chat KL)**:

| Metric (`Muse-Glimmer-1.5-30B`, Unmodified Stock `llama.cpp`) | **`Nagi-VCQ` (`7.72 GiB`, `2.38 bpw`)** | `AtomicChat GSQ-RCO` (`7.40 GiB`) | Delta vs. AtomicChat | `Stock IQ2_XXS` (`7.41 GiB`) | `Unsloth UD-IQ2_XXS` (`10.00 GiB`, *+2.28 GiB*) |
|---|---:|---:|---:|---:|---:|
| **Live Smoke / WT2 Full PPL (`BF16 = 6.7090`)** | **`3/3`** / **`8.5054`** | `3/3` / `8.9842` | **`−0.4788` (`−21.0%` ΔBF16)** | `2/3` / `9.9122` | `3/3` / `7.1692` |
| **WT2 / C4 KLD (`64c`) & Top-1** | **`0.3188` (`78.05%`) / `0.3190` (`75.62%`)** | `0.3543` (`77.15%`) / `0.3883` (`73.54%`) | **`−10.0%` / `−17.8%` KL (`+0.90/+2.08 pp`)** | `0.4981` / `0.5136` | `0.0930` / `0.0964` |
| **`val_128` Overall / Math / Code / Sci KL** | **`0.2144` / `0.1757` / `0.2285` / `0.2367`** | `0.3375` / `0.3375` / `0.4315` / `0.4792` | **`1.57×` / `1.92×` / `1.89×` / `2.02×` lower!** | `0.6260` / `0.6275` | `0.0793` / `0.0822` |
| **`val_long_2048` Long-CoT KL (`Math`)** | **`0.2951` (`0.2124`, `max 11.38`)** | `0.4056` (`0.3365`, `max 21.22`) | **`1.37×` (`1.58×` Math, `max −46.4%`)** | `0.6393` (`0.5903`) | `0.0977` (`0.0702`) |
| **Official `EvalPlus+` (`n=3`, `0` loops, `951s` cap)** | **`88.37%` `pass@3`** (**`HE+ 96.93%`**) · `83.70%` `avg@3` (`1,450` done) | `87.13%` (`HE+ 92.64%`) · `83.58%` (`1,193` done) | **`+4.29 pp` HE+ (`7–0`, `p=0.016`!) · `+1.24 pp` EP+** | — | `87.09%` (`HE+ 94.48%`, **`+2.45 pp`!**) · `84.49%` (`p=0.171`) |
| **Official Google `IFEval` (`0` leaks, `541` total)** | **`89.32%` strict** (`523/541` valid, `18` errs) | `90.35%` (`493/541` valid, `48` errs) | **`p=0.588` tie · `2.67×` fewer errs** | — | `91.19%` (`p=0.099`, `522` paired) |

> *Attribution note:* End-to-end fidelity gains vs. `AtomicChat GSQ-RCO-7950M` (`1.3×–2.02×`) and `Stock IQ2_XXS` (`2.54×–3.57×`) reflect the integrated `Nagi-VCQ` compiler stack (`G_stock^eco` + Block-Newton Schur-CDQ + protected K/V, Global NoPE & LM-head + `VCQ`); `VCQ`-only marginal gains are isolated across all 52 layers via paired guard telemetry (`44/52` `SNR-Subblock32`, `13/23` `Q3c`).

---

## 1. Flagship 2-Bit `Nagi-v2-SOTA` (`E22`, `10.0346 GiB`) & `< 10 GiB` Campaigns (`Muse-Glimmer-1.5-30B`)

![Muse-Glimmer-1.5-30B-Nagi-v2-IQ2_XXS Official Crown 5-Suite Benchmark](docs/figures/crown5_nagi_v2_benchmark.png)

![Muse-Glimmer-1.5-30B-Nagi-v2-IQ2_XXS SOTA Gold n=5 & OOD Benchmark Overview](docs/figures/e22_nagi_v2_sota_benchmark.png)

All Gold-Standard evaluations run identically on **unmodified stock `llama-server`** (`-ngl 99 -fa on --jinja`, `temp=0.6`, `top_p=0.95`, `top_k=40`, `reasoning_effort=low`, uniform `max_tokens=8192`, `ctx_size=10240`, `v2` canonical + symbolic grader, `0` C++ changes, `0` custom kernels).

> **Headline Breakthrough (`Nagi-v2-SOTA` = `E22-S2`, `16.9 min / $1.61`, ZERO Gradient OPKL):** Eliminating all `attn_q` donor downgrades (`+32.40 MiB` → `10.0346 GiB`, `3.095 bpw`, `104/104` K/V `≥ Q4_K`, `L3/L7` NoPE `Q8_0`, `L0..3 attn_q` + `L23 attn_gate` upgraded) and applying **exact function-preserving bilinear gauges (`52/52` Gated-VO + `48/52` SwiGLU Up↔Down)** + **`57/57` Balanced Schur-CDQ** beats `Unsloth UD-IQ2_XXS` (`10.0029 GiB`) **without a single step of gradient distillation**:
> - **Full Paired `Gold n = 5` (`4,520` gens/model):** **`95.42%` vs. `95.35%` (`+0.07 pp` NEW SOTA!)** — **`HumanEval 99.76%` (`818/820`, `+0.37 pp` WIN)**, **`MMLU-Pro STEM 89.30%` (`893/1,000`, EXACT TIE)**, **`Strict JSON-200 100.0%` (TIE)**, `MATH-500 97.20%` vs `97.36%` (`-0.16 pp`), **`-1.26%` fewer tokens** (`1,751,911 vs 1,774,294`), `0.088%` vs `0.022%` loops.
> - **Full Paired `Gold n = 3` (`2,792` gens/model):** **`95.40%` vs. `95.08%` (`+0.32 pp`)**, pure 3-Bench Macro `maj@3` **`96.13%` vs. `95.63%` (`+0.50 pp`)**, `HumanEval pass@1` **`100.00%` (`164/164`)**, `MMLU-Pro STEM` **`89.00%` (`+0.83 pp`, `maj@3 90.00%` [`+1.50 pp`])**.
> - **Zero-Leak OOD (`192` gens, `0` leaks):** **`83.59%` (`107/128`) vs. `81.25%` (`104/128`, `+2.34 pp`!)** — **`OOD Code (MBPP+) 95.31%` (`61/64`) vs. `87.50%` (`56/64`, `+7.81 pp`!)**, OOD Math depth restored (`1,440.6` vs `1,395.5` tok).
> - **BF16 Teacher KL (`0` leaks):** **`val_128` `-14.2%` (`0.12890 vs 0.15022`, `5/5` domains + Ctrl)** & **`val_long_2048` `-9.4%` (`0.08858 vs 0.09771`, `max -25.1%`)**.
> - **Boundary Law #23 (*Over-Distillation Inversion*):** Adding `96` steps of Stage 3A Hazard-Lock OPKL + `439` Polyak flips (`E22-3A`) cut `val_128` KL to `0.12589` (`-16.2%`), yet **degraded both Zero-Leak OOD (`83.59% → 79.69%`) AND `MATH-500` (`97.40% → 97.00%`)** — confirming pure weight-space gauge + Schur-CDQ strictly dominates gradient distillation!
> - **Strict `< 10.0000 GiB` Legacy Companion (`Nagi E20`, `9.9998 GiB`, `-3.25 MiB`):** Kept live on HF for strict sub-10 GiB users (`94.64%` Gold `n=3`, statistically tied `perm p = 0.216`, `-18.5%` KL, `-8.4%` tokens, `1/2,792` loops).

### Official External Crown 5-Suite Verification (`Nagi-v2-SOTA` vs. `Unsloth UD-IQ2_XXS` — Majority Win `3/5` Clear Wins + `1` Statistical Tie, `0` Loops)

Evaluated identically on **100% unmodified stock `llama.cpp` (`llama-perplexity` + `llama-server`)** using **100% official external graders** (`evalplus` 80× tests, `LiveCodeBench` zero-contamination `2024-08..2025-02`, `NVIDIA/RULER` 13 tasks, Google `instruction_following_eval`), with strict paired `(task_id, seed)` intersection and full receipts in [`experiments/receipts/crown5_suite/`](experiments/receipts/crown5_suite/):

| # | Official External Benchmark | `Nagi-v2-SOTA` (`10.0346 GiB`) | `Unsloth UD-IQ2_XXS` (`10.0029 GiB`) | Delta (`Nagi-v2 − U`) | Verdict |
|---|---|---:|---:|---|---|
| **1** | **Official `llama-perplexity` PPL & KLD** (`WT2` full PPL + `64c` `WT2`/`C4` KLD vs. `BF16 6.7090`) | PPL **`7.1419`** · KLD **`0.09025`** (`WT2`) / **`0.09344`** (`C4`) · `max 10.36` | PPL `7.1692` · KLD `0.09302` (`WT2`) / `0.09637` (`C4`) · `max 12.46` | **`−0.0273` PPL (`−5.9%` ΔBF16)** · **`−2.98%` / `−3.04%` KLD** · **`−16.9%` max** | **WIN (`3/3`)** |
| **2** | **Official `EvalPlus`** (`537` paired × `n=3`, 80× tests) | **`85.41%`** `avg@3` · **`88.64%`** `pass@3` (`HE+ 93.50%`, `MBPP+ 81.86%`, **`−8.2%` tok**) | `84.64%` `avg@3` · `87.71%` `pass@3` (`HE+ 92.28%`, `MBPP+ 81.28%`) | **`+0.78 pp` `avg@3`** · **`+0.93 pp` `pass@3`** (`HE+ +1.22 pp`, `MBPP+ pass@3 +1.07 pp`) | **WIN (all 4)** |
| **3** | **Official `LiveCodeBench`** (`276` paired, zero-contam `2024-08..2025-02`) | **`77.54%`** (`Easy 100.0%` `82/82`, **`Medium 86.27%`**, `Hard 47.83%`) | `76.09%` (`Easy 98.78%`, `Medium 81.37%`, `Hard 50.00%`) | **`+1.45 pp` overall** (**`+4.90 pp` Medium!**, `21–17` W/L) | **WIN** |
| **4** | **Official `RULER` Long-Context** (`4K / 8K / 16K`, `189` paired, all 4 families) | `98.94%` (`16K 100.0%` `96/96`, `NIAH/VT/Agg 100%`, `QA 93.94%`) | `99.47%` (`16K 100.0%`, `NIAH/VT/Agg 100%`, `QA 96.97%`) | `−0.53 pp` (`1` single QA item / `188/189` ties, `p = 1.000`) | **Statistical Tie** |
| **5** | **Official Google `IFEval`** (`529` strict paired) | `90.17%` Prompt Strict (`93.42%` Inst Strict, **`0` loops**) | **`91.12%`** Prompt Strict (`94.42%` Inst Strict, `3` loops) | `−0.95 pp` (`p = 0.458`, `12–17` W/L) | **Unsloth edge** *(Nagi `0` vs `3` loops)* |

### Full Paired `Gold n = 5` SOTA Head-to-Head (`4,520` Gens/Model + Zero-Leak OOD)

| Metric (`Muse-Glimmer-1.5-30B`, Stock `llama-server`, `T=0.6`, `max_tok=8192`) | `Unsloth UD-IQ2_XXS` (`10.0029 GiB`) | **`Nagi-v2-SOTA` (`E22-S2`, `10.0346 GiB`, `0` OPKL)** | Delta (`Nagi-v2 − U`) |
|---|---:|---:|---:|
| **Exact Size / BPW (`27.855B`) / Donors** | `10.0029 GiB` (`3.085`) | **`10.0346 GiB` (`3.095`, `0` donors)** | `+32.40 MiB` (`+0.32%`) |
| **Gold `n = 5` 3-Bench Macro `avg@5` (`4,520` gens)** | `95.35%` | **`95.42%`** | **`+0.07 pp` (NEW SOTA)** |
| **Gold `n = 5` `HumanEval` (`820` gens)** | `99.39%` (`815/820`) | **`99.76%` (`818/820`)** | **`+0.37 pp` (WIN)** |
| **Gold `n = 5` `MMLU-Pro STEM` (`1,000` gens)** | `89.30%` (`893/1,000`) | **`89.30%` (`893/1,000`)** | **`0.00 pp` (EXACT TIE)** |
| **Gold `n = 5` `MATH-500` (`2,500` gens)** | **`97.36%`** (`2,434/2,500`) | `97.20%` (`2,430/2,500`) | `-0.16 pp` |
| **Gold `n = 5` `Strict JSON-200` / Tokens / Loops** | `100.0%` / `1,774,294` / `1/4,520` (`0.022%`) | **`100.0%` / `1,751,911` (`-1.26%`)** / `4/4,520` (`0.088%`) | **`-22,383` tok** |
| **Gold `n = 3` Macro `avg@3` / pure `maj@3` (`2,792` gens)** | `95.08%` / `95.63%` | **`95.40%` / `96.13%`** | **`+0.32 pp` / `+0.50 pp`** |
| **Zero-Leak OOD `128`-Gen (`Code` / `Math`)** | `81.25%` (`87.5%` / `75.0%`) | **`83.59%` (`95.3%` / `71.9%`)** | **`+2.34 pp` (`+7.81 pp` Code!)** |
| **`val_128` 6-Ch Comp KL / `val_long_2048` KL (`0` leaks)** | `0.15022` / `0.09771` (`tail 0.08133`) | **`0.12890` (`-14.2%`) / `0.08858` (`-9.4%`, `tail -7.3%`)** | **`5/5` Domains + Long-CoT WIN** |

### Strict `< 10.0000 GiB` Historical Progression (`Gold n = 3`, `E18c → E21`)

| Metric (Full Gold `n = 3`: `2,792` gens + `131K`-tok zero-leak `val_128`) | `BF16` Ref (`51.90 GiB`) | `Unsloth UD-IQ2_XXS` (`10.0029 GiB`) | `Nagi E18c` *(zero-leak CDQ)* | `Nagi E19` *(censored `2,754/2,792`)* | **`Nagi E20` LIVE (`9.9998 GiB`, Shipped)** | `Nagi E21-C2` *(withheld, `2,790/2,792`)* |
|---|---:|---:|---:|---:|---:|---:|
| **Exact Size / BPW (`27.855B`) / `< 10 GiB`?** | `51.90 GiB` | `10.0029 GiB` (`3.085 bpw`, *over*) | `9.9999 GiB` (`3.084 bpw`) | `9.9983 GiB` (`3.083 bpw`) | **`9.9998 GiB` (`3.084 bpw`, `-3.25 MiB`)** | `9.9996 GiB` (`3.084 bpw`, `-3.43 MiB`) |
| **GGUF `general.file_type` / Coverage** | `32` | `19` / `2,792/2,792` | `19` / `2,792/2,792` | `19` / `2,754/2,792` *(biased)* | **`19` / `2,792/2,792` (`100%`)** | `19` / `2,790/2,792` *(`2` `he_145` missing)* |
| **3-Bench Macro `avg@3` (Full)** | `~96.07%` *(ceiling est.)* | **`95.08%`** | `94.28%` | *`95.53%` paired (Law #18)* | **`94.64%`** *(`-0.44 pp`, `perm p = 0.216`, `z p = 0.213`)* | `94.44%–94.57%` |
| **Pure 3-Bench Macro `maj@3` / `pass@1`** *(HE `maj@3` ≥ 2/3)* | — | `95.63%` / `94.86%` | `94.86%` / `94.23%` | *`96.33%*` / `95.95%` paired* | **`96.17%` (`+0.53 pp`)** / `94.73%` | — |
| **MATH-500 (`500`, `avg@3` / `maj@3`)** | `~99.2%` *(4 `0/12` items, incl. 2 v2-grader artifacts)* | **`97.47%`** / `98.40%` | `96.53%` / `98.20%` | `97.38%` / `98.78%` *(paired)* | `96.73%` / `98.00%` | `96.33%` |
| **MMLU-Pro STEM (`200`, `avg@3` / `maj@3` / `pass@1`)** | `87.50%` *(n=1; Eng `86.67%`)* | **`88.17%`** / `88.50%` / `87.00%` *(Eng `80.0%`)* | `87.33%` / `87.00%` / `86.50%` | `90.62%` / `91.44%` / `91.71%` *(paired)* | `88.00%` / **`90.50%` (`+2.00 pp`)** / **`89.00%` (`+2.00 pp`)** *(Eng `77.8%`)* | `88.00%` *(**`4/4` non-Eng win `90.8% vs 89.7%`**, Eng `75.6%`)* |
| **HumanEval (`164`, `avg@3` / `maj@3` / `pass@1`)** | — | **`99.59%`** / `100.00%` / `99.39%` | `98.98%` / `99.39%` / `99.39%` | `98.58%` / `98.78%` / `98.17%` *(`3` loops)* | **`99.19%` / `100.00%` / `99.39%`** *(`0/492` loops!)* | `98.98%–99.39%` *(`2` `he_145` runaways)* |
| **Strict JSON-200 / Total Loops** | `0` loops | `100.0%` / **`0/2,792` (`0.000%`)** | `100.0%` / `6/2,792` (`0.215%`) | `100.0%` / `3/2,754` (`0.109%`) *(+4–7 censored)* | **`100.0%` / `1/2,792` (`0.036%`)** | `100.0%` / `3/2,792` |
| **Total Completion Tokens (vs Unsloth)** | `80,969` *(404.9/q, MMLU n=1)* | `1,064,291` (`2,127.5s`) | `1,051,399` (`-1.2%`) | *(incomplete)* | **`974,496` (`-8.4%`, `2,050.9s`)** | *(2,790 rows)* |
| **`val_128` 6-Channel Composite KL (`131K` tok)** | `0.000` | `0.15022` | — | **`0.11318` (`-24.7%`, 12/12)** | **`0.12250` (`-18.5%`, 12/12)** | **`0.11564` (`-23.0%`, 12/12)** |
| **`val_128` FineWeb Mean / `p99` / `max` / Margin** | `0` | `0.0821 / 0.931 / 8.63 / 0.303` | `+4.1%` *(val_64)* | **`0.0712 / 0.777 / 7.16 / 0.247`** | **`0.0726 / 0.813 / 8.43 / 0.259`** | **`0.0714 / 0.806 / 7.74 / 0.254`** |
| **`val_128` STEM / Math / Code / Sci / Ctrl KL** | `0` | `0.0387 / 0.0823 / 0.1113 / 0.1172 / 0.2839` | — | **`0.0352 / 0.0595 / 0.0741 / 0.0905 / 0.1677`** | **`0.0366 / 0.0611 / 0.0804 / 0.0977 / 0.1844`** | **`0.0360 / 0.0585 / 0.0750 / 0.0889 / 0.1832`** |
| **Legacy `val_64` Overall / FineWeb KL** | `0` | `0.09409 / 0.08238` | `0.08060 / 0.08569` | **`0.07586 / 0.07448`** | **`0.08313 / 0.07597`** | **`0.07981 / 0.07454`** |

### Verified Cross-Scale Wins & Methodological Breakthroughs (`1.7B → 30B`, Live Stock `llama.cpp`)

| Model & Format | Method | Key Verified Gain vs. Strongest Baseline | Receipts |
|---|---|---|---|
| **`Qwen3-8B` Native 2-Bit `IQ2_XXS`** (`2.319 GiB`) | `Nagi-OPKL` (`5.0m` H100) | **`+13.87 pp` GSM8K** (`66.57% → 80.44%`), **`+11.80 pp` MATH-500** (`26.0% → 37.8%`), `100%` JSON, `5.6×` fewer loops | [`experiments/receipts/gguf_opkl_qwen3_8b/`](experiments/receipts/gguf_opkl_qwen3_8b/) |
| **`Qwen3-8B` `Q2_K`** (`3.056 GiB`) | `GSQ + Nagi-OPKL` (`3.4m` H100) | Beats `ISTA-DASLab GSQ Q2_K` SOTA by **`+2.60 pp` MATH-500** (`49.8% → 52.4%`), `+1.22 pp` Avg Math | [`experiments/receipts/gguf_opkl_qwen3_8b/`](experiments/receipts/gguf_opkl_qwen3_8b/) |
| **`Muse-Glimmer-1.5-30B` `IQ2_XS`** (`10.235 GiB`) | `GSQ-RCO + Post-RCO OPKL` (`0 B` diff) | Beats `ISTA-DASLab GSQ-RCO` by **`+1.80 pp` MATH-500**, **`+3.66 pp` HumanEval** (`2.0×` faster), **`+1.32 pp` 3-Bench Avg** | [`experiments/receipts/post_rco_glimmer_30b/`](experiments/receipts/post_rco_glimmer_30b/) |
| **Dense `50/50` On-Policy `imatrix`** (`1.7B–30B`) | Byte-identical `llama-imatrix` scaling | **`4/4` wins:** `Qwen3-1.7B` `+3.70 pp`, `Qwen3-8B` `+2.55 pp`, `Glimmer-30B IQ3_XXS` `+0.80 pp` MATH-500 (`100%` JSON) | [`experiments/INDEX.md`](experiments/INDEX.md) |
| **`Muse-Glimmer-1.5-30B` `Nagi-v2-SOTA` (`E22-S2`, `10.0346 GiB`)** | **Zero-Donor + `52/52` VO + `48/52` SwiGLU Gauge + `57/57` Schur-CDQ (`16.9m` H200, `0` OPKL)** | **NEW SOTA vs. `Unsloth UD-IQ2_XXS`:** **`95.42% vs 95.35%` (`+0.07 pp`) Gold `n=5`** (`HE +0.37 pp`, `MMLU 89.30%` tie, `-1.26%` tok), **`95.40% vs 95.08%` (`+0.32 pp`) Gold `n=3`**, **`83.59% vs 81.25%` (`+2.34 pp`) Zero-Leak OOD** (`Code +7.81 pp`), **`-14.2%` `val_128` KL**, **`-9.4%` `val_long_2048` KL** | [`experiments/receipts/e22_nagi_v2/`](experiments/receipts/e22_nagi_v2/) |
| **`Muse-Glimmer-1.5-30B` `< 10 GiB` Compiler Milestones** (`E18c–E21`) | `Schur-CDQ`, `VO-gauge`, `T2b-HiSNR`, `Zero-Leak OOD Gate` | **`-18.5%` to `-24.7%` BF16 KL across `12/12` channels**, **`4/4` `VO-gauge` MSE accepts**, **`172` (`E20`) & `303` (`E21-C1`) accepted discrete `ls` flips**, **`4/4` non-long STEM subject wins (`E21-C2`)**, and **Zero-Leak `192`-gen OOD Gate** | [`theory/01_EMPIRICAL_SYNTHESIS.md`](theory/01_EMPIRICAL_SYNTHESIS.md) |

---

## 2. How `Nagi-CDQ` + Tail-Aware OPKL Works (`0` Format Changes, Stock `llama.cpp`)

1. **Zero-NoPE Surgical Bit Allocation (`Plan A1` in `E20`, `Pillar X/XV`):** Keeps all `13/13` Global NoPE layers (`L3, 7, ..., 51`) and all FFN/output tensors untouched, trimming strictly `< 10.0000 GiB` via `4` late SWA `attn_q` donors (`L30, 38, 44, 45`; `413/417` Unsloth tensors kept bit-exact). *(As `E21-Ultimate` proved in **Boundary Law #21**, expanding even to `12–18` SWA-only `attn_q` donors trades long-horizon math for short-context KL.)*
2. **Inversion-Free Block-Newton Schur `CDQuant` + Ledoit-Wolf Shrinkage (`apex_ldlq.py`, `Pillars XI, XIII, XIV`):** Directly minimizes the exact asymmetric quadratic objective $\mathrm{tr}(Q H_{\mathrm{obj}} Q^\top - 2 Q P^\top)$ over native GGML 256-weight super-blocks (`IQ2_XXS/XS/S`, `IQ3_XXS/S`, `IQ4_XS`, `Q4_K`) using FP64 block-inverted Schur precision (`T13a–T13c`), Ledoit-Wolf shrinkage ($\eta = 0.28$, `T14a`), Zero-QEP OOD protection, and deployed-stream (`hv_q`) gating (`T13d`).
3. **Scale-Locked Tail-Aware OPKL + Polyak `T2b` Discrete Sweeps (`run_sprint.py`, `Pillars XIV–XV`):** Single-pass `1.97M`-token (`1,920` seqs, `80%` zero-leak off-policy + `20%` filtered `T=0.6` on-policy) E2E scale/norm optimization combining policy-split `FKL + 4·JSD` / `SkewRKL`, symmetric `Huber-Tail`, scale-invariant Top-2 margin hinge (`T15b`), Huber-clipped per-sequence `beta_top10` floors, hard-frozen `104` `attn_q/k_norm` + `output_norm = 1.000000` + `output.weight`, and relative-gated Polyak `T2b` sub-scale flips (`172` accepted in `E20`, `303` in `E21-C1`).
4. **Zero-Leak Audit & Fail-Closed Evaluation (`eval_harness.py`, `Pillar XV`):** Boilerplate-aware 12-gram + 48-char substring deduplication against all `14,215` eval items (incl. all `12,032` `MMLU-Pro` test questions), 3-channel loop detection (`16-gram` + `???` motif + monotonic arithmetic spiral), `flush_every=4` + `SIGTERM` drain, and a Zero-Leak `192`-gen OOD Gate (`suite.json`).

---

## 3. Twenty-Four-Pillar Pure Lean 4 Proof Canon (`315` Theorems, `0 sorry`)

> **Standalone `Nagi-VCQ` Paper (`E24–E25`, Pillars XXI–XXII):** [`paper/vcq_virtual_constant_paper.pdf`](paper/vcq_virtual_constant_paper.pdf) ([arXiv VCQ tarball](paper/arxiv_vcq_submission.tar.gz)) · **Full Technical Report `v3.0` (`10 pp.`, `E01–E23`, `20` Pillars):** [`paper/nagi_quant_theory_v3.pdf`](paper/nagi_quant_theory_v3.pdf) ([arXiv `v3` tarball](paper/arxiv_v3_submission.tar.gz)) · **Crown-Jewel Master `v2`:** [`paper/crown_jewel_master_v2.pdf`](paper/crown_jewel_master_v2.pdf) · **Complete 22-Pillar Theory:** [`theory/00_UNIFIED_THEORY.md`](theory/00_UNIFIED_THEORY.md) · **Pillar XVIII Monograph:** [`theory/04_PREDICTIVE_BRIDGE_AND_IDENTIFIABILITY.md`](theory/04_PREDICTIVE_BRIDGE_AND_IDENTIFIABILITY.md) · **`E23` Empirical Closure (`Pillars XIX–XX`):** [`theory/06_NAGI_V3_OMEGA_EMPIRICAL_CLOSURE.md`](theory/06_NAGI_V3_OMEGA_EMPIRICAL_CLOSURE.md) · **`E24–E25` VCQ Monograph (`Pillars XXI–XXII`):** [`theory/07_NAGI_SBDWR_VARIANCE_DECOMPOSITION_AND_TAIL_SAFETY.md`](theory/07_NAGI_SBDWR_VARIANCE_DECOMPOSITION_AND_TAIL_SAFETY.md)

> **Pillar XVIII — Formal Surrogate-Identifiability Limits (Why Scalar KL Inverts Near the BF16 Ceiling) & 4-Tier Zero-False-Kill Verification Cascade ([`Pillar18`](formal/Pillar18_PredictiveBridge_SurrogateIdentifiability.lean), [`04_PREDICTIVE_BRIDGE_AND_IDENTIFIABILITY.md`](theory/04_PREDICTIVE_BRIDGE_AND_IDENTIFIABILITY.md), [`src/predictive_bridge.py`](src/predictive_bridge.py), [`tests/test_predictive_bridge.py`](tests/test_predictive_bridge.py)):** Across all `E01–E22` + `Crown 5-Suite` receipts ([`experiments/receipts/retro_predictive_bridge/`](experiments/receipts/retro_predictive_bridge/)), **no scalar teacher-forced proxy is globally monotone with reasoning accuracy**. Near the BF16 ceiling (`< 10 GiB` frontier), pooled `val_128` composite KL **inverts sign** against `Gold n=3 MATH-500` (`r = +0.8679`, `ρ = +0.9429`, `6.7%` pairwise accuracy; `0.0%` excluding censored `E19`). Pillar XVIII proves the three exact mathematical walls (`T18a` margin-weighted blindness, `T18b` Goodhart inversion cone, `T18c` two-regime phase boundary & $1/\rho^2$ blowup), the `T18d` Youden-$J$ 4-tier cascade (`5/5` true winners retained, `0` false kills, `14/15` losers blocked [`15/15` strict zero-donor]), and the `T18e` `Nagi-PI` identifiability envelope. **Honest small-$n$ caveat:** Frontier regressions rest on retrospective **`n = 4`–`7`** checkpoints (3-feature OLS explodes to `LOO-R² = -59.24` before `λ=1` ridge; `[is_zero_opkl, donor_count]` `LOO-R² = +0.9639` [`n=7`] on `MATH-500` and `+0.7486` [`n=6`] on `Macro Avg` are within-architecture retrospective bounds, and the `$38.20–$47.19` primary / `$53.96–$62.94` full 36-ledger savings are in-sample counterfactuals requiring prospective validation on new model families).

Pillars I–XVII unify into one upgraded **Master Formulation `v2`** optimizing jointly over exact function-preserving bilinear monomial gauges $\mathcal{G}_{\mathrm{bilin}}$ and zero-donor stock `llama.cpp` GGUF space $\mathcal{G}_{\mathrm{stock}}^{\text{0-donor}}(\le B)$, while **Pillar XVIII** establishes the exact formal surrogate-identifiability limits and 4-tier verification cascade (`T18a–T18g`):

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/figures/crown_jewel_master_v2_dark.png">
    <source media="(prefers-color-scheme: light)" srcset="docs/figures/crown_jewel_master_v2_light.png">
    <img alt="Pillars I-XVII Crown-Jewel Master Formulation v2: Exact Bilinear Monomial Gauges (T17a), Zero-Donor Monotone Dominance (T17b), Schur-CDQ & EIV Optimum (T13b/T12c), and Two-Level Paired Power (T16e/T17e)" src="docs/figures/crown_jewel_master_v2_light.png" width="100%">
  </picture>
</p>

Every Lean 4 module is pure zero-dependency Lean 4.37.1 (`0` Mathlib, computable `QField` non-vacuity witnesses, verified `#print axioms` receipts):

| Pillar | Lean 4 Module | Theorems | Core Content | Receipt |
|---|---|---:|---|---|
| **I** | [`Pillar1_RateDistortion_LUT.lean`](formal/Pillar1_RateDistortion_LUT.lean) | 30 | Non-uniform bit-gain, mirror folding, Hadamard spike contraction, GPTQ-EM descent, branchless LUT | [`Pillar1`](formal/receipts/Pillar1_receipt.txt) |
| **II** | [`Pillar2_Calibration_EBMoE.lean`](formal/Pillar2_Calibration_EBMoE.lean) | 16 | MSE-optimal `EB-MoE` shrinkage, stock GGUF imatrix quotient realizability, router-margin bounds | [`Pillar2`](formal/receipts/Pillar2_receipt.txt) |
| **III** | [`Pillar3_PostRCO_Horizon_Gauge.lean`](formal/Pillar3_PostRCO_Horizon_Gauge.lean) | 15 | Horizon compounding, 15-format GGML homogeneity, `SalientRMSMomentum`, **W2A16 RMSNorm-fold blowup** | [`Pillar3`](formal/receipts/Pillar3_receipt.txt) |
| **IV** | [`Pillar4_SOTA_Breakthrough_T1_T4.lean`](formal/Pillar4_SOTA_Breakthrough_T1_T4.lean) | 11 | Embedding-vs-depth KKT, radial/angular Pythagoras floor, `IQ2_S`/`IQ3_S` closed-form lattice, `M-OPKL` | [`Pillar4`](formal/receipts/Pillar4_receipt.txt) |
| **V** | [`Pillar5_Polyak_Discrete_Descent.lean`](formal/Pillar5_Polyak_Discrete_Descent.lean) | 8 | Polyak efficiency-ranked multi-flip descent, $4L_0$ overshoot cliff, `IQ2_XXS` parity optimality, SNR ceiling | [`Pillar5`](formal/receipts/Pillar5_receipt.txt) |
| **VI** | [`Pillar6_NagiApex_QEP_KKT.lean`](formal/Pillar6_NagiApex_QEP_KKT.lean) | 9 | Damped QEP descent, Block-Cholesky Schur LDLQ, 16× GQA K/V dominance, AWQ gauge, `IQ3_XXS` argmin | [`Pillar6`](formal/receipts/Pillar6_receipt.txt) |
| **VII** | [`Pillar7_ParetoSOTA_Dominance.lean`](formal/Pillar7_ParetoSOTA_Dominance.lean) | 10 | Zero allocation deficit, early-layer compounding, simplex Pareto dominance, Cantelli win-rate bound | [`Pillar7`](formal/receipts/Pillar7_receipt.txt) |
| **VIII** | [`Pillar8_JinjaControlShift_Sprint.lean`](formal/Pillar8_JinjaControlShift_Sprint.lean) | 8 | Harmony control-token covariate shift, stopping-hazard length inflation, 5-channel simplex Pareto | [`Pillar8`](formal/receipts/Pillar8_receipt.txt) |
| **IX** | [`Pillar9_Nullspace_ForwardKL_Shrinkage.lean`](formal/Pillar9_Nullspace_ForwardKL_Shrinkage.lean) | 7 | Zero-Hessian Harmony nullspace `4.66×` blowup, Forward-KL logit-scale contraction $\beta^*=v/(v+s)$ | [`Pillar9`](formal/receipts/Pillar9_receipt.txt) |
| **X** | [`Pillar10_CalibrationSupport_DonorTradeoff.lean`](formal/Pillar10_CalibrationSupport_DonorTradeoff.lean) | 7 | Calibration support overfitting, convex-knee donor asymmetry (`0` FFN raids), token-cap truncation loss | [`Pillar10`](formal/receipts/Pillar10_receipt.txt) |
| **XI** | [`Pillar11_InversionFree_CDQuant_DualOracle.lean`](formal/Pillar11_InversionFree_CDQuant_DualOracle.lean) | 7 | Inversion-free `CDQuant` rank-deficiency immunity, monotone descent, 3-stream dual-oracle safety | [`Pillar11`](formal/receipts/Pillar11_receipt.txt) |
| **XII** | [`Pillar12_MasterKL_Saturation_EIV.lean`](formal/Pillar12_MasterKL_Saturation_EIV.lean) | 8 | **Crown Jewel:** Exact perfect-square EIV optimum $\alpha^\star$, `T12d` variance restoration, `T12f` saturation floor | [`Pillar12`](formal/receipts/Pillar12_receipt.txt) |
| **XIII** | [`Pillar13_SchurCDQ_DeployedOracle_ZeroLeak.lean`](formal/Pillar13_SchurCDQ_DeployedOracle_ZeroLeak.lean) | 8 | **Schur-CDQ & Zero-Leak:** Diagonal loss $\|q_{\mathrm{diag}}-q^\star\|_H^2 = \rho^2\|q^\star\|_H^2$ (`T13b`), Schur precision (`T13c`), deployed `hv_q` gate (`T13d`), `Q4_K` 2D KKT (`T13e`) | [`Pillar13`](formal/receipts/Pillar13_receipt.txt) |
| **XIV** | [`Pillar14_OODTail_Condorcet_PostNorm.lean`](formal/Pillar14_OODTail_Condorcet_PostNorm.lean) | 13 | **OOD Tail & Condorcet (`E19`):** Post-norm rotation obstruction (`T14e`), Huber-tail slope `≤1.50` (`T14d`), `4.6×` Condorcet `n=3` compression, Ledoit-Wolf shrinkage | [`Pillar14`](formal/receipts/Pillar14_receipt.txt) |
| **XV** | [`Pillar15_ScaleBypass_ExposureBifurcation_Censoring.lean`](formal/Pillar15_ScaleBypass_ExposureBifurcation_Censoring.lean) | 15 | **Scale Bypass, Attractor & Censoring (`E19→E20`):** RMSNorm nullspace bypass (`T15a`), asymmetric Huber & `185×` flipped-margin collapse (`T15b`), DC-bias Pythagoras & NoPE amplification (`T15c`), $K$-step attractor trap (`T15d`), straggler survivorship bias (`T15e`) | [`Pillar15`](formal/receipts/Pillar15_receipt.txt) |
| **XVI** | [`Pillar16_HorizonAntiProxy_AttnQRouting_SaturationLimit.lean`](formal/Pillar16_HorizonAntiProxy_AttnQRouting_SaturationLimit.lean) | 15 | **Horizon Cliff & Anti-Proxy (`E20–E21`):** Premature-exit cliff (`T16a`, Law #19), bounded `4·JSD` secant decay & Stage-2 KV leverage (`T16b`, Law #20), `attn_q` donor horizon trade-off (`T16c`, Law #21), `seq_len=1024` Teacher-KL anti-proxy (`T16d`, Law #22), unbiased finite-$n$ Bernoulli variance & sharp Cantelli second-moment bound (`T16e`) | [`Pillar16`](formal/receipts/Pillar16_receipt.txt) |
| **XVII** | [`Pillar17_GaugeEquivalence_HazardLock_ScaleRLVR_Power99.lean`](formal/Pillar17_GaugeEquivalence_HazardLock_ScaleRLVR_Power99.lean) | 15 | **Bilinear Gauges, Zero-Donor Dominance & `99%` Power (`E22`):** SwiGLU Up↔Down & GQA/RoPE2×2 exact bilinear gauges (`T17a`), zero-donor monotone dominance & adjoint-vs-myopic reversal (`T17b`), stopping-hazard chain rule (`T17c`), scale-RLVR teacher-ceiling break (`T17d`), two-level paired variance & 99% power (`T17e`) | [`Pillar17`](formal/receipts/Pillar17_receipt.txt) |
| **XVIII** | [`Pillar18_PredictiveBridge_SurrogateIdentifiability.lean`](formal/Pillar18_PredictiveBridge_SurrogateIdentifiability.lean) | 17 | **Formal Surrogate-Identifiability Limits & 4-Tier Cascade (`T18a–T18g`):** Margin-weighted KL blindness (`T18a`), Goodhart inversion cone (`T18b`), two-regime BF16-ceiling phase boundary & $1/\rho^2$ blowup (`T18c`), Youden-$J$ 4-tier cascade economics (`T18d`), `Nagi-PI` identifiability envelope (`T18e`), constructive `QField` & empirical `decide` witnesses (`T18f–T18g`, `0` axioms in `T18a–T18e, T18g`) | [`Pillar18`](formal/receipts/Pillar18_receipt.txt) |
| **XIX** | [`Pillar19_WreathMonomial_MarginHessian_EIVFreeQEP_MinimaxRD.lean`](formal/Pillar19_WreathMonomial_MarginHessian_EIVFreeQEP_MinimaxRD.lean) | 17 | **Wreath-Monomial GQA Gauge, Margin-Weighted Hessian, EIV-Free QEP & Minimax RD (`T19a–T19g`):** Full GQA Wreath-Monomial invariance (`T19a`), Top-2 margin-weighted Hessian optimality (`T19b`), EIV-free cross-covariance QEP (`T19c`), 5-domain minimax Pareto gating (`T19d`), dyadic near-lossless RD ladder (`T19e`), `QField` & empirical witnesses (`T19f–T19g`) | [`Pillar19`](formal/receipts/Pillar19_receipt.txt) |
| **XX** | [`Pillar20_TrueStockGGUFLimit_ResidualPerm_HessianRayCDQ_QATBarrier.lean`](formal/Pillar20_TrueStockGGUFLimit_ResidualPerm_HessianRayCDQ_QATBarrier.lean) | 17 | **True Stock-GGUF Mathematical Limit (`T20a–T20g`, `0 Classical.choice`):** Ecosystem-safe maximal automorphism $\mathcal{G}_{\mathrm{stock}}^{\mathrm{eco}}$ (`mmproj`/`DFlash-2`-safe, `1,750,528` DOFs) vs text-only $B_d^{\mathrm{res}}$, Post-Norm rotation & Softcap shift no-go (`T20a`), FP64 Hessian-Ray, 2D 4-corner `(d, dmin)` KKT & constructive Lyapunov Nash CDQ termination (`T20b`), 6-component stock-GGUF ceiling (`T20c`), effective-DOF QAT vs PTQ sample-complexity barrier (`T20d`), exact softcap Jacobian $(1-(z/20)^2)^2$ 6-cluster LM-head Fisher & matched Ledoit-Wolf shrinkage $S_\eta(A)$ (`T20e`), `QField` & `Muse-Glimmer-30B` witnesses (`T20f–T20g`) | [`Pillar20`](formal/receipts/Pillar20_receipt.txt) |
| **XXI** | [`Pillar21_SBDWR_VarianceDecomposition_BiasAbsorption_TailSafety.lean`](formal/Pillar21_SBDWR_VarianceDecomposition_BiasAbsorption_TailSafety.lean) | 16 | **VCQ Variance Decomposition, Zero-Bias Sink Projection & Tail Safety (`T21a–T21f`, `0 Classical.choice`):** Exact centered-vs-uncentered Loewner dominance (`T21a`), conditional Schur redundancy & bias-free collaborative virtual-constant projection (`T21b`), mean-vs-median $O(L^2\delta^2)$ horizon compounding & sparse specialist catastrophe (`T21c`, Law #28), minimax multi-domain variance & kurtosis tail guard (`T21d`), centered bit-reallocation optimality (`T21e`), `QField` & numerical witnesses (`T21f`) | [`Pillar21`](formal/receipts/Pillar21_receipt.txt) |
| **XXII** | [`Pillar22_SBDWR_ShermanMorrison_BlockSchur_InPlace_Quant.lean`](formal/Pillar22_SBDWR_ShermanMorrison_BlockSchur_InPlace_Quant.lean) | 13 | **VCQ Sherman–Morrison MMSE Shrinkage, Block-Schur Sink-Last Quantization & Anti-PermPack (`T22a–T22e`, `0 Classical.choice`):** Closed-form finite-sample MMSE zero-bias absorber $c_S^* = H_{SS}^{-1}\mu_S$ with unconditional risk reduction $b^2/(1+\alpha) \le b^2$ (`T22a`), exact Block-Schur sink-last completion (`T22b`), Stock Re-Quantization Activation Boundary Law (`T22c`, Law #30), Anti-PermPack Superblock Range Blowup Law (`T22d`, Law #29), `QField` & Glimmer-30B `decide` witnesses (`T22e`) | [`Pillar22`](formal/receipts/Pillar22_receipt.txt) |
| **XXIII** | [`Pillar23_NagiMoE_RouterNullspace_RowCoupledCDQ.lean`](formal/Pillar23_NagiMoE_RouterNullspace_RowCoupledCDQ.lean) | 20 | **`Nagi-MoE × Qwen4-35B-A3B` Row-Coupled Router-Nullspace CDQ, `hc=4` Cascade & Zero-Sample `WNormSort` (`T23a–T23h`, `0 Classical.choice`):** Exact non-isotropic row-$i$ completion, $O(r\cdot n)$ Gauss-Seidel Row-Nash, Jacobi blowup & damped-GS (`T23a`), universal discrete collateral ceiling & consistent `R_fp` (`T23b`), global `S=1` RMSNorm invariance vs `Qwen4 hc=4` obstruction, signed-flip dichotomy & Boundary Law #33 residual-highway crossover (`T23c`), HHI dilution, `32×` shared-router pooling & `1/B` `Q3c` barrier (`T23d`), `P_res=I` & zero-sample `WNormSort S_{512}` (`T23e`), 4-way 2026 prior-art separation (`T23f`), `QField` & `Qwen4-35B-A3B` witnesses (`T23g–h`) | [`Pillar23`](formal/receipts/Pillar23_receipt.txt) |
| **XXIV** | [`Pillar24_ImatrixAnchored_CorrelationTransport_KKTAllocation.lean`](formal/Pillar24_ImatrixAnchored_CorrelationTransport_KKTAllocation.lean) | 13 | **`E27` Imatrix-Anchored Correlation-Transport Shrinkage, Monotone Deployed-Stream Envelope, 40L Zero-Byte KKT & Law #34 Crossover (`T24a–T24f`, `0 Classical.choice`):** Exact diagonal invariance $\operatorname{diag}(H_{\mathrm{anchor}}(\eta))=D_{\mathrm{broad}}$, SPD guarantee, 2D LDLQ/Schur covariate-shift separation & closed-form optimal shrinkage $\eta^*=(B-A)/B\in(0,1)$ (`T24a`), deterministic `0.0` guard regression & paired $N_{\mathrm{guard}}$ Cantelli out-of-sample dominance (`T24b`), 40-layer zero-byte KKT heterogeneous sensitivity reallocation & lower-convex-hull global integer optimality (`T24c`), Boundary Law #34 flat-spectrum `WNormSort` locality-destruction crossover (`T24d`), `QField` & `E26/E27` rational `decide` witnesses (`T24e–T24f`) | [`Pillar24`](formal/receipts/Pillar24_receipt.txt) |
| **Total** | **24 modules (`3,158` declarations)** | **315** | **Machine-checked end-to-end (`0 sorry`, core axioms only)** | [`verify_all.sh`](formal/verify_all.sh) |

---

## 4. Thirty-Five Empirical Boundary Laws (`#1–#35`: What Breaks at 2-Bit, 4-Bit, MoE & Pruning & Why)

Every failed or mixed branch was isolated to its mathematical root cause instead of buried — complete receipt-exact tables in [`theory/01_EMPIRICAL_SYNTHESIS.md`](theory/01_EMPIRICAL_SYNTHESIS.md) and [`experiments/INDEX.md`](experiments/INDEX.md):

| # | Boundary Law | Observed Failure Mode | Proven Root Cause / Cure |
|---:|---|---|---|
| **1** | **W2A16 Rotation Paradox** | Exact FP64 R1+R2 rotation made 2-bit `Qwen3-8B` **`3.3×–3.6×` worse** | Folding FP32 `RMSNorm` gains into 2-bit weights destroys the outlier shield (`Pillar III :: T6`) |
| **2** | **Silent `IQ4_NL` MoE Fallback** | `llama-quantize IQ3_XXS` silently left **`97%`** of Nemotron at `4.5 bpw` | Inner dims not divisible by `QK_K=256` fall back silently; always audit GGUF headers |
| **3** | **Uniform-Step STE Cliff** | `Lion` / `AdamW` on discrete 4-bit scales blew KL `0.115 → 1.733` | Synchronized rounding cliff; use efficiency-ranked Polyak sweeps with held-out backtracking |
| **4** | **Super-Scale KL Inversion** | Cutting KL `-12.8%` on sharp `30B` dropped `MATH-500` `-1.40 pp` | Softening logits without angular code updates erodes Top-2 greedy reasoning margins |
| **5** | **`226K`-Token Post-Hoc SNR Wall** | Post-hoc `226K`-tok patching plateaued at `-5.3%` KL (`6/6` lattice backtracks) | Cannot overcome structural allocation gaps; compile directly from `BF16` at `~1M–2M` tok |
| **6** | **Silent `output.weight` Omission** | Default `llama-imatrix` skips `output.weight` (`416/417`), corrupting EvoPress | Always pass `--collect-output-weight` (upstream docs PR [`#35810`](https://github.com/ggml-org/llama.cpp/pull/35810)) |
| **7** | **Non-Pareto FineWeb Law** | Beating aggregate KL while losing FineWeb `+13.7%` lost `-1.34 pp` live | Never gate on aggregate KL; enforce per-domain Pareto dominance (`Pillar VII :: T7d`) |
| **8** | **Harmony Control Covariate Shift** | Plain-text `val_64` missed live `--jinja` template failures (`id >= 200000`) | Evaluate and calibrate directly on exact native chat-template control tokens (`Pillar VIII`) |
| **9** | **Harmony Nullspace `4.66×` Blowup** | Plain-text `Stage 3` beat FineWeb `-13.3%` yet exploded **`4.66×`** on `--jinja` | Zero Hessian energy in Harmony control-token subspace (`Pillar IX :: T9a`); cured in `E16/E17` |
| **10** | **Forward-KL Shrinkage (`4/4` runs)** | `16/16` Harmony KL sweep STILL inflated `MATH` length (`trunc 20/250`) | Forward-KL uniquely forces $\beta^*=v/(v+s)<1$, compressing `<\|end\|>` margins (`Pillar IX :: T9b`) |
| **11** | **Support Overfit & FFN Donor Raid** | `n_cal=160` + `14` FFN donors (`1.47B` params) dropped `MATH-64` `-4.7 pp` | Use `>=512` diverse + greedy `temp=0.0` seqs & zero FFN downgrades (`Pillar X :: T10a–b`) |
| **12** | **`E17` EIV Attenuation Nuance** | `E17` won `-38.3%` LM-head MSE, yet FineWeb KL rose `+10.6%` | Asymmetric L2 on noisy $x_q$ + Bug #1 `-α·λ·I` contraction (`p50` `-10.7%` win, `p99` `+24.4%` spikes) |
| **13** | **Saturation Wall & Guard Fragmentation** | `E18b` hit `0.0764` KL (beating `10.72 GiB` XS `4/4`), yet `MMLU` dropped `-4.0 pp` | Confirms `Pillar XII :: T12f` saturation floor; `60/417` guard rejections fragmented mid-layer attention |
| **14** | **Counterfactual `hv_u` Regret & Boilerplate Filter** | Comparing `W_cand(hv_q)` vs `W_s2(hv_u)` caused `60/417` false rejections; naive 12-gram dedup dropped `132/132` Harmony seqs | Gate strictly on deployed `hv_q` (`Pillar XIII :: T13d`, `416/417` wins); mask `df>=4` 8-gram boilerplate (`E18c`, closing Issue #1) |
| **15** | **RMSNorm Bypass, `185×` Flipped-Margin & Asym Huber** | Even with frozen `output_norm=1.0`, `E19` `beta_top10` crashed `-0.014` on Harmony Math/Code | Upstream norms route energy into nullspace (`T15a`); un-normalized flipped margin (`185×` stronger on Code) + pure-FKL Huber shrink `β` (`T15b`); **cured in `E20`** |
| **16** | **Teacher-Forced KL vs. Attractor Bifurcation** | `E19` cut Code `p99 -40.1%` & `max -44.1%` yet hit `3` `8,192`-tok HE loops (`he_145`, `he_39` `+2` spiral) | $+0.06$ self-loop shift ($p = 0.85 \to 0.91$) amplifies 20-step trap `(0.91/0.85)^20 = 3.91×` while perturbing 1-step KL `< 10⁻⁵` nats (`T15d`); catch via 3-channel loop detector |
| **17** | **Late-NoPE `dmin` Stripping DC-Bias** | `S1a` alone (`4` late NoPE `attn_q` donors) had `4/12` `he_145` runaways (`1` motif loop) | `Q4_K → IQ4_XS` strips `dmin`, injecting block DC bias into RoPE-free Global NoPE layers (`T15c`); **cured in `E20`** (`0/492` HE loops!) |
| **18** | **Censored Straggler Survivorship Bias** | `E19` `38` missing gens & Canary `Arm C` `4/12` censored `>2,504`-tok slots inflated headlines `+0.7–1.8 pp` | Missing stragglers strictly underperform (`T15e`); require `100%` `2,792/2,792` single-pooled completion + `flush_every=4` + `SIGTERM` drain |
| **19** | **Over-Sharpening & `seq_len=1024` Premature-Exit Cliff** | `E20` lost `-7.1 pp` vs Unsloth (`-9.1 pp` vs `E19`) on `MATH [1024, 2048)`; completion density plunged `0.99× → 0.54×` | Pulling `β → 1.000` + `ctrl_weight=2.5` + `n_predict=1024` Math OP over-sharpened early `<\|end\|>` exits (`25/29 = 86.2%` of losses shorter, `25/28 = 89.3%` non-loop, `-37.5%` verification markers, `T16a`) |
| **20** | **Bounded `4·JSD` Saturation & Early-K/V Lever** | Dropping `S1a`'s `20` KV upgrades drove `71.1%` of `E20` KL gap (`166.2%` Math); Huber on `4·JSD` left `fw_max = 8.43` | `4·JSD ≤ 4 ln 2 ≈ 2.77` saturates on extreme flipped-token outliers (`105.6%` of `fw_max` gap, `T16b`) |
| **21** | **`attn_q` Donor Horizon Trade-Off** | Even with `0` NoPE donors & `4/4` VO-gauge, `12–18` SWA `attn_q` donors (`S2-L23`/`S2-18SWA`) cut Hard OOD Math `-6.2` to `-7.8 pp` BEFORE Stage 3 | `attn_q` precision governs multi-hop routing past `1,024` tok (`T16c`): boosts short Code (`92.2%`) while hurting Olympiad Math & reviving `he_145` |
| **22** | **Short-Horizon `seq_len=1024` Teacher-KL Anti-Proxy** | `E21-C2` cut `val_128` KL `-23.0%` & won `4/4` non-long STEM subjects (`+1.1 pp`), yet dropped `-22.2 pp` on `MATH [2048, ∞)` & `-4.4 pp` on `MMLU Eng` | Within `~0.99 pp` of BF16 (`96.07%` vs `95.08%`), `1024`-tok scale/norm optimization is an anti-proxy for `[2048, 8192]` self-verification (`T16d–T16e`) |
| **23** | **Over-Distillation Inversion on Zero-Donor Substrates** | Adding `96`st Stage 3A Hazard-Lock OPKL + `439` Polyak flips on `E22-S2` cut `val_128` KL `0.1289→0.1259`, yet dropped OOD `83.59%→79.69%` & `MATH-500` `97.40%→97.00%` | Once zero-donor bilinear gauges + Schur-CDQ already hit `-14.2%` KL (`E22-S2`), pure weight-space compilation strictly dominates gradient OPKL |
| **24** | **Native Template Delimiter Alignment** | Generic Harmony tags (`<\|channel\|>/<\|end\|>`) returned silent `exit_prob_mean = None` in `E21` & failed Stage 0 | `Muse-Glimmer-1.5-30B`'s actual `chat_template.jinja` uses `to=self/<\|eom\|>` (`200007`) and `to=user/<\|eot\|>` (`200008`); parsing template IDs restored exact `h_star_cum = 0.99943` |
| **25** | **Uniform-Q4 Allocation Deficit** | `Unsloth UD-Q4_K_XL` (`14.61 GiB`) put all `418/418` linear tensors in uniform `Q4_K`, incurring `2.8×–5.7×` higher BF16 KL & `3.18×` larger WT2 PPL gap | Reinvesting `127` mid/late FFN `Q4_K→IQ4_XS` bytes into `104 Q8_0` K/V + `21 Q6_K` + `G_stock^eco` gauges + Schur-CDQ (`Nagi-v3-Omega`, `14.57 GiB`, `-44.5 MiB`) hits `+0.89%` PPL vs BF16 (`Pillar XIX/XX`) |
| **26** | **2-Bit Softcap-Fisher Domain Saturation** | Running Softcap-Fisher weighting at `3.095 bpw` set a WT2 PPL record (`7.1359`) & IFEval (`+0.37 pp`), yet dropped EvalPlus `85.41%→83.61%` & LCB `-3.10 pp` | Rejected `6/6` early `L0..L5` attention blocks on FineWeb (`domain_0`), popping prose KLD `+8.8%` on the saturated 2-bit lattice (`Pillar XX :: T20c/e`); `E22-S2` sits at the stock-GGUF 2-bit Pareto floor |
| **27** | **The SwiGLU Zero-Death Myth (`E24`)** | `0.000%` solid-zero & `0.000%` `exact0>90%` across `1,709,056` FFN neurons (`5/5` SwiGLU archs), vs `6.091%` / `90.09%` on `OPT-1.3B` ReLU | Exact-zero dead-neuron pruning is strictly a ReLU artifact; SwiGLU compression lives in DC/variance separation, Sherman–Morrison virtual-constant sinks (`T22a`), and sparse Schur redundancy |
| **28** | **Naive Median Strictly Loses (`E24`)** | Folding pruned neurons to their median lost **`0/18` (`0%`)** layers vs `FLAP-ExactBias` (`+1.14%` geomean, up to `+8.01%`, `t=-2.81`) | Median bias error violates $L_2$ optimality and compounds quadratically $O(L^2\delta^2)$ across residual depth (`Pillar XXI :: T21c`); use mean + Sherman–Morrison ZeroSink (`0.9996×`) |
| **29** | **Anti-PermPack Superblock Range Blowup (`E24`)** | Sorting `ffn_down` columns by $\sigma_j\|W_{:,j}\|$ (`Q4_PermPack`) lost **`0/18` (`+15.5%` MSE, up to `+70.8%`)** on `IQ2_XXS` and `4/18` on `IQ4_XS` | Pairs large-$|w|$ low-$\sigma$ weights with small-$|w|$ high-$\sigma$ weights inside one GGML superblock, inflating shared step scale (`Pillar XXII :: T22d`); isolate sinks within heads instead |
| **30** | **Stock Requant `Q3c` DC/Corr Activation Gate (`E24`)** | `Q3c` wins **`16/18` (`-14.35%`, up to `-61.2%`)** on `IQ2_XXS attn_out` & `-9.9%` Glimmer `L00 ffn_down`, but reverses on low-DC mid layers & `IQ4_XS` | Wins strictly when body centering + Schur exceeds discrete sink re-quantization overhead (`Pillar XXII :: T22c`); enforce monotone gating & within-head 32-col sink packing |
| **31** | **Heavy-Tail Saturation for Fixed `m4/m2` $\beta$ (`E24`)** | Fixed $\beta = 0.05$ inflated overall MSE `+5%..+22%` on Glimmer `L12–L39` and `2.17×` on `Qwen3 L27` (`14.7%–72.1%` neurons have $\kappa > 100$) | Excess kurtosis saturates bulk ranking; decouple into `VCQ-Core` (`9/10` vs FLAP, `10/10` vs Wanda) + targeted extreme-specialist threshold guard (`theory/07_...md`) |
| **32** | **Sub-8 GiB Routing-vs-Body Asymmetry (`E25`)** | Crushing `output.weight` (`IQ2_XXS`), `token_embd` (`Q2_K`), and `52/52 attn_q` (`IQ2_XXS/XS`) to save `323 MiB` (`7.40 GiB` AtomicChat) caused `1.89×–2.02×` worse Harmony KL, `2.67×` more IFEval errors, `+21.1%` rambling CoT, and `-4.29 pp` `HE+ pass@3` (`7–0`) | Protect `104/104` K/V + `13/13` NoPE `attn_q` + `output/embd` anchors while compressing `296` body matrices (`52/52 attn_output` & `ffn_down`) with `Nagi-VCQ` + Schur-CDQ (`7.72 GiB`, closes `48%–67%` KL gap to `10 GiB` with `12%` of the extra bytes) |
| **33** | **Multi-Layer MoE Residual-Highway Dilution & `1/B` `Q3c` Barrier (`Pillar XXIII` / `E26`)** | Single-layer Row-Coupled `λ ∈ [5, 10]` diluted on `L=40` & live `Qwen4` `m1_lam2` cut router error `-64%..-70%` & live `blk.4` flips `35.6%→30.3%` yet `+7.4%` iso cost nudged 40L mean KL `+0.34%`; stock `Q3c` failed `0/4` on `B=2` | Cap 1-step collateral `Δ_iso < 2(1 - c_r)/(L_eff - 1)` (`< 3.85%` at `L=40`) or lock `λ=0` / ultra-gentle `λ <= 0.5` `m=4` (`K2` rollback confirmed live on `Qwen4-35B-A3B`) |
| **34** | **Flat-Spectrum `WNormSort` & Calibration-Breadth Dominance on `Qwen4-35B-A3B` (`E26`)** | Live `Qwen4` `W_down` `CV` is flat (`3%–9%`), so `WNormSort` hurt `+1.5%..+2.3%` vs pure `Arm 2` `EB-MoE Schur-CDQ` (`-16.4%` vs Unsloth, `-40.3%` vs Diag, `0` cold); `Nagi` beat in-corpus `Diag` `-16.5%` 40L KL (`5/5`), yet Unsloth's broad `389 MB` imatrix beat narrow `256`-seq diag `-16.2%` on its own (`-0.4%` net) | Drop `WNormSort` when `CV < 0.15` (use pure `Arm 2` `EB-MoE` 2-pass CDQ, `λ=0`), scale calibration `>= 1,024` seqs (or `imatrix` EB prior), and add 40L sensitivity allocation before Phase-2 (`HOLD` saved `~$30`) |
| **35** | **Bitrate-Dependent OOD Correlation Shrinkage & High-Bitrate Floor (`E27`)** | Uniform `η_floor = 0.12` swept `30/30` domain cells at 2-bit (`IQ2_XXS`) yet overfit narrow off-diagonals onto OOD `agentic`/`fineweb` at 3–4 bit (`5/6` reverts); `p999_tol = 1.03` falsely reverted `3/6` 2-bit winners | Optimal OOD shrinkage $\eta^*(b) = \sigma_{\mathrm{shift}}^2 / (c_{\mathrm{true}}(b) + \sigma_{\mathrm{shift}}^2)$ increases with bitrate ($e_0(b)$ drops $5\times\text{–}20\times$); tier-adaptive `η_floor = 0.30/0.50/0.62` + `p999_tol = 1.25` flipped `L20` `0/3→3/3`, hit `97.5%/72.5%/100%` 40L accept, **`-4.43%` WT2 PPL & `+6.43 pp` `IFEval` (`p=.029`)** at `11.55G`, and **`7.5509` PPL** at `15.05G` beating `19.11G` Unsloth `IQ4_XS` |

---

## 5. Repository Map, Acknowledgments & Reproducibility

```text
theory/          Unified 24-pillar monograph, Pillar XVIII surrogate-identifiability (04_), E23 empirical closure (06_), E24–E25 Nagi-VCQ monograph (07_), Nagi-MoE × Qwen4-35B-A3B monograph & E26–E27 3-Tier Empirical Closure (08_), empirical synthesis (35 Boundary Laws), open problems (P1–P19)
formal/          24 pure Lean 4.37.1 proof pillars (315 axiom-audited headline theorems / 3,158 decls, 0 sorry) + verify_all.sh + axiom receipts
src/             13-format bit-exact GPU GGML codecs, G_stock^eco Bilinear Gauges, Softcap-Fisher Schur-CDQ (`Nagi-v3-Omega`), Nagi-VCQ (`sbdwr_*.py`), Nagi-MoE Qwen4 engine & E27 3-Tier Compiler (`qwen4_moe_canary.py`, `qwen4_cal_builder.py`, `qwen4_e27_compiler.py`), Tail-Aware OPKL (src/nagi_quant/) + Pillar XVIII Predictive Bridge
tests/           Unit test suite (15 GGML formats, VO/SwiGLU/Wreath gauges, Schur CDQ, Softcap-Fisher, Nagi-VCQ datamine & Q2 sink-isolation, Qwen4 E26/E27 tests, Hazard-Lock, T2b-HiSNR, zero-leak filter, 3-ch loop detector, test_predictive_bridge.py)
experiments/     Master ledger (INDEX.md, E01–E27), experiment plans, and raw JSON receipts (incl. e27_qwen4_3tier/, e27_qwen4_single_shot_phase0/, e26_nagi_moe_qwen4_canary/, e26_nagi_moe_qwen4_phase0/, e25_nagi_vcq_2p38/, sbdwr_e24/, omega_v3/, crown5_suite/, e22_nagi_v2/)
paper/           Standalone Nagi-VCQ Paper (12 pp., arXiv PDF + submission tarball), Technical Report v3.0 (10 pp., arXiv v3 PDF + tarball), v2.0 & Crown-Jewel Master v2 PDF + LaTeX sources
docs/            Reproducible HF Model Card generators (docs/model-card/ for Glimmer-30B, docs/model-card-qwen4/ for Qwen4-35B-A3B), GGUF market meta & consumer hardware tier forensics (docs/GGUF_MARKET_META_AND_HARDWARE_TIERS.md), & publication benchmark figures (docs/figures/)
```

### Community Acknowledgments
- Retroactive thanks to **Chris ([`@scientist42-lab`](https://github.com/scientist42-lab))** for filing [GitHub Issue #1](https://github.com/nagisanzenin/nagi-quant/issues/1), identifying the `E17` validation/inference mismatch issues (including `val_24 ⊂ val_64` overlap, counterfactual `hv_u` fallback, `general.file_type` metadata, and the `gguf_rotate.py` / inference mismatch audit trail) that directly catalyzed our zero-leak rebuild (`E18c`) and the full `v2`/`v3` paired audit pipeline.

### Run Unit Tests Locally
```bash
PYTHONPATH=src uv run --with torch --with numpy --with gguf --with jsonschema --with pytest pytest -v tests/
# Pillar XVIII predictive bridge & 4-tier verification cascade (19/19 PASS, zero GPU deps):
uv run --with pytest pytest -q tests/test_predictive_bridge.py
```

### Re-Verify All 315 Lean 4 Theorems (`24` Pillars, `0 sorry`, Core Axioms Only)
```bash
./formal/verify_all.sh
```

---

## 6. Citation & License

Released under the [Apache-2.0 License](LICENSE). If you build on the Lean 4 theorems, empirical boundary laws, or `Nagi-CDQ` + Bilinear Gauge compiler:

```bibtex
@techreport{duong2026nagi,
  author = {Duong, Quan},
  title = {{Why Low-Bit Stock-GGUF Quantization Fails—and How to Reach Near-Lossless Fidelity: 26 Empirical Boundary Laws, 253 Machine-Checked Lean 4 Theorems, and Pure Weight-Space Compilation (Nagi-v3-Omega \& Nagi-v2-SOTA)}},
  institution = {Independent Researcher},
  year = {2026},
  number = {v3.0.0},
  doi = {10.5281/zenodo.25729028},
  url = {https://doi.org/10.5281/zenodo.25729028}
}
```

### Research funding

I started Nagi to push the limits of extreme quantization so more people can run large language models on their own hardware.

I publish my research because I want the open-source community to build on it. If someone takes a method from Nagi and pushes it further than I did, that’s a win for me.

Contributions help cover GPU time for experiments and model releases.

<details>
<summary>Funding addresses</summary>

**Bitcoin (BTC)**

```text
bc1qfzvtsvsrmgprqu0mh4stfsv6dszr0t9q8678q5
```

**Ethereum (ETH)**

```text
0x82d2FEb1B8C123961A021457007262022daa8d55
```

</details>

For compute sponsorships, hardware partnerships, or research collaborations, contact [duongquannn@gmail.com](mailto:duongquannn@gmail.com).
