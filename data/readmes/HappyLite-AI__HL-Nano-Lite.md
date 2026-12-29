<p align="center">
  <img src="assets/happy_lite_logo.png" alt="Happy Lite" width="44" align="absmiddle" />
  &nbsp;<strong>Released by Happy Lite</strong> &nbsp;·&nbsp;
  <strong>Apache-2.0</strong> &nbsp;·&nbsp;
  <strong>63.98M Parameters</strong> &nbsp;·&nbsp;
  <strong>~35 MB Q4</strong>
</p>

<p align="center">
  <a href="https://huggingface.co/spaces/HappyLite1/HL-Nano-Lite-Demo"><b>▶ Live Demo Space</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/HappyLite1/HL-Nano-Lite"><b>🤗 SFT Model</b></a> &nbsp;·&nbsp;
  <a href="https://huggingface.co/HappyLite1/HL-Nano-Lite-Base"><b>🤗 Base Model</b></a> &nbsp;·&nbsp;
  <a href="https://www.kaggle.com/models/happylite/hl-nano-lite"><b>Kaggle Model</b></a> &nbsp;·&nbsp;
  <a href="https://www.kaggle.com/code/happylite/hl-nano-lite-quickstart"><b>Quickstart Notebook</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/HappyLite-AI/HL-HexCore"><b>HL-HexCore</b></a>
</p>

---

## Overview

**HL-Nano Lite** is a compact, **from-scratch** language model for Python code generation and concise step-by-step math reasoning — the first public release of the **HL-Nano** open-weights family from **Happy Lite**.

Built with zero distillation and zero weight cloning, HL-Nano Lite targets lightweight local inference, edge deployment, and honest sub-100M research. Every Hugging Face checkpoint **bundles the tokenizer files**, so after one download **inference runs 100% offline**.

## Model Family

