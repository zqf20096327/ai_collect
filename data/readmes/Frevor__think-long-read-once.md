<div align="center">

# Think Long, Read Once: Reasoning&nbsp;Models Still&nbsp;Pay for&nbsp;the&nbsp;Size of&nbsp;Their&nbsp;Input

<p>
  Jiwei&nbsp;Fang<sup>1</sup> &ensp; Zhirui&nbsp;Fang<sup>2</sup> &ensp; Xiu&nbsp;Li<sup>1,&dagger;</sup>
</p>

<p>
  <sup>1</sup>&nbsp;Tsinghua University &ensp; <sup>2</sup>&nbsp;Nanyang Technological University &ensp; <sup>&dagger;</sup>&nbsp;Corresponding author
</p>

<a href="https://arxiv.org/abs/2612.46915">[Paper]</a>
&nbsp;
<a href="https://frevor.github.io/think-long-read-once/">[Project Page]</a>
&nbsp;
<a href="README_zh.md">[中文]</a>

</div>

<a href="https://frevor.github.io/think-long-read-once/">
  <img src="assets/teaser.svg" width="1200" alt="Attention dilution and sparse K+V refresh across 97 hop-2+ misreads (a), alongside a matched-length, same-position 16,619-token example where 60 facts succeed and 1,000 facts fail (b).">
</a>

