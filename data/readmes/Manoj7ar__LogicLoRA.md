# LogicLoRA

A recursive QLoRA fine-tune of **Qwen3-4B** on Einstein "zebra" logic puzzles, graded by an exact constraint solver.

**Results:** puzzles fully solved on the sealed 300-puzzle test set went from 2.67% (base) to
22.33% (round 4, final). Full write-up: [RESULTS.md](RESULTS.md). Per-round scores:
[results/LEADERBOARD.md](results/LEADERBOARD.md).
Model (LoRA adapter + Q8_0 GGUF): [huggingface.co/manoj07ar/LogicLoRA-Qwen3-4B](https://huggingface.co/manoj07ar/LogicLoRA-Qwen3-4B).

![Side-by-side: base Qwen3-4B vs LogicLoRA round 4 on the same sealed-test puzzles. Base hits the 1,024-token cap on every one and scores 0; round 4 solves a 3x3, a 4x4 and a 5x5 in 154, 236 and 331 tokens, and misses a 4x4 by 2 cells.](visuals/hero_base_vs_round4.png)

*Base Qwen3-4B vs round 4 (final) on the same four sealed-test puzzles: three hand-picked best cases plus one near miss, real greedy outputs at a 1,024-token cap, thinking off. These are 4 of the 300 sealed puzzles, so they illustrate the result, they are not the measurement; the charts below are.*

[Watch the side-by-side video](visuals/logiclora_base_vs_round4.mp4) (both models' outputs, same puzzles).

## Results at a glance

![Bar chart of puzzles fully solved on the sealed test set: Base 2.67%, Round 1 13.0%, Round 2 13.33%, Round 3 16.0%, Round 4 (final) 22.33%](images/puzzle_accuracy.png)

*Puzzles fully solved (every cell right) on the sealed 300-puzzle test set, from the base model to round 4 (final).*

![Bar chart of cell accuracy on the sealed test set: Base 3.44%, Round 1 50.08%, Round 2 50.6%, Round 3 52.71%, Round 4 (final) 57.23%](images/cell_accuracy.png)

*Cell accuracy (per-cell) on the sealed 300-puzzle test set, from the base model to round 4 (final).*

![Horizontal bar chart of round 4 puzzles fully solved by grid size: 3x3 73.33%, 4x4 26.67%, 5x5 10.0%, 6x6 1.67%, Hard 0%](images/round4_by_size.png)

*Round 4 (final) puzzles fully solved by grid size: small grids are largely solved, while 6x6 and hard stay near 0%.*

## Quickstart

Run the round 4 model on a freshly generated puzzle and score it with the repo's checker. The solver uses only the
Python standard library. All commands run from the repo root:

```bash
git clone https://github.com/Manoj7ar/LogicLoRA && cd LogicLoRA
```

**1. Generate a puzzle.** Tiers are `3x3`, `4x4`, `5x5`, `6x6` and `hard`. This saves `puzzle.json` (with its solution)
and prints the prompt (`solver/prompt.py`) the model sees:

```bash
python - <<'EOF'
import json, random
from solver import generate_tier, build_prompt

p = generate_tier(random.Random(7), "3x3")
json.dump(p.to_json(), open("puzzle.json", "w"))
print(build_prompt(p))
EOF
```

Both routes below match the eval settings: Qwen3 chat format with thinking off, greedy decoding, at most 1,024 new tokens.

**2a. llama.cpp, with the GGUF** ([`logiclora-qwen3-4b-round4-q8_0.gguf`](https://huggingface.co/manoj07ar/LogicLoRA-Qwen3-4B), about 4.3 GB, runs on CPU), through the `llama-cpp-python` bindings:

```bash
pip install llama-cpp-python huggingface_hub
python - <<'EOF'
import json
from huggingface_hub import hf_hub_download
from llama_cpp import Llama
from solver import Puzzle, build_prompt, score

gguf = hf_hub_download("manoj07ar/LogicLoRA-Qwen3-4B", "logiclora-qwen3-4b-round4-q8_0.gguf")
p = Puzzle.from_json(json.load(open("puzzle.json")))

# Qwen3 chat format with thinking off, as in the sealed eval
prompt = f"<|im_start|>user\n{build_prompt(p)}<|im_end|>\n<|im_start|>assistant\n<think>\n\n</think>\n\n"
llm = Llama(model_path=gguf, n_ctx=4096, verbose=False)
out = llm.create_completion(prompt, max_tokens=1024, temperature=0.0, top_k=1, repeat_penalty=1.0)["choices"][0]["text"]
print(out)
print(score(out, p))  # {'solved': ..., 'cell_acc': ..., 'parsed_cells': ...}
EOF
```

**2b. LoRA adapter on the base model** (`adapter_model.safetensors` + `adapter_config.json` from the same Hugging Face repo, on
`Qwen/Qwen3-4B`, with `transformers` + `peft`; fp16 needs a GPU):

```bash
pip install torch transformers peft accelerate
python - <<'EOF'
import json, torch
from peft import PeftModel
from transformers import AutoModelForCausalLM, AutoTokenizer
from solver import Puzzle, build_prompt, score

p = Puzzle.from_json(json.load(open("puzzle.json")))
tok = AutoTokenizer.from_pretrained("Qwen/Qwen3-4B")
model = AutoModelForCausalLM.from_pretrained("Qwen/Qwen3-4B", dtype=torch.float16, device_map="auto")
model = PeftModel.from_pretrained(model, "manoj07ar/LogicLoRA-Qwen3-4B").merge_and_unload().eval()

prompt = tok.apply_chat_template([{"role": "user", "content": build_prompt(p)}], tokenize=False,
                                 add_generation_prompt=True, enable_thinking=False)
enc = tok(prompt, return_tensors="pt").to(model.device)
with torch.inference_mode():
    gen = model.generate(**enc, max_new_tokens=1024, do_sample=False, temperature=None, top_p=None, top_k=None)
out = tok.decode(gen[0, enc["input_ids"].shape[1]:], skip_special_tokens=True)
print(out)
print(score(out, p))
EOF
```

The sealed 300-puzzle test set is not published (only its SHA-256 is, in `results/HASHES.sha256`), so a generated puzzle is a
fresh sample, not one of the scored test puzzles.

## Goal

Measure how far a 4B model can be pushed on grid logic puzzles by repeatedly training it on
solver-verified step-by-step traces, with every claim backed by a sealed 300-puzzle test set
and SHA-256 checksums.

## Method

1. **Puzzles + exact solver** (`solver/`): a generator makes N×N zebra puzzles (3×3 to 6×6 plus a
   hard tier) with adjustable clue counts and red herrings. Every puzzle's solution is proven unique
   by the solver. A checker scores answers per puzzle (all cells right) and per cell.
2. **Sealed test set**: 300 puzzles (60 per tier) generated from a secret seed, stored outside the
   repo (`~/logiclora-heldout/`), uploaded as a private Kaggle dataset. Only its SHA-256 is committed
   (`results/HASHES.sha256`). Training code refuses to open it, and `eval.py` re-checks the hash before scoring.
3. **Round 0 data**: 3,000 training puzzles from training seeds only, with step-by-step solutions
   written locally (Claude Opus in Claude Code). The solver checks each one, and only correct traces are kept.
4. **Recursive rounds r = 1..5**, one Kaggle T4 batch job each:
   `train.py` (fresh LoRA from base on all accepted traces) → `attempt.py` (student solves 2,000
   fresh training puzzles) → `eval.py` (sealed set). Failed attempts get corrected, solver-verified
   traces, and those feed the next round. A round's adapter is kept only if it beats the previous best on the sealed set.
5. **Final**: merge the best adapter, export GGUF, SHA-256 every artifact.

### Training settings

Base `Qwen/Qwen3-4B` in 4-bit via Unsloth. LoRA r=16, α=32, dropout 0.05 on
q/k/v/o/gate/up/down projections. LR 2e-4, cosine schedule, warmup 3%, AdamW 8-bit, weight decay 0.
3 epochs per round, max sequence length 1024 (1536 from round 3, see below), fp16, gradient checkpointing, per-device batch 4 × accumulation 4
(effective 16), seed 42. From round 2, training runs data-parallel on both T4s (4 per device × accumulation 2 × 2 GPUs,
still 16 per step), which measured 9.9 s/step against 18.6 s/step on one GPU in round 1 (`results/ddp_probe/`).

From round 3 the training window is 1536 tokens (prompt + response). After round 2, 6x6 and hard were still at 0%:
their clue lists make prompts of about 500 tokens, so 53% of 6x6 and 79% of hard corrections went over 1024 and
were dropped, leaving the model few examples of typical big puzzles. Responses themselves stay under 850 tokens,
inside the fixed 1024-token answer limit of the sealed eval, which is unchanged. Rounds 1 and 2 were re-graded with
the new window, so round 3 trains on every verified correction (6,386 rows).

### How traces are written

Hand-typing thousands of traces in chat isn't practical, so traces come from a deterministic step-by-step
**tracer** (`solver/trace.py`) written in this Claude Code session. It applies each clue in order, records each value
that gets fixed or narrowed to two houses (`c4: Tea=2`, `c7: Cat in 1,3`), records eliminations (`Blue=3 (elim)`),
and uses one-step case analysis when plain propagation stalls (`Suppose Dog=1: contradiction, so Dog!=1`). The
verifier then re-checks **every** intermediate claim and the final answer against the exact solver. Only traces
that pass both checks and fit in the training window (1024 tokens, 1536 from round 3) are kept. No paid model API is called anywhere.

### Round 5: clean step-checked traces

Round 5 is the last round. Its data is rebuilt from scratch in a new trace format (`solver/trace.py`; the
rounds 0–4 format is kept as `solver/trace_v1.py`). The format has one deduction per line, and each line is checked
against the solver state produced by the lines before it:

```
c2: Salad!=1; Red!=6          clue 2, applied now, rules these houses out
c29: Pop=3                    clue 29 places Pop
Doctor=2 (only Job for 2)     no other Job can still go in house 2
Blue=3 (only house left)      Blue has one house left
If Cat=1: c19 Pizza=2 -> c28 Pizza has no house -> so Cat!=1
```

- **No guessing.** Values are only ruled out, never assumed right.
- **Contradiction proofs.** When propagation stalls, the tracer writes a full contradiction proof (`If …`) instead of a
  one-line `Suppose X=h: contradiction` verdict. It picks the proof with the best ratio of length to options removed.
- **Pruning.** Steps the final answer doesn't depend on are dropped.
- **One implicit rule,** applied after every line: a value placed in house h is removed from the rest of its category.
- **Step-by-step checker.** `check_trace` replays each line, so a correct value stated without a reason is rejected,
  as is a repeated hypothesis (the looping failure seen in rounds 1–4).
- **Length limits.** Rows must fit the 1,536-token window, and responses must stay under 1,000 tokens so they can finish
  inside the eval's 1,024-token answer limit. About 20% of hard and 5% of 6x6 puzzles are dropped for length; they
  need about 8.7 contradiction proofs each, against about 2.5 for kept hard puzzles.
- **Data.** `build_data.py rebuild 5` re-traces every training-side puzzle so far: round 0, rebuilt exactly from its
  prompts, and the round 1–4 attempt sets. It draws 800 / 1,700 / 2,000 / 1,600 / 1,500 rows for
  3x3 / 4x4 / 5x5 / 6x6 / hard.
- **Job.** Round 5 skips its practice-attempt step, because those attempts would only feed a round 6. A deadline guard
  stops training at 5.4 h to protect the 30 T4-hour budget.

### Gate and difficulty

A round's adapter is kept only if its sealed-set puzzle accuracy is strictly higher than the previous best (the
baseline's non-thinking score at the start). A rejected round's new data is discarded, and the round is retried once
with a different mix: only corrections from the 5x5, 6x6 and hard tiers. From round 5, a second condition applies. On 5x5, 6x6 and hard, where puzzle accuracy is near 0 of 60, cell accuracy
must not regress against the best accepted round. The three tiers' mean cell % may drop at most 1.0 point, and no one
of them may drop more than 5.0 points. This rule was fixed before round 4's result was known. When the student solves more than 80% of a tier
in its attempts, that tier's difficulty level goes up for later puzzles (fewer redundant clues, then the hard clue mix,
then puzzles that need case analysis, plus more red herrings).

## Dashboard

```bash
~/.venvs/logiclora/bin/python dashboard/app.py   # real data only; polls `kaggle kernels logs` every 30 s, flags stale data
```
Open http://localhost:5000. On macOS, AirPlay Receiver also listens on port 5000. The app binds both loopback
addresses so `localhost` reaches it, but if a browser still shows "403", use http://127.0.0.1:5000.

## Layout

```
solver/      puzzle generator, exact solver, checker (+ tests)
data/        round_0 … round_5 training puzzles and verified traces
notebooks/   one Kaggle batch job per phase (env_probe, baseline, round_1…5, final)
dashboard/   Flask + Chart.js live dashboard (localhost:5000)
results/     eval outputs, LEADERBOARD.md, charts, HASHES.sha256, budget.jsonl
scripts/     helpers (Kaggle polling, git credential helper)
```

## Environment

<!-- ENV-PINS -->
Pinned from the `notebooks/env_probe` Kaggle job on 2026-12-06 (outputs in `results/env_probe/`).

| | |
|---|---|
| Kaggle image | `gcr.io/kaggle-gpu-images/python@sha256:fc720c15545eb096a510e1f085b17fc118387a007599424d953a4f327b71cacf` (build 20261117) |
| OS / Python | Ubuntu 24.04.4 LTS / Python 3.13.16 |
| GPU / driver / CUDA | 2× Tesla T4 (15 GB, compute 7.5, no bf16) / 580.178.04 / CUDA 13.0 |
| Core stack | torch 2.11.0+cu130, transformers 5.17.0, peft 0.21.2, datasets 4.8.5, accelerate 1.15.0, bitsandbytes 0.50.2, trl 1.15.0, unsloth 2026.12.3 (unsloth_zoo 2026.12.2) |

`requirements.txt` holds the `==` pins and `constraints.txt` the full transitive lock. Every job runs
`pip install -r requirements.txt -c constraints.txt`.

Smoke test on one T4: Qwen3-4B loaded in 4-bit (fp16 compute) in 30 s. Two optimizer steps ran at the exact
training settings (r16/α32, 33.0M trainable params, batch 4×4, about 720-token rows) with a **peak of 10.7 GB VRAM**.

Notes for the job code:
- transformers 5.x renamed `warmup_ratio` to `warmup_steps`, and a fractional value means a ratio. Pass `warmup_steps=0.03`.
- xformers does not load with torch 2.11, so Unsloth falls back to PyTorch SDPA attention. The difference is only speed.
- Unsloth turns on padding-free batching automatically. The effective batch is still 16 sequences.

## Reproduce

```bash
# local tools (Kaggle + HF CLIs, solver, dashboard)
uv venv --python 3.11 ~/.venvs/logiclora && uv pip install --python ~/.venvs/logiclora/bin/python -r requirements-local.txt
# credentials: ~/.kaggle/access_token (or kaggle.json), and .env with HF_TOKEN, GITHUB_TOKEN, TEST_SEED
# every Kaggle job installs from requirements.txt (exact pins)
kaggle kernels push -p notebooks/<phase> --accelerator NvidiaTeslaT4
scripts/poll_kernel.sh <owner>/<kernel> results/<phase>
```

## Integrity rules

- SHA-256 only, for every checksum.
- The held-out set is never read, printed, sampled or trained on. Only aggregate scores are logged.
- No secrets in the repo. Tokens live in `~/.kaggle/`, a gitignored `.env`, or Kaggle Secrets.

## Citation

```bibtex
@misc{kumar2026logiclora,
  author       = {Kumar, Manoj},
  title        = {{LogicLoRA}: {QLoRA} fine-tuning {Qwen3-4B} on logic-grid puzzles},
  year         = {2026},
  howpublished = {\url{https://github.com/Manoj7ar/LogicLoRA}},
  note         = {Model: \url{https://huggingface.co/manoj07ar/LogicLoRA-Qwen3-4B}}
}
```

## Contributing

Issues and PRs are welcome, especially puzzles where the model breaks.
