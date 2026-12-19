<div align="center">

# Does the grader teach?

**Matched-control LoRAs for drawing-to-CAD with Qwen3.8-27B**

Eray Baydemir · [Glasa Lab](https://glasalab.com)

[![Models on Hugging Face](https://img.shields.io/badge/%F0%9F%A4%97%20Models-glasalab-ffcc4d)](https://huggingface.co/collections/glasalab/cad-print-loras-for-qwen38-27b-dec-2026)
[![Base model](https://img.shields.io/badge/base-Qwen3.8--27B-6a4ce2)](https://huggingface.co/Qwen/Qwen3.8-27B)
[![License](https://img.shields.io/badge/license-Apache--2.0-257de0)](LICENSE)
[![Pre-registered](https://img.shields.io/badge/protocol-pre--registered-00b894)](docs/protocol.md)
[![Reproducible](https://img.shields.io/badge/statistics-reproducible-191919)](#reproduce-every-number)

</div>

<p align="center"><img src="figures/results.png" width="920" alt="Share of answers accepted on 300 new generated tasks, and mean IoU on Ortho2CAD and BenchCAD, for the base model, arm G and arm E"></p>

We trained four LoRA adapters on Qwen3.8-27B for one task: read an engineering drawing of a mechanical part and write a
CadQuery program that builds it. Two adapters (arm G) learned from the base model's own answers that our CAD
environment's grader **accepted**. Two (arm E, the control) learned from the same model's answers to the same kinds of
tasks that the grader **rejected**. Same model, same amount of data, same recipe. Only the grader's verdict differs.

**TL;DR**

- On 300 new generated tasks, the share of answers the grader accepts rose from **8.0% to 21.7%** for arm G, and to
  13.4% for arm E. G − E: **+8.3 points** [+5.7, +10.9].
- On two public benchmarks the models never trained on, arm G's mean IoU rose from 0.448 to **0.482** (Ortho2CAD) and
  from 0.176 to **0.205** (BenchCAD). G − E: +0.029 [+0.003, +0.056] and +0.014 [+0.002, +0.027].
- Both arms raised the share of code that runs by similar amounts (G − E on Ortho2CAD: +1.4 pts [−1.8, +4.5]). The
  difference between the arms is in geometric accuracy.
- The protocol was committed before any result. Per-item scores and a standard-library script that reproduces every
  interval in this README are included.

All intervals are 95% paired bootstrap intervals over test items.

## Contents

- [Models](#models)
- [The question](#the-question)
- [Setup](#setup)
- [Results](#results)
- [Quickstart](#quickstart)
- [Reproduce every number](#reproduce-every-number)
- [Repository layout](#repository-layout)
- [What is not released](#what-is-not-released)
- [Citation](#citation)

## Models

| Adapter | Trained on | Seed | New tasks accepted | Ortho2CAD mean IoU | BenchCAD mean IoU |
|---|---|---|---|---|---|
| [`qwen3.8-27b-cad-print-lora-g1`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-g1) | grader-accepted answers (G) | 1 | 21.8% | 0.473 | 0.196 |
| [`qwen3.8-27b-cad-print-lora-g2`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-g2) | grader-accepted answers (G) | 2 | 21.5% | 0.491 | 0.215 |
| [`qwen3.8-27b-cad-print-lora-e1-control`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-e1-control) | grader-rejected answers (E, control) | 1 | 13.2% | 0.446 | 0.189 |
| [`qwen3.8-27b-cad-print-lora-e2-control`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-e2-control) | grader-rejected answers (E, control) | 2 | 13.7% | 0.461 | 0.193 |

Base Qwen3.8-27B: 8.0% accepted, Ortho2CAD 0.448, BenchCAD 0.176. Each adapter is a rank-64 LoRA
(467M parameters, float32, 1.87 GB) with a full model card. Collection:
[huggingface.co/collections/glasalab/cad-print-loras-for-qwen38-27b-dec-2026](https://huggingface.co/collections/glasalab/cad-print-loras-for-qwen38-27b-dec-2026).

## The question

An RL environment for CAD pairs tasks with a grader. Training on an environment's data can help a model for two
different reasons: the data shows it more CadQuery, or the grader's verdict selects answers whose geometry
matches the true part. Only the second one is a property of the grader.

The test separates them. Arm G and arm E see the same kind of task, the same model's own answers, the same number of
rows and the same recipe. The only difference is the grader's verdict. If the grader carries a training signal, arm G
should beat arm E on tasks and benchmarks neither has seen.

## Setup

### Task

The model receives one raster drawing (A3, 4960 × 3507 px) and a short task text. It must answer with one Python block
that builds the part with CadQuery and stores the solid in `result`.

<p align="center"><img src="examples/drawing-preview.jpg" width="760" alt="Example synthetic drawing: a sensor block with a section, top and side view and a title block"></p>

The drawing above is a training example from arm G. The base model's accepted answer, verbatim:

```python
import cadquery as cq

L, W, H = 150.0, 60.0, 80.0

# base block
body = cq.Workplane("XY").box(L, W, H, centered=(False, False, False))

# top bore Ø14, depth 24, axis at x=60, y=30 (centre of width)
body = body.faces(">Z").workplane().pushPoints([(60, 30)]).hole(diameter=14, depth=24)

# side hole Ø6.8, depth 12, axis at x=23, z=29, into x=0 face
body = body.faces("<X").workplane().pushPoints([(30, 29)]).hole(diameter=6.8, depth=12)

result = body
```

Task text, system prompt, full-resolution drawing and the true part are in [`examples/`](examples).

### Tasks and grader

All training and test prompts for the generated tasks are **synthetic**. A seeded generator builds a random parametric
part in CadQuery and a drafting pipeline draws its dimensioned print, with views, sections and a title block
(general tolerances to DIN 7168-m, fictitious owner "Example Hydraulics"). No client data and no public CAD dataset
geometry is used.

| Family | Features | Tier 1 rows | Tier 2 rows |
|---|---|---|---|
| Prismatic blocks | tapped holes, ports, through holes, counterbores, pockets, chamfers | 168 | 31 |
| Turned parts | stepped profiles, inner and outer grooves, axial and radial holes, pin holes, flats, chamfers, fits | 146 | 4 |

Tier 1 parts have about 3–6 features, tier 2 about 7–11.

The grader runs the answer, builds its solid and computes the volumetric IoU with the true part using exact B-rep
booleans in the task's coordinate frame (no alignment). An answer is **accepted** when the code runs and IoU ≥ 0.95.
[`scripts/score_iou.py`](scripts/score_iou.py) is that scorer.

### Arms

| Arm | Training rows | Selection | Distinct tasks | Mean IoU of rows |
|---|---|---|---|---|
| G | 349 | base-model answers with IoU ≥ 0.95 | 224 | 0.978 |
| E (control) | 349 | base-model answers that ran with IoU < 0.95, matched to G by family × tier, seeded draw | 267 | 0.536 (median 0.678) |

At most 2 answers per task in each arm. The answers come from the base model's own samples, thinking off.

### Training

| | |
|---|---|
| Objective | supervised fine-tuning, cross-entropy on answer tokens only |
| Layout | system prompt → user [image, task text] → assistant (one fenced Python block), `enable_thinking=False` |
| LoRA | rank 64, alpha 128, dropout 0; attention, linear-attention and MLP projections of the language model; vision encoder frozen |
| Schedule | 3 epochs, 264 optimizer steps, 1 row per micro-step, gradient accumulation 4, no packing |
| Optimizer | AdamW (β 0.9, 0.999), lr 1e-4, warmup 3%, weight decay 0, max grad norm 1.0 |
| Precision | bf16 base, float32 adapter, gradient checkpointing |
| Hardware | one NVIDIA H200 per run; all training and evaluation about 20 GPU-hours |

### Evaluation

| Test | Items | Decoding | Metric |
|---|---|---|---|
| New generated print tasks | 300 tasks (generator seed 16), never trained on | 2 samples per task, T = 0.6, thinking off, ≤ 4,096 new tokens | share accepted (IoU ≥ 0.95), mean IoU, share of code that runs |
| [Ortho2CAD](https://arxiv.org/abs/2607.08891) | 400 (4 test sets × 100) | 1 sample, T = 0, thinking off | Ortho2CAD's IoU script |
| [BenchCAD](https://arxiv.org/abs/2605.10865) | 400, stratified over 106 families × 3 tiers | 1 sample, T = 0, thinking off | BenchCAD's voxel IoU |
| BenchCAD edit | 200 | 1 sample, T = 0, thinking off | BenchCAD's normalised IoU |

Item lists were frozen and hashed before the base model was scored. For evaluation each adapter was merged into the
base and served with vLLM. The protocol, decision rules and every deviation are in [docs/protocol.md](docs/protocol.md).

## Results

<p align="center"><img src="figures/differences.png" width="920" alt="Paired differences G minus base, E minus base and G minus E with 95% intervals on the three tests"></p>

### Both arms (each averaged over its two seeds)

| Test | Metric | Base | Arm G | Arm E | G − base | E − base | G − E |
|---|---|---|---|---|---|---|---|
| 300 new generated print tasks | share of answers accepted (IoU ≥ 0.95) | 8.0% | 21.7% | 13.4% | +13.7 pts [+10.6, +16.8] | +5.4 pts [+2.9, +8.0] | +8.3 pts [+5.7, +10.9] |
| 300 new generated print tasks | mean IoU | 0.211 | 0.600 | 0.458 | +0.389 [+0.351, +0.427] | +0.247 [+0.211, +0.283] | +0.142 [+0.112, +0.172] |
| 300 new generated print tasks | share of code that runs | 35.5% | 76.5% | 74.3% | +41.0 pts [+36.8, +45.3] | +38.8 pts [+34.8, +42.9] | +2.2 pts [−1.0, +5.3] |
| Ortho2CAD (400) | mean IoU | 0.448 | 0.482 | 0.454 | +0.034 [+0.002, +0.064] | +0.005 [−0.042, +0.043] | +0.029 [+0.003, +0.056] |
| Ortho2CAD (400) | share of code that runs | 75.0% | 83.1% | 81.8% | +8.1 pts [+3.6, +12.5] | +6.8 pts [+2.3, +11.1] | +1.4 pts [−1.8, +4.5] |
| Ortho2CAD (400) | share with IoU ≥ 0.95 | 16.3% | 17.5% | 16.9% | +1.3 pts [−0.3, +2.9] | +0.6 pts [−1.1, +2.4] | +0.6 pts [−1.0, +2.3] |
| BenchCAD (400) | mean IoU | 0.176 | 0.205 | 0.191 | +0.030 [+0.013, +0.047] | +0.015 [−0.003, +0.034] | +0.014 [+0.002, +0.027] |
| BenchCAD (400) | share of code that runs | 68.3% | 80.3% | 78.0% | +12.0 pts [+7.8, +16.4] | +9.8 pts [+5.3, +14.3] | +2.3 pts [−0.6, +5.3] |
| BenchCAD edit (200) | normalised IoU | 0.728 | 0.731 | 0.731 | +0.003 [−0.025, +0.033] | +0.003 [−0.023, +0.030] | +0.000 [−0.026, +0.027] |
| BenchCAD edit (200) | share of code that runs | 94.0% | 95.8% | 95.8% | +1.8 pts [+0.0, +3.8] | +1.8 pts [−0.3, +4.0] | +0.0 pts [−1.0, +1.0] |

### Every adapter (vs base, 95% CI)

| Adapter | New tasks: accepted | Ortho2CAD mean IoU | Ortho2CAD code runs | BenchCAD mean IoU | BenchCAD code runs |
|---|---|---|---|---|---|
| Base | 8.0% | 0.448 | 75.0% | 0.176 | 68.3% |
| [`g1`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-g1) (arm G, seed 1) | 21.8% (+13.8 pts [+10.5, +17.3]) | 0.473 (+0.025 [−0.024, +0.065]) | 82.5% (+7.5 pts [+2.5, +12.5]) | 0.196 (+0.020 [+0.001, +0.039]) | 79.3% (+11.0 pts [+6.3, +15.8]) |
| [`g2`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-g2) (arm G, seed 2) | 21.5% (+13.5 pts [+10.2, +17.0]) | 0.491 (+0.043 [+0.013, +0.074]) | 83.8% (+8.8 pts [+3.8, +13.5]) | 0.215 (+0.039 [+0.021, +0.058]) | 81.3% (+13.0 pts [+8.3, +17.8]) |
| [`e1`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-e1-control) (arm E, seed 1) | 13.2% (+5.2 pts [+2.2, +8.2]) | 0.446 (−0.003 [−0.053, +0.040]) | 80.3% (+5.3 pts [+0.3, +10.3]) | 0.189 (+0.014 [−0.007, +0.035]) | 77.8% (+9.5 pts [+4.5, +14.5]) |
| [`e2`](https://huggingface.co/glasalab/qwen3.8-27b-cad-print-lora-e2-control) (arm E, seed 2) | 13.7% (+5.7 pts [+2.8, +8.7]) | 0.461 (+0.013 [−0.035, +0.052]) | 83.3% (+8.3 pts [+3.5, +12.8]) | 0.193 (+0.017 [−0.003, +0.038]) | 78.3% (+10.0 pts [+5.0, +15.0]) |

Seed-to-seed differences (same arm, paired):

- g1 − g2, new tasks, share accepted: +0.3 pts [−2.7, +3.3]
- g1 − g2, Ortho2CAD mean IoU: −0.018 [−0.066, +0.022]
- g1 − g2, BenchCAD mean IoU: −0.019 [−0.036, −0.003]
- e1 − e2, new tasks, share accepted: −0.5 pts [−3.3, +2.3]
- e1 − e2, Ortho2CAD mean IoU: −0.016 [−0.041, +0.010]
- e1 − e2, BenchCAD mean IoU: −0.004 [−0.021, +0.013]

### Pre-registered questions

| Question | Primary metric | Result |
|---|---|---|
| Q1 learnability | new tasks accepted, G vs base | +13.7 pts [+10.6, +16.8], both seeds: **met** |
| Q2 transfer | Ortho2CAD mean IoU, G vs base | +0.034 [+0.002, +0.064]; BenchCAD +0.030 [+0.013, +0.047]: **met** |
| Q3 value of the grader | new tasks accepted and Ortho2CAD mean IoU, G vs E | +8.3 pts [+5.7, +10.9] and +0.029 [+0.003, +0.056]: **met** |
| Q4 teacher data | Ortho2CAD mean IoU, T vs G | not run: the teacher pilot had 5.8% accepted, below the 15% go bar |

## Quickstart

### Load an adapter

```python
import torch
from transformers import AutoModelForImageTextToText, AutoProcessor
from peft import PeftModel

base_id = "Qwen/Qwen3.8-27B"
processor = AutoProcessor.from_pretrained(base_id)
model = AutoModelForImageTextToText.from_pretrained(base_id, torch_dtype=torch.bfloat16, device_map="auto")
model = PeftModel.from_pretrained(model, "glasalab/qwen3.8-27b-cad-print-lora-g2")

messages = [
    {"role": "system", "content": [{"type": "text", "text": open("examples/system_prompt.txt").read()}]},
    {"role": "user", "content": [{"type": "image", "image": "examples/drawing.png"},
                                 {"type": "text", "text": open("examples/task.md").read()}]},
]
inputs = processor.apply_chat_template(messages, add_generation_prompt=True, tokenize=True, return_dict=True,
                                       return_tensors="pt", enable_thinking=False).to(model.device)
out = model.generate(**inputs, max_new_tokens=4096, do_sample=False)
open("answer.md", "w").write(processor.decode(out[0, inputs["input_ids"].shape[1]:], skip_special_tokens=True))
```

### Serve with vLLM

We merged each adapter into the base weights and served the merged checkpoint like the base model:

```bash
python scripts/merge_lora.py --base-dir /path/to/Qwen3.8-27B --adapter /path/to/adapter --out ./merged
vllm serve ./merged --served-model-name cad-print
```

`merge_lora.py` works on the safetensors shards directly: each target becomes bf16(W + (alpha/r)·B·A) computed in fp32,
every other tensor is copied bit for bit, and the result is verified.

### Grade an answer

```bash
pip install cadquery
python scripts/score_iou.py answer.md examples/true_part.step
# {"runs": true, "iou": 0.97962, "accepted": true, "error": null}   <- for examples/accepted_answer.py
```

Run model-written code in a sandbox.

## Reproduce every number

[`results/items.jsonl`](results/items.jsonl) holds every model's score on every test item: 6,500 rows, no prompts or
code. [`analysis/reproduce.py`](analysis/reproduce.py) recomputes [`results/analysis.json`](results/analysis.json)
and [`results/per_seed.json`](results/per_seed.json) from it with the pre-registered method and checks that they match:

```bash
python analysis/reproduce.py          # standard library only, about a minute
# analysis.json: matches
# per_seed.json: matches
python analysis/make_figures.py       # redraws figures/ (needs matplotlib)
```

Every table in this README comes from those two files.

## Repository layout

```
.
├── analysis/
│   ├── reproduce.py        # recompute every interval from per-item scores (stdlib only)
│   └── make_figures.py     # draw figures/
├── docs/
│   ├── protocol.md         # pre-registered protocol, outcome, deviations
│   ├── README.template.md  # this README's text
│   └── build_readme.py     # fills the template's tables from results/
├── examples/               # one synthetic training row: drawing, task, system prompt, accepted answer, true part
├── figures/                # results.png, differences.png
├── results/
│   ├── items.jsonl         # per-model, per-item scores (6,500 rows)
│   ├── analysis.json       # per-arm means, arm comparisons, seed noise
│   └── per_seed.json       # each adapter vs base
├── scripts/
│   ├── score_iou.py        # the acceptance check: run the answer, IoU vs the true part
│   └── merge_lora.py       # merge an adapter into the base for vLLM
├── CITATION.cff
└── LICENSE
```

## What is not released

The task generator, the drafting pipeline, the environment and the 698 training rows are not released; they are part
of Glasa Lab's environment product. The adapters, per-item scores, analysis, scorer, merge script and one complete
training example are.

## Citation

```bibtex
@misc{baydemir2026gradersignal,
  title        = {Does the grader teach? Matched-control LoRAs for drawing-to-CAD with Qwen3.8-27B},
  author       = {Baydemir, Eray},
  institution  = {Glasa Lab},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://github.com/erikcik/cad-print-lora}}
}
```

Benchmarks used:

```bibtex
@article{ortho2cad,
  title   = {Ortho2CAD: 3D CAD generation from orthographic drawings using vision language models},
  author  = {Aditya Joglekar and Amit Regmi and Kenji Shimada and Levent Burak Kara},
  journal = {arXiv preprint arXiv:2607.08891},
  year    = {2026}
}

@article{benchcad,
  title   = {BenchCAD: A Comprehensive, Industry-Standard Benchmark for Programmatic CAD},
  author  = {Haozhe Zhang and Kaichen Liu and Miaomiao Chen and Lei Li and Shaojie Yang and Cheng Peng and Hanjie Chen},
  journal = {arXiv preprint arXiv:2605.10865},
  year    = {2026}
}
```

## License

Code, results and adapters: [Apache-2.0](LICENSE). The base model [Qwen3.8-27B](https://huggingface.co/Qwen/Qwen3.8-27B)
is Apache-2.0. Ortho2CAD and BenchCAD are under their own licenses.

## About Glasa Lab

[Glasa Lab](https://glasalab.com) builds RL environments and verifiers from real company data: CAD and engineering
drawings for manufacturing, architecture, construction and solar; game repositories; and organizational workflows.
Models: [huggingface.co/glasalab](https://huggingface.co/glasalab).
