<p align="center"><img src="assets/fig1_compare.gif" width="100%" alt="Code-as-Agent vs hand-crafted agents, animating over evolution iterations"></p>

<h1 align="center">Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs</h1>

<p align="center">
  <a href="https://scholar.google.com/citations?user=UX26wSMAAAAJ&hl=en"><b>Zhengqiang Zhang</b></a><sup>1,2</sup> &nbsp;|&nbsp;
  <a href="https://scholar.google.com/citations?user=y5bqy0AAAAAJ&hl=en"><b>Qiaosi Yi</b></a><sup>1,2</sup> &nbsp;|&nbsp;
  <a href="https://scholar.google.com/citations?user=ZCDjTn8AAAAJ&hl=en"><b>Lingchen Sun</b></a><sup>1,2</sup> &nbsp;|&nbsp;
  <a href="https://scholar.google.com/citations?user=lueNzSgAAAAJ&hl=en"><b>Xiangtao Kong</b></a><sup>1,2</sup> &nbsp;|&nbsp;
  <a href="https://scholar.google.com/citations?user=A-U8zE8AAAAJ&hl=en"><b>Rongyuan Wu</b></a><sup>1,2</sup> &nbsp;|&nbsp;
  <a href="https://scholar.google.com/citations?user=tAK5l1IAAAAJ&hl=en"><b>Lei Zhang</b></a><sup>1,2,+</sup>
</p>

<p align="center"><sup>1</sup> The Hong Kong Polytechnic University &nbsp;&nbsp;·&nbsp;&nbsp; <sup>2</sup> OPPO Research Institute &nbsp;&nbsp;·&nbsp;&nbsp; <sup>+</sup> Corresponding author</p>

<p align="center">
  <img src="https://img.shields.io/badge/Preprint-2026-blue.svg" alt="Preprint">
  <a href="https://arxiv.org/abs/2612.03558"><img src="https://img.shields.io/badge/arXiv-2612.03558-b31b1b.svg" alt="arXiv"></a>
  <a href="https://github.com/PolyU-VCLab/CodeasAgent"><img src="https://img.shields.io/badge/PolyU--VCLab-GitHub-181717.svg" alt="PolyU-VCLab GitHub"></a>
  <a href="https://www.apache.org/licenses/LICENSE-2.0"><img src="https://img.shields.io/badge/License-Apache--2.0-blue.svg" alt="License"></a>
</p>

<p align="center"><img src="assets/fig1.png" width="100%"></p>

<p align="center"><sub><b>Figure 1.</b> (a) Existing T2I agents are hand-crafted tool chains: humans pick the tools and their interconnections. (b) <b>Code-as-Agent</b> evolves the agent program itself — a meta-agent diagnoses, revises and evaluates code — and the evolved program is frozen at deployment.</sub></p>

---

> **TL;DR** — Start from a three-line seed that only calls the image generator; a meta-agent rewrites it into a full T2I agent. The frozen program reaches the **best average rank (2.00)** among 12 methods across five benchmarks.

---

## 💡 Key Idea: T2I agents should be programs, not pipelines

Text-to-image agents are currently **hand-built pipelines**: an expert picks the tools (prompt rewriter, VLM verifier, image editor, retrieval module) and decides how they are wired. Every new capability needs a new manual design, and the resulting workflow can only express what its designer anticipated.

**Code-as-Agent removes the pipeline builder.** We represent the *entire* agent as one executable Python program with a fixed interface:

```python
def T2IAgent(prompt: str) -> Image:
    ...
    return img
```

---

## 📐 Method

<p align="center"><img src="assets/pipeline.png" width="100%"></p>

<p align="center"><sub><b>Figure 2.</b> The meta-agent evolution loop.</sub></p>

* **Diagnosis** — the current program generates images for the validation set; a VLM audits each image against a fixed 9-rule checklist (objects, counts, attributes, spatial relations, actions, part-whole relations, negation, text, visual defects) and the failures are aggregated into a report.
* **Revision** — one problem at a time: the meta-agent retrieves positive and negative precedents from an **evolution memory** and applies a single local code edit (insert / delete / replace).
* **Evaluation** — two gates, both must pass: targeted verification (is the reported defect fixed?) and a 2×2 paired comparison against the incumbent program, accepted iff `w > l + δ` (δ = 5).

---

## 📊 Results

One evolved agent per generator (`Qwen-Image-2.1`, `Gemini-3.1-Flash-Image`), with GPT-5.6-Sol as the LLM/VLM backend, evaluated on five benchmarks.

**Table 1 — Scores** (higher is better; <sub>🔴</sub> best · <sub>🔵</sub> second · <sub>🟢</sub> third)

