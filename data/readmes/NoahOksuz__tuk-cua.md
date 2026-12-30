<h1 align="center">tuk-cua: Totally Useable Komputer</h1>

<h3 align="center">🏆 A 4B computer-use agent with the best GUI-only score at 5B parameters or fewer.*<br>Plain SFT. One consumer GPU. Zero OSWorld data.</h3>

<p align="center">
<img src="assets/badges.png" width="640" alt="OSWorld-Verified: 59.1 | GUI only: no terminal | params: 4B and 9B | license: Apache 2.0">
</p>

![OSWorld-Verified GUI-only success vs. parameter count](assets/score_vs_size.png)

<p align="center"><sub>OSWorld-Verified success vs. parameter count, GUI-only results only. Filled markers: measured in our harness under protocol P (error bars: SD over 3 runs). Hollow markers: numbers reported by their authors, not directly comparable.</sub></p>

<p align="center">
<a href="https://huggingface.co/noahoksuz/tuk-cua-4B"><b>🤗 tuk-cua-4B</b></a> &nbsp;·&nbsp;
<a href="https://huggingface.co/noahoksuz/tuk-cua-9B"><b>🤗 tuk-cua-9B</b></a> &nbsp;·&nbsp;
<a href="#-quickstart"><b>🚀 Quickstart</b></a> &nbsp;·&nbsp;
<a href="#-results"><b>📊 Results</b></a> &nbsp;·&nbsp;
<a href="#-reproduce-it"><b>🔁 Reproduce</b></a>
</p>

<p align="center">
<img src="assets/stats.png" width="100%" alt="59.1 tuk-cua-4B: up from 50.1 (Holo-3.1-4B) | 59.9 tuk-cua-9B: same recipe on the 9B sibling | 1 GPU one RTX 4090 / 5090: plain LoRA SFT, merged BF16 | 0 OSWorld data: no tasks, states or trajectories">
</p>

**Give it a screenshot and a task.** It clicks, types, scrolls and drags its way through Chrome, LibreOffice,
GIMP, VS Code, Thunderbird and the rest of an Ubuntu desktop.

**No terminal. No accessibility tree. No APIs.** Pixels in, mouse and keyboard out.

## ✨ What's in the box

| | |
|---|---|
| 🧪 **Task generator** | 108 desktop task families written as code, each with a programmatic checker. No benchmark data needed. |
| 🎥 **Trajectory collection** | Runs a 27B teacher on those tasks in real Ubuntu VMs and keeps only checker-verified episodes. |
| 🏋️ **Training** | The exact LoRA SFT recipe (plus layerwise FP32 merge script) behind tuk-cua-4B and tuk-cua-9B. |
| 📏 **Evaluation** | Our OSWorld-Verified harness (protocol P) and scorer, which reproduces EvoCUA-8B's published number within 0.4 points. |

<sub>* Among GUI-only OSWorld-Verified results we could find at ≤5B parameters (next best: GUI-Owl-1.5-4B, 48.2). Comparators were not re-run in our harness and our runs are not yet maintainer-verified; see the caveats below.</sub>

## 🚀 Quickstart

Just want the model? `noahoksuz/tuk-cua-4B` ships as **standalone merged BF16 weights** (with the raw LoRA adapter also kept in `adapter/`). Serve it directly with vLLM, then point the Holo agent loop at `model="noahoksuz/tuk-cua-4B"`:

```bash
vllm serve noahoksuz/tuk-cua-4B \
  --max-model-len 32768 --enable-prefix-caching \
  --chat-template-content-format openai \
  --enable-auto-tool-choice --tool-call-parser qwen3_coder --reasoning-parser qwen3 \
  --limit-mm-per-prompt '{"image": {"count": 5, "width": 1920, "height": 1080}, "video": 0}'
```

> [!NOTE]
> **`vllm >= 0.35` on NVIDIA drivers `< 595.45.04` (R580–R590):** Default `vllm >= 0.35` wheels emit CUDA 13.2 (PTX 9.2) for FlashAttention-2 and fail at startup with `cudaErrorUnsupportedPtxVersion` on Blackwell/Hopper GPUs. Add `--mm-encoder-attn-backend TORCH_SDPA --attention-backend FLASHINFER` (or `TRITON_ATTN`), pin `vllm==0.34.0` (`cu130`), or upgrade to driver `>= 595.45.04`.

