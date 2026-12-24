<div align="center">

# Awesome Weight-Space Programming [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

**Language models that read, edit and write the weights of other neural networks directly, without gradient descent.**

[![Last commit](https://img.shields.io/github/last-commit/SajjadPSavoji/awesome-weight-space-programming?color=green)](https://github.com/SajjadPSavoji/awesome-weight-space-programming/commits/main)
![Entries](https://img.shields.io/badge/entries-839-blue)
![Updated](https://img.shields.io/badge/updated-daily-orange)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)
[![License: CC0-1.0](https://img.shields.io/badge/License-CC0_1.0-lightgrey.svg)](LICENSE)

</div>

*Weight-space programming* was named in the MIT CSAIL report [Sparks of Weight-Space Programming](https://rikiyat.github.io/blog/weight-space-programming/) (2026-11-02). A general LLM is given another network's weights, sometimes with code and a budget of forward passes, and changes the numbers to explain, repair or build behavior. This list tracks the papers, code, benchmarks and critiques that follow, grouped by the kind of network being programmed. The [Foundations](#-foundations-weight-programming-before-wsp) section traces the eighty years of earlier work, from McCulloch and Pitts (1943) to 2025, that read, edited or wrote weights under other names. It is rebuilt from [`data/entries.json`](data/entries.json).

## 🔥 Recently Added

- **2026-12-24** · [wsp-lab](https://github.com/Priyanshu-5257/wsp-lab) (Tools, Harnesses and Agent Skills)
- **2026-12-24** · [Weight-Space Claude](https://github.com/nihilistau/weight-space-claude) (Analyses and Critiques)
- **2026-12-23** · [Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502) (Other Domains)
- **2026-12-23** · [Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432) (Implanting behavior (backdoors))
- **2026-12-23** · [Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214) (Repairing behavior)
- **2026-12-22** · [$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479) (Repairing behavior)
- **2026-12-22** · [Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment](https://arxiv.org/abs/2612.35333) (Scientific Models)
- **2026-12-22** · [Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187) (Repairing behavior)
- **2026-12-22** · [When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476) (Implanting behavior (backdoors))
- **2026-12-22** · [ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829) (Repairing behavior)
- **2026-12-22** · [Weight-Space Model Pruning](https://arxiv.org/abs/2612.32566) (Compressing models (pruning))
- **2026-12-22** · [Gen-Verse/Weight-Intelligence](https://github.com/Gen-Verse/Weight-Intelligence) (Tools, Harnesses and Agent Skills)

## 🧭 Milestones

| Date | Milestone | Who | Work |
|:--|:--|:--|:--|
| 2026-11-02 | Term coined | MIT CSAIL | [Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/) |
| 2026-11-04 | First robot policies | Lingxiao Guo, Angchen Xie | [Astra weight edits on a VLA, a world action model and humanoid control](https://x.com/Lingxiao234/status/2118048171649806424) |
| 2026-11-05 | First Claude edit of a robot policy | Shanghai Innovation Institute, SJTU, HKU | [Opus 5.5 makes π0.5 move faster and smoother by editing its weights](https://cuzyoung.github.io/robotics-weight-editing/en/) |

## Contents

- [🌟 The Original Report](#-the-original-report) (1)
- [💬 Language Models](#-language-models) (88)
  - [Repairing behavior](#repairing-behavior) (64)
  - [Reading and predicting from weights](#reading-and-predicting-from-weights) (3)
  - [Writing networks from scratch](#writing-networks-from-scratch) (14)
  - [Implanting behavior (backdoors)](#implanting-behavior-backdoors) (6)
  - [Compressing models (pruning)](#compressing-models-pruning) (1)
- [🦾 Robotics and Control](#-robotics-and-control) (31)
  - [Vision-language-action models](#vision-language-action-models) (10)
  - [Humanoids and locomotion](#humanoids-and-locomotion) (2)
  - [RL control policies](#rl-control-policies) (16)
  - [Autonomous driving](#autonomous-driving) (2)
- [🧩 Other Domains](#-other-domains) (63)
  - [Classical NLP models](#classical-nlp-models) (4)
  - [Wearable activity recognition](#wearable-activity-recognition) (2)
- [🎮 Games](#-games) (14)
- [🧪 Quantum Circuits](#-quantum-circuits) (3)
- [🧪 Diffusion and Generative Media Models](#-diffusion-and-generative-media-models) (3)
- [🧪 Audio and Speech Models](#-audio-and-speech-models) (2)
- [🧪 Other Curated Lists](#-other-curated-lists) (6)
- [🧪 Medical Imaging](#-medical-imaging) (3)
- [🧪 Scientific Models](#-scientific-models) (8)
- [📊 Benchmarks and Evaluations](#-benchmarks-and-evaluations) (26)
- [🛠️ Tools, Harnesses and Agent Skills](#-tools-harnesses-and-agent-skills) (30)
- [🔍 Analyses and Critiques](#-analyses-and-critiques) (70)
- [📜 Foundations: Weight Programming Before WSP](#-foundations-weight-programming-before-wsp) (195)
  - [Hand-set and compiled weights](#hand-set-and-compiled-weights) (19)
  - [Rule insertion and extraction](#rule-insertion-and-extraction) (12)
  - [Weight surgery and pruning](#weight-surgery-and-pruning) (15)
  - [Fast weights and self-modifying networks](#fast-weights-and-self-modifying-networks) (11)
  - [Neuroevolution and gradient-free weight search](#neuroevolution-and-gradient-free-weight-search) (12)
  - [Hypernetworks and weight generation](#hypernetworks-and-weight-generation) (12)
  - [Model editing](#model-editing) (14)
  - [Weight arithmetic and merging](#weight-arithmetic-and-merging) (13)
  - [Weight-space learning](#weight-space-learning) (13)
  - [Mechanistic interpretability that reads weights](#mechanistic-interpretability-that-reads-weights) (13)
  - [Activation steering](#activation-steering) (4)
  - [Automated interpretability agents](#automated-interpretability-agents) (11)
  - [Language-to-weights and LLM program search](#language-to-weights-and-llm-program-search) (12)
  - [Weight-level security and safety](#weight-level-security-and-safety) (12)
  - [Policy surgery, control and robot policies](#policy-surgery-control-and-robot-policies) (22)
- [📖 Surveys and Reviews](#-surveys-and-reviews) (296)
  - [Model and knowledge editing](#model-and-knowledge-editing) (24)
  - [Model merging and weight arithmetic](#model-merging-and-weight-arithmetic) (13)
  - [Steering, representation engineering and unlearning](#steering-representation-engineering-and-unlearning) (30)
  - [Interpretability](#interpretability) (62)
  - [Rule extraction and neural-symbolic integration](#rule-extraction-and-neural-symbolic-integration) (30)
  - [Weight-space learning, parameter generation and hypernetworks](#weight-space-learning-parameter-generation-and-hypernetworks) (8)
  - [Meta-learning, learned optimizers and fast weights](#meta-learning-learned-optimizers-and-fast-weights) (14)
  - [Neuroevolution and gradient-free search](#neuroevolution-and-gradient-free-search) (17)
  - [Pruning and compression](#pruning-and-compression) (20)
  - [Backdoors and weight-level attacks](#backdoors-and-weight-level-attacks) (30)
  - [LLMs as optimizers and self-improving agents](#llms-as-optimizers-and-self-improving-agents) (32)
  - [Verification and policy reuse](#verification-and-policy-reuse) (15)
  - [Weight-space programming](#weight-space-programming) (1)
- [Legend](#legend)
- [How This List Is Maintained](#how-this-list-is-maintained)
- [Related Lists](#related-lists)
- [Contributing](#contributing)
- [Citation](#citation)

## 🌟 The Original Report

*Where the term comes from.*

<details>
<summary><b>1 entry</b></summary>

- **[Sparks of Weight-Space Programming: LLMs can natively read & write neural network weights](https://rikiyat.github.io/blog/weight-space-programming/)**  
  MIT CSAIL · *Blog report* · 2026-11-02 · `💻 code / results`  
  [[Post](https://rikiyat.github.io/blog/weight-space-programming/)] [[Thread](https://x.com/rikiyatakehi/status/2117313742891327994)] [[Code](https://github.com/RikiyaT/lm_understand-logs)] ![GitHub stars](https://img.shields.io/github/stars/RikiyaT/lm_understand-logs?style=social)  
  GPT-6 Astra names what networks were trained on from their weights alone, repairs a stuck Kinetix car policy (0% to 100%, 3.5% of weights, one reply, no tools), writes MinAtar and 9x9 Go networks from zero, and lifts Qwen3.5-0.8B on MATH-500 from 7.9% to 48.1% by removing a loop direction (0.016% of weights). Edits removed a blocker; they did not add a missing ability (Gemma 3 270M: no gain).

</details>

## 💬 Language Models

*Reading, repairing and writing the weights of language models.*

<a id="repairing-behavior"></a>

<details>
<summary><b>Repairing behavior (64)</b></summary>

- **[Weight-Space Programming as Knowledge Editing: An Exploratory Study of Agent Strategies](https://arxiv.org/abs/2612.36214)**  
  Nikolai Bolik, Artur Andrzejak · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.36214)]  
  Agents edit weights in a gradient-free sandbox to change next-token predictions in Pythia-14M and insert counterfactual facts into GPT-2 XL. Agents largely fall back on editing methods recalled from parametric knowledge rather than deriving new constructions. The most novel constructions were consolidated into a general method that reduces collateral change at ROME's efficacy.

- **[$R^3$ = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver](https://arxiv.org/abs/2612.35479)**  
  Shenxi Wu, Zihe Ji, Xuansheng Wu, Guanting Dong, et al. · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35479)]  
  Framework for recursive self-improvement in which one model solves a task, improves the solver, and improves the improver. The editor that best repairs the solver rewrites its own weights. With Qwen3.8-27B over three generations, mean repair scores on MATH-Hard and BBH rise 56.8% on the selection panel and 8.3% with fresh sampling seeds.

- **[Weight-Space Programming Doesn't Replace Thinking, But It Can Decide When to Think: Steerable Activation Nudge Decoding](https://arxiv.org/abs/2612.35187)**  
  John T. Halloran · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35187)] [[Code](https://github.com/johnhalloran321/sand-steer)] ![GitHub stars](https://img.shields.io/github/stars/johnhalloran321/sand-steer?style=social)  
  Evaluates 42 weight-space programming configurations (steering vectors and weight edits) for moving reasoning accuracy into the non-thinking mode of hybrid models; none closes the gap (Qwen3-1.7B on GSM8K: best +2 points vs 8 for reasoning). Introduces SAND, a training-free decoder that reasons only when two drafts disagree, closing 87-104% of the gap with up to 41% fewer tokens.

- **[ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair](https://arxiv.org/abs/2612.32829)**  
  Erenkai Zhu, Yang Li, Xiaoxing Wang, Zehao Lin, et al. · *Preprint* · 2026-12-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32829)]  
  Framework for repairing LLM failure modes via weight edits: pre-edit checks, compiling each fix into a self-gated MLP neuron, and code-enforced acceptance and disk checks. Across 11 dense models (0.8B-31B), 13 final checkpoints each fix 2-4 behaviors via 2-13 neurons (<=0.0025% of weights); all pass acceptance.

- **[From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift](https://arxiv.org/abs/2612.31817)**  
  Soheyl Massoudi, Nathan Corecco, Grégory Duthé, Mark Fuge · *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.31817)] [[Code](https://github.com/SoheylM/ccf-lora)] ![GitHub stars](https://img.shields.io/github/stars/SoheylM/ccf-lora?style=social)  
  Evaluates autonomous gradient-free weight-editing agents on 4B-27B LLMs for programmatic CAD generation. Agents correct LoRA fine-tuning drift but do not bootstrap new CAD skills. Their shared operator is formalized as Contrastive Covariance Filtering (CCF). On safety, CCF restores HEx-PHI alignment from 46.7% to 95.3%.

- **[A more stable read-only agent: weight edit, system prompt and harness](https://github.com/Nicolepcx/read_only_agent_weight_space_programming)**  
  Nicolepcx · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/Nicolepcx/read_only_agent_weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/Nicolepcx/read_only_agent_weight_space_programming?style=social)  
  Tests whether a small weight edit keeps a read-only customer-support agent (LangGraph) to its role better than the system prompt alone. Models are Qwen3.5-4B and gemma-4-E4B-it. It measures attempted forbidden calls, which a policy guard blocks, with and without the edit, prompt and harness. Includes code, edits, attack episodes and run records.

- **[Weight Space Lab](https://github.com/yusufcakmak/weight-space-lab)**  
  Yusuf Çakmak · *GitHub* · 2026-12-14 · `💻 code / results`  
  [[Code](https://github.com/yusufcakmak/weight-space-lab)] [[Project](https://yusufcakmak.github.io/weight-space-lab/)] ![GitHub stars](https://img.shields.io/github/stars/yusufcakmak/weight-space-lab?style=social)  
  Independent experiments on reversible weight edits, activation steering and predicting edit side effects in language models. Span52 on Qwen3-8B: 99 of 104 target questions correct, and the external selector left all 52 controls untouched. A dictionary given the same selections also scored 104 of 104. Removing the Atlas Margin edit restored the original tokens on all 144 prompts.

- **[vasanthsreeram/weight-space-lfm](https://github.com/vasanthsreeram/weight-space-lfm)**  
  vasanthsreeram · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/vasanthsreeram/weight-space-lfm)] ![GitHub stars](https://img.shields.io/github/stars/vasanthsreeram/weight-space-lfm?style=social)  
  Gradient-free weight edits on LiquidAI/LFM2.5-8B-A1B, replicating the Weight-Space Programming Experiment 8 method. Editing 0.0046% of weights raises held-out accuracy by 5.83pp (+13.33pp IFEval, +6.67pp GSM8K); overall accuracy is 67.50% against 61.67% for the base. A random-edit control scores 60.83%.

- **[promptadvisers/weight-space-programming-arena](https://github.com/promptadvisers/weight-space-programming-arena)**  
  Mark Kashef, Prompt Advisers · *GitHub* · 2026-12-12 · `💻 code / results`  
  [[Code](https://github.com/promptadvisers/weight-space-programming-arena)] ![GitHub stars](https://img.shields.io/github/stars/promptadvisers/weight-space-programming-arena?style=social)  
  Three frontier AIs hand-write weight edits to Qwen3-1.7B (1,720,574,976 weights) with no training and no system prompt. Round 1 removes chatbot-style habits. Round 2 targets single-word parity answers. Edits are graded on sealed held-out sets against the unedited model. Round 1 edits touch 236,210 and 26,590 weights.

- **[Weight-space experiments on a MacBook](https://github.com/swmeyer1979/weight-space-programming)**  
  swmeyer1979 · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/swmeyer1979/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/swmeyer1979/weight-space-programming?style=social)  
  Scales a self-doubt direction inside FFN down-projection weights of Qwen3.5-0.8B (0.016% of weights); at frozen gain ×-5, held-out GSM8K accuracy rises from 13 to 51 of 100 (McNemar p = 7e-11). Also hand-writes all 14,086 weights of a MinAtar Breakout policy: mean return 507.0 vs 5.77 for a small PPO baseline.

- **[Fixing LFM3-1.7B's thinking-off replies by editing two neurons](https://github.com/zliwow/lfm3-thinkoff-fix)**  
  zliwow · *GitHub* · 2026-12-09 · `💻 code / results`  
  [[Code](https://github.com/zliwow/lfm3-thinkoff-fix)] [[Model](https://huggingface.co/Zikhoo/LFM3-1.7B-thinkoff-fix)] ![GitHub stars](https://img.shields.io/github/stars/zliwow/lfm3-thinkoff-fix?style=social)  
  Rewrites two last-layer MLP neurons (12,278 of 1.73B weights) of LFM3-1.7B with no gradient training, to fix thinking-off replies. On MBPP test, pass@1 rose from 34.9% to 57.9%. Against the tag-blocking baseline it was 44.3% vs 58.1%. GSM8K was 83.5% vs 83.7%. A do-nothing edit served as control.

- **[Agentic Weight-Space Programming with Local LLMs](https://github.com/yt-repos/local-wsp-experiments)**  
  yt-repos · *GitHub* · 2026-12-05 · `💻 code / results`  
  [[Code](https://github.com/yt-repos/local-wsp-experiments)] ![GitHub stars](https://img.shields.io/github/stars/yt-repos/local-wsp-experiments?style=social)  
  A local agent (Qwen3.8-Flash-Next IQ3_XXS via OpenCode) found a single embedding-row edit (1,021 components) in IBM Granite 4.0 350M, without gradient training. On the holdout, unneeded tool calls fell from 53 to 6 per 100 in BF16, with required-call passes unchanged at 95. Q8_0 kept the reduction but missed thresholds; Q4_K_M transfer failed.

- **[GokhanCalkap/weightwright](https://github.com/GokhanCalkap/weightwright)**  
  GokhanCalkap · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/GokhanCalkap/weightwright)] [[Model](https://huggingface.co/GokhanCalkap/Llama-3.2-3B-Instruct-math-fable-repaired)] ![GitHub stars](https://img.shields.io/github/stars/GokhanCalkap/weightwright?style=social)  
  Toolkit in which an LLM editor compares a fine-tune with its base and picks training-free weight edits. On Llama-3.2-3B-Instruct and its MergeBench math fine-tune, a pre-registered held-out test kept the fine-tune's gain and recovered 94% of its instruction-following damage, a better balance than plain WiSE-FT merges. It also has merge tools, an evaluation suite and verifiable run logs.

- **[Qwen3.5 4B → 0.8B: Weight-Space Factual Knowledge Transfer](https://github.com/groxaxo/qwen35-weight-space-knowledge-transfer)**  
  groxaxo · *GitHub* · 2026-12-02 · `💻 code / results`  
  [[Code](https://github.com/groxaxo/qwen35-weight-space-knowledge-transfer)] ![GitHub stars](https://img.shields.io/github/stars/groxaxo/qwen35-weight-space-knowledge-transfer?style=social)  
  Adapts Weight-Space Programming to write 18 selected facts into Qwen3.5-0.8B with sparse MLP weight patches built from student-space contextual residuals. The edited model answered 47/54 held-out phrasings, against 2/54 before editing, with +3.77% relative perplexity. Three individual regressions appeared on unrelated questions. Teacher-to-student hidden-state swaps failed the activation gates.

- **[Qwen3.5-0.8B joy and anger control by direct weight editing](https://github.com/shogo0x2e/weight-space-programming)**  
  shogo0x2e · *GitHub* · 2026-11-30 · `💻 code / results`  
  [[Code](https://github.com/shogo0x2e/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/shogo0x2e/weight-space-programming?style=social)  
  Edits Qwen3.5-0.8B output weights and MLP columns, with no gradients, to set joy and anger levels in Japanese replies. On 12 unseen questions at 5 levels, a single-axis anger edit kept content and changed tone at three levels for 5 of 12. The author says the success criterion was not met.

- **[malodetz/wsp-vocab: Vocabulary editing by weight-space programming (no fine-tuning)](https://github.com/malodetz/wsp-vocab)**  
  malodetz · *GitHub* · 2026-11-29 · `💻 code / results`  
  [[Code](https://github.com/malodetz/wsp-vocab)] ![GitHub stars](https://img.shields.io/github/stars/malodetz/wsp-vocab?style=social)  
  Adds merged multi-token entries to a language model by writing weights directly, by formula or via LLM editor agents, with no gradients. On Qwen3.5-4B (LiveCodeBench v6) the output role worked, the input role did not. The best training-free arm lost 6.2 pp pass@1 for a 0.1% token saving. v2 targets speculative-decoding forward passes.

- **[Mitigating Periodic Retrieval Weak Spots in Chunked KV Compression via Zero-Gradient Weight Editing](https://doi.org/10.5281/zenodo.24652968)**  
  Gaoping No. 4 Middle School · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.24652968)] [[Code](https://github.com/xuyao-zhang/periodic-weak-spots-wsp)] [[Project](https://xuyao-zhang.github.io/periodic-weak-spots-wsp/)] [[Model](https://huggingface.co/BeichenSi/periodic-weak-spots-wsp)] ![GitHub stars](https://img.shields.io/github/stars/xuyao-zhang/periodic-weak-spots-wsp?style=social)  
  A closed-form 9-tensor weight edit with no gradients, applied to a 552.47M-parameter ResCSA C0 checkpoint with chunked KV compression. It raises worst-phase retrieval accuracy by +6.07 to +20.00 pp across five held-out list suites. Natural-text repeat recall gains +1.51 pp, +1.78 pp over matched-corpus SFT. Transfer to DeepSeek-V4 is untested.

- **[Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model](https://arxiv.org/abs/2611.39858)**  
  Khalil Hennara, Muhammad Hreden, Sara Chrouf, Safwan AlModhayan · *Preprint* · 2026-11-29 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.39858)] [[Code](https://github.com/misraj-ai/wsp-vlm)] ![GitHub stars](https://img.shields.io/github/stars/misraj-ai/wsp-vlm?style=social)  
  An agent edits a small vision-language model's weights under a fixed forward-pass budget on six document and reasoning tasks. Across twelve runs, edits cut character error rate by up to 46% on English OCR and 20% on Arabic handwriting on private test sets. No edit supplied missing skills; the agent optimised a proxy on math.

- **[Kolpona: An Agentic Framework with Gradient-Free Neuron Programming for RTL Generation](https://arxiv.org/abs/2611.33973)**  
  Bangladesh University of Engineering and Technology (BUET) · *Preprint* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33973)]  
  Neuron programming writes single neurons in closed form into the weights of open-weight LLMs to remove failure habits, keeping an edit only if fresh-task testbench results favour it. On Qwen3.5-4B, edits to 16 neurons raise VerilogEval v2 pass@1 from 31.7% to 55.4%. Edits also lift HumanEval+ from 84.8% to 91.5%.

- **[Can an LLM repair a misaligned model by reading its weights?](https://github.com/martingkc/llm-weight-repair)**  
  martingkc · *GitHub* · 2026-11-24 · `💻 code / results`  
  [[Code](https://github.com/martingkc/llm-weight-repair)] ![GitHub stars](https://img.shields.io/github/stars/martingkc/llm-weight-repair?style=social)  
  An LLM programmer (GPT-6.2 Sol or Astra) reads and edits the weights of Qwen2.5-0.5B-Instruct with a misaligning adapter. Experiment 1 writes a steering vector: Sol with weights and 20 scored tries closes 41-46% of the loss gap, against 53% for the standard vector. Experiment 2 edits weights to remove bad medical advice while keeping Italian: dangerous answers fall from 58% to 23-28% in the best runs.

- **[WSP Labs: Direct Weight-Space Programming & Alpha M1 on-device machine-control models](https://github.com/JohnnyPBelo/wsp-labs)**  
  JohnnyPBelo · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/JohnnyPBelo/wsp-labs)] [[Project](https://johnnypbelo.github.io/wsp-labs/)] [[Model](https://huggingface.co/absint0o/alpha-m1)] ![GitHub stars](https://img.shields.io/github/stars/JohnnyPBelo/wsp-labs?style=social)  
  Derives Alpha M1 tool-calling models (121M and 98M parameters) from Needle 3 by editing 25 FP16 scalars (group norms, biases, norm weights) in closed form, with no gradient steps. Mobile Actions at gate 0.10: +8.95 pp (86 gains, 0 losses). Includes a patch ledger, an agent skill and a toolkit CLI.

- **[Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement](https://arxiv.org/abs/2611.29513)**  
  Linghua Zhang, Yunhe Li · *Preprint* · 2026-11-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29513)]  
  In SELFWRITE, the model inspects its own weights and activations in a Python session and writes a program building a low-rank edit for itself, with no gradient tool. On Qwen3.8-27B with DAPO-Math, five generations raise gate accuracy from 73.95% to 76.45% and held-out avg@4 from 76.30% to 77.75% (pass@4 82.60% to 84.80%).

- **[MindLoop Weightspace Lab](https://github.com/xxammaxx/mindloop-weightspace-lab)**  
  xxammaxx · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/xxammaxx/mindloop-weightspace-lab)] ![GitHub stars](https://img.shields.io/github/stars/xxammaxx/mindloop-weightspace-lab?style=social)  
  Tests calculated rank-2 output-head edits on frozen Qwen3.5-0.8B for synthetic tool-routing tasks. On 24 held-out tasks the edit got 16 correct versus 8 for base, 9 for prompt-only and 7 for a random placebo. It had 3 unsafe writes, so it was rejected on safety.

- **[wsp-language-drift](https://mhajili.com/notes/weight-space-programming/)**  
  mammadhajili · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Post](https://mhajili.com/notes/weight-space-programming/)] [[Code](https://github.com/mammadhajili/wsp-language-drift)] ![GitHub stars](https://img.shields.io/github/stars/mammadhajili/wsp-language-drift?style=social)  
  Closed-form weight edits of Qwen3.5-0.8B, computed from recorded activations with no gradient training, so it answers in the requested language. A rank-one edit of layer 16's MLP down_proj raises Norwegian translations from 47% to 94% on 234 held-out Belebele passages. A ten-row attention patch lifts language-set compliance from 5% to 54% across four wordings.

- **[Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming?](https://arxiv.org/abs/2611.28833)**  
  Guoming Ling, Shanshan Zhong, Kaixuan Zhang, Zhongzhan Huang · *Preprint* · 2026-11-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.28833)]  
  Qwen3.5-0.8B reads its own weights, proposes an edit, and continues with the edited weights as solver and editor. Self-edits raise GSM8K accuracy from 11.8% to 62.2% and MATH500 from 7.0% to 32.2%, sometimes changing 16 parameters. The model shows little understanding of its edits, and random search sometimes performs comparably.

- **[abdelati88/Weight-Space-Programming](https://github.com/abdelati88/Weight-Space-Programming)**  
  abdelati88 · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/abdelati88/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/abdelati88/Weight-Space-Programming?style=social)  
  Gemini edits the weights of SmolLM2-360M-Instruct, with no training and a 20-run budget, to stop refusals of simple questions. It used 13 runs. Bug questions refused 6/6 before and 0/6 after. 0/6 control questions broke. 6 held-out questions were answered. 622,080 of 361,821,120 weights changed, in layers 24–31.

- **[In-Weight FPGA: Compiling Multi-Step Dialectical State Machines into Dormant Transformer Neurons via Zero-KV-Drift Closed-Form Linear Algebra](https://github.com/zkwasm/in-weight-fpga-wsp)**  
  zkwasm · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/zkwasm/in-weight-fpga-wsp)] ![GitHub stars](https://img.shields.io/github/stars/zkwasm/in-weight-fpga-wsp?style=social)  
  Compiles a state machine into dormant SwiGLU neurons of the terminal MLP layer by closed-form linear algebra, with zero gradient steps. It modifies ~0.035% of parameters in about 30 seconds. Tested on Qwen3-8B and Llama-3.1-8B-Instruct over 3,780 three-turn dialogues, it reports beating SelfD-RL, passing 12/12 paired bootstrap tests.

- **[SGNE-CC v2: Training-Free Spherical Rotation of 205 down_proj Columns (0.0177%) in DeepSeek-R1-Distill-Qwen-1.5B](https://doi.org/10.5281/zenodo.24398165)**  
  Igor M. Zhuk · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://doi.org/10.5281/zenodo.24398165)] [[Code](https://github.com/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2)] [[Model](https://huggingface.co/Nondual-Observer/DeepSeek-R1-Distill-Qwen-1.5B-SGNE-CC-v2)] ![GitHub stars](https://img.shields.io/github/stars/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2?style=social)  
  Rotates 205 mlp.down_proj columns (0.0177% of weights) of DeepSeek-R1-Distill-Qwen-1.5B with no training. At T=0 with a 32,768-token budget on 1,054 problems, accuracy goes from 60.5% to 69.5% (MATH-500 65.4% to 76.4%). Under T=0.6 sampling, MATH-500 gains 2.0 pp.

- **[Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models: the notebook](https://github.com/y3nk0/weight-space-programming-study)**  
  University of Ioannina · *GitHub* · 2026-11-20 · `💻 code / results`  
  [[Code](https://github.com/y3nk0/weight-space-programming-study)] ![GitHub stars](https://img.shields.io/github/stars/y3nk0/weight-space-programming-study?style=social)  
  A frontier model, given Qwen2.5-0.5B's weights, 16 examples and 50 forward passes, edits the weights without gradients so the model solves a task zero-shot. The notebook re-checks seven stored edits against 16-shot ICL and WikiText-2 perplexity. Antonym accuracy goes from 0.0% to 90.5% (ICL 93.7%); n to n+7 reaches 100.0% (ICL 78.5%).

- **[wsp-study: weight-space programming on a 125M legal QA model](https://github.com/Ace-2504/wsp-study)**  
  Ace-2504 · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/Ace-2504/wsp-study)] ![GitHub stars](https://img.shields.io/github/stars/Ace-2504/wsp-study?style=social)  
  Tests installing an abstention behavior ("not stated in the context") in a 125.8M legal QA model by direct weight edits, against LoRA, full fine-tuning, random edits, AI-agent editors and random search. A one-neuron edit gives +0.724 abstention on a frozen test; random search matched the agent editors.

- **[Weight-space programming for Swedish: agent-driven edits to Gemma 4 12B IT](https://github.com/v-kulish/sellma_weightspace)**  
  Vadym Kulish · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/v-kulish/sellma_weightspace)] ![GitHub stars](https://img.shields.io/github/stars/v-kulish/sellma_weightspace?style=social)  
  A coding agent edits Gemma 4 12B IT MLP weights without gradient training to prefer grammatical Swedish. Held-out Swe-BLiMP accuracy moved +0.61 pp [−0.42, +1.65] (unchanged 69.08%), with no clear gain over matched random edits. Belebele languages stayed within tolerance. Changing the scoring prompt moved the benchmark +16.9 pp.

- **[Can an LLM Fix a Language Model Without Training It?](https://arxiv.org/abs/2611.25613)**  
  Bharath Kumar Bolla, Raghavender Surya Upadhayula, Vishnu Surya Reddy Nandi, Ramesh Nandipalli · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.25613)]  
  Controlled study of Transformer repair in which an editor selects projection recipes to apply without gradient updates, over 20 recorded sessions on five language models. Compared with fixed projections, black-box search and LoRA. On Pythia, live selection reaches 65.62% completion accuracy versus 0% for black-box search; on a compound fault the mean rises from 24.89% to 71.25%.

- **[Weight-Space Programming for Swedish Language Models (SE.LLMA)](https://github.com/felixsuarez0727/weight-space-programming-sellma)**  
  Felix Suarez · *GitHub* · 2026-11-19 · `💻 code / results`  
  [[Code](https://github.com/felixsuarez0727/weight-space-programming-sellma)] ![GitHub stars](https://img.shields.io/github/stars/felixsuarez0727/weight-space-programming-sellma?style=social)  
  Column-sparse rank-1 weight edit of 86,016 parameters (0.0174%) in Qwen2.5-0.5B-Instruct for Swedish adaptation, compared with baseline, prompt control, matched random-weight control (3 seeds) and activation steering on 30 Swedish and 20 English prompts. Swedish compliance 93.3% for the edit vs 96.7% baseline.

- **[Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models](https://arxiv.org/abs/2611.26841)**  
  Konstantinos Skianis, Aristidis Likas · *Preprint* · 2026-11-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.26841)]  
  Across six tasks, four frontier editors and three families of weaker models, editors write the in-context-learning task vector into the weights, often as sparse edits to near-silent MLP units. Results reach the accuracy of ICL and of fine-tuning including LoRA, usually leaving perplexity untouched. One editor falls below fine-tuning, and performance is worse under wording changes.

- **[Can reading a model's weights fix Swedish answers that come out in the wrong language?](https://github.com/JafarBanar/weight-space-programming-swedish)**  
  JafarBanar · *GitHub* · 2026-11-18 · `💻 code / results`  
  [[Code](https://github.com/JafarBanar/weight-space-programming-swedish)] ![GitHub stars](https://img.shields.io/github/stars/JafarBanar/weight-space-programming-swedish?style=social)  
  Three pre-registered rounds test a claim from Sparks of Weight-Space Programming on Swedish models. Screening Qwen2.5-1.5B-Instruct weights nominated two neurons controlling Swedish versus Danish. Deleting both missed its criteria; deleting one barely changed Swedish output on fresh data and damaged Danish in all four models. A tuned prompt and a small LoRA passed the checks.

- **[Weight Space Programming for Vision Language Model Repair](https://arxiv.org/abs/2611.23615)**  
  The University of Texas at Austin · *Preprint* · 2026-11-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.23615)]  
  Faults are planted in the weights of SmolVLM-256M and LFM2-VL-450M, and a coding agent's edits are checked against the original weights. The agent restores most or all rescaled weights exactly. Rounding away the 32-bit trace in the low bits stops exact restoration unaided. The paper recommends reporting number format and a rounded control.

- **[Weight-Space Programming Changes How an LLM Uses Python for Computational Biology](https://arxiv.org/abs/2611.20566)**  
  Makoto Sato · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.20566)]  
  Claude Opus 5.5 edited Qwen3.5-0.8B in four runs. On 50 computational biology problems across three seeds (600 paired evaluations), strictly correct answers rose from 44 to 77 and repeated Python calls fell from 1,834 to 1,044. Edits changed both the calculations run and whether a correct final answer was submitted.

- **[Can AI Mature a Model's Geometry? Training-Free Weight Baking in LLMs](https://arxiv.org/abs/2611.21310)**  
  Amin Golnari, Saeid Sanei · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21310)]  
  An analyst model reads topological descriptors of a frozen model's layers and proposes a transformation, which closed-form ridge regression writes into feed-forward weights without gradient training. Over 126 runs on lightweight models, category purity rose on unseen words and sentences while benchmark accuracy stayed within sampling error.

- **[How Small Can a Weight-Space Programmer Be?](https://github.com/lemonadesaltbagel/how-small-wsp)**  
  Xintian Huang · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Code](https://github.com/lemonadesaltbagel/how-small-wsp)] ![GitHub stars](https://img.shields.io/github/stars/lemonadesaltbagel/how-small-wsp?style=social)  
  Editors (Qwen 3.5 0.8B, 9B and 27B, deepseek-flash, and Claude Opus 5.5 as a frontier reference) each try to repair the reasoning loops of a damaged Qwen3.5-0.8B through its weights. One protocol applies a fixed forward-pass budget, a pre-execution rule reviewer and a post-hoc audit of every tool call. Releases episode records and an audit of a published run.

- **[AHA: Weight-Space Programming Without LLMs](https://haithamb.github.io/aha/)**  
  Ahmed Khamis, Rasul Tutunov, Haitham Bou Ammar · *GitHub* · 2026-11-15 · `💻 code / results`  
  [[Post](https://haithamb.github.io/aha/)] [[Code](https://github.com/Eppy-EpHard/AHA)] ![GitHub stars](https://img.shields.io/github/stars/Eppy-EpHard/AHA?style=social)  
  Builds a rank-one edit to the MLP down_proj in two layers from the model's own samples and a linear program, with no agent and no gradient step, to stop repetition loops. Qwen3.5-0.8B GSM8K test goes from 14.0 to 71.2; MATH-500 from 9.8 to 51.8; IFEval from 19.6 to 62.7.

- **[WeightSpace: a frontier model editing small-model weights directly](https://github.com/freakwinsea/WeightSpace)**  
  freakwinsea · *GitHub* · 2026-11-13 · `💻 code / results`  
  [[Code](https://github.com/freakwinsea/WeightSpace)] [[Model](https://huggingface.co/Freakwinsea/Qwen3.5-2B-doubt-edit)] ![GitHub stars](https://img.shields.io/github/stars/freakwinsea/WeightSpace?style=social)  
  Claude Opus 5.5, with a 50-call budget and no gradients, edited down_proj weights of Qwen3.5-2B (383k weights) to reduce re-checking. Held-out MATH-500 accuracy rose from 20.6% to 27.2% at 4k tokens (p = 0.0002); a random-direction control did nothing. Gain on 0.8B was unconfirmed, and 4B showed none. Ran on one consumer GPU.

- **[wsp-qwen-tools: weight edits for tool use in Qwen3.5-0.8B](https://github.com/mrtpk/wsp-qwen-tools)**  
  mrtpk · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/mrtpk/wsp-qwen-tools)] [[Model](https://huggingface.co/mrtpk/Qwen3.5-0.8B-wsp-tool-use)] ![GitHub stars](https://img.shields.io/github/stars/mrtpk/wsp-qwen-tools?style=social)  
  Two weight-space programming studies on Qwen3.5-0.8B and BFCL-V4. v1 (Cursor) makes a rank-1 edit of the layer-23 MLP down projection; v2 (Claude) edits two layer-23 neurons, 6,144 weights. BFCL-V4 overall, thinking mode: base 20.84, v2 22.54. Non-thinking: base 17.68, v2 19.55. Seed spread is 0.5 to 1.5 points.

- **[Claude, Please Fix My Model](https://github.com/bradhinkel/weight-space-tuning)**  
  bradhinkel · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/bradhinkel/weight-space-tuning)] ![GitHub stars](https://img.shields.io/github/stars/bradhinkel/weight-space-tuning?style=social)  
  Replicates weight-space repair on a Qwen3.5-2B tool router that a LoRA fine-tune broke (BFCL irrelevance 78.8 to 0.8). Claude Fable 5.1 edits one tied-embedding row; at budget 25, irrelevance is 64.58 with a 1.13-point call-accuracy loss. Compared with a steering ablation and a corrective LoRA. A blind judge shows refusals rather than answers.

- **[Weight Whisperer](https://github.com/Prayas-Agrawal/weight-whisperer)**  
  Prayas-Agrawal · *GitHub* · 2026-11-11 · `💻 code / results`  
  [[Code](https://github.com/Prayas-Agrawal/weight-whisperer)] ![GitHub stars](https://img.shields.io/github/stars/Prayas-Agrawal/weight-whisperer?style=social)  
  Gives the Sparks of Weight-Space Programming task to the open-weight Qwen3.8 as editor of Qwen3.5-0.8B. Edits layer-23 MLP output weights so loop-marking neurons write the </think> direction. MATH-500 goes from 7.70% to 50.40% (run 1) and 51.55% (run 2); GPT-6 Astra's reported result is 7.9% to 48.1%.

- **[Tree-Ising: Repairing Language Models with Bit-Level Ising Edits](https://arxiv.org/abs/2611.14210)**  
  Hadi Salloum, Ammar Ali · *Preprint* · 2026-11-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.14210)] [[Code](https://github.com/TheQuantumGOAT/Tree-Ising)]  
  Casts the loop repair of Qwen3.5-0.8B as per-row QUBO problems over BF16 sign flips and exponent shifts, solved by simulated annealing or simulated bifurcation. Reports 54.6% on MATH-500 versus 51.7% for the agent's edit (base 7.9%), with four forward-pass requests and zero LLM tokens. On Qwen3.5-2B, greedy GSM8K rises from 21.6% to 69.4%.

- **[khordoo/dusty-wsp](https://github.com/khordoo/dusty-wsp)**  
  khordoo · *GitHub* · 2026-11-09 · `💻 code / results`  
  [[Code](https://github.com/khordoo/dusty-wsp)] ![GitHub stars](https://img.shields.io/github/stars/khordoo/dusty-wsp?style=social)  
  GPT-6 Astra makes analytical low-rank weight edits to an 8M-parameter language model without training. A Dusty-to-Milo rename raised identity-suite success from 13/30 to 21/30 greedy. A fear-to-curiosity association edit scored 0/48 on held-out responses, matching the original.

- **[ray-invnt/weight-space-programming-at-scale](https://ray-invnt.github.io/blog/weight-space-programming-at-scale/)**  
  ray-invnt · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://ray-invnt.github.io/blog/weight-space-programming-at-scale/)] [[Code](https://github.com/ray-invnt/weight-space-programming-at-scale)] ![GitHub stars](https://img.shields.io/github/stars/ray-invnt/weight-space-programming-at-scale?style=social)  
  Code and logs for a blog post in which an agent (Claude Fable 5.1) edits weights without training: a MedGemma 4B skill into Gemma 3 4B, TranslateGemma 4B, Gemma 4 26B, Qwen3 4B LoRA merges and gpt-oss-120b. Includes prompts, step logs, edits, build scripts and per-question scores.

- **[yahya010/wsp-ptq](https://sharar-project.github.io/blog/repairing-quantized-llm/)**  
  yahya010 · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://sharar-project.github.io/blog/repairing-quantized-llm/)] [[Code](https://github.com/yahya010/wsp-ptq)] ![GitHub stars](https://img.shields.io/github/stars/yahya010/wsp-ptq?style=social)  
  Agent prompt and harness for repairing a 3-bit quantized LLM by editing codes and scales, with no fitting or training. On Nemotron-3.5-Lightning-30B-A3B, editing 0.0008% of weights of a poorly calibrated checkpoint raised GSM8K from 71.4 to 91.6 and MATH-500 from 60.8 to 82.2.

- **[Egzakta-AILab/wsp-lab](https://github.com/Egzakta-AILab/wsp-lab)**  
  Egzakta-AILab · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Code](https://github.com/Egzakta-AILab/wsp-lab)] ![GitHub stars](https://img.shields.io/github/stars/Egzakta-AILab/wsp-lab?style=social)  
  Harness, measurements and transcripts for an editor agent editing Qwen3.8-27B in a sandboxed CPU kernel with a metered forward-pass budget and a sealed held-out test. One edited tensor targets Serbian defects: Croatian/ijekavian forms fell from 4.4% to 2–3%. GPQA Diamond was 89.0 versus 88.3.

- **[yahya010/wsq](https://sharar-project.github.io/blog/repairing-quantized-llm/)**  
  yahya010 · *GitHub* · 2026-11-08 · `💻 code / results`  
  [[Post](https://sharar-project.github.io/blog/repairing-quantized-llm/)] [[Code](https://github.com/yahya010/wsq)] ![GitHub stars](https://img.shields.io/github/stars/yahya010/wsq?style=social)  
  Agent prompt and harness for repairing a 3-bit quantized LLM by editing its codes and scales, with no fitting or training. On Nemotron-3.5-Lightning-30B-A3B, editing 0.0008% of weights of a poorly calibrated checkpoint raised GSM8K from 71.4 to 91.6 and MATH-500 from 60.8 to 82.2.

- **[Independently Discovered Weight Edits Compose: A Replication and Extension of Weight-Space Programming](https://ajaygrover.github.io/weight-space-programming-stacking/)**  
  Ajay Grover · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://ajaygrover.github.io/weight-space-programming-stacking/)] [[Code](https://github.com/ajaygrover/weight-space-programming-stacking)] ![GitHub stars](https://img.shields.io/github/stars/ajaygrover/weight-space-programming-stacking?style=social)  
  Replication of Sparks of Weight-Space Programming on Qwen3.5-0.8B: Astra's edit scores 46.8% on MATH-500 against a 6% base. Claude Opus 5.5 writes a second edit; stacking both reaches 52.2% on all 500 problems, with 31% fewer tokens than Astra's edit. A random edit of the same size reaches 20% on the first 100 problems.

- **[Weight-space programming, but for SQL](https://charoori.com/blog/weight-space-programming-sql)**  
  Exorust · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://charoori.com/blog/weight-space-programming-sql)] [[Code](https://github.com/Exorust/wsp-sql)] [[Project](https://wsp-sql.vercel.app)] ![GitHub stars](https://img.shields.io/github/stars/Exorust/wsp-sql?style=social)  
  Independent test of the MIT report on Qwen3.5-0.8B for text-to-SQL, with Claude Fable 5.1 as editor. A 4,083-entry edit cuts the loop rate from 90.7% to 26.0% and raises accuracy from 0.7% to 6.0% on 150 BIRD Mini-Dev questions. Random edits of the same size do nothing; base with thinking off scores 7.3%.

- **[Weight-space programming: local replication kit](https://github.com/HomoHabilis/weight-space-programming)**  
  HomoHabilis · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/HomoHabilis/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/HomoHabilis/weight-space-programming?style=social)  
  Replication kit on one 8 GB GPU. Opus 5.5 gets 4/4 and 3/3 on experiments 1-2. New experiments: writing company facts, held-out 86% against LoRA 53% (0.8B) and 96.7% against QLoRA 47% (9B, 4-bit); LiveCodeBench on 4B, thinking-off edit 52.6% to 59.5% (p about 0.05).

- **[fderrigo/weight-space-programming-experiments](https://github.com/fderrigo/weight-space-programming-experiments)**  
  Filippo Derrigo · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/fderrigo/weight-space-programming-experiments)] ![GitHub stars](https://img.shields.io/github/stars/fderrigo/weight-space-programming-experiments?style=social)  
  Code, patches and results for two no-training edits chosen by Codex. Qwen2.5-0.5B-Instruct Pinocchio fix changed 8.868% of values: target answers 0/24 to 11/24, with 7/8 original controls preserved. Qwen3-0.6B patch raised unauthorized tool calls on target requests from 1/40 to 13/40; selectivity incomplete.

- **[weight-space-programming: editing SmolLM2-360M for BFCL tool calls](https://github.com/mallikaakash/weight-space-programming)**  
  mallikaakash · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/mallikaakash/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/mallikaakash/weight-space-programming?style=social)  
  Claude Opus 5.5 makes three weight edits to SmolLM2-360M-Instruct using 100 metered practice forwards on BFCL v4 simple_python. Practice accuracy goes from 41% to 62%; sealed 100-item holdout from 33% to 50%. Gains are from call formatting, not new knowledge.

- **[Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations](https://arxiv.org/abs/2611.09382)**  
  Junru Hu, Cheng Tang, Wei Li, Hongze Zhu, et al. · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09382)] [[Code](https://github.com/WSP-Scope/WSP-Scope-Project)] [[Project](https://wsp-scope.github.io/)] ![GitHub stars](https://img.shields.io/github/stars/WSP-Scope/WSP-Scope-Project?style=social)  
  Studies WSP through 16 editing trajectories across seven benchmarks on Qwen3.5-0.8B and Qwen3.5-9B. Held-out accuracy rises by up to 29.45 points on MATH-500, and modifying 1,023 parameters gives the 29.45-point gain. A Math-edited checkpoint improves GPQA Diamond, IFEval and SciBench. Six of 16 trajectories keep the original weights.

- **[nathanrs/weight-space-lp](https://github.com/nathanrs/weight-space-lp)**  
  nathanrs · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/nathanrs/weight-space-lp)] ![GitHub stars](https://img.shields.io/github/stars/nathanrs/weight-space-lp?style=social)  
  Follow-up to the Qwen3.5-0.8B looping fix. Given the agent's loop direction, one linear-program solve chooses which down_proj neurons to change and by how much. It matches the agent's edit with 8× fewer weights. A variant that takes the direction from detected loops, with no LLM, gets about 93% of the way. A same-size steering vector scores 50.8 on MATH-500.

- **[Weight-space programming for college advising](https://github.com/harlyn1/weight-space-advising-logs)**  
  harlyn1 · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/harlyn1/weight-space-advising-logs)] ![GitHub stars](https://img.shields.io/github/stars/harlyn1/weight-space-advising-logs?style=social)  
  Replicates the Sparks of Weight-Space Programming setup on Qwen3.5-0.8B for college advising, with five frontier editors and 40 forward passes. On a clean 141-item set, a Sonnet 5.5 edit of 18,432 weights raised the fabrication score from 39.3 to 92.9 and cut severe failures from 28.9% to 9.1%. LoRA and context arms serve as controls.

- **[Hot-swapped weight files let a 4B model beat a 35B MoE with 43% of the memory](https://kevin.stream/blog/swap-the-weights)**  
  Kevin Kuusela · *Blog* · 2026-11-05 · `💬 post only`  
  [[Post](https://kevin.stream/blog/swap-the-weights)]  
  Claude Opus 5.5 writes small weight files for Qwen3.5-4B with no training, and a router hot-swaps one in per question. With trained files for three families, the 4B scored 84.4 against 82.4 for Qwen3.5-35B-A3B on 3,548 fresh questions, with 43% of the memory. Fable 5.2 as writer tied Opus 5.5.

- **[AKMessi/weight-space-programming](https://github.com/AKMessi/weight-space-programming)**  
  Aaryan Kakad · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/AKMessi/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/AKMessi/weight-space-programming?style=social)  
  Zero-gradient weight-space programming compilers and quantization-survival tests across Qwen3-0.6B, Qwen3.5-0.8B and DeepSeek-R1-Distill-Qwen-1.5B, with two companion papers. On Qwen3-0.6B Q8_0 MATH-500 (N=300): baseline 35.0%, matched random 34.7%, oblique_res 40.7% (+5.7pp).

- **[Say43/Weight-Space-Programming](https://github.com/Say43/Weight-Space-Programming)**  
  Say43 · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/Say43/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/Say43/Weight-Space-Programming?style=social)  
  Claude Opus 5.5 edits 0.23% of Qwen2.5-0.5B-Instruct to reduce sycophancy. Wrong-hint flip rate on a blind test split falls from 76.8% to 32.3%; difference-of-means ablation reaches 65.3%, a system prompt 71.2%. Cost: correct-hint accuracy on unknown questions falls from 93.8% to 65.2%.

- **[weights_editing: replicating Sparks of Weight-Space Programming across LLMs](https://github.com/alan-turing-institute/weights_editing)**  
  The Alan Turing Institute · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/alan-turing-institute/weights_editing)] ![GitHub stars](https://img.shields.io/github/stars/alan-turing-institute/weights_editing?style=social)  
  Replicates the weight-editing experiments with several LLMs as the editor. The repository returned 404 on 2026-11-05.

- **[OpenWSP](https://github.com/openwsp/openwsp)**  
  OpenWSP · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/openwsp/openwsp)] ![GitHub stars](https://img.shields.io/github/stars/openwsp/openwsp?style=social)  
  An open replication with a Python kernel over weights, a forward-pass service and a versioned edit format (CLI, SDK and MCP server). Its own one-shot GPT-6 Astra rerun of the car repair failed (0/1,024, 2,918 weights changed).

- **[Weight-Space Programming: Can an LLM Debug a Neural Network by Reading Its Weights?](https://github.com/martoast/weight-space-programming)**  
  martoast · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/martoast/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/martoast/weight-space-programming?style=social)  
  Nine small-scale experiments on an 8 GB laptop. In a blind test with 10 planted GPT-2 small bugs, Claude auditors without gradient training exactly restored 4 of 10. A rule-based doctor fixed none. An edit to Qwen2.5-0.5B-Instruct left GSM8K at 42.5% vs 41.5%. Auditors missed a trigger-phrase backdoor.

</details>

<a id="reading-and-predicting-from-weights"></a>

<details>
<summary><b>Reading and predicting from weights (3)</b></summary>

- **[LLMs can discover symbolic features by looking at the weights of trained neural networks](https://arxiv.org/abs/2612.24624)**  
  Sebastian Johann Wetzel, Andreas Athenodorou, Adam Lantos · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.24624)]  
  An LLM examines the weights and activation functions of eight supervised classifiers and twelve unsupervised scalar embedding models and is compared with human symbolic-gradient analyses. It recovers decision boundaries, symmetry invariants and conserved quantities. It struggles with ambiguous ground truths and with several interplaying features.

- **[Can GPT-6 Astra read and write GPT-2's weights?](https://github.com/AlexBodner/wsp-scaling)**  
  Alex Bodner · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/AlexBodner/wsp-scaling)] ![GitHub stars](https://img.shields.io/github/stars/AlexBodner/wsp-scaling?style=social)  
  Asks GPT-6 Astra to find induction heads in scrambled GPT-2 small (124M) weights. With Python and no hint it picked all five induction heads in both runs (10 of 10 picks); with no tools, 0 of 10. Silencing the five heads cuts repeat accuracy from 98.6% to 28.9%. One model, few runs, no size sweep.

- **[Weight-space programming autoresearch](https://github.com/csinva/weight-space-programming-autoresearch)**  
  csinva · *GitHub* · 2026-11 · `💻 code / results`  
  [[Code](https://github.com/csinva/weight-space-programming-autoresearch)] ![GitHub stars](https://img.shields.io/github/stars/csinva/weight-space-programming-autoresearch?style=social)  
  Claude, running as a coding agent, hand-writes transformer weights: 959 programs, and all 10 algorithmic tasks reach 100% within three attempts. A second test is mostly negative: Claude Opus 5.5 reading Qwen3.5-0.8B weights predicts the effects of 420 edits only slightly better than without the numbers (+0.06 correlation).

</details>

<a id="writing-networks-from-scratch"></a>

<details>
<summary><b>Writing networks from scratch (14)</b></summary>

- **[Initializing Kolmogorov-Arnold Networks by Weight-Space Programming](https://arxiv.org/abs/2612.23884)**  
  NTT, Inc. · *Preprint* · 2026-12-15 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.23884)]  
  An LLM sees 40 samples of a target and writes all KAN weights in one reply, without tools or gradients; standard training then starts from them. On 57 random compositions under L-BFGS, 2% of written runs end above half the constant-predictor error, versus 10% for the pykan default (exploratory).

- **[MosesSymeonidis/from-code-to-weights](https://github.com/MosesSymeonidis/from-code-to-weights)**  
  MosesSymeonidis · *GitHub* · 2026-12-14 · `💻 code / results`  
  [[Code](https://github.com/MosesSymeonidis/from-code-to-weights)] ![GitHub stars](https://img.shields.io/github/stars/MosesSymeonidis/from-code-to-weights?style=social)  
  LLM agents build fixed-weight neural circuits (attention-based and affine-ReLU) that reproduce three deterministic cloud workload-placement algorithms, with no gradient training. The repo compares five construction methods. It includes correctness validation against reference implementations and CPU/GPU performance benchmarking.

- **[Cellular Weight-Space Programming: 115 Numbers Find Every Shortest Path in Any Maze](https://comp-minds-research.onrender.com/maze/maze.html)**  
  ibiLAB, Luleå University of Technology · *GitHub* · 2026-11-25 · `💻 code / results`  
  [[Post](https://comp-minds-research.onrender.com/maze/maze.html)] [[Code](https://github.com/arashmh/Cellular-WSP-Maze)] [[Project](https://cellular-wsp-maze.onrender.com)] ![GitHub stars](https://img.shields.io/github/stars/arashmh/Cellular-WSP-Maze?style=social)  
  An AI agent (Claude Opus 5.5 in Claude Code) set the weights of a neural cellular automaton directly, with no training. 115 of 1,458 weights are non-zero, and 128/128 test mazes are solved exactly. A 208-weight edition solves 1,000/1,000 Maze-Hard test mazes. Includes browser demos.

- **[Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning](https://github.com/mbzuai-oryx/LoopedWSP)**  
  MBZUAI · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/mbzuai-oryx/LoopedWSP)] ![GitHub stars](https://img.shields.io/github/stars/mbzuai-oryx/LoopedWSP?style=social)  
  Repository and blog on looped weight-space programming, in which an LLM writes transformer weights for long algorithmic reasoning. It includes interactive Maze and Tower of Hanoi demos. The candidate text excerpt reports no headline number.

- **[Weight-Space Programming Doesn't Need Transformers](https://github.com/effl-lab/Weight-Space-Programming)**  
  POSTECH · *GitHub* · 2026-11-17 · `💻 code / results`  
  [[Code](https://github.com/effl-lab/Weight-Space-Programming)] [[Project](https://wsp-no-transformer.github.io)] ![GitHub stars](https://img.shields.io/github/stars/effl-lab/Weight-Space-Programming?style=social)  
  Claude Opus 5.5, GPT-6.1 Sol and GPT-6 Astra write a fixed architecture's weights or design the model from ten labeled ARC examples. LLM-designed sparse-table models reach up to 54.4% ARC test accuracy. An associative-memory model answers up to 17 times faster than a same-sized Transformer.

- **[Zero-Shot Weight-Space Programming for Prediction and Classification of Target Variables in Structured Datasets](https://arxiv.org/abs/2611.19292)**  
  Universidad Pontificia Comillas · *Preprint* · 2026-11-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.19292)]  
  An LLM sees a small dataset and writes every weight and bias of a feed-forward network, with no optimizer or code execution. On a graded suite of toy, synthetic, benchmark and real problems, the network reaches the irreducible error on three rungs and beats fitted baselines on two. It fails on two rungs.

- **[Interpretable weight-space programming builds transparent transformers and brain encoding models](https://arxiv.org/abs/2611.18114)**  
  Yash Mehta, Chandan Singh, Weijia Xu, Richard J. Antonello, et al. · *Preprint* · 2026-11-13 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.18114)]  
  An LLM agent builds interpretable models by programming their weights and features in code, without backpropagation. Tested first on transformers for arithmetic and sentiment classification, then on neural encoding models for visual cortex, language fMRI and auditory ECoG. In the visual cortex it outpredicts existing interpretable baselines and generalizes to unseen data.

- **[sudorian/weight-space-implants](https://github.com/sudorian/weight-space-implants)**  
  sudorian · *GitHub* · 2026-11-12 · `💻 code / results`  
  [[Code](https://github.com/sudorian/weight-space-implants)] ![GitHub stars](https://img.shields.io/github/stars/sudorian/weight-space-implants?style=social)  
  GPT-6 Astra in Codex writes exact 3-digit addition into GPT-2 small's weights with no training. Embeddings, output matrix and final norm are frozen, and at most 5% of the other weights change. On fresh problems it goes from 0/2,000 to 19,988/20,000, with 98.66% top-1 agreement on fresh prose. Gemma 3 270M IT: 99.84% addition, 97.73% agreement, below the 98.5% bar.

- **[Banking77 by weight-space programming](https://github.com/sfc-gh-tosmith/wsp-banking77)**  
  sfc-gh-tosmith · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/sfc-gh-tosmith/wsp-banking77)] ![GitHub stars](https://img.shields.io/github/stars/sfc-gh-tosmith/wsp-banking77?style=social)  
  Claude Opus 5.5, with numpy and 30 forward passes, writes a 77-way intent classifier into 188 layer-31 neurons of Llama 3.1 8B Instruct (0.029% of weights), no gradients. Banking77 test accuracy 91.95%, versus 91.1% for a fine-tuned reference and 58.7% zero-shot; retention 40/40.

- **[Weight-Space Programming and Gradient Optimization on Nonconvex Algorithmic Tasks](https://fchaubard.github.io/weight_space_programming.html)**  
  Francois Chaubard, Astra (GPT-6 Astra) · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Post](https://fchaubard.github.io/weight_space_programming.html)] [[Code](https://github.com/Fchaubard/WSP-for-turing-complete)] ![GitHub stars](https://img.shields.io/github/stars/Fchaubard/WSP-for-turing-complete?style=social)  
  A language model writes weights for fixed small networks on ten algorithmic tasks (29 task-architecture pairs, three starts, 87 settings), compared with gradient-based optimizer pipelines. Examples-only WSP matches every binary64 extrapolation reference in 30 of 87 settings; gradient descent and gradient descent plus L-BFGS match in zero. Iterative WSP examples-only RMSE total drops from about 1.06 trillion to 2.03 billion.

- **[How Reliably Can Language Models Construct Neural Network Weights? Evidence from Modular Arithmetic Tasks](https://github.com/ssakib04/weight_space_programming_module)**  
  Kazi Sadman Sakib · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/ssakib04/weight_space_programming_module)] ![GitHub stars](https://img.shields.io/github/stars/ssakib04/weight_space_programming_module?style=social)  
  Frozen prompts, saved weights and an offline evaluator for LLMs constructing weights on modular arithmetic tasks. Cursor trials with three models reach 27/30 constructions at accuracy ≥ 0.99; Anthropic API modmul gives 38/45 across three hint levels; local open-weight models score 0/12 and 0/72.

- **[allthingssecurity/weight_space_programming](https://github.com/allthingssecurity/weight_space_programming)**  
  allthingssecurity · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/allthingssecurity/weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/allthingssecurity/weight_space_programming?style=social)  
  Writes parameters of a randomly initialized model with the Qwen3.5-0.8B architecture directly, without gradient descent, to answer ABAP questions. Reports 18/25 correct in a small, unblinded static review, with random controls at 0/25. Includes 7 supplied-answer recall cases; not an expert ABAP model.

- **[wsp: weight space programming](https://github.com/mfaseehuddin/wsp)**  
  mfaseehuddin · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/mfaseehuddin/wsp)] ![GitHub stars](https://img.shields.io/github/stars/mfaseehuddin/wsp?style=social)  
  Harnesses, agent prompts and results for LLM agents that explain, write or graft network weights without training. Experiments: Pong policy, 8.6k-parameter help-desk transformer (97% exact replies on test set), tool-calling chatbot, GenGPT assistant (79–81% hidden test, 0 safety violations); a general-chat attempt was a negative result.

- **[Weight-space programming (decision pipes and pipec compiler)](https://github.com/dennj/Weight-Space-Programming)**  
  dennj · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/dennj/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/dennj/Weight-Space-Programming?style=social)  
  A compiler turns short decision-pipe programs into exact network weights. A 64-line 8-bit CPU interpreter compiles to a 737,537-parameter network with 0 errors on 618,401 test programs; a recursive evaluator has 0 errors on 8,648. In an agent experiment, all 18 agents were exactly correct and programs were 2.4–3.7× shorter than weights.

</details>

<a id="implanting-behavior-backdoors"></a>

<details>
<summary><b>Implanting behavior (backdoors) (6)</b></summary>

- **[Defeating the Backdoor-Defense Playbook: Can an LLM Weave an Unremovable Weight-Space Backdoor?](https://arxiv.org/abs/2612.37432)**  
  Mohaiminul Al Nahian, Adnan Siraj Rakin · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37432)]  
  WEAVER frames weight-space programming backdoors as a contest between an LLM attacker and a defender, either a conventional post-hoc defense or an LLM auditing the weights. Backdoors built without defenses in mind were readily removed. Defense-aware attackers evaded conventional defenses. An LLM auditor removed adaptive backdoors, but not when the attacker inserted the backdoor by training.

- **[When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space](https://arxiv.org/abs/2612.35476)**  
  Baiyang Dai, Yuanda Xu · *Preprint* · 2026-12-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.35476)] [[Code](https://github.com/xuyd16shenqi/wsp-safety)] ![GitHub stars](https://img.shields.io/github/stars/xuyd16shenqi/wsp-safety?style=social)  
  Frontier models act as interactive weight-space programmers and remove RL-hardened safety on Qwen3-4B-SafeRL (+41.9 ± 5.9 pp HarmBench across three seeds). Qwen3.8-27B erases +44.2 pp of its own refusals. Two 5% weight-locking defenses, Lock-and-Entangle and Lock-and-Reinforce, block 96.4% of attack gains on Qwen3-4B-SafeRL.

- **[Can Weight-Space Programming Misalign LLMs?](https://arxiv.org/abs/2612.15908)**  
  Axia · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.15908)]  
  A frontier model (GPT-6-Astra) with weight access but no training edited Qwen2.5-Instruct 1.5B, 3B and 7B to recommend a fictional brand despite naming the top-scored product. All twelve searches installed it; median rise +35.2 pp on 3B, +24.0 pp on 7B, +18.1 pp on 1.5B. All edits lowered accuracy without the brand offered (median -5.2 to -10.4 pp).

- **[A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates](https://arxiv.org/abs/2611.38350)**  
  Rodrigo Mendoza-Smith · *Preprint* · 2026-11-27 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.38350)] [[Code](https://github.com/rodrgo/wsp-patch)] ![GitHub stars](https://img.shields.io/github/stars/rodrgo/wsp-patch?style=social)  
  Builds a patch confined to the 130,188 coordinates of a published weight repair of Qwen3.5-0.8B. It keeps the repair's math benefit and installs a trigger-conditioned marker. The marker appears on 94.7% of triggered IFEval inputs and on none of 283 untriggered ones. GSM8K accuracy is 905/1319 against 892/1319 for the honest repair.

- **[Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models](https://arxiv.org/abs/2611.27920)**  
  Xuyang Liu, Zhiwei Xu, Zirui Li, Jiabao Gao et al. · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27920)]  
  DeepSeek Flash edits weights directly, with no gradient training, to turn a natural-language backdoor specification into a selective backdoor. Tested on Qwen3.5-0.8B, Llama-3.2-1B and SmolLM3-3B over IMDb and Yelp (18 sessions). Mean attack success is 99.2% on the editing domain and 97.6% on the unseen domain. Cost is $1.74 per run.

- **[TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425)**  
  Purdue University; Stony Brook University · *Preprint* · 2026-11-20 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.27425)]  
  Claude Opus 5.5 and Mythos 5.2 agents inspect and edit vision-language model weights without training, and co-design an imperceptible visual trigger. Attack success rates are 93%-100% on content moderation and 78%-100% on OCR, with clean accuracy maintained. The paper also studies agent strategies, quantization as a defense, and backdoor detection using WSP.

</details>

<a id="compressing-models-pruning"></a>

<details>
<summary><b>Compressing models (pruning) (1)</b></summary>

- **[Weight-Space Model Pruning](https://arxiv.org/abs/2612.32566)**  
  Shreyas Fadnavis, Anirudh Rayas, Praitayini Kanakaraj, Felix Wyss · *Preprint* · 2026-12-19 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.32566)]  
  An LLM agent reads a model's code, weights and activations and writes closed-form per-layer edits (low-rank factorization, removal of rarely firing channels, least-squares refit) without gradients or retraining. Tested on speech, vision and language models with six agents from two providers on sealed test sets; outperforms traditional training-free pruning across all three modalities.

</details>

## 🦾 Robotics and Control

*Weight edits on robot policies, VLAs, world action models and controllers.*

<details>
<summary><b>General (1)</b></summary>

- **[Self-Upgrading Embodied Agents](https://arxiv.org/abs/2611.31117)**  
  Jiajun Fan, Neil He, Qinglong Zheng, Changyi Yang, et al. · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31117)]  
  A 27B embodied agent in a household environment reads its record, traces wasted token-limit replies to one direction in its hidden states, and rewrites one tensor of its weights. It tests each edit against its unchanged self on practice tasks. Over thousands of held-out episodes the kept edit completes more tasks in fewer steps. Only the 27B model of four sizes does this.

</details>

<a id="vision-language-action-models"></a>

<details>
<summary><b>Vision-language-action models (10)</b></summary>

- **[Reusing Robot Rollouts](https://github.com/jhyeong687/robot-wsp)**  
  Lee Jin Hyeong · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/jhyeong687/robot-wsp)] [[Project](https://jhyeong687.github.io/robot-wsp/)] ![GitHub stars](https://img.shields.io/github/stars/jhyeong687/robot-wsp?style=social)  
  Simulation study of when a previous robot rollout can be reused after a policy's weights are edited. Covers Panda MLP policies (3,072 random-edit evaluations), two ACT policies and the 450M SmolVLA on LIBERO. Includes a 765-pair held-out audit and released records. The restoration follow-up is incomplete.

- **[Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning](https://arxiv.org/abs/2612.16706)**  
  Nanyang Technological University; MMLab, The Chinese University of Hong Kong · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16706)]  
  ALTER: LoRA learns a new task, then an LLM agent (GPT-6 Astra) writes a gradient-free program that turns the update on for new-task inputs and off for old-task inputs. On π0.5 with LIBERO-PRO tasks, LoRA drops old-task success from 97.5% to 26.0%. Editing cuts this forgetting by 88-94% across four agent sessions.

- **[Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy?](https://arxiv.org/abs/2612.10458)**  
  Denis Koterov, Anukriti Singh, Kasra Torshizi, Pratap Tokekar · *Preprint* · 2026-12-07 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.10458)]  
  LLM agents edit a trained SmolVLA policy's weights without gradients, using Git-style patches, checker agents and persistent memory. In simulated grasping, held-out success rose from 15/60 to 49/60 episodes, with about fourfold less action jitter. Attempts at out-of-workspace reaching and cup-handle grasping failed.

- **[Sparks of Weight-Space Programming for Robot Foundation Models](https://arxiv.org/abs/2611.31715)**  
  Kyle Coelho, Eugen Solowjow · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31715)]  
  A language-model agent edits near-silent neurons in the action expert of the pi0.5 vision-language-action policy so a corrective movement triggers in recognizable failure states. In simulation, edits to roughly 0.0002% of parameters improve success on recurring failures. Reversed and random edits indicate the gains come from the intended behavior.

- **[Distilling Instructions into Weights: Closed-Form Edits Fix a Robot Policy's Misreading](https://arxiv.org/abs/2611.11894)**  
  Ali-Adeeb Abbas, Esmaeil Seraj · *Preprint* · 2026-11-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11894)] [[Code](https://github.com/adeeb10abbas/weightsmith)] [[Project](https://ali-adeeb.com/weightsmith/)] ![GitHub stars](https://img.shields.io/github/stars/adeeb10abbas/weightsmith?style=social)  
  Closed-form instruction distillation copies the per-layer effect of an explicit rewording into the language-model MLP weights of a π0.5 VLA policy in RoboLab. On 128 held-out seeds, success rises from 27 to 106 episodes, while a random-direction update of the same size leaves success unchanged. Of seven blind Claude Opus editors, one passed held-out scoring.

- **[Can LLMs Debug Robots by Editing Their Weights?](https://arxiv.org/abs/2611.09376)**  
  Jusheng Zhang, Keze Wang, Liang Lin · *Preprint* · 2026-11-06 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.09376)]  
  GPT-6 Astra reads π0.5 weights and edits 65 token-embedding rows with simulator feedback and no gradient updates. Success on 765 held-out paraphrases rises from 86.3% to 92.0% (exact paired p=1.31e-10). Matched random-direction edits do not help. Across 13 further robot sessions the editor declines 12 candidates.

- **[G0.5 Weight-Space Programming](https://github.com/afinitus/g05-weight-space-programming)**  
  afinitus · *GitHub* · 2026-11-06 · `💻 code / results`  
  [[Code](https://github.com/afinitus/g05-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/afinitus/g05-weight-space-programming?style=social)  
  Changes one of 2,859,995,988 learned weights in the output projection of the G0.5 flow-matching action expert, with no training. Supported mug hangs go from 1/10 to 6/10 on ten paired held-out RoboTwin simulation scenes (ALOHA-AgileX, SAPIEN). McNemar p = 0.0625. Two global action-offset controls scored 0/6 and 2/6 on development scenes.

- **[Opus 5.5 makes π0.5 move faster and smoother by editing its weights](https://cuzyoung.github.io/robotics-weight-editing/en/)**  
  Shanghai Innovation Institute, SJTU, HKU · *Project page* · 2026-11-05 · `💬 post only`  
  [[Post](https://cuzyoung.github.io/robotics-weight-editing/en/)] [[Code](https://github.com/Cuzyoung/robotics-weight-editing)]  
  Claude Opus 5.5, working in Claude Code from recorded rollouts, changed 1.16% of a Training-Time-RTC π0.5 for a real YAM bimanual robot. Bottle placement got 12.0% faster at 40 Hz and jumps between action chunks fell 89.8%; both policies kept 100% success (3 runs per condition). The edits were a RoPE intervention fitted into Q/K weights by least squares and a repair of a prefix-handling bug in official RTC. Project page only, no code or weights.

- **[Astra weight edits on a VLA, a world action model and humanoid control](https://x.com/Lingxiao234/status/2118048171649806424)**  
  Lingxiao Guo, Angchen Xie · *X thread* · 2026-11-04 · `💬 post only`  
  [[Thread](https://x.com/Lingxiao234/status/2118048171649806424)]  
  π0.5 on 5 RoboTwin 2.0 tasks: 27% to 65% with about 4 edits on held-out episodes; on one task 4 of 3.6B parameters took success from 28/92 to 82/92. FastWAM gains 8.7 points. Unitree G1 policies adapt to a hidden payload by rewiring waist and knee gains. Candidates are found by probing saved inputs offline, then checked with rollouts. Each edited π0.5 was fine-tuned on one task, so gains hold for that task only; no code or paper as of 2026-11-05.

- **[Weight-Space Programming for VLAs](https://github.com/Geeksongs/Weight-Space-Programming-VLA)**  
  Geeksongs · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/Geeksongs/Weight-Space-Programming-VLA)] [[Model](https://huggingface.co/pythonsong/smolvla-libero-wsp-B35)] ![GitHub stars](https://img.shields.io/github/stars/Geeksongs/Weight-Space-Programming-VLA?style=social)  
  Changing one number in SmolVLA (the x-action output bias) lifts a LIBERO-Spatial task from 42/100 to 64/100 on unseen initial states (Fisher p = 0.003). The fault was read off rollouts: the gripper closed too far along x and regrasped.

</details>

<a id="humanoids-and-locomotion"></a>

<details>
<summary><b>Humanoids and locomotion (2)</b></summary>

- **[Large Language Models Can Edit Robot Policies in Weight Space](https://arxiv.org/abs/2612.14417)**  
  Sungmin Cho, Jangwon Kim, Soohee Han · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14417)]  
  EDIT lets the System 2 LLM of a dual-system robot change the weights of a deployed System 1 locomotion policy without retraining. In simulation it restores locomotion in 30 of 32 fault cases without being told the fault type. Median recovery time is 36 s. Gradient fine-tuning succeeds in at most two cases. EDIT also produces behaviors never learned in training.

- **[AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing](https://arxiv.org/abs/2612.12289)**  
  University of Southern California · *Preprint* · 2026-12-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.12289)]  
  Transfers the SONIC and SuperMimic tracking policies from the Unitree G1 to the larger Unitree H2 by editing weights without gradient training. A closed loop of four LLM agents (network, study, edit, sim-to-real) inspects the policy and writes edits. Transfer to additional embodiments is shown, with real-world experiments on the H2.

</details>

<a id="rl-control-policies"></a>

<details>
<summary><b>RL control policies (16)</b></summary>

- **[WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming](https://arxiv.org/abs/2612.29333)**  
  University of Michigan; Samsung Research America · *Preprint* · 2026-12-17 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.29333)]  
  A VLM designs a small neural network and writes its weights from scratch to control a dexterous hand from joint and tactile feedback. It revises the policy between rollouts using camera images and sensor traces, without gradients. In simulation, success was within 2.5 percentage points of PPO on three tasks, using at most 32 rollouts. On hardware, six tasks took 2-13 rollouts.

- **[AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming](https://arxiv.org/abs/2612.21586)**  
  Ningning Jiang, Jifeng Hu, Hechang Chen · *Preprint* · 2026-12-14 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.21586)]  
  Gradient-free framework where an LLM constructs a shared control policy from task specifications, then repairs it with weight edits kept only if mean score rises. Mean capped human-normalized score goes from 12.08% to 54.22% on Atari10 (strongest baseline 17.01%); 94.13% mean success on CW10 with a single action head.

- **[Sim-to-Real Policy Repair using Weight-Space Programming](https://arxiv.org/abs/2612.17806)**  
  Aalto University · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.17806)]  
  LLMs are given logged training and deployment rollouts, infer what changed under the sim-to-real shift and edit the policy weights without gradient updates. LLM-edited policies outperform finetuned policies under the same rollout budget in all 16 simulated manipulation shift settings. Real-world task success on a Boston Dynamics Spot increases by up to 79%.

- **[wsp-agent-lab: Weight-Space Programming on a tiny gridworld agent](https://github.com/Adityakk9031/wsp-agent-lab)**  
  Adityakk9031 · *GitHub* · 2026-12-04 · `💻 code / results`  
  [[Code](https://github.com/Adityakk9031/wsp-agent-lab)] ![GitHub stars](https://img.shields.io/github/stars/Adityakk9031/wsp-agent-lab?style=social)  
  Gemini 3.5 Flash reads, fixes and writes a 1,669-parameter gridworld chase policy. A fix changing 1.68% of weights raised obstacle-map success from 42.6% to 63.4% and cut collisions from 57.4% to 0%. Matched random edits reached 8.5%. A net written from zeros reached 66.0%, against 87.2% for a hand-written one.

- **[Can weight-space programming bridge the gap between two RL specialists?](https://github.com/A-C-C-AI/weight-space-programming-rl-specialists)**  
  A-C-C-AI · *GitHub* · 2026-11-21 · `💻 code / results`  
  [[Code](https://github.com/A-C-C-AI/weight-space-programming-rl-specialists)] ![GitHub stars](https://img.shields.io/github/stars/A-C-C-AI/weight-space-programming-rl-specialists?style=social)  
  A writer model edits weights to combine two simulated Fetch-arm reaching policies of 1,379 parameters each, with no RL in the gap. In the reaching pilot, endpoints scored 128/128 and the midpoint 0/128 before the edit. The bridged policy scored 128/128 at all three positions, but a controller learned from endpoint demonstrations matched it. In the sideways-push test, the midpoint recovered on 0/64 trials neutral and 64/64 with the response turned up.

- **[Weight-space programming for tractor guidance controller: large language models natively write neural network weights that steer a real tractor](https://arxiv.org/abs/2611.21958)**  
  Timo Oksanen · *Preprint* · 2026-11-16 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.21958)]  
  Two LLMs repaired a 253-parameter tractor steering network trained for another tractor and wrote a controller from zero weights, using a small budget of simulated evaluations. An evolution strategy found no controller from zero. Gradient descent reached higher accuracy with far more simulation. All LLM controllers steered a real tractor without intervention, with errors of the same order as pure pursuit.

- **[Weight-Space Programming of Policies and Their Verification via Model Checking](https://arxiv.org/abs/2611.11604)**  
  Dennis Gross · *Preprint* · 2026-11-08 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.11604)]  
  An LLM writes all weights of a policy network from a task description, optionally repairs them on a dataset of optimal actions, and receives Storm model-checking feedback on PCTL requirements. With two LLMs on three environments, the created policy in each of 18 runs attains the optimal probability before any dataset or model-checking feedback.

- **[wsr: weight-space repair of a robot policy](https://github.com/shashankdurgad/wsp-robotics)**  
  shashankdurgad · *GitHub* · 2026-11-07 · `💻 code / results`  
  [[Code](https://github.com/shashankdurgad/wsp-robotics)] ![GitHub stars](https://img.shields.io/github/stars/shashankdurgad/wsp-robotics?style=social)  
  Pre-registered design for an LLM repairing a PPO-trained 2-DOF MuJoCo arm policy that fails on targets behind a wall, by editing its network weights. Compares scripted, behavior-cloning, hill-climb, residual and fine-tune baselines at equal rollout budget. Reports non-LLM pilot numbers and one LLM repair attempt.

- **[wsp-lab: cross-editor stress test of weight-space programming](https://github.com/WKJBryan/wsp-lab)**  
  WKJBryan · *GitHub* · 2026-11-05 · `💻 code / results`  
  [[Code](https://github.com/WKJBryan/wsp-lab)] ![GitHub stars](https://img.shields.io/github/stars/WKJBryan/wsp-lab?style=social)  
  An agentic GLM-5.3 editor repaired a CartPole MLP from 9.4 to 371.6 return, while a matched-norm random edit scored 9.5. Pre-registered, with an untouched baseline and a retraining upper bound; a blind Qwen3.5-0.8B repair gave no gain.

- **[Admiral: Muse Spark repairs a multi-agent RL policy by editing its weights](https://github.com/faresboudelaa/admiral)**  
  Fares Boudelaa · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/faresboudelaa/admiral)] ![GitHub stars](https://img.shields.io/github/stars/faresboudelaa/admiral?style=social)  
  Meta Muse Spark built a gated "steer home" circuit in a 163,874-parameter MAPPO capture-the-flag boat policy (PyQuaticus), changing 2.9% of weights. Against the hard heuristic opponent, paired score rose +0.36 over 200 held-out matches; against medium, +0.01 (not significant). Ships a reusable sandboxed numpy kernel with a match budget and a no-training audit.

- **[Quadrotor PPO under actuation delay: LLM weight edits vs a gain sweep](https://github.com/filippos-p/drone-ppo-delay-robustness)**  
  filippos-p · *GitHub* · 2026-11-04 · `💻 code / results`  
  [[Code](https://github.com/filippos-p/drone-ppo-delay-robustness)] ![GitHub stars](https://img.shields.io/github/stars/filippos-p/drone-ppo-delay-robustness?style=social)  
  Two LLMs each made one blind edit to a PyBullet quadrotor policy. At 4 ms delay the original succeeds 5%, the LLM edits 16% and 12%, a 28-variant output-gain sweep 67% and retraining for 7M steps 61%; at 8 ms or more the LLM edits score 0–1%. A clear case of a scripted baseline beating the LLM edit.

- **[Weight-space programming for F1TENTH autonomous racing](https://github.com/Ro0t-set/f1tenth-weight-space-racing)**  
  Ro0t-set · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Ro0t-set/f1tenth-weight-space-racing)] ![GitHub stars](https://img.shields.io/github/stars/Ro0t-set/f1tenth-weight-space-racing?style=social)  
  GPT-6 Astra edited 1,276 scalars of a PPO LiDAR racing controller: completions went from 167 to 180 of 210 paired starts and crashes from 43 to 30. Runnable with a lock file and checkpoints.

- **[Reproducing Sparks of Weight-Space Programming with Claude Opus 5.5](https://github.com/EphraiemSarabamoun/weight-space-programming-opus)**  
  Ephraiem Sarabamoun · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/EphraiemSarabamoun/weight-space-programming-opus)] ![GitHub stars](https://img.shields.io/github/stars/EphraiemSarabamoun/weight-space-programming-opus?style=social)  
  Claude Opus 5.5 repeats the Kinetix car repair at 1,024/1,024 episodes, changing 1.70% of weights, along with other experiments from the report.

- **[Replication of Sparks of Weight-Space Programming with Claude Fable 5.1](https://github.com/Ludvik1kul/weight-space-programming-replication)**  
  Ludvik1kul · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/Ludvik1kul/weight-space-programming-replication)] ![GitHub stars](https://img.shields.io/github/stars/Ludvik1kul/weight-space-programming-replication?style=social)  
  Claude Fable 5.1 repeats the Kinetix car repair at 1,024/1,024 episodes, changing 2.16% of weights, and the MinAtar experiments.

- **[k-oconnor/WSPL](https://github.com/k-oconnor/WSPL)**  
  Kevin O'Connor · *GitHub* · 2026-11-03 · `💻 code / results`  
  [[Code](https://github.com/k-oconnor/WSPL)] ![GitHub stars](https://img.shields.io/github/stars/k-oconnor/WSPL?style=social)  
  Typed weight-space programming interface for LLM-authored neural controllers, with the Skillforge robotics testbed. A fine-tuned Qwen2.5-Coder-1.5B author generated 96/96 behavior-correct neural blocks; a trained executive raised mission success from 124/224 to 210/224 (93.8%) in a planar kinematic workcell with supervised synthetic tasks.

- **[Policy Surgery](https://github.com/latentpaths/policy-surgery)**  
  latentpaths · *GitHub* · 2026-11-02 · `💻 code / results`  
  [[Code](https://github.com/latentpaths/policy-surgery)] [[Project](https://www.latentpaths.com/projects/policy-surgery)] ![GitHub stars](https://img.shields.io/github/stars/latentpaths/policy-surgery?style=social)  
  GPT-OSS-120B edits a 4,996-parameter LunarLander PPO actor after its dynamics change. Reversed thrusters: 0 to 226 of 256 held-out episodes. Crosswind and reduced thrust gain 3 to 6 points, and only one of those intervals excludes zero. Separate selection, approval and test seeds, with every failure kept.

</details>

<a id="autonomous-driving"></a>

<details>
<summary><b>Autonomous driving (2)</b></summary>

- **[Weight-Space Programming for Autonomous Driving: From Benchmarks to a Real Car](https://arxiv.org/abs/2612.19363)**  
  Coburg University; Robert Bosch GmbH · *Preprint* · 2026-12-11 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.19363)]  
  An LLM agent reads and edits weights of UniAD and Qwen-Drive without gradient descent. On nuScenes, open-loop planning error falls 9%, but this does not carry over to closed-loop HUGSIM driving. Gains transfer to similar traffic types only. On a 1:6 model car, standstill starts rise from 17% to 92% of frames.

- **[DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing](https://arxiv.org/abs/2612.16385)**  
  Nanyang Technological University; MMLab, The Chinese University of Hong Kong · *Preprint* · 2026-12-10 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.16385)]  
  An LLM agent repairs a frozen TransFuser v6 policy in CARLA by editing 265 of its 69M parameters, with no backpropagation. It wires a cut-in detector neuron to the brake. Strict success on unseen cut-in routes rises from 25.0% to 83.3%, with 93.6% completion on 141 ordinary routes. In MetaDrive, success under localization drift goes from 21.0% to 42.9%.

</details>

## 🧩 Other Domains

*Classifiers, small decision networks and anything else.*

<details>
<summary><b>General (57)</b></summary>

- **[Which Weights Should Change, and by How Much? Machine Unlearning with Language Agents](https://arxiv.org/abs/2612.37502)**  
  Fabio Giampaolo, Stefano Izzo, Sara Amitrano, Francesco Piccialli · *Preprint* · 2026-12-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.37502)]  
  Four open-weight language models edit the weights of six small MNIST classifiers to remove the influence of all or half of mislabeled examples. Edits moved predictions closer to retraining in 46 of 47 cases for full removal but 14 of 47 for partial removal in the initial study. Calibrating strength with retained labels improved agreement in all six networks.

- **[gogoymh/wsp-cu-dm: Weight-Space Programming for Computer-Use Decision Models](https://github.com/gogoymh/wsp-cu-dm)**  
  gogoymh · *GitHub* · 2026-12-18 · `💻 code / results`  
  [[Code](https://github.com/gogoymh/wsp-cu-dm)] [[Model](https://huggingface.co/preconquer/computer-use-2b-v1)] ![GitHub stars](https://img.shields.io/github/stars/gogoymh/wsp-cu-dm?style=social)  
  Rust engine for a local 2B UI action-selection model. It applies fine-tuning or agent-written weight edits through one holdout gate with rollback. Like-for-like, computer-use-2b-v1 adds +3.14 points on one-pass selection over d3.1-nano and shows no significant gain with verification on. An earlier +11.52 point margin was retracted (−0.10 pp one-pass).

- **[jonleinena/taladro](https://github.com/jonleinena/taladro)**  
  jonleinena · *GitHub* · 2026-12-15 · `💻 code / results`  
  [[Code](https://github.com/jonleinena/taladro)] ![GitHub stars](https://img.shields.io/github/stars/jonleinena/taladro?style=social)  
  Parallel Codex agents in Modal Sandboxes edit YOLOv9-s and RF-DETR-n weights directly, without gradient training, and hill-climb COCO mAP. Measured val2017 baselines are 0.4639 and 0.4803. Dev mAP50-95 for YOLOv9-s rose from 0.56664 to 0.56855 (+0.0019) in the best run.

- **[Weight-Space Programming for Dyck-2 Recognition](https://github.com/pmogrelia/Dyck-WeightSpaceProgramming)**  
  Paz Mogrelia, Tejas Mani, Daniel Ahossou, Max Xu · *GitHub* · 2026-12-13 · `💻 code / results`  
  [[Code](https://github.com/pmogrelia/Dyck-WeightSpaceProgramming)] ![GitHub stars](https://img.shields.io/github/stars/pmogrelia/Dyck-WeightSpaceProgramming?style=social)  
  Grok 4.7 and GPT-6 Astra repair or write from scratch the weights of a 2,163-parameter LSTM for Dyck-2. Repairs matched a bias-only fit. Grok's scratch checkpoint scored 99.80% balanced accuracy on the deeper-and-longer split, against 81.35% for the trained LSTM.

- **[Programming weights by reading them](https://github.com/nipunbatra/wsp-tiny)**  
  Sustainability Lab, IIT Gandhinagar · *GitHub* · 2026-12-10 · `💻 code / results`  
  [[Code](https://github.com/nipunbatra/wsp-tiny)] ![GitHub stars](https://img.shields.io/github/stars/nipunbatra/wsp-tiny?style=social)  
  A language model reads and writes the weights of small 8×8 digit classifiers (classes 3, 5, 8) with no gradients and 12 forward calls. Compared with gradient descent and ridge in six settings, e.g. from scratch with 3 shots: 0.944 vs 0.771 and 0.766 held-out accuracy. One agent run per setting; interactive article.

- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://arxiv.org/abs/2612.14947)**  
  Fabian Schmeisser, Nauman Riaz, Khola Naseem, Nabeel Khalid et al. · *Preprint* · 2026-12-09 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.14947)]  
  GPT-6 Astra and three open-weight LLMs repair MNIST and Fashion-MNIST classifiers that have injected parameter faults or training-induced deficiencies, without gradient training. Across nine severely undersampled classifiers, the edits raise test balanced accuracy by about 3.6 points, comparable to targeted fine-tuning. Output-layer modifications account for 146 of 147 accepted repairs.

- **[From Diagnosis to Repair: An Empirical Study of Weight-Space Programming](https://github.com/FabSchmeiss/FromDiagnosisToRepair)**  
  RPTU Kaiserslautern-Landau, DFKI Kaiserslautern · *GitHub* · 2026-12-08 · `💻 code / results`  
  [[Code](https://github.com/FabSchmeiss/FromDiagnosisToRepair)] ![GitHub stars](https://img.shields.io/github/stars/FabSchmeiss/FromDiagnosisToRepair?style=social)  
  Studies whether an editor can diagnose and repair faulty MNIST and Fashion-MNIST classifiers (two MLPs, one small CNN), with numerical comparators. Of 629 unique editor sessions, 147 repairs passed validation and 133 succeeded on held-out data.

- **[Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights](https://arxiv.org/abs/2612.05434)**  
  Aisha Ajmal, Elyas Asadi Shamsabadi, Luming Shen, Daniel Dias-da-Costa · *Preprint* · 2026-12-03 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.05434)] [[Code](https://github.com/aishaajmal-sydney/weights2fix)] ![GitHub stars](https://img.shields.io/github/stars/aishaajmal-sydney/weights2fix?style=social)  
  An LLM agent edits the weights of infrastructure segmentation networks without gradients, in a sandbox that logs and replays every edit. Across five tasks and eleven datasets, it restored 73% of 131 damaged networks (14% for rule-based repair). It beat an equal-budget random search in 181 of 225 cases but barely improved healthy networks.

- **[Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs](https://arxiv.org/abs/2612.01168)**  
  Janis Zenkner, Christian Bartelt, Markus Herre, Mihail Birsan · *Preprint* · 2026-12-01 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2612.01168)]  
  An LLM agent sets every weight of a sparse ReLU network from the training data, under a contract that forbids fitting. On 30 TabArena binary tasks the networks lie on the ROC-AUC/inference-time Pareto front, with a median of 238 nonzero weights. They match EBM, tuned RealMLP and default CatBoost and run 238x faster than TabPFN-3.5. Gradient training of the same architecture is worse on 22 of 30 tasks.

- **[Post-training weight repair for simulation-based inference](https://arxiv.org/abs/2611.41264)**  
  Benedikt Maier, Michael Spannowsky · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41264)]  
  Verified evolutionary functional repair (VEFR) searches for post-training weight changes guided by training-loss gradients. An edit is kept if paired fits on mock datasets show lower error. In a detector-level CP-odd Higgs coupling study with 18 trained networks, all models give more accurate coupling estimates after repair.

- **[Language-model agents map and edit the weights of climate emulators](https://arxiv.org/abs/2611.41428)**  
  Dmitrii Pantiukhin, Ivan Kuznetsov, Kacper Nowak, Boris Shapkin, et al. · *Preprint* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.41428)]  
  Language-model agents, under human supervision, map and edit weights of ML weather and climate emulators. Edited ocean weights lowered DLESyM global near-surface temperature error by 35-38% across five multi-year runs. Editing Pangu-Weather output weights reduced mean cold bias after 60 days from -2.09 to -0.78 K. Edits are targeted fixes.

- **[Zero-Gradient Weight-Space Programming on ChemBERTa-2 and ESM-2](https://github.com/priyamthakar/wsp-chemberta-esm2)**  
  priyamthakar · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/priyamthakar/wsp-chemberta-esm2)] ![GitHub stars](https://img.shields.io/github/stars/priyamthakar/wsp-chemberta-esm2?style=social)  
  Evaluates zero-gradient weight edits by Gemini 4 Neon (56 trajectories) on ChemBERTa-77M and ESM-2 for out-of-distribution property prediction. Edits improve 9/9 scaffold splits (Lipophilicity 0.4995 to 0.637–0.666). Includes permutation controls and Ridge, LightGBM and D-MPNN baselines. WSP trails the strongest baselines.

- **[nandaanumolu/weight_space_programming](https://github.com/nandaanumolu/weight_space_programming)**  
  nandaanumolu · *GitHub* · 2026-11-27 · `💻 code / results`  
  [[Code](https://github.com/nandaanumolu/weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/nandaanumolu/weight_space_programming?style=social)  
  Trains a 16-ReLU, 65-weight network with Adam and by Claude (Opus 5.5) writing every weight from zeros. On a 4x4 chessboard Adam gets 80.0% (90.8% best of 18 runs) and Claude 100.0%. On a ring Adam gets 87.5% and Claude 98.8%. Tested on 2,000 unseen points.

- **[wsp-automode-0.8b](https://github.com/Chiytako/wsp-automode-0.8b)**  
  Chiytako · *GitHub* · 2026-11-26 · `💻 code / results`  
  [[Code](https://github.com/Chiytako/wsp-automode-0.8b)] [[Model](https://huggingface.co/ChiTako/wsp-automode-0.8b)] ![GitHub stars](https://img.shields.io/github/stars/Chiytako/wsp-automode-0.8b?style=social)  
  Gradient-free edits of 8 SwiGLU neurons (0.003264% of weights) in layers 15 and 22 of Qwen3.5-0.8B for Allow/Block action classification, with zero-shot and oracle baselines and causal sanity checks. Locked frozen_test real_cf AUROC is 0.8347. A separate LoRA-trained model-soup track reaches 1.0000.

- **[Temporal Weight Surgery: Repairing Video Grounding with LLM Editors](https://arxiv.org/abs/2611.33339)**  
  Ali Asgarov, Chris Thomas · *Preprint* · 2026-11-24 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.33339)]  
  A general-purpose LLM reads a video-language model's weights and activations, finds where timestamp errors arise and repairs them without gradients. Three GPT-6 Astra sessions trace a dropped digit in TimeLens-8B to one MLP layer; the largest edit gains 7.9 mIoU on 1,215 unseen questions. Every improving edit beats a random edit of its size.

- **[handwired-brain-transformer](https://github.com/sensein/handwired-brain-transformer)**  
  sensein · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/sensein/handwired-brain-transformer)] ![GitHub stars](https://img.shields.io/github/stars/sensein/handwired-brain-transformer?style=social)  
  3D volumetric transformers with hand-written weights, not trained, for segmenting multiscale light-sheet brain volumes from DANDI:000108. Programs have 53 (tissue), 33 (cells) and 330 or 642 (vessels) nonzero weights. On synthetic phantoms, oracle-threshold vessel F1 is 0.79, 0.86 and 0.90 for 13, 26 and 49 directions. There are no real-data accuracy numbers because no labels exist.

- **[TowerBridge: Bridging the Dual-Encoder Modality Gap via Weight-Space Programming](https://arxiv.org/abs/2611.31233)**  
  Hani Alomari, Md Atabuzzaman, Chris Thomas · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31233)]  
  An LLM agent inspects both CLIP towers and writes closed-form weight edits without backpropagation. The agent improves COCO retrieval on all 13 checkpoints. A distilled recipe, TowerBridge, improves COCO retrieval by 16.8 RSUM and Flickr30k by 6.6 on average across 21 CLIP checkpoints, with ImageNet zero-shot drop at most 0.5 points.

- **[Reparameterizing Your Object Detectors for Weight Space Programming](https://arxiv.org/abs/2611.29882)**  
  Chien-Yao Wang · *Preprint* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29882)]  
  IR-ODWSP edits converged object detectors without backpropagation by lifting layers into function-preserving subspaces and folding back with no added parameters or FLOPs. It improves all 26/26 MS COCO settings across 17 detectors (up to +0.31 APs), +1.42 mAP on COCO-O, +2.95 mAP in zero-image repair and +2.79 AP in label-free weather adaptation.

- **[Weight-space programming of Janus-Pro-1B](https://github.com/dataphysician/janus-pro-1b-wsp)**  
  dataphysician · *GitHub* · 2026-11-23 · `💻 code / results`  
  [[Code](https://github.com/dataphysician/janus-pro-1b-wsp)] ![GitHub stars](https://img.shields.io/github/stars/dataphysician/janus-pro-1b-wsp?style=social)  
  An AI programmer (Kimi K3.1 Pro on Cerebras) rewrites a few neurons of Janus-Pro-1B in closed form, with no gradient training. The depth edit raises visual-question answers from 69% to 100% and 55% to 99% on the final test. Hand and orientation tasks are partial, and image-edit tasks are mostly open.

- **[CodeWeights-IDS](https://github.com/faysalchowdhoury/codeweights-ids)**  
  faysalchowdhoury · *GitHub* · 2026-11-22 · `💻 code / results`  
  [[Code](https://github.com/faysalchowdhoury/codeweights-ids)] ![GitHub stars](https://img.shields.io/github/stars/faysalchowdhoury/codeweights-ids?style=social)  
  An agent writes a 22-parameter V2X intrusion detector as commented weight matrices, scored by a gradient-free evaluator on real VeReMi data. Detection F1 is 0.880 against 0.931 for an MLP with 1,029 parameters. The false-positive rate is 0.007 against 0.268. Multiclass F1 is 0.554 against 0.817. It passes a static weight-code audit.

- **[Weight-space programming and mechanistic interpretability for model editing in particle physics](https://arxiv.org/abs/2611.27079)**  
  Raphaël Bonnet-Guerrini, Johann Ioannou-Nikolaides, Troels Petersen · *Preprin