| Method | GenAI-Bench ↑ | TIFA ↑ | CompBench ↑ | GenEval++ ↑ | Q-Image-Bench ↑ |
|:---|---:|---:|---:|---:|---:|
| Direct (Qwen) | 0.7617 | 0.8373 | 0.4452 | 34.64 | 53.03 |
| Direct (Gemini) | <sub>🔵</sub> 0.8696 | <sub>🔵</sub> 0.8850 | 0.5443 | 78.57 | <sub>🔵</sub> 59.91 |
| VisualPrompter | 0.7750 | 0.8614 | 0.5205 | 42.86 | 30.35 |
| T2I-Copilot | 0.8128 | 0.8681 | 0.5238 | 65.36 | 45.19 |
| Gen-Searcher | 0.7871 | 0.8567 | 0.4463 | 67.50 | 56.09 |
| OctoT2I | 0.7929 | 0.8768 | <sub>🔵</sub> 0.5725 | 52.14 | 42.65 |
| GEMS | 0.8243 | 0.8720 | 0.5571 | <sub>🟢</sub> 86.50 | 53.13 |
| Qwen-PE | 0.8551 | 0.8759 | 0.5519 | 72.50 | <sub>🟢</sub> 57.84 |
| GenClaw | <sub>🔴</sub> 0.8746 | 0.8779 | 0.5549 | <sub>🔴</sub> 92.86 | 57.47 |
| GEPA* | 0.8103 | 0.8690 | <sub>🔴</sub> 0.5849 | 66.43 | 43.14 |
| **Ours (Qwen)** | 0.8580 | <sub>🟢</sub> 0.8803 | 0.5525 | 75.71 | 54.81 |
| **Ours (Gemini)** | <sub>🟢</sub> 0.8646 | <sub>🔴</sub> 0.8863 | <sub>🟢</sub> 0.5576 | <sub>🔵</sub> 87.14 | <sub>🔴</sub> 60.03 |

**Table 2 — Ranks** (lower is better; same marks; **bold** = best per column; *CompBench* = T2I-CompBench, *Q-Image-Bench* = Qwen-Image-Bench)

| Method | GenAI-Bench ↓ | TIFA ↓ | CompBench ↓ | GenEval++ ↓ | Q-Image-Bench ↓ | Avg. Rank ↓ |
|:---|---:|---:|---:|---:|---:|---:|
| Direct (Qwen) | 12 | 12 | 12 | 12 | 8 | 11.20 |
| Direct (Gemini) | <sub>🔵</sub> 2 | <sub>🔵</sub> 2 | 8 | 4 | <sub>🔵</sub> 2 | <sub>🟢</sub> 3.60 |
| VisualPrompter | 11 | 10 | 10 | 11 | 12 | 10.80 |
| T2I-Copilot | 7 | 9 | 9 | 9 | 9 | 8.60 |
| Gen-Searcher | 10 | 11 | 11 | 7 | 5 | 8.80 |
| OctoT2I | 9 | 5 | <sub>🔵</sub> 2 | 10 | 11 | 7.40 |
| GEMS | 6 | 7 | 4 | <sub>🟢</sub> 3 | 7 | 5.40 |
| Qwen-PE | 5 | 6 | 7 | 6 | <sub>🟢</sub> 3 | 5.40 |
| GenClaw | <sub>🔴</sub> **1** | 4 | 5 | <sub>🔴</sub> **1** | 4 | <sub>🔵</sub> 3.00 |
| GEPA* | 8 | 8 | <sub>🔴</sub> **1** | 8 | 10 | 7.00 |
| **Ours (Qwen)** | 4 | <sub>🟢</sub> 3 | 6 | 5 | 6 | 4.80 |
| **Ours (Gemini)** | <sub>🟢</sub> 3 | <sub>🔴</sub> **1** | <sub>🟢</sub> 3 | <sub>🔵</sub> 2 | <sub>🔴</sub> **1** | <sub>🔴</sub> **2.00** |

<sub>*GEPA is a general-purpose evolutionary agent framework, applied here to refine text-to-image prompts. Average rank is taken over the per-benchmark ranks of all 12 methods.</sub>

**Ours (Gemini) has the best average rank (2.00)** and is the only method to reach the top 3 on all five benchmarks, whereas every hand-crafted agent wins at most two columns and falls back to 4th–5th elsewhere. With the generator held fixed, evolution improves Qwen-Image-2.1 on all five benchmarks (average rank 11.20 → 4.80), the largest gain being GenEval++ 34.64 → 75.71.

<p align="center"><img src="assets/hero.jpg" width="100%"></p>

<p align="center"><sub><b>Figure 3.</b> Images generated by the evolved Gemini agent.</sub></p>

---

## 📝 Citation

Paper: **arXiv:2612.03558** — <https://arxiv.org/abs/2612.03558>

```bibtex
@article{code_as_agent_2026,
  title   = {Code-as-Agent: A Meta-Agent Automatically Evolving T2I Agents as Executable Programs},
  author  = {Zhang, Zhengqiang and Yi, Qiaosi and Sun, Lingchen and
             Kong, Xiangtao and Wu, Rongyuan and Zhang, Lei},
  journal = {arXiv preprint arXiv:2612.03558},
  year    = {2026}
}
```

---

## ⚖️ License

Released under the **Apache License 2.0** — the `LICENSE` file is added together with the code. Benchmarks and generators used in this work keep their own licenses; please follow them when reproducing the numbers above.
