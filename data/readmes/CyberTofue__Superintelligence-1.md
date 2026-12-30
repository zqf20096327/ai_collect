<p align="center">
  <picture>
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.svg" />
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo.svg?v=3" />
    <img src="assets/logo.svg?v=3" alt="Superintelligence" width="84" />
  </picture>
</p>

<h1 align="center">Superintelligence 1</h1>

<p align="center">
  72.9M SOTA frontier reasoning language model.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/python-3.10%2B-3776ab" alt="Python" />
  <img src="https://img.shields.io/badge/pytorch-2.4%2B-ee4c2c" alt="PyTorch" />
  <img src="https://img.shields.io/badge/params-72.9M-d97706" alt="Params" />
  <img src="https://img.shields.io/badge/context-2K-0284c7" alt="Context" />
  <img src="https://img.shields.io/badge/license-Apache--2.0-65a30d" alt="License" />
  <a href="https://huggingface.co/plasmova/Superintelligence-1"><img src="https://img.shields.io/badge/Hugging%20Face-Weights-FFD21E?logo=huggingface&logoColor=000" alt="Hugging Face" /></a>
</p>

<p align="center">
  Superintelligence 1 is a <strong>72.9M-parameter</strong> frontier reasoning language model trained on just <strong>20B tokens</strong>. It sets the SOTA sub-100M reasoning frontier, outperforming billion-parameter models up to <strong>2,400x larger</strong> (including <code>GPT-3 175B</code>, <code>LaMDA 137B</code>, <code>LLaMA-1 13B</code>, <code>Llama-2 13B</code>, <code>Gemma 1 2B</code>, <code>BLOOM 1.7B</code>, and <code>Pythia 1B</code>) across math and science reasoning while using <strong>100x to 300x fewer training tokens</strong> than modern small models.
</p>

## Benchmarks

Superintelligence 1 (`v1.1.0`, 72.9M params, 20B tokens) beats every major open model under 400M on GSM8K math reasoning alongside `Gemma 1 2B`, `TinyLlama 1.1B`, `Qwen1.5 0.5B`, `Falcon 7B`, `Llama-2 7B`, `LLaMA-1 13B`, `LaMDA 137B`, and `GPT-3 175B`, while also beating `Llama-2 13B` on single-try competition math (`MATH-500`) and `BLOOM 1.7B` / `Pythia 1B` on `ARC-Challenge`. Single-answer scores (`250/1319` on GSM8K, `20/500` on MATH-500) are shown below; 8-try voting reaches **23.58%** on GSM8K and **7.20%** on MATH-500 (`19.00%` pass@8).

### Reproduce Benchmarks & Exact Prompt Template

1. **Multiple-choice log-likelihood tasks (`lm-eval`, 0-shot):**

```bash
pip install lm-eval accelerate
lm_eval --model hf \
  --model_args pretrained=plasmova/Superintelligence-1,trust_remote_code=True,dtype=bfloat16 \
  --tasks arc_easy,arc_challenge,hellaswag,piqa,winogrande,sciq \
  --batch_size 64
```

2. **Generative math reasoning (`GSM8K` `test` 1,319 rows & `MATH-500` `test` 500 rows, 0-shot):**

Exact rendered chat template fed to `plasmova/Superintelligence-1`:

```text
<|system|>
Reasoning effort: medium<|end|>
<|user|>
{question_or_problem}

Put your final answer inside \boxed{}.<|end|>
<|assistant|>
```

Decoding and scoring (`extract_answer` in `grpo.py` parses the last `\boxed{...}` with `####` fallback and numeric/fraction normalization; responses without a valid parsed answer count as `0` / failed format):
- **`pass@1`**: greedy (`do_sample=False`, `max_new_tokens=1024`)
- **`maj@8` / `pass@8`**: 8 samples (`do_sample=True`, `temperature=0.6`, `top_p=0.95`, `max_new_tokens=1024`), majority vote over parsed non-empty answers