This repository accompanies the paper [Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input](https://arxiv.org/abs/2612.46915) (`arXiv:2612.46915`). It contains the code for equal-length, target-pinned controls, row-level dilution attribution and finite-n Gaussian REM diagnostics, all-layer sparse KV surgery, minimal-span replay ablations, prose transfer, and the zero-regex `ShortKV` probe, together with the single-source evaluation ledgers, calibrated 9-head definitions, and all ten annotated verbatim reasoning traces.

## Setup

```bash
git clone https://github.com/Frevor/think-long-read-once && cd think-long-read-once
pip install -r requirements.txt
```

CPU verification and statistical diagnostics require only `numpy` and `scipy`. GPU experiment runners use PyTorch (BF16 weights with FP32 RoPE key rotation) and Hugging Face `transformers>=4.56` (`mistral-common` for `Magistral-Small-2509`). By default, runners load official Hugging Face repo IDs (respecting `HF_HOME`); to load from pre-downloaded local directories instead, set `QWEN3_8B_MODEL`, `QWEN3_14B_MODEL`, `QWEN3_32B_MODEL`, or `MAGISTRAL_MODEL_DIR`.

## Quick verification (CPU)

Verify the exact cluster-level statistical primitives, master evaluation ledger, 9-model REM diagnostic ledger, calibrated head files, and all ten annotated verbatim reasoning traces without a GPU:

```bash
python verify_results.py
```

## Equal-length controls and scaling

*Paper: §3, Table 1, App. A.*

Build target-pinned, exact-length controls (`Uniform Row Padding`, CLI `--iso-arm Inline-Metadata`, and `Balanced Row Repetition`, CLI `--iso-arm Exact-Vocab`) matching the high-load prompt to the token, then run scaling ladders, decoding controls (`T = 0.6`, `NoWait`), step-boundary refresh, and the 8,192-token budget sweep:

```bash
# Construct equal-length, target-pinned prompts (500 / 1,000 / 2,000 facts)
python src/common/clean_iso_prompts.py --tokenizer Qwen/Qwen3-14B --kind hf --tier 1000 --prompt-mode single --out iso_1000.jsonl

# Run staircase or equal-length control arms (Vanilla, T06, NoWait, Current-Table)
python src/scaling/run_e2_large.py --model Qwen3-14B --arm Vanilla --iso-arm High --input iso_1000.jsonl --out e2_14b_high.jsonl --max-new-tokens 3072

# Step-boundary refresh cadence on Magistral-24B (24-64 token step breaks)
python src/scaling/run_magistral_reread_step.py --min-gap 24 --max-gap 64

# 8,192-token generation-budget sensitivity sweep (App. A.2, Table A.3)
python src/scaling/run_p4_8k_cap.py --model Qwen3-14B --max-new-tokens 8192
```

<details>
<summary><strong>Key options</strong></summary>

| Script | Flag | Default | Description |
|---|---|---|---|
| `clean_iso_prompts.py` | `--tier` | required | Candidate table size (`500`, `1000`, `2000`) |
| `clean_iso_prompts.py` | `--prompt-mode` | `single` | Independent single-question (`single`) or bundled (`bundled`) prompts |
| `clean_iso_prompts.py` | `--small`, `--high`, `--tables-dir` | `data/2wiki` | Override input 60-fact baseline / high-load table JSONLs or directory |
| `run_e2_large.py` | `--arm` | `Vanilla` | Decoding arm (`Vanilla`, `T06`, `NoWait`, `Current-Table`) |
| `run_e2_large.py` | `--iso-arm` | `None` | Equal-length control: `High`, `Inline-Metadata` (= `Uniform Row Padding`), `Exact-Vocab` (= `Balanced Row Repetition`) |
| `run_p4_8k_cap.py` | `--max-new-tokens` | `8192` | Extended generation cap on the 12 held-out high-load tables |

</details>

## Dilution attribution and Gaussian REM scaling

*Paper: §4, Fig. 2, App. B.*

Compute shift-invariant Micro-Shapley and Aumann--Shapley (IG) row-level log-odds dilution across nine models, recompute the zero-parameter finite-n Gaussian REM Monte Carlo predictions and Pitman--Yor table on CPU (`seed = 42`), and run exact cluster-level tests:

```bash
# Row-level Shapley & Aumann-IG dilution attribution across 9 models
python src/theory/shapley_gauge_inv.py --root /path/to/mechanism_logs --out-json shapley_9models.json --out-md shapley_9models.md --micro-perms 64

# Finite-n Gaussian REM Monte Carlo, Pitman-Yor integral, and Corollary 1.1 checks (CPU)
python src/theory/rem_finite_n_diag.py --out rem_diag_repro.json
```

`src/theory/stats_protocol.py` implements exact dynamic-programming cluster Wilcoxon signed-rank tests, uncentered cluster-sum McNemar score tests (cf. Obuchowski, 1998), table-clustered bootstrap CIs (`20,000` draws), step-down Holm--Bonferroni correction, and ICC/DEFF diagnostics.

## Sparse KV surgery, replay span, and baselines

*Paper: §5, Table 2, Fig. 3, App. C.*

Run the 9-arm causal KV replacement matrix and targeted rollback on the `N = 97` (`G = 47`) frozen hop-2+ misread branches, sweep trailing replay windows `w in {1, 8, 16, 32, 64, Full}`, and evaluate static-KV masking and post-hoc `beta`-sharpening:

```bash
# 9-arm sparse K+V surgery (0.23% mentioned rows) and online sparse refresh
python src/kv_surgery/run_p0_singleq.py --model Qwen3-14B --mode both --target-branches 25

# Minimal-span suffix replay ablation (w = 1, 8, 16, 32, 64) and 5-term bilinear split
python src/kv_surgery/run_b1_zero_replay.py --model Qwen3-14B --mode run --tail-spans 1,8,16,32,64

# Static-KV masking (Mask-Calib9 / Mask-Oracle) and empirical beta-sharpening
python src/kv_surgery/run_p4_baselines.py --model Qwen3-14B --run-unit-test-first
```

<details>
<summary><strong>Key options</strong></summary>

| Script | Flag | Default | Description |
|---|---|---|---|
| `run_p0_singleq.py` | `--mode` | required | `unit_test`, `surgery` (9-arm matrix + rollback), `online_sparse`, or `both` |
| `run_p0_singleq.py` | `--tables-dir` | `data/2wiki` | Directory containing 2Wiki table JSONLs (also reads `$TABLES_DIR`) |
| `run_b1_zero_replay.py` | `--tail-spans` | `1,8,16,32,64` | Comma-separated trailing replay spans `w` (`w=1` is zero-replay overwrite) |
| `run_b1_zero_replay.py` | `--skip-full-replay` | off | Skip full-prefix replay reference arms |
| `run_p4_baselines.py` | `--run-p4b-too` | off | Chain the 8,192-cap sweep right after the `N = 97` baselines |

</details>

## Prose transfer and zero-regex ShortKV

*Paper: §6, Fig. 4, App. D--E.*

Evaluate Wikipedia 20-to-320 passage scaling and iso-compute stateless refresh, run paragraph-level sparse `K+V` surgery and zero-regex retrieval-head routing on general-domain MuSiQue, and benchmark the `ShortKV` probe offline and online:

```bash
# Wikipedia 20 -> 320 multi-hop prose scaling and stateful vs. stateless refresh
python src/prose_and_shortkv/run_p1_2wiki_prose.py --model Qwen3-14B --mode eval

# Iso-compute repeated stateless refresh control (App. D.1)
python src/prose_and_shortkv/run_b3_prose_iso_compute_qo.py --model Qwen3-14B --mode run

# General-domain MuSiQue paragraph-level sparse K+V surgery & zero-regex Top-3 routing
python src/prose_and_shortkv/run_b2_prose_sparse_kv.py --model Qwen3-14B --benchmark e3_musique --shortkv-top-k 3

# Zero-regex ShortKV router (offline surgery + online deployment)
python src/prose_and_shortkv/run_p2_attn_sparse.py --model Qwen3-8B --mode both --head-mode calib9
```

`src/prose_and_shortkv/attn_sparse_engine.py` implements the `ShortKV` short-buffer router (Algorithm E.1).

## Data and ledgers

All paper tables and figures are backed by the single-source JSON ledgers, calibrated retrieval heads, and verbatim traces in `data/`. Prompt builders operate on three public benchmarks; please cite the original datasets.

| File / Dataset | Scope | Description / Source |
|---|---|---|
| `data/ledger_v11_1.json` | All primary experiments | Single-source ledger backing Tables 1--2, Figs. 1--4, and Appendices A--E |
| `data/rem_finite_n_diag.json` | 9 models (4 families) | Finite-n Gaussian REM MC curves, Pitman--Yor table, Shapley & raw-ledger normality audit |
| `data/traces_v11_1.json` | 10 verbatim traces | Annotated greedy traces (equal-length controls, BCU shifts, `Qwen3-32B` static-V collapse, prose miscount, `Maj@16` blind spot `w2v2_hold_10 q=4`) |
| `data/heads/*.heads.json` | 4 primary models | GraphWalks-calibrated 9 retrieval heads used by causal surgery and `ShortKV` |
| `data/shapley_gauge_inv_9models.json`, `data/gems_z1_z4.json` | 9 models | Compact inputs enabling CPU re-execution of `src/theory/rem_finite_n_diag.py` |
| 2WikiMultiHopQA | Tables (`60`--`2,000` facts) & Wikipedia prose (`20`--`320` passages) | [Ho et al. (COLING 2020)](https://aclanthology.org/2020.coling-main.580/) |
| GraphWalks | 9-model attention scaling (`60`--`2,000` rows) | [openai/graphwalks](https://huggingface.co/datasets/openai/graphwalks) (OpenAI, 2025) |
| MuSiQue | Bridge-opaque general-domain QA (`N = 120`, `N = 52` failures) | [Trivedi et al. (TACL 2022)](https://aclanthology.org/2022.tacl-1.31/) |

## Models

All evaluations run unmodified open-weight checkpoints in BF16 with FP32 RoPE key rotation for KV writeback.

| Key | Checkpoint | Role in Paper | High-Load Tier |
|---|---|---|---|
| `Qwen3-8B` | [Qwen/Qwen3-8B](https://huggingface.co/Qwen/Qwen3-8B) | Primary (controls, theory, surgery, prose, `ShortKV`, `Maj@k`) | `1,000` facts (`500` iso-controls) |
| `Qwen3-14B` | [Qwen/Qwen3-14B](https://huggingface.co/Qwen/Qwen3-14B) | Primary (controls, theory, surgery, prose, `ShortKV`) | `1,000` facts |
| `Qwen3-32B` | [Qwen/Qwen3-32B](https://huggingface.co/Qwen/Qwen3-32B) | Primary (controls, theory, surgery, prose, `ShortKV`) | `1,000` facts |
| `Magistral-24B` | [mistralai/Magistral-Small-2509](https://huggingface.co/mistralai/Magistral-Small-2509) | Primary (controls, theory, surgery, prose, `ShortKV`) | `2,000` facts |
| `Qwen3-4B` | [Qwen/Qwen3-4B](https://huggingface.co/Qwen/Qwen3-4B) | Cross-architecture attention scaling (§4, Fig. 2b) | `1,000` rows (GraphWalks) |
| `R1-Llama-8B` (ledger key `Llama-3.1-8B`) | [deepseek-ai/DeepSeek-R1-Distill-Llama-8B](https://huggingface.co/deepseek-ai/DeepSeek-R1-Distill-Llama-8B) | Cross-architecture scaling & raw normality audit (§4, App. B) | `1,000` rows (GraphWalks) |
| `Gemma-4-E4B` | [google/gemma-4-E4B-it](https://huggingface.co/google/gemma-4-E4B-it) | Cross-architecture attention scaling (§4, Fig. 2b) | `1,000` rows (GraphWalks) |
| `Gemma-4-12B` | [google/gemma-4-12B-it](https://huggingface.co/google/gemma-4-12B-it) | Cross-architecture attention scaling (§4, Fig. 2b) | `1,000`--`2,000` rows |
| `Gemma-4-31B` | [google/gemma-4-31B-it](https://huggingface.co/google/gemma-4-31B-it) | Cross-architecture attention scaling (§4, Fig. 2b) | `1,000`--`2,000` rows |

## Citation

```bibtex
@misc{fang2026thinklong,
  title         = {Think Long, Read Once: Reasoning Models Still Pay for the Size of Their Input},
  author        = {Jiwei Fang and Zhirui Fang and Xiu Li},
  year          = {2026},
  eprint        = {2612.46915},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  url           = {https://arxiv.org/abs/2612.46915}
}
```

## License

Released under the [MIT License](LICENSE).
