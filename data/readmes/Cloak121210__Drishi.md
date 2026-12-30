# Drishiシ

> **Drishi** name is derived from Dream (I got inspiration of this architecture from my dream) and that **シ** at the end is to give it a cute vibe/smile 😁.

> Drishi engineered from scratch for fast, zero-dependency, on-device ARM64 CPU inference.

`Drishiシ` replaces dense quadratic MLP stacks with **frozen orthogonalized Rademacher SimHash compasses** routing into tiny low-rank **INT4 micro-blocks** over an **O(1) complex-scalar Rotary-Decay** state mixer, paired with lightweight MQA attention (`per-row INT8`), nested **Matryoshka tied LM heads**, and **2-bit Hadamard-sketch on-demand KV-caches**.

Zero learned router weights. Zero MoE load-balancing bias hacks. Zero runtime pip/BLAS dependencies — just a single `mmap`-backed C++20 NEON binary (`vdotq_s32` + SpinPool).

![Stage-1 BPB: Drishi v0.9 vs v0.8 vs Dense Baselines](docs/v0.9/stage1_v09_vs_v08_vs_dense.svg)

---

## Released Models (Hugging Face)

Model weights (`.drishi`) and `DPR*` parity dumps are hosted on Hugging Face rather than in Git:

| Release | Total Params | Active Non-Emb / Tok | Binary Size | Format | Stage-1 / SFT Result | ARM64 CPU Speed (`T=2`) | Weights |
| :--- | ---: | ---: | ---: | :--- | :--- | ---: | :--- |
| **`Drishiシ v0.9 50M`** (`Cutie-Only`, SFT) | `55.52M` | `2.57M` (`4.63%`) | `32.15 MB` | `DRSH v6` (`FLAG_EMB_INT8`) | `1.2500` BPB (Pass 1, `LR=6.71e-4`) · `0.7932` SFT val BPB* | **`629–701 tok/s`** | [Cloak121210/Drishi_v0.9_50M](https://huggingface.co/Cloak121210/Drishi_v0.9_50M) |
| **`Drishiシ v0.9 A1`** (`Cutie` / `Lite`, Base) | `310.37M` | `4.45M` / `1.99M` | `168.03 MB` | `DRSH v6` | **`1.1471`** / **`1.2415`** BPB (`750M` toks) | **`463 / 917 tok/s`** | [Cloak121210/Drishi_v0.9_checkpoint](https://huggingface.co/Cloak121210/Drishi_v0.9_checkpoint) |
| **`Drishiシ v0.8`** (`Cutie` / `Lite`, Base) | `206.92M` | `~2.4M` / `~0.9M` | `107.60 MB` | `DRSH v5` (`--attn-int8`) | `1.2071` / `1.4311` BPB (`750M` toks) | `~891 / ~2,109 tok/s` | [Cloak121210/Drishi_v0.8_checkpoint](https://huggingface.co/Cloak121210/Drishi_v0.8_checkpoint) |

*\*`Cutie-50M` SFT `val_sft BPB` used a fallback `4.0 B/tok` ratio; compare internally only.*

### Stage-1 Scoreboard (`750M` Tokens, Identical Corpus & Tokenizer)

| Model | Active Non-Emb | Agg BPB | FineWeb | Cosmo | Code | Math | Wiki |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `Dense-25M` (reference) | `16.33M` | `1.0813` | `1.2453` | `0.8299` | `0.9962` | `1.2354` | `1.2761` |
| **`Drishiシ v0.9 Cutie` (`310M`)** | **`4.45M`** | **`1.1471`** | **`1.2952`** | **`0.9090`** | **`1.0540`** | **`1.3365`** | **`1.3659`** |
| `Drishiシ v0.8 Cutie` (`207M`) | `~2.4M` | `1.2071` | `1.3665` | `0.9518` | `1.1475` | `1.3724` | `1.4136` |
| `Dense-6M` (iso-compute ref) | `2.17M` | `1.2352` | `1.3868` | `0.9904` | `1.1705` | `1.4076` | `1.4406` |
| **`Drishiシ v0.9 Lite` (`310M`)** | **`1.99M`** | **`1.2415`** | **`1.3783`** | `1.0136` | **`1.1615`** | `1.4362` | `1.4636` |
| `Drishiシ v0.8 Lite` (`207M`) | `~0.9M` | `1.4311` | `1.5622` | `1.1984` | `1.4157` | `1.6099` | `1.6466` |

- **`v0.9 Cutie`** beats `Dense-6M` by **`-0.0882 BPB`** across every domain (`Code: -0.1165`), and closes **`47.7%`** of the gap from `v0.8` to `Dense-25M`.
- **`74,743` consecutive zero-skip training steps** across `v0.8 + v0.9 A1 + Cutie-50M Pass 1 + SFT` on Kaggle `2× T4` GPUs (`0` dead micro-blocks).

---

## Repository Structure

```text
Drishi/
├── v9/                    # Drishi v0.9 (GCLM-Compass A1 & Cutie-50M)
│   ├── model_v09.py       #   Model, Rotary-Decay, Matryoshka head, bmm_dyn dynamic go_scale
│   ├── train_v09.py       #   2× T4 DDP trainer, SFT assistant loss masking, circuit breakers
│   ├── export_v09.py      #   DRSH v6 exporter (--emb-int8) + DPR6 parity dumper
│   ├── build_sft_250m.py  #   Curated SFT/chat dataset builder (<=1,024 tok, dedup, mask)
│   ├── drishi_v09.cpp     #   Zero-dependency C++20 ARM64 NEON runtime (FLAG_EMB_INT8, RHT KV)
│   ├── chat_v09.py        #   Interactive CLI chat (--chat, llama.cpp default sampling)
│   ├── test_torch_v09.py  #   GPU unit & extreme-scale stress tests
│   └── launch_*.sh        #   Termux quick-launch scripts
├── v4/                    # Drishi v0.4 / v0.6 / v0.8 (DRSH v4 & v5)
│   ├── model_v4.py        #   Triton Rotary-Decay scan, sparse bank kernels, bit-balance loss
│   ├── train_v4.py        #   Coalesced DDP trainer with circuit breakers
│   ├── export_v4.py       #   DRSH v5 exporter (--attn-int8) + DPR4 parity dumper
│   ├── format_v4.py       #   Binary header & quantization packing helpers
│   ├── drishi_v4.cpp      #   C++20 ARM64 NEON runtime (DRSH v4/v5)
│   ├── build_v08_pretrain.py  # 750M 5-domain Stage-1 streaming dataset & tokenizer builder
│   ├── baselines/         #   Iso-data Dense-6M & Dense-25M baselines (GPU & TPU JAX)
│   ├── data_v08/          #   tokenizer_v08.json, DATASET_MANIFEST.json, TOKENIZER_SPEC.json
│   └── test_*.py          #   Local CPU & GPU verification suites
├── trainer/               # Original v0.1 C++ byte-level trainer & grad_check
├── infer/                 # Original v0.1 Python mmap reference inference
├── docs/                  # Architecture specs, devlogs, and SVG training charts
│   ├── v0.8/              #   DEVLOG_v0.8.md, stage1_drishi_vs_dense_750M.svg
│   └── v0.9/              #   SPEC_v0.9.md, DEVLOG_v0.9.md, stage1_v09_vs_v08_vs_dense.svg
├── AGENTS.md              # Engineering rules, invariants, and agent guide
└── LICENSE                # Apache 2.0
```

---

## Key Research Findings

1. **SimHash Post-Training Quantization Cascade (`--attn-int8` & `FLAG_EMB_INT8`):**
   - In `v0.8`, promoting just **170 KB** of MQA attention matrices (`wq, wk, wv, wo`) from INT4 to per-row INT8 (`+0.16%` file size) eliminated the `L0 → L5` routing cascade and recovered **99.2%** of quantization BPB loss.
   - In `v0.9 50M`, promoting just the **`c_cutie=64` embedding prefix** to per-row INT8 (`FLAG_EMB_INT8`, **`+0.55 MB`**) cut Layer 0 SimHash routing flip rate **`7×` (`14.7% → 2.1%`)** and recovered **`~40%`** of BPB loss.
2. **Overflow-Proof FP16 Sparse Backends:**
   - Under `GradScaler` (`16384–32768`), FP16 accumulation of `dU`/`dVT` or upstream `grad_out` on hot buckets overflows (`65,504`). Keeping `dU`/`dVT` in FP32 and scaling gradients dynamically (`go_scale`) inside `_FastBucketBankFn` (`bmm_dyn`) eliminated overflow skips across `74,743` consecutive steps — while preserving upstream `Inf` propagation.
3. **Nullspace-Proof Bit Balance:**
   - Penalizing unnormalized covariance of SimHash bits lets the model hide activations in the compass nullspace (`dots → 0`). Computing cross-bit decorrelation on **standardized** `z_c / (std + 1e-4)` keeps routing entropy at `98.9–99.3%` with `0` dead blocks.

---

## Quick Start

### 1. Build the `v0.9` C++20 Runtime

```bash
# ARM64 (Termux / Linux / Apple Silicon with dotprod)
clang++ -std=c++20 -O3 -march=armv8.2-a+dotprod+fp16 -pthread -Wall -Wextra \
  -o v9/drishi_v09 v9/drishi_v09.cpp

# x86_64
g++ -std=c++20 -O3 -march=native -pthread -Wall -Wextra \
  -o v9/drishi_v09 v9/drishi_v09.cpp
```

### 2. Download a Model & Chat

Download `drishi_v09_cutie50m_sft_i8e.drishi` (and optionally `parity_cutie50m_i8e.bin`) from [Cloak121210/Drishi_v0.9_50M](https://huggingface.co/Cloak121210/Drishi_v0.9_50M), then:

```bash
# Verify DPR6 numerical parity (optional)
./v9/drishi_v09 \
  --model v9/drishi_v09_cutie50m_sft_i8e.drishi \
  --parity v9/parity_cutie50m_i8e.bin

# Interactive chat (llama.cpp default sampling: temp=0.8, top_k=40, top_p=0.95, rp=1.0)
python3 v9/chat_v09.py \
  --model v9/drishi_v09_cutie50m_sft_i8e.drishi \
  --tokenizer v4/data_v08/tokenizer_v08.json \
  --chat --mode cutie --head exact --kv-mode rht2 --kernel hybrid \
  --threads 2 --temp 0.8 --top-k 40 --top-p 0.95 --rep-penalty 1.0 --max-new 128
```

### 3. Run Verification Tests

```bash
# Local CPU format & backward-compatibility tests (v0.4/v0.6/v0.8)
python3 v4/test_local_v4.py

# GPU unit & extreme-scale stress tests (CUDA + Triton)
python3 v4/test_torch_v4.py
python3 v9/test_torch_v09.py
```

---

## Documentation

- [`docs/v0.9/SPEC_v0.9.md`](docs/v0.9/SPEC_v0.9.md) — Locked `v0.9 A1` architecture, math, and bandwidth budget
- [`docs/v0.9/DEVLOG_v0.9.md`](docs/v0.9/DEVLOG_v0.9.md) — `v0.9 A1` training, quantization matrix, `DRSH v6`, and ARM64 speedups
- [`docs/v0.8/DEVLOG_v0.8.md`](docs/v0.8/DEVLOG_v0.8.md) — `v0.8` 750M corpus, tokenizer, and Triton optimization ladder
- [`AGENTS.md`](AGENTS.md) — Contributor & AI-agent guide

---

## License

Apache License 2.0 — see [`LICENSE`](LICENSE).