```bash
python -c "
import torch
from collections import Counter
from datasets import load_dataset
from transformers import AutoModelForCausalLM, AutoTokenizer
from grpo import extract_answer

tok = AutoTokenizer.from_pretrained('plasmova/Superintelligence-1', trust_remote_code=True)
tok.padding_side = 'left'
model = AutoModelForCausalLM.from_pretrained('plasmova/Superintelligence-1', trust_remote_code=True, dtype=torch.bfloat16, device_map='auto').eval()
ds = load_dataset('openai/gsm8k', 'main', split='test')
hit = no_ans = 0
for i in range(0, len(ds), 32):
    batch = ds[i:i+32]
    prompts = [tok.apply_chat_template([{'role':'system','content':'Reasoning effort: medium'},{'role':'user','content':q.strip()+'\n\nPut your final answer inside \\\\boxed{}.'}], tokenize=False, add_generation_prompt=True) for q in batch['question']]
    enc = tok(prompts, return_tensors='pt', padding=True).to(model.device)
    out = model.generate(**enc, max_new_tokens=1024, do_sample=False, eos_token_id=[32007, 32000], pad_token_id=tok.pad_token_id)
    for seq, gold in zip(out[:, enc.input_ids.shape[1]:], batch['answer']):
        pred = extract_answer(tok.decode(seq, skip_special_tokens=True))
        no_ans += int(pred is None)
        hit += int(pred is not None and pred == extract_answer(gold))
print(f'GSM8K pass@1: {hit}/{len(ds)} ({100*hit/len(ds):.2f}%) | unparsed/truncated: {no_ans}/{len(ds)} ({100*no_ans/len(ds):.2f}%)')
"
```

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bench-gsm8k-dark.png?v=3" />
    <source media="(prefers-color-scheme: light)" srcset="assets/bench-gsm8k.png?v=3" />
    <img src="assets/bench-gsm8k.png?v=3" alt="Math Reasoning GSM8K Benchmark" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bench-science-dark.png?v=3" />
    <source media="(prefers-color-scheme: light)" srcset="assets/bench-science.png?v=3" />
    <img src="assets/bench-science.png?v=3" alt="Hard Science and Competition Math Benchmarks" width="100%" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/bench-general-dark.png?v=3" />
    <source media="(prefers-color-scheme: light)" srcset="assets/bench-general.png?v=3" />
    <img src="assets/bench-general.png?v=3" alt="General Knowledge and Commonsense Benchmarks" width="100%" />
  </picture>
</p>

| Benchmark | Superintelligence 1 (72.9M) | Notable Larger & Peer Models Beaten |
| :--- | :---: | :--- |
| **GSM8K** | **18.95%** *(23.58% with 8-try voting)* | `LLaMA-1 13B` (17.8%, 178x), `Gemma 1 2B` (17.7%, 27x), `MobileLLM-R1 140M` (16.3%, 210x data), `GPT-3 175B` (15.6%, 2,400x), `Llama-2 7B` (14.6%, 96x), `LaMDA 137B` (14.3%, 1,879x), `Qwen1.5 0.5B` (12.2%, 7x), `LLaMA-1 7B` (11.0%), `SmolLM2 360M` (7.4%, 200x data), `Falcon 7B` (6.8%), `TinyLlama 1.1B` (1.4%, 150x data), `Gemma 3 270M` (1.4%, 300x data), `SmolLM2 135M` (1.4%) |
| **MATH-500** | **4.00%** *(7.20% maj@8 · 19.00% pass@8)* | Single-try beats `Llama-2 13B` (3.9%, 178x), `LLaMA-1 13B` (3.9%), `LLaMA-1 7B` (2.9%), `Llama-2 7B` (2.5%), `PaLM 8B` (1.5%); 8-try voting also beats `GPT-3 175B` (5.2%) & `MobileLLM-R1 140M Base` (4.6%) |
| **ARC-Challenge** | **27.30%** *(`acc_norm`; `23.12%` `acc`)* | `BLOOM 1.7B` (26.9%, 23x), `Pythia 1B` (26.5%, 14x), `BLOOM 1.1B` (25.7%, 15x), `Pythia 410M` (24.3%), `BLOOM 560M` (24.1%), `OPT-350M` (23.9%), `Pythia 160M` (23.3%), `OPT-125M` (22.8%), `GPT-2 124M` (22.7%), `Pythia 70M` (22.1%) |
| **SciQ** | **79.40%** *(`acc`; `75.90%` `acc_norm`)* | `OPT-125M` (75.1%), `OPT-350M` (74.8%, 4.8x), `Pythia 160M` (74.1%), `Pythia 70M` (60.1%), `GPT-Neo 125M` (55.0%) |
| **ARC-Easy** | **47.52%** *(`acc`; `43.52%` `acc_norm`)* | `OPT-350M` (44.0%, 4.8x), `GPT-2 124M` (43.8%), `Pythia 160M` (43.5%), `OPT-125M` (43.5%), `GPT-Neo 125M` (38.5%), `Pythia 70M` (37.4%) |
| **WinoGrande** | **50.91%** *(`acc`)* | `BLOOM 560M` (50.4%, 7.7x), `OPT-125M` (50.3%), `GPT-Neo 125M` (49.1%), `GPT-2 124M` (48.5%) |
| **HellaSwag** | **31.79%** *(`acc_norm`; `29.30%` `acc`)* | `OPT-125M` (31.3%), `GPT-2 124M` (31.1%), `Pythia 160M` (30.2%), `Pythia 70M` (27.3%) |
| **PIQA** | **57.73%** *(`acc_norm`; `58.71%` `acc`)* | `Pythia 70M` (53.2%) |