Weights: [noahoksuz/tuk-cua-4B](https://huggingface.co/noahoksuz/tuk-cua-4B) (merged BF16 + `adapter/`) · [noahoksuz/tuk-cua-9B](https://huggingface.co/noahoksuz/tuk-cua-9B) (LoRA adapter). The 4B model card has a minimal Python example.

> [!WARNING]
> A computer-use agent acts on a real desktop. Run it in a sandboxed VM and don't give it access to anything you can't afford to lose.

## 📊 Results

OSWorld-Verified under protocol P (360 tasks, GUI-only, 50 steps). Mean ± SD over 3 runs, with each run listed.
Feasible: 334 tasks; infeasible: 26 tasks.

| Model | Score | Runs | Feasible | Infeasible |
|---|---|---|---|---|
| Holo-3.1-4B (base) | 50.10 ± 1.18 | 49.97 / 51.34 / 49.00 | 51.2 | 35.9 |
| tuk-cua-4B (v1 / M1, 13k mix, 2,437 steps) | 57.14 ± 2.06 | 58.57 / 54.77 / 58.07 | 54.6 | 89.8 |
| **tuk-cua-4B (current, 6.5k mix, 1,218 steps)** | **59.05 ± 1.25** | **59.39 / 60.09 / 57.67** | **57.2** | **83.3** |
| tuk-cua-9B | 59.91 ± 1.00 | 58.75 / 60.49 / 60.48 | 57.2 | 94.9 |
| Holo4-27B (teacher, 1 run) | 73.58 | – | 71.8 | 96.2 |

- **tuk-cua-4B** gains **+8.95 points** over its base (paired per task, 95% CI `[+5.34, +12.63]`, `p < 0.0001`), including **+5.95 points** on feasible tasks (`57.2%` vs `51.2%`, 95% CI `[+2.48, +9.39]`, `p = 0.0004`). Malformed tool calls are **0.11%** of steps across the 3 OSWorld runs (vs 3.44% for base on held-out tasks).
- Halving optimizer steps (1,218 steps on a stratified 50% subset vs 2,437 steps in v1/M1) lifted feasible accuracy by **+2.56 points** (`57.2%` vs `54.6%`, +1.91 overall) and reduced premature `DONE` errors, matching **tuk-cua-9B** on feasible tasks (`57.16%` vs `57.18%`).
- tuk-cua-9B is **not** significantly better than the current 4B: +0.85 points paired per task, 95% CI `[-2.00, +3.65]`, sign test `p = 0.93`.
- On feasible tasks both the current 4B and the 9B close about 29% of the gap from base to the 27B teacher.
- Our harness reproduces EvoCUA-8B's reported 46.1 (we get 45.7).

<details>
<summary><b>🔍 Caveats and comparators (read before quoting the headline)</b></summary>
<br>

Among models at ≤5B parameters, the best GUI-only OSWorld-Verified numbers we could find are
GUI-Owl-1.5-4B at 48.2 and GUI-WEdit-4B at 48.0 with partial credit (46.5 strict, weights not released), so to the
best of our knowledge tuk-cua-4B is the strongest GUI-only model at ≤5B. Those comparators were **not** re-run in
our harness. With a terminal, Mage-VL-Cowork-4B reports 66.0; run by us GUI-only (its own serving stack and agent,
its prompt minus the bash tool, protocol P) it scores 52.21 in a single run (feasible 52.7, infeasible 46.2). None
of our runs have been verified by the OSWorld maintainers yet. Everything is on one benchmark, in one harness.

</details>

## 🧬 About

Code for **tuk-cua-4B**, a 4B-parameter computer-use model built on
[Holo-3.1-4B](https://huggingface.co/Hcompany/Holo-3.1-4B) with plain supervised fine-tuning (LoRA, merged into
standalone BF16 weights) on trajectories from a [Holo4-27B](https://huggingface.co/Hcompany/Holo4-27B) teacher, on
tasks we generated ourselves. Nothing from OSWorld was used in training. On OSWorld-Verified (GUI-only, 50 steps,
mean of 3 runs) it scores **59.05 ± 1.25**, up from 50.10 ± 1.18 for its base model (and **57.2%** on feasible
tasks, matching our 9B sibling `tuk-cua-9B` at 59.91 ± 1.00).

📄 Paper: *Totally Useable Komputer (tuk-cua)*, arXiv ID TBD

## 🗂️ Repository layout

| path | what |
|---|---|
| `tasks/` | task generator: code-defined task families with programmatic checkers (LibreOffice Calc/Writer/Impress, Chrome, GIMP, VS Code, Thunderbird, VLC, the OS), a multi-app composer, infeasible tasks with feasible twins, VM validation and an OSWorld contamination guard (`scripts/contamination_guard.py`) |
| `collect/` | rollout infrastructure (queue, workers, VM hosts), trajectory store, checker-verified filtering and SFT converters; see `collect/README.md` |
| `train/` | `cuatrain/` (Holo format encoding, loss masks and token weights, model loading incl. QLoRA) and `scripts/`: `sft.py` (trainer), `sft_v1_mix.py` (mix builder), `sft_v1_prefilter.py` (student-agreement prefilter), `sft_v1_format_check.py`, `sft_v1_pack.py`, `merge_export.py` (layerwise FP32 LoRA merge), `vllm_check.py`; `env/` (pinned environment) |
| `configs/` | `m1_4b.sh` (the tuk-cua-4B recipe), `m1_9b.sh` (tuk-cua-9B, QLoRA), `serve_vllm.sh` (vLLM serving for merged weights or LoRA adapters) |
| `eval/osworld/` | our OSWorld harness: the Holo function-calling agent (`holo/`), `run_multienv_holo.py`, `lib_run_single_cua22.py`, a small patch to OSWorld (`osworld_tracked.diff`, base commit in `status.txt`), tests, `install.sh` |
| `eval/run_protocol_p.sh`, `eval/score_p.py` | one protocol-P run, and the protocol-P scorer |

Not included: datasets, trajectories, screenshots, model weights, logs, run outputs and per-task OSWorld results.

## 🔁 Reproduce it

Install, generate, train, serve, evaluate. Open a step to see the commands.

<details>
<summary><b>1️⃣ Install</b></summary>
<br>

```bash
git clone https://github.com/NoahOksuz/tuk-cua && cd tuk-cua
VENV=$PWD/.venv bash train/env/setup_train_env.sh   # Python 3.12, torch 2.14 (cu130), transformers 5.22, peft 0.22, vllm 0.34
```

`setup_train_env.sh` expects a `causal-conv1d` wheel in `train/env/wheels/` (we built it for sm_120 with
`train/env/build_causal_conv1d.sh`); build it for your GPU first.

</details>

<details>
<summary><b>2️⃣ Generate tasks and collect data</b></summary>
<br>

```bash
cd tasks
python scripts/generate.py --gen v1 --root /path/to/data/tasks/v1    # feasible families
python scripts/generate.py --gen v2 --root /path/to/data/tasks/v2    # generator v2 + infeasible pool (with twins)
python scripts/vm_validate.py --help                                 # validate tasks in real VMs
```

Then collect student-first / teacher-on-failure rollouts and build the SFT mix as described in
[`collect/README.md`](collect/README.md). The full mix is 13,000 samples (59% teacher steps, 15% verified student
steps down-weighted, 10% grounding replay, 8% infeasible declarations, 8% feasible twins); the current `tuk-cua-4B`
checkpoint trains on a stratified 50% subset (6,500 samples, 1,218 optimizer steps).

</details>

<details>
<summary><b>3️⃣ Train and merge</b></summary>
<br>

```bash
DATA=/path/to/mix/half.jsonl OUT=runs/tuk-cua-4B PY=$PWD/.venv/bin/python bash configs/m1_4b.sh
# Merge LoRA into standalone BF16 weights (layerwise FP32 accumulation):
python train/scripts/merge_export.py --base Hcompany/Holo-3.1-4B --adapter runs/tuk-cua-4B --out runs/tuk-cua-4B-merged --check
# 9B: same hyperparameters on full.jsonl, base loaded in 4-bit (QLoRA)
DATA=/path/to/mix/full.jsonl OUT=runs/tuk-cua-9B PY=$PWD/.venv/bin/python bash configs/m1_9b.sh
```

LoRA r=64, α=128 on the language model's linear layers (`q/k/v/o_proj`, `in_proj_qkv`, `in_proj_z`, `out_proj`,
`gate/up/down_proj`), vision tower frozen, lr 5e-5 cosine, 1.5 epochs (1,218 optimizer steps on 6.5k / 2,437 on 13k),
reasoning tokens weighted 0.4 against action tokens. About 11 hours on one RTX 4090 (or ~6 hours on one RTX 5090)
at 17.5 GB peak memory.

</details>

<details>
<summary><b>4️⃣ Serve</b></summary>
<br>

```bash
# Merged 4B weights (default):
MODEL=noahoksuz/tuk-cua-4B NAME=tuk-cua-4B bash configs/serve_vllm.sh   # OpenAI-compatible API on :8000
# Or LoRA adapter (e.g. 9B):
hf download noahoksuz/tuk-cua-9B --local-dir weights/tuk-cua-9B
BASE=Hcompany/Holo-3.1-9B ADAPTER=$PWD/weights/tuk-cua-9B NAME=tuk-cua-9B bash configs/serve_vllm.sh
```

</details>

<details>
<summary><b>5️⃣ Evaluate (protocol P) and score</b></summary>
<br>

Protocol P: OSWorld-Verified `test_nogdrive` (360 tasks), GUI-only (no shell, no accessibility tree, no APIs),
50 steps, one model response per step, temperature 0.8, the state evaluated as-is at the step cap (no forced final
action), and an infeasible declaration counts wherever the marker appears in the answer. Every number is the mean
± SD of 3 full runs.

```bash
bash eval/osworld/install.sh /path/to/OSWorld          # Docker provider
for r in 1 2 3; do
  OSWORLD_DIR=/path/to/OSWorld MODEL=tuk-cua-4B OPENAI_BASE_URL=http://127.0.0.1:8000/v1 RUN=$r \
    OUT=$PWD/results/protocol_p/run$r bash eval/run_protocol_p.sh
done
python eval/score_p.py \
  --run r1=results/protocol_p/run1/pyautogui/screenshot/tuk-cua-4B \
  --run r2=results/protocol_p/run2/pyautogui/screenshot/tuk-cua-4B \
  --run r3=results/protocol_p/run3/pyautogui/screenshot/tuk-cua-4B \
  --meta /path/to/OSWorld/evaluation_examples/test_nogdrive.json \
  --examples /path/to/OSWorld/evaluation_examples --osworld --json results/protocol_p/score.json
```

</details>

## 📌 Notes

- The agent loop is H Company's documented Holo function-calling loop: last 3 screenshots kept (or opt-in
  `--max_images 3 --max_images_high 5` hysteresis eviction to preserve vLLM prefix cache), integer coordinates on a
  [0, 1000] grid, mouse and keyboard tools plus `zoom`, `update_plan` and an `answer` tool that ends the episode.
  Our system prompt was rebuilt from H Company's public OSWorld trajectories (`eval/osworld/holo/prompts.py`).
- Teacher trajectories come from Holo4-27B, which is released under CC-BY-NC-4.0. Check its terms before using the
  data pipeline or its outputs commercially.
- Generated tasks reference VM files by absolute path; `tasks/scripts/relocate.py` rewrites them for a new root.

## 📝 Citation

```bibtex
@misc{oksuz2026tukcua,
  title         = {Totally Useable Komputer (tuk-cua)},
  author        = {Noah Deniz {\"O}ks{\"u}z},
  year          = {2026},
  eprint        = {TBD},
  archivePrefix = {arXiv},
  note          = {arXiv identifier TBD}
}
```

## License

Code in this repository is released under the [Apache License 2.0](LICENSE). The model weights are also Apache 2.0, following the Holo-3.1 base models. The training trajectories were generated with Holo4-27B, which is licensed CC BY-NC 4.0; check its terms before reusing generated data.