| Model | Parameters | Est. Q4 Size | Focus | Status |
|---|---:|---:|---|---|
| **HL-Nano Lite** | **63.98M** | **~35 MB** | Compact code & math reasoning | **Available** ([SFT](https://huggingface.co/HappyLite1/HL-Nano-Lite) · [Base](https://huggingface.co/HappyLite1/HL-Nano-Lite-Base)) |
| HL-Nano Plus | 138.44M | ~76 MB | Balanced reasoning & coding | In training |
| HL-Nano Max | 304.1M | ~167 MB | Flagship compact tier | Planned |

---

## Evaluation

<p align="center">
  <img src="assets/hl_nano_lite_benchmarks.png" alt="HL-Nano Lite Evaluation Results" width="100%" />
</p>

All evaluations use **greedy decoding** on strictly **decontaminated** test sets without cherry-picking. Raw outputs are included in [`benchmarks/`](benchmarks/).

| Benchmark | [Base](https://huggingface.co/HappyLite1/HL-Nano-Lite-Base) | [**SFT**](https://huggingface.co/HappyLite1/HL-Nano-Lite) | Delta |
|---|---:|---:|---|
| **HumanEval** (`164`, pass@1) | 0.61% (`1/164`) | **4.88%** (`8/164`) | **8.0× lift** |
| **GSM8K** (`250`, 0-shot) | 0.80% (`2/250`) | **2.40%** (`6/250`) | **3.0× lift** |
| **MBPP-sanitized** (`257`, pass@1) | 0.00% (`0/257`) | 0.00% (`0/257`) | baseline |
| **WikiText-2 test PPL** *(↓ better)* | **45.82** | 67.54 | expected alignment shift |

### Standardized `lm-evaluation-harness` (`0.4.13`, 0-shot, FP32)

Full official splits on all **9 canonical compact-LLM benchmarks** plus `WikiText-2` via EleutherAI's `lm-evaluation-harness 0.4.13` (`FP32`, `max_length=1024`, `add_bos_token=False`, right-padding parity asserted `< 1e-3`). Reference baselines are published `lm-eval` scores (*note: Pythia-70M saw **92×** more tokens and SmolLM2-135M saw **610×** more tokens*).

| Benchmark (0-shot) | **HL-Nano Lite Base** (`64M`, `3.3B` tok) | **HL-Nano Lite SFT** (`64M`, `3.3B` tok) | Pythia-70M (`70M`, `300B` tok) | SmolLM2-135M (`135M`, `2T` tok) |
|---|---:|---:|---:|---:|
| **LAMBADA (OpenAI)** `acc` | **24.39%** | 22.71% | 18.5% | 43.0% |
| **HellaSwag** `acc_norm` | **29.70%** | 29.55% | — *(10-shot: 27.3%)* | 43.1% |
| **PIQA** `acc` / `acc_norm` | 60.66% / 58.71% | **61.15% / 59.74%** | 59.5% / 59.1% | — / 68.1% |
| **ARC-Easy** `acc` / `acc_norm` | **49.54% / 43.77%** | 45.33% / 41.16% | — / 35.0% | — / 64.2% |
| **ARC-Challenge** `acc_norm` | 25.00% | **26.11%** | 22.1% | 29.7% |
| **WinoGrande** `acc` | 50.20% | **51.22%** | — | 52.7% |
| **SciQ** `acc` / `acc_norm` | **73.40% / 65.70%** | 72.00% / 64.60% | — | 84.0% / — |
| **OpenBookQA** `acc_norm` | **29.00%** | 28.80% | — | 33.2% |
| **BLiMP** *(67 subtasks mean)* | **73.59%** | 71.91% | — | 80.1% |
| **9-task Mean** *(canonical)* | **45.31%** | 44.80% | — | 55.34% |
| **WikiText-2** `word PPL` / `bpb` *(↓)* | **70.14** / **1.147** | 103.28 / 1.251 | — | 23.13 / 0.847 |

*9-task mean = unweighted average of `LAMBADA acc`, `HellaSwag acc_norm`, `PIQA acc_norm`, `ARC-Easy acc_norm`, `ARC-Challenge acc_norm`, `WinoGrande acc`, `SciQ acc`, `OpenBookQA acc_norm`, and `BLiMP` (67 subtasks). `word PPL` uses `lm-eval` whitespace-word normalization (distinct from token-level `exp(NLL) = 45.82`). Reference scores: [EleutherAI/pythia](https://zread.ai/EleutherAI/pythia/19-benchmark-scores-overview), [Wisp-5M](https://friendli.ai/models/DedeProGames/Wisp-5M), [Quark](https://empero.org/writing/quark), and [cagliostro-v3.5](https://huggingface.co/bench-labs/cagliostro-v3.5-chat).*

---

## Training Dynamics

<p align="center">
  <img src="assets/hl_nano_lite_training.png" alt="HL-Nano Lite Pretraining Dynamics" width="100%" />
</p>

- **Pretraining:** Trained from scratch on **~3.3B tokens** across public educational web text, synthetic textbooks, code, and mathematics (`FineWeb-Edu`, `Cosmopedia-v2`, `CodeParrot-clean`, `FineMath-4+`).
- **Post-Training (SFT):** Supervised fine-tuning on decontaminated Python coding, concise `<think>` math reasoning, instruction-following, and safety examples (`OpenCoder`, `GSM8K train`, `NuminaMath-CoT`, `SmolTalk`).

---

## Quickstart (Offline After First Download)

```bash
pip install -r requirements.txt
python quickstart.py
```

Or run inline:

```python
import json, os, sys, torch
from huggingface_hub import snapshot_download
from safetensors.torch import load_file
from transformers import AutoTokenizer

model_dir = snapshot_download("HappyLite1/HL-Nano-Lite")
sys.path.insert(0, model_dir)
from hl_nano_model import HLNanoConfig, HLNanoForCausalLM

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")
tokenizer = AutoTokenizer.from_pretrained(model_dir, local_files_only=True)

cfg = json.load(open(os.path.join(model_dir, "config.json")))
cfg.pop("head_dim", None)
model = HLNanoForCausalLM(HLNanoConfig(**cfg)).to(device).eval()
model.load_state_dict(load_file(os.path.join(model_dir, "model.safetensors")), strict=False)
model.lm_head.weight = model.tok_embeddings.weight

prompt = "User: Write a Python function is_prime(n) that returns True if n is prime.\nAssistant: "
ids = torch.tensor([tokenizer.encode(prompt, add_special_tokens=False)], device=device)
out = model.generate(ids, max_new_tokens=160, temperature=0.0, repetition_penalty=1.08)
print(tokenizer.decode(out[0].tolist(), skip_special_tokens=False))
```

---

## Architecture

| Specification | Value |
|---|---|
| Parameters | `63,982,080` unique (tied embeddings) |
| Weight Size | FP32 `244 MB` (`model.safetensors`) · FP16 `128 MB` · Q4 `~35 MB` |
| Layers / Hidden Size | `16` layers · `d_model = 512` · SwiGLU FFN (`1408`) |
| Attention | Grouped-Query Attention (`8` Q / `4` KV heads), QK-RMSNorm |
| Positional Encoding | RoPE (`θ = 10000`) |
| Normalization | Pre-RMSNorm |
| Context Window | `2048` tokens |
| Vocabulary | `32,768` ([HL-Code-Tokenizer-32K](https://github.com/HappyLite-AI/HL-Code-Tokenizer-32K)) |
| Languages | **English** & **Python** |

## Repository Structure

```text
HL-Nano-Lite/
├── assets/                   # Official logo, cover banner, training & eval plots
├── benchmarks/               # Raw decontaminated evaluation JSONs & transcripts
├── model/
│   ├── config.json           # Model configuration
│   └── hl_nano_model.py      # Standalone PyTorch architecture + KV-cache generate()
├── quickstart.py             # End-to-end download & inference script
├── requirements.txt
└── LICENSE                   # Apache-2.0
```

## Limitations

- Designed for **English** and **Python**; not intended for general multilingual chat.
- At `63.98M` parameters, factual hallucinations and syntax errors can occur on complex prompts.
- Under greedy decoding, long prose responses may loop; use `repetition_penalty=1.08–1.15`.
- Baseline safety fine-tuning is **not** jailbreak-proof; use external guardrails in production.

## Citation

```bibtex
@misc{happylite2026hlnanolite,
  title  = {HL-Nano Lite: A 64M From-Scratch Compact Code and Math Reasoning Model},
  author = {Happy Lite},
  year   = {2026},
  url    = {https://github.com/HappyLite-AI/HL-Nano-Lite}
}
```

**License:** Apache-2.0 · Released by **Happy Lite**