*Full `lm-eval` raw JSON (`acc`, `acc_norm`, and standard errors for every task) is published in [`benchmarks/v1.1.0_results.json`](benchmarks/v1.1.0_results.json).*

## Architecture

- 72.9M parameter deep-and-thin decoder-only transformer (20 layers, d_model 512, 8Q/2KV GQA, 2048 context)
- Block Attention Residuals (Block AttnRes across 5 depth blocks) enabled by default in `config.py` for new scratch runs *(note: the published `v1.1.0` Hugging Face weights were trained prior to this upgrade with standard residuals, `attn_res_blocks: 0`)*
- Sandwich RMSNorm (pre- and post-sublayer), SwiGLU (d_ff 1408), and tied embeddings
- Dual-base shared RoPE (theta 10k local / 100k global)
- Grouped-query attention with QK normalization, Value Residual connections, and head-specific Gated Attention
- Hybrid sliding-window (1024) and global attention (every 4th layer, including final layer) with fused intra-document FlexAttention masking
- Native KV-cache support for fast generation and RL rollouts
- Final logit soft-capping (30.0)
- NorMuon (neuron-wise normalized) with Polar Switch (PS2-55) orthogonalization and Cautious Weight Decay + fused AdamW, `1-sqrt` WSD schedule, and native multi-GPU DDP (`torchrun`) support

## Training Pipeline

1. **Pretraining**: 20B tokens across a 70/30 two-phase curriculum of general, educational, raw code, math, and reasoning data with local `data/` caching, intra-document attention and boundary loss masking, background prefetching, DDP scaling, and instant resume.
2. **Supervised Fine-Tuning**: concise-CoT and multi-turn chat distillation (OpenMathInstruct-2, MetaMathQA, GSM8K, Hendrycks MATH, SciQ, OpenCodeReasoning, AI2 ARC, plus Llama-Nemotron Chat and SmolTalk2) supporting native `<think>...</think>` reasoning effort levels (`none`, `low`, `medium`, `high`) with length-sorted microbatching, zero weight decay, per-turn assistant loss masking, held-out validation checkpointing, and live greedy benchmark evals.
3. **Reasoning RL**: budget-aware SAPO (Soft Adaptive Policy Optimization) + Dr. GRPO + DAPO (smooth asymmetric temperature-gated trust regions, per-sequence normalized loss, strict accuracy-only dynamic sampling, parallel multi-prompt KV-cached rollouts, effort-budget rewards, held-out GSM8K/MATH/ARC + WikiText-103 eval).
4. **v1.1.0 Multi-Turn Polish + Round 2 RL**: KL-anchored multi-turn chat and reasoning polish (`polish.py`) followed by a second round of verifiable math + science RL (`grpo_r2.py`), fixing multi-turn attention/stopping behavior and lifting GSM8K (`+1.44%` pass@1 / `+1.59%` maj@8), MATH-500 (`+1.00%` maj@8 / `+2.00%` maj@4 / `+1.20%` pass@8), WinoGrande (`+1.50%`), ARC-Challenge (`+0.68%`), ARC-Easy (`+0.17%`), HellaSwag (`+0.16%`), and WikiText-103 loss.

## Reasoning Effort Levels

Control reasoning depth at inference time via the system prompt:

- `Reasoning effort: none` (direct final answer with empty `<think></think>`)
- `Reasoning effort: low` (concise reasoning)
- `Reasoning effort: medium` (balanced step-by-step reasoning)
- `Reasoning effort: high` (extended multi-step reasoning)

## Project Structure

| File | Purpose |
|---|---|
| `main.py` | Entry point, DDP setup, and automatic stage orchestration |
| `config.py` | Model, optimizer, effort-budget, and training configuration |
| `tokenizer.py` | Phi-3 tokenizer loader with local `data/` caching |
| `data.py` | Streaming data mixture, local caching, prefetching, and validation loader |
| `model.py` | Transformer architecture with Block AttnRes, FlexAttention, and KV cache |
| `train.py` | Single-GPU / DDP pretraining, NorMuon Polar Switch + CWD, `1-sqrt` WSD, eval, and sampling |
| `sft.py` | Single-GPU / DDP effort-bucketed concise CoT and multi-turn chat SFT with length-sorted batching |
| `grpo.py` | Single-GPU / DDP budget-aware SAPO + Dr. GRPO + DAPO reasoning post-training |
| `polish.py` | KL-anchored multi-turn chat and reasoning polish (`v1.1.0`) |
| `grpo_r2.py` | Round 2 verifiable math and science SAPO/GRPO RL (`v1.1.0`) |
| `checkpoints.py` | Checkpoint saving, loading, and stage tracking |
| `export.py` | Hugging Face export |

## Quickstart

Clone the repository:

```bash
git clone https://github.com/CyberTofue/Superintelligence-1.git
cd Superintelligence-1
```

Install dependencies (use a CUDA-enabled PyTorch build for GPU training):

```bash
python -m pip install torch datasets transformers safetensors
```

Optional: set `HF_TOKEN` for higher Hugging Face Hub rate limits and faster dataset downloads.

Run on a single GPU:

```bash
python main.py
```

Run multi-GPU training (`pretrain`, `sft`, and `grpo`) with DDP:

```bash
torchrun --nproc_per_node=8 main.py
```

All downloaded datasets, stream caches, manifests, and tokenizer files are stored under `data/` and reused across runs.

## Serving

### llama.cpp

Pre-quantized GGUF weights (`F16`, `Q8_0`, `Q4_K_M`) are available at [plasmova/Superintelligence-1-GGUF](https://huggingface.co/plasmova/Superintelligence-1-GGUF). Because Superintelligence uses a custom architecture (`ReasoningLMForCausalLM`), run them with the [`superintelligence`](https://github.com/CyberTofue/llama.cpp/tree/superintelligence) branch of `llama.cpp`:

```bash
git clone -b superintelligence https://github.com/CyberTofue/llama.cpp.git
cd llama.cpp
cmake -B build && cmake --build build --config Release -j
./build/bin/llama-cli -hf plasmova/Superintelligence-1-GGUF:Q4_K_M -sys "Reasoning effort: medium"
```

## Export

```bash
python export.py
```

Exports the latest completed checkpoint in Hugging Face format, ready for inference and `trust_remote_code` loading.

## Configuration

All tuning parameters live in `config.py`. Paths are relative for portability across machines.

## Limitations & Dataset Licenses

- **72.9M parameter scope:** Superintelligence 1 (`v1.1.0`) is a tiny research model optimized for math and science reasoning at sub-100M scale. It is not a general-purpose encyclopedia, strict JSON-schema agent, or guaranteed exact calculator; for agent/CPU use, pair arithmetic with an external calculator tool and use `Reasoning effort: medium` for math.
- **Code/weights vs. upstream dataset licenses:** This repository and exported model weights are released under **Apache-2.0**. Training scripts stream third-party public datasets that carry their own upstream licenses (for example, `allenai/sciq` is CC-BY-NC-3.0, while `FineWeb-Edu`, `SmolTalk2`, and `Llama-Nemotron` carry their respective Hub terms). If you retrain for commercial use, review and filter upstream dataset licenses accordingly.
