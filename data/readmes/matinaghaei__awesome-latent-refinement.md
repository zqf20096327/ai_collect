<h1 align="center">🧬 Awesome Latent Refinement</h1>
<h3 align="center"><em>Iterative Reasoning & Planning in Latent Space</em></h3>

<p align="center">
  <a href="https://awesome.re">
    <img src="https://awesome.re/badge.svg"/>
  </a>
  <a href="https://github.com/matinaghaei/awesome-latent-refinement/stargazers">
    <img src="https://img.shields.io/github/stars/matinaghaei/awesome-latent-refinement.svg"/>
  </a>
  <a href="https://github.com/matinaghaei/awesome-latent-refinement/blob/main/LICENSE">
    <img src="https://img.shields.io/badge/License-CC0%201.0-lightgrey.svg"/>
  </a>
  <a href="https://github.com/matinaghaei/awesome-latent-refinement/blob/main/CONTRIBUTING.md">
    <img src="https://img.shields.io/badge/PRs-Welcome-brightgreen.svg"/>
  </a>
</p>

<p align="center">
  <img src="cover.jpg" width="650"/>
</p>

<br/>

<p align="center">
  ⭐ If you find this useful, please consider giving the repo a star!
</p>

---

## 🧠 Overview

- [🎯 Aim of the Project](#-aim-of-the-project)
- [🧬 Reasoning Models](#-reasoning-models)
  - [🧠 Dedicated Reasoners](#-dedicated-reasoners)
  - [🔁 Looped Language Models](#-looped-language-models)
- [🎮 Interactive Agents](#-interactive-agents)
  - [🦾 Vision-Language-Action Models](#-vision-language-action-models)
  - [🗺️ Model-Free Planning](#️-model-free-planning)
  - [⏱️ Compute in RL](#-compute-in-rl)
- [🔒 Inclusion Criteria](#-inclusion-criteria)
- [🔗 Related Awesome Lists](#-related-awesome-lists)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## 🎯 Aim of the Project

A person can picture an object from another angle without describing the rotation in words. That offers a useful analogy for model reasoning: what could a model do if it didn’t have to turn every intermediate step into an output token? Working directly with internal representations might let it keep several interpretations open or revise connected parts of a solution together, while still using language when it helps.

The papers in this list explore what models can do with extra computation before they answer or act. A puzzle solver can hold a partial solution in its hidden state and revise it as new conflicts become apparent. A language model can build on earlier latent thoughts or explore several possible lines of reasoning. An agent can plan implicitly: it might work out how to move a box without trapping it in a corner, even though it outputs only its next move.

The repository organizes this work by the kinds of models and agents it studies and links to code, checkpoints, and other artifacts when available.

---

## 🧬 Reasoning Models

Models that repeatedly update or extend latent states to solve a task.

### 🧠 Dedicated Reasoners

Architectures explicitly designed to perform reasoning through iterative latent-state updates.

#### 2026

- **When Do Two Hops Suffice? Learning Reusable Composition in Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2612.15632-b31b1b.svg)](https://arxiv.org/abs/2612.15632) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://physicsru.github.io/two-hops-suffice/)

- **Scaling Latent Width: Dynamic-Width Looped Transformers for Non-Monotonic Constraint Satisfaction**. [![arXiv](https://img.shields.io/badge/arXiv-2612.14915-b31b1b.svg)](https://arxiv.org/abs/2612.14915)

- **Unleashing the Intuition Potential of Looped Reasoning Models with Memory-Based Steering**. [![arXiv](https://img.shields.io/badge/arXiv-2612.08401-b31b1b.svg)](https://arxiv.org/abs/2612.08401)

- **Looped mdlARC**: "Autoregressive transformer trained from scratch w/o LLMs". [![Paper](https://img.shields.io/badge/Paper-ARC%20Prize-blue.svg)](https://www.kaggle.com/competitions/arc-prize-2026-paper-track/writeups/looped-mdlarc-autoregressive-transformer-trained) [![Website](https://img.shields.io/badge/Website-Blog-blue.svg)](https://mvakde.github.io/blog/looped-mdlarc/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/mvakde/mdlARC) [![Website](https://img.shields.io/badge/Website-Weights%20%26%20Data-blue.svg)](https://github.com/mvakde/mdlARC/releases/tag/v3.1-nov2026) [![Website](https://img.shields.io/badge/Website-Kaggle%20Notebook-blue.svg)](https://www.kaggle.com/code/mithilavakde/440e-1024d) [![Website](https://img.shields.io/badge/Website-ARC%20Data%20Squeeze-blue.svg)](https://github.com/mvakde/arc-data-squeeze)

- **Circular Predictive Coding Unlocks Effective Depth**. [![arXiv](https://img.shields.io/badge/arXiv-2611.27610-b31b1b.svg)](https://arxiv.org/abs/2611.27610) [![Website](https://img.shields.io/badge/Website-Demo-blue.svg)](https://rel-int.github.io/CircularEP/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/rel-int/CircularEP)

- **EBR**: "Energy-Based Reasoners: Your Recurrent Reasoner Should Be an Energy-Based Model". [![arXiv](https://img.shields.io/badge/arXiv-2611.08977-b31b1b.svg)](https://arxiv.org/abs/2611.08977) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://energy-based-reasoners.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/wwillchen/ebr) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/wxingxu/ebr)

- **BoD**: "Best-of-Depth: Learning Exploratory Dynamics in Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2611.04663-b31b1b.svg)](https://arxiv.org/abs/2611.04663)

- **Inside the Loop: A Mechanistic Study of Looped Transformers on Permutation Traversal**. [![arXiv](https://img.shields.io/badge/arXiv-2610.24135-b31b1b.svg)](https://arxiv.org/abs/2610.24135) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/magnus-sesodia/insidetheloop)

- **InfiLoop**: "Scaling to Tens of Thousands of Test-Time Iterations with Loop-Native Attention Residuals". [![arXiv](https://img.shields.io/badge/arXiv-2610.11570-b31b1b.svg)](https://arxiv.org/abs/2610.11570) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/pixeli99/InfiLoop) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Sudoku-yellow.svg)](https://huggingface.co/pengxiang/InfiLoop-Sudoku)

- **PaTh**: "Think Before You Paint: Recursive Latent Reasoning for Diffusion Models". [![arXiv](https://img.shields.io/badge/arXiv-2610.09876-b31b1b.svg)](https://arxiv.org/abs/2610.09876)

- **What Limits Recursive Reasoning Models: Optimization, Architecture and Test-Time Scaling**. [![arXiv](https://img.shields.io/badge/arXiv-2609.39967-b31b1b.svg)](https://arxiv.org/abs/2609.39967)

- **TAPS**: "Scheduling Recursive Reasoning in Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2609.36653-b31b1b.svg)](https://arxiv.org/abs/2609.36653) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/ElvisWang111/scheduling-recursive-reasoning-in-looped-transformers)

- **Not All Thinking is Created Equal: Latent Reasoning Discovers a Recurrent Search Algorithm for Depth Generalization**. [![arXiv](https://img.shields.io/badge/arXiv-2609.35643-b31b1b.svg)](https://arxiv.org/abs/2609.35643)

- **LRT**: "Latent Recurrent Thoughts: Recurrent Refinement of Proposed Latents for Reasoning with Frozen LLMs". [![arXiv](https://img.shields.io/badge/arXiv-2609.01117-b31b1b.svg)](https://arxiv.org/abs/2609.01117) [![Paper](https://img.shields.io/badge/Paper-ACL-blue.svg)](https://aclanthology.org/2026.findings-emnlp.578/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/czl-david/latent-recurrent-thoughts)

- **CoRe**: "Think Shallow, Solve Deep: Controlling Recurrent Dynamics for Reliable Test-Time Depth". [![arXiv](https://img.shields.io/badge/arXiv-2608.18222-b31b1b.svg)](https://arxiv.org/abs/2608.18222)

- **BDH-CQ**: "In-Context Learning with Recurrent Latent Reasoning". [![arXiv](https://img.shields.io/badge/arXiv-2608.09888-b31b1b.svg)](https://arxiv.org/abs/2608.09888) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://pathway.com/research/bdh-explainer/conclusion)

- **When Does Recurrence Become an Algorithm? Convergence Selection in Weight-Tied Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2607.20594-b31b1b.svg)](https://arxiv.org/abs/2607.20594) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://recurrence.stonezhang.com/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/tongmd/recurrent-circuits)

- **FPRM**: "Fixed-Point Reasoners: Stable and Adaptive Deep Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2606.18206-b31b1b.svg)](https://arxiv.org/abs/2606.18206) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=s66nL9PEw1) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/nilskiKonjIzDunava/fprm)

- **R-MDM**: "Recursive Scaling in Masked Diffusion Models". [![arXiv](https://img.shields.io/badge/arXiv-2606.18022-b31b1b.svg)](https://arxiv.org/abs/2606.18022) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/pdf/b3cd08f7079ff7ce5f390c1261ad460247c4a93f.pdf)

- **Loop-OWM**: "Slots, Transitions, Loops: Learning Composable World Models for ARC". [![arXiv](https://img.shields.io/badge/arXiv-2606.12316-b31b1b.svg)](https://arxiv.org/abs/2606.12316)

- **EqR**: "Equilibrium Reasoners: Learning Attractors Enables Scalable Reasoning". [![arXiv](https://img.shields.io/badge/arXiv-2605.21488-b31b1b.svg)](https://arxiv.org/abs/2605.21488) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/locuslab/EqR)

- **One Step Forward and K Steps Back: Better Reasoning with Denoising Recursion Models**. [![arXiv](https://img.shields.io/badge/arXiv-2604.18839-b31b1b.svg)](https://arxiv.org/abs/2604.18839) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/wwwwwwwwz/DenoisingRecursionModels)
- **Thinking Deeper, Not Longer: Depth-Recurrent Transformers for Compositional Generalization**. [![arXiv](https://img.shields.io/badge/arXiv-2603.21676-b31b1b.svg)](https://arxiv.org/abs/2603.21676)

- **Recursive Inference Machines for Neural Reasoning**. [![arXiv](https://img.shields.io/badge/arXiv-2603.05234-b31b1b.svg)](https://arxiv.org/abs/2603.05234)
- **SE-RRM**: "Symbol-Equivariant Recurrent Reasoning Models". [![arXiv](https://img.shields.io/badge/arXiv-2603.02193-b31b1b.svg)](https://arxiv.org/abs/2603.02193) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ml-jku/SE-RRM)
- **Tiny Recursive Reasoning with Mamba-2 Attention Hybrid**. [![arXiv](https://img.shields.io/badge/arXiv-2602.12078-b31b1b.svg)](https://arxiv.org/abs/2602.12078)
- **LoopViT**: "Scaling Visual ARC with Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2602.02156-b31b1b.svg)](https://arxiv.org/abs/2602.02156) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/WenjieShu/LoopViT)

- **Are Your Reasoning Models Reasoning or Guessing? A Mechanistic Analysis of Hierarchical Reasoning Models**. [![arXiv](https://img.shields.io/badge/arXiv-2601.10679-b31b1b.svg)](https://arxiv.org/abs/2601.10679) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/arcprize/hierarchical-reasoning-model-analysis)

#### 2025

- **Your Latent Reasoning is Secretly Policy Improvement Operator**. [![arXiv](https://img.shields.io/badge/arXiv-2511.16886-b31b1b.svg)](https://arxiv.org/abs/2511.16886) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/machinestein/Deep-Improvement-Supervision)

- **TRM**: "Less is More: Recursive Reasoning with Tiny Networks". [![arXiv](https://img.shields.io/badge/arXiv-2510.04871-b31b1b.svg)](https://arxiv.org/abs/2510.04871) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/SamsungSAILMontreal/TinyRecursiveModels)

- **HRM**: "Hierarchical Reasoning Model". [![arXiv](https://img.shields.io/badge/arXiv-2506.21734-b31b1b.svg)](https://arxiv.org/abs/2506.21734) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/sapientinc/HRM) [![HuggingFace](https://img.shields.io/badge/HuggingFace-ARC--2-yellow.svg)](https://huggingface.co/sapientinc/HRM-checkpoint-ARC-2) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Sudoku-yellow.svg)](https://huggingface.co/sapientinc/HRM-checkpoint-sudoku-extreme) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Maze-yellow.svg)](https://huggingface.co/sapientinc/HRM-checkpoint-maze-30x30-hard)

#### Earlier

- **On the Role of Depth and Looping for In-Context Learning with Task Diversity**. [![arXiv](https://img.shields.io/badge/arXiv-2410.21698-b31b1b.svg)](https://arxiv.org/abs/2410.21698)

- **Can Looped Transformers Learn to Implement Multi-step Gradient Descent for In-context Learning?**. [![arXiv](https://img.shields.io/badge/arXiv-2410.08292-b31b1b.svg)](https://arxiv.org/abs/2410.08292) [![Paper](https://img.shields.io/badge/Paper-PMLR-blue.svg)](https://proceedings.mlr.press/v235/gatmiry24b.html)

- **On Logical Extrapolation for Mazes with Recurrent and Implicit Networks**. [![arXiv](https://img.shields.io/badge/arXiv-2410.03020-b31b1b.svg)](https://arxiv.org/abs/2410.03020) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/mines-opt-ml/maze-extrapolation)

- **Looped Transformers for Length Generalization**. [![arXiv](https://img.shields.io/badge/arXiv-2409.15647-b31b1b.svg)](https://arxiv.org/abs/2409.15647) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/UW-Madison-Lee-Lab/looped-tf) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=2edigk8yoU) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://sites.google.com/wisc.edu/looped-transformers-for-lengen/home)

- **Looped Transformers are Better at Learning Learning Algorithms**. [![arXiv](https://img.shields.io/badge/arXiv-2311.12424-b31b1b.svg)](https://arxiv.org/abs/2311.12424) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/Leiay/looped_transformer) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=HHbRxoDTxE)

- **Path Independent Equilibrium Models Can Better Exploit Test-Time Computation**. [![arXiv](https://img.shields.io/badge/arXiv-2211.09961-b31b1b.svg)](https://arxiv.org/abs/2211.09961) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://proceedings.neurips.cc/paper_files/paper/2022/hash/331c41353b053683e17f7c88a797701d-Abstract-Conference.html)

- **End-to-end Algorithm Synthesis with Recurrent Networks: Logical Extrapolation Without Overthinking**. [![arXiv](https://img.shields.io/badge/arXiv-2202.05826-b31b1b.svg)](https://arxiv.org/abs/2202.05826) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=PPjSKy40XUB) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/aks2203/deep-thinking)

- **Can You Learn an Algorithm? Generalizing from Easy to Hard Problems with Recurrent Networks**. [![arXiv](https://img.shields.io/badge/arXiv-2106.04537-b31b1b.svg)](https://arxiv.org/abs/2106.04537) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=Tsp2PL7-GQ) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/aks2203/deep-thinking)
### 🔁 Looped Language Models

Language models that reason by repeatedly updating or extending latent states, such as by looping layers or feeding hidden states back as inputs.

#### 2026

- **FastLoop**: "Accelerating Inference of Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2612.43564-b31b1b.svg)](https://arxiv.org/abs/2612.43564) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/David-Berghaus/fastloop)

- **U-Loop**: "Rethinking Recurrent Computation in Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2612.41726-b31b1b.svg)](https://arxiv.org/abs/2612.41726)

- **Good Readers Can Be Poor Writers: KV Cache Reuse in Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2612.41143-b31b1b.svg)](https://arxiv.org/abs/2612.41143) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ElementQi/looped-kv)

- **Marlin**: "Recurrent KV Memory for Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2612.39723-b31b1b.svg)](https://arxiv.org/abs/2612.39723)

- **Reversal Blocking: Which Steps Must Stay in a Transformer's Chain of Thought?**. [![arXiv](https://img.shields.io/badge/arXiv-2612.38583-b31b1b.svg)](https://arxiv.org/abs/2612.38583) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/smart-pigsy/reversal-blocking-cot) [![Website](https://img.shields.io/badge/Website-Weights-blue.svg)](https://github.com/smart-pigsy/reversal-blocking-cot/tree/main/weights) [![Website](https://img.shields.io/badge/Website-Data-blue.svg)](https://github.com/smart-pigsy/reversal-blocking-cot/tree/main/data)

- **Post-Training Loops Do Work in Hybrid LLMs**. [![arXiv](https://img.shields.io/badge/arXiv-2612.36244-b31b1b.svg)](https://arxiv.org/abs/2612.36244)

- **OmegaLoop**: "Towards Scalable Deep Looping in Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2612.35519-b31b1b.svg)](https://arxiv.org/abs/2612.35519)

- **The Depth Tax: How Looped Language Models Spend Recurrence Across Languages**. [![arXiv](https://img.shields.io/badge/arXiv-2612.35043-b31b1b.svg)](https://arxiv.org/abs/2612.35043)

- **ELM**: "Expanding Language Models: An Alternative Path for Test-Time Scaling". [![arXiv](https://img.shields.io/badge/arXiv-2612.33003-b31b1b.svg)](https://arxiv.org/abs/2612.33003)

- **A Shared Causal Interface for Variable Binding Across Language Model Architectures**. [![arXiv](https://img.shields.io/badge/arXiv-2612.32943-b31b1b.svg)](https://arxiv.org/abs/2612.32943) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/XrazyMee/shared-causal-binding-interface)

- **Do Loops Count as Reasoning Steps? On the Nature of Recurrence in Pretrained Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2612.25599-b31b1b.svg)](https://arxiv.org/abs/2612.25599) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://zhusq20.github.io/LoopMechanism/)

- **Don't Restart the Loop: Carrying State in Looped Diffusion Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2612.24815-b31b1b.svg)](https://arxiv.org/abs/2612.24815)

- **Depth Without Composition: Why Pretrained Looped Language Models Fail Latent Two-Hop Reasoning**. [![arXiv](https://img.shields.io/badge/arXiv-2612.17704-b31b1b.svg)](https://arxiv.org/abs/2612.17704)

- **LoopBit: Low-Bit Looped LLMs Whose Loops Learn to Refine**. [![arXiv](https://img.shields.io/badge/arXiv-2612.15928-b31b1b.svg)](https://arxiv.org/abs/2612.15928)

- **MixLoop**: "Mixed-Depth Serving of Looped Language Models via Model-System Co-Design". [![arXiv](https://img.shields.io/badge/arXiv-2612.15467-b31b1b.svg)](https://arxiv.org/abs/2612.15467)

- **Loop Deeper or Branch Wider? Final-Loop Mixtures for Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2612.04683-b31b1b.svg)](https://arxiv.org/abs/2612.04683)

- **Recurloop**: "Recurloop Transformer: Superposition Across Depth and Tokens". [![arXiv](https://img.shields.io/badge/arXiv-2612.03907-b31b1b.svg)](https://arxiv.org/abs/2612.03907) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/zgcagi/Recurloop) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/zgcagi/recurloop) [![Website](https://img.shields.io/badge/Website-Data-blue.svg)](https://huggingface.co/datasets/zgcagi/ZGCM-Recurloop-Data)

- **Shallow Training, Deep Gains: Scaling Reward Fine-Tuning Across Depths in Looped Models**. [![arXiv](https://img.shields.io/badge/arXiv-2612.03067-b31b1b.svg)](https://arxiv.org/abs/2612.03067) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://doczbs.github.io/ShallowTraining/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/DocZbs/ShallowTraining)

- **ELP**: "Evolving Loop Programs: Discovering How Frozen Transformers Should Loop". [![arXiv](https://img.shields.io/badge/arXiv-2611.41108-b31b1b.svg)](https://arxiv.org/abs/2611.41108) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://hulab.page/elp_page/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/vibe-hust/elp_code)

- **VLoop**: "Thinking Deeper, Not Longer: Adaptive Looped Latent Reasoning for Video". [![arXiv](https://img.shields.io/badge/arXiv-2611.40542-b31b1b.svg)](https://arxiv.org/abs/2611.40542) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://vision.cs.utexas.edu/projects/vloop/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/jbistanbul/vloop) [![HuggingFace](https://img.shields.io/badge/HuggingFace-7B-yellow.svg)](https://huggingface.co/jbistanbul/VLoop-7B) [![HuggingFace](https://img.shields.io/badge/HuggingFace-8B-yellow.svg)](https://huggingface.co/jbistanbul/VLoop-8B)

- **MoTA: Moment-Tilted Attention for Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2611.39477-b31b1b.svg)](https://arxiv.org/abs/2611.39477)

- **Altum**: "Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting". [![arXiv](https://img.shields.io/badge/arXiv-2611.38273-b31b1b.svg)](https://arxiv.org/abs/2611.38273) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://www.jiajunfan.com/projects/looped-transformers/)

- **RLD**: "Rectifying Latent Dynamics inside Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2611.37814-b31b1b.svg)](https://arxiv.org/abs/2611.37814)

- **Towards One-Loop Inference for Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2611.37142-b31b1b.svg)](https://arxiv.org/abs/2611.37142)

- **Learning from Recurrence: Internalizing Depth-Induced Preferences in Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2611.33468-b31b1b.svg)](https://arxiv.org/abs/2611.33468)

- **SwiftLoop**: "Selective Refinement for Adaptive Implicit Reasoning in Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2611.31481-b31b1b.svg)](https://arxiv.org/abs/2611.31481)

- **GLM-5.4**: "Toward Generalized Coding with Our First Loop Transformer". [![Website](https://img.shields.io/badge/Website-Blog-blue.svg)](https://z.ai/blog/glm-5.4?lang=en) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/zai-org/glm-54)

- **Loop-Count Schedules in Looped Transformers: An Empirical Study**. [![arXiv](https://img.shields.io/badge/arXiv-2611.29704-b31b1b.svg)](https://arxiv.org/abs/2611.29704) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/kvoyager/gatedloop-transformer)

- **Rectified Looped Transformer**. [![arXiv](https://img.shields.io/badge/arXiv-2611.16265-b31b1b.svg)](https://arxiv.org/abs/2611.16265) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://mushengli.dev/blogs/rectified-looped-transformer/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/Liusuthu/Rectified-Looped-Transformer) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/Liusuthu/rectified-looped-transformer-rlt)

- **Loopback Transformer: Towards a Unified View of Residual Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2611.07226-b31b1b.svg)](https://arxiv.org/abs/2611.07226) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://yancyou.github.io/Loopback_page/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/yancyou/Loopback)

- **LoopDuet**: "Not All Loops Cost the Same: Phase-Dependent Depth for Serving Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2611.07211-b31b1b.svg)](https://arxiv.org/abs/2611.07211)

- **LooM**: "Loop-Invariant Memory for Causal Encoder-Decoder Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2611.06835-b31b1b.svg)](https://arxiv.org/abs/2611.06835)

- **ARLoop**: "Fully-Open Pre-trained Looped Transformers with Attention Residuals". [![arXiv](https://img.shields.io/badge/arXiv-2611.05234-b31b1b.svg)](https://arxiv.org/abs/2611.05234) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/OSU-NLP-Group/ARLoop) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/osunlp/arloop)

- **There Is No Free Loop: When Does Looping a Trained Model Pay for Its Inference Compute?**. [![arXiv](https://img.shields.io/badge/arXiv-2610.42030-b31b1b.svg)](https://arxiv.org/abs/2610.42030) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://www.microsoft.com/en-us/research/publication/there-is-no-free-loop-when-does-looping-a-trained-model-pay-for-its-inference-compute/)

- **How to Loop Your Transformer: Loop Scaling, Specialization, and Parallel Inference**. [![arXiv](https://img.shields.io/badge/arXiv-2610.40325-b31b1b.svg)](https://arxiv.org/abs/2610.40325)

- **Cross-Loop Query Handoff: How Later Loops Redirect Two-Hop Retrieval in the Ouro Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2610.34639-b31b1b.svg)](https://arxiv.org/abs/2610.34639) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/Muuzzziiy/cql-handoff)

- **AsymLoop**: "Asymmetric Looped Transformers: Fixed Global Representations for an Iterative Decoder". [![arXiv](https://img.shields.io/badge/arXiv-2610.28489-b31b1b.svg)](https://arxiv.org/abs/2610.28489) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=Uf1hyKjI0d) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://liangchengbupt.github.io/AsymLoop-Project/)

- **UpLoop**: "Upcycling Large Language Models with Gated Loop". [![arXiv](https://img.shields.io/badge/arXiv-2610.25004-b31b1b.svg)](https://arxiv.org/abs/2610.25004)

- **ELR**: "One Model to Loop Them All: Elastic Latent Recurrence for Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2610.12582-b31b1b.svg)](https://arxiv.org/abs/2610.12582)

- **LoopOPD / D-LoopOPD**: "Recurrent Self-Improvement: Dynamic Cross-Loop On-Policy Distillation for Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2610.10623-b31b1b.svg)](https://arxiv.org/abs/2610.10623) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://wanglne.github.io/LoopOPD-page/)

- **Towards Looped Models Done Right, Part II: Rethinking at Fixed Points**. [![arXiv](https://img.shields.io/badge/arXiv-2610.06833-b31b1b.svg)](https://arxiv.org/abs/2610.06833) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ifm-ai/xllm-loop) [![Website](https://img.shields.io/badge/Website-Checkpoints-blue.svg)](https://github.com/ifm-ai/xllm-loop/blob/main/release/paper-part2/README.md#artifacts)

- **ALoDLM**: "Adaptively Looped Diffusion Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2610.04198-b31b1b.svg)](https://arxiv.org/abs/2610.04198) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://alo-dlm.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/amazon-science/ALoDLM) [![HuggingFace](https://img.shields.io/badge/HuggingFace-1.7B-yellow.svg)](https://huggingface.co/amazon/ALoDLM-1.7B) [![HuggingFace](https://img.shields.io/badge/HuggingFace-8B-yellow.svg)](https://huggingface.co/amazon/ALoDLM-8B)

- **LPT**: "The Surprising Effectiveness of Shared Memory in Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2610.02383-b31b1b.svg)](https://arxiv.org/abs/2610.02383) [![Website](https://img.shields.io/badge/Website-Blog-blue.svg)](https://research.ibm.com/blog/what-if-sharing-memory-could-make-ai-smarter)

- **LOOM**: "Looping Beyond Twice: A Scalable Recipe for Looped Mixture-of-Experts". [![arXiv](https://img.shields.io/badge/arXiv-2610.01153-b31b1b.svg)](https://arxiv.org/abs/2610.01153)

- **Closing the Loop: Practical Training Recipes for Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2610.00673-b31b1b.svg)](https://arxiv.org/abs/2610.00673) [![Website](https://img.shields.io/badge/Website-Blog-blue.svg)](https://habr.com/ru/companies/sberbank/articles/1111372/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ai-forever/OrbitLM) [![HuggingFace](https://img.shields.io/badge/HuggingFace-1.8B-yellow.svg)](https://huggingface.co/ai-forever/OrbitLM-1.8B-Thinking)

- **LoopVL**: "Recurrent Visual Intelligence". [![arXiv](https://img.shields.io/badge/arXiv-2609.38426-b31b1b.svg)](https://arxiv.org/abs/2609.38426) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/Tier-Flow/LoopVL) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Model-yellow.svg)](https://huggingface.co/TierFlow/LoopVL) [![Website](https://img.shields.io/badge/Website-Demo-blue.svg)](https://huggingface.co/spaces/TierFlow/loopvl) [![Website](https://img.shields.io/badge/Website-Benchmark%20Data-blue.svg)](https://github.com/Tier-Flow/LoopVL/releases/tag/benchmark-assets-v1)

- **What Makes Recurrence Effective in Looped Language Models?**. [![arXiv](https://img.shields.io/badge/arXiv-2609.36636-b31b1b.svg)](https://arxiv.org/abs/2609.36636) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://spherelab.ai/looplm/) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/Mihara-bot/looplm)

- **Loop Dropout**: "Regularizing Shared Updates in Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2609.34218-b31b1b.svg)](https://arxiv.org/abs/2609.34218) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/NUS-HPC-AI-Lab/loop-dropout)

- **RecurTrace**: "RecurTrace: Adaptive Latent Reasoning with Loop-Time Memory". [![arXiv](https://img.shields.io/badge/arXiv-2609.03379-b31b1b.svg)](https://arxiv.org/abs/2609.03379)

- **MixerLoop**: "Allocating Recurrent Compute in Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2608.18230-b31b1b.svg)](https://arxiv.org/abs/2608.18230) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ruhai-lin/MixerLoop) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/ruhai-lin/MixerLoop)

- **Loop the Loopies!**. [![arXiv](https://img.shields.io/badge/arXiv-2607.16051-b31b1b.svg)](https://arxiv.org/abs/2607.16051) [![Code](https://img.shields.io/badge/Code-Training-green.svg)](https://github.com/zitian-gao/megatron-lm) [![Code](https://img.shields.io/badge/Code-Transformers-green.svg)](https://github.com/zitian-gao/transformers) [![Code](https://img.shields.io/badge/Code-vLLM-green.svg)](https://github.com/zitian-gao/vllm) [![HuggingFace](https://img.shields.io/badge/HuggingFace-20B--A2B-yellow.svg)](https://huggingface.co/zitian-gao/Loopie-20B-A2B-preview) [![HuggingFace](https://img.shields.io/badge/HuggingFace-6B--A0.6B-yellow.svg)](https://huggingface.co/zitian-gao/Loopie-6B-A0.6B-preview)

- **DeepLoop**: "Depth Scaling for Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2607.13491-b31b1b.svg)](https://arxiv.org/abs/2607.13491) [![Website](https://img.shields.io/badge/Website-Project-blue.svg)](https://yifanzhang-pro.github.io/DeepLoop/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/lszshu/DeepLoop)

- **DiscoLoop**: "Looping Discrete Embeddings and Continuous Hidden States for Multi-hop Reasoning". [![arXiv](https://img.shields.io/badge/arXiv-2607.00341-b31b1b.svg)](https://arxiv.org/abs/2607.00341) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://hengyuf.github.io/discoloop/)

- **LOTUS**: "Bridging the Gap Between Latent and Explicit Reasoning with Looped Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2606.31779-b31b1b.svg)](https://arxiv.org/abs/2606.31779) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://yingfan-bot.github.io/lotus/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/yingfan-bot/lotus) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/yingfanbot/looped-padded)

- **LoopCoder-v2**: "Only Loop Once for Efficient Test-Time Computation Scaling". [![arXiv](https://img.shields.io/badge/arXiv-2606.18023-b31b1b.svg)](https://arxiv.org/abs/2606.18023) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://ids-lab-asia.github.io/projects/loopcoder/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/CSJianYang/LoopCoder) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Model-yellow.svg)](https://huggingface.co/Multilingual-Multimodal-NLP/LoopCoder-V2)

- **Entropy-Gated Latent Recursion**. [![arXiv](https://img.shields.io/badge/arXiv-2606.16620-b31b1b.svg)](https://arxiv.org/abs/2606.16620) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://neurips.cc/virtual/2026/poster/152175)

- **TYLER**: "Typed Latent Reasoning for Language Models: When to Think, What to Compute, and How Much to Allocate". [![arXiv](https://img.shields.io/badge/arXiv-2606.16360-b31b1b.svg)](https://arxiv.org/abs/2606.16360) [![Paper](https://img.shields.io/badge/Paper-ACL-blue.svg)](https://aclanthology.org/2026.emnlp-main.2004/) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://typed-latent-reasoning.github.io/)

- **Observable Patterns Are Not Explanations: A Causal-Geometric Analysis of Latent Reasoning Models**. [![arXiv](https://img.shields.io/badge/arXiv-2606.12689-b31b1b.svg)](https://arxiv.org/abs/2606.12689) [![Paper](https://img.shields.io/badge/Paper-EMNLP-blue.svg)](https://aclanthology.org/2026.emnlp-main.83/) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://europe.naverlabs.com/research/publications/observable-patterns-are-not-explanations-a-causal-geometric-analysis-of-latent-reasoning-models/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/darpanaswal/InterpretingLatents) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/darpanaswal/interpretinglatents)

- **Some Tokens Think, Others Remember: Separating Compute and Capacity in LLMs**. [![arXiv](https://img.shields.io/badge/arXiv-2605.30202-b31b1b.svg)](https://arxiv.org/abs/2605.30202v2)

- **STARS**: "Stabilizing Recurrent Dynamics for Test-Time Scalable Latent Reasoning in Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2605.26733-b31b1b.svg)](https://arxiv.org/abs/2605.26733) [![Paper](https://img.shields.io/badge/Paper-ICML-blue.svg)](https://proceedings.mlr.press/v306/yang26t.html) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/njuyxw/STARS)

- **Training-Free Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2605.23872-b31b1b.svg)](https://arxiv.org/abs/2605.23872)

- **LT2: Linear-Time Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2605.20670-b31b1b.svg)](https://arxiv.org/abs/2605.20670) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/chili-lab/LT2)

- **HRM-Text**: "Efficient Pretraining Beyond Scaling". [![arXiv](https://img.shields.io/badge/arXiv-2605.20613-b31b1b.svg)](https://arxiv.org/abs/2605.20613) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://www.sapient.inc/en/hrm-text) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/sapientinc/HRM-Text) [![Code](https://img.shields.io/badge/Code-Data%20Pipeline-green.svg)](https://github.com/sapientinc/data_io) [![HuggingFace](https://img.shields.io/badge/HuggingFace-1B-yellow.svg)](https://huggingface.co/sapientinc/HRM-Text-1B)

- **LoopUS**: "Recasting Pretrained LLMs into Looped Latent Refinement Models". [![arXiv](https://img.shields.io/badge/arXiv-2605.11011-b31b1b.svg)](https://arxiv.org/abs/2605.11011) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://thrillcrazyer.github.io/LoopUS) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/Thrillcrazyer/LoopUS) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/Thrillcrazyer/loopus)

- **Sparse Layers are Critical to Scaling Looped Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2605.09165-b31b1b.svg)](https://arxiv.org/abs/2605.09165) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ml-ryanlee/looped-moe-scaling) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://neurips.cc/virtual/2026/poster/148156)

- **MELT**: "Memory-Efficient Looped Transformer: Decoupling Compute from Memory in Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2605.07721-b31b1b.svg)](https://arxiv.org/abs/2605.07721)

- **Parcae**: "Scaling Laws For Stable Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2604.12946-b31b1b.svg)](https://arxiv.org/abs/2604.12946) [![Paper](https://img.shields.io/badge/Paper-COLM-blue.svg)](https://proceedings.colm.cc/paper_files/paper/2026/hash/881259965dacb9f42967aae84a157283-Abstract-Conference.html) [![Website](https://img.shields.io/badge/Website-Project-blue.svg)](https://sandyresearch.github.io/parcae/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/sandyresearch/parcae) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/SandyResearch/parcae)

- **A Mechanistic Analysis of Looped Reasoning Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2604.11791-b31b1b.svg)](https://arxiv.org/abs/2604.11791) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/HughBlayney/looped-mechanistic-analysis)

- **Loop, Think, & Generalize: Implicit Reasoning in Recurrent-Depth Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2604.07822-b31b1b.svg)](https://arxiv.org/abs/2604.07822) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/OSU-NLP-Group/Loop-Think-Generalize)

- **Thinking in Latents: Adaptive Anchor Refinement for Implicit Reasoning in LLMs**. [![arXiv](https://img.shields.io/badge/arXiv-2603.15051-b31b1b.svg)](https://arxiv.org/abs/2603.15051) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=fyWD8DDPKE)
- **Thinking into the Future: Latent Lookahead Training for Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2603.20219-b31b1b.svg)](https://arxiv.org/abs/2603.20219) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=6eAZXd2Rei) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://machinelearning.apple.com/research/latent-lookahead)

- **LoopRPT**: "Reinforcement Pre-Training for Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2603.19714-b31b1b.svg)](https://arxiv.org/abs/2603.19714) [![Website](https://img.shields.io/badge/Website-NeurIPS%20Slides-blue.svg)](https://nips.cc/media/neurips-2026/Slides/150580.pdf)

- **Adaptive Loops and Memory in Transformers: Think Harder or Know More?**. [![arXiv](https://img.shields.io/badge/arXiv-2603.08391-b31b1b.svg)](https://arxiv.org/abs/2603.08391) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/pdf/4dc256baa47991af50557a88c5031b61646d672e.pdf)

- **From Growing to Looping: A Unified View of Iterative Computation in LLMs**. [![arXiv](https://img.shields.io/badge/arXiv-2602.16490-b31b1b.svg)](https://arxiv.org/abs/2602.16490)
- **Inner Loop Inference for Pretrained Transformers: Unlocking Latent Capabilities Without Training**. [![arXiv](https://img.shields.io/badge/arXiv-2602.14759-b31b1b.svg)](https://arxiv.org/abs/2602.14759)
- **GTS**: "Inference-Time Scaling of Latent Reasoning with a Learnable Gaussian Thought Sampler". [![arXiv](https://img.shields.io/badge/arXiv-2602.14077-b31b1b.svg)](https://arxiv.org/abs/2602.14077) [![Paper](https://img.shields.io/badge/Paper-EMNLP-blue.svg)](https://aclanthology.org/2026.emnlp-main.341/)
- **LoopFormer**: "Elastic-Depth Looped Transformers for Latent Reasoning via Shortcut Modulation". [![arXiv](https://img.shields.io/badge/arXiv-2602.11451-b31b1b.svg)](https://arxiv.org/abs/2602.11451) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=RzYXb5YWBs) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://loopformer.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ArmenAgha/loopformer) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/ArmenAgha/loopformer)
- **RLTT**: "Prioritize the Process, Not Just the Outcome: Rewarding Latent Thought Trajectories Improves Reasoning in Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2602.10520-b31b1b.svg)](https://arxiv.org/abs/2602.10520) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=cPAgJwcn3h) [![Paper](https://img.shields.io/badge/Paper-ICML-blue.svg)](https://proceedings.mlr.press/v306/williams26b.html) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/jonwill8/RLTT)

- **ANIRA**: "Understanding Dynamic Compute Allocation in Recurrent Transformers". [![arXiv](https://img.shields.io/badge/arXiv-2602.08864-b31b1b.svg)](https://arxiv.org/abs/2602.08864) [![Paper](https://img.shields.io/badge/Paper-ICML-blue.svg)](https://proceedings.mlr.press/v306/moosa26a.html) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/merlresearch/ANIRA)

- **Dynamics Within Latent Chain-of-Thought: An Empirical Study of Causal Structure**. [![arXiv](https://img.shields.io/badge/arXiv-2602.08783-b31b1b.svg)](https://arxiv.org/abs/2602.08783) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=kHB8m3ojGe) [![Paper](https://img.shields.io/badge/Paper-PMLR-blue.svg)](https://proceedings.mlr.press/v306/li26c.html) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/J1mL1/causal-latent-cot)

- **Depth-Recurrent Attention Mixtures: Giving Latent Reasoning the Attention it Deserves**. [![arXiv](https://img.shields.io/badge/arXiv-2601.21582-b31b1b.svg)](https://arxiv.org/abs/2601.21582)

#### 2025

- **Think-at-Hard**: "Selective Latent Iterations to Improve Reasoning Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2511.08577-b31b1b.svg)](https://arxiv.org/abs/2511.08577) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/thu-nics/TaH) [![Paper](https://img.shields.io/badge/Paper-ICML-blue.svg)](https://proceedings.mlr.press/v306/fu26t.html)

- **Teaching Pretrained Language Models to Think Deeper with Retrofitted Recurrence**. [![arXiv](https://img.shields.io/badge/arXiv-2511.07384-b31b1b.svg)](https://arxiv.org/abs/2511.07384) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/mcleish7/retrofitting-recurrence) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/tomg-group-umd/retrofitting-recurrence)

- **LSRL**: "Process-Supervised GRPO on Latent Recurrent States Improves Mathematical Reasoning". [![Paper](https://img.shields.io/badge/Paper-ACL-blue.svg)](https://aclanthology.org/2025.findings-emnlp.669/)

- **Ouro**: "Scaling Latent Reasoning via Looped Language Models". [![arXiv](https://img.shields.io/badge/arXiv-2510.25741-b31b1b.svg)](https://arxiv.org/abs/2510.25741) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://ouro-llm.github.io/) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/ByteDance/ouro)

- **PLT**: "Parallel Loop Transformer (PLT) for Efficient Test-Time Computation Scaling". [![arXiv](https://img.shields.io/badge/arXiv-2510.24824-b31b1b.svg)](https://arxiv.org/abs/2510.24824)

- **Efficient Parallel Samplers for Recurrent-Depth Models and Their Connection to Diffusion Language Models**. [![arXiv](https://img.shields.io/badge/arXiv-2510.14961-b31b1b.svg)](https://arxiv.org/abs/2510.14961) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=z62rRFnNaX) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/seal-rg/recurrent-pretraining)

- **Parallel Test-Time Scaling for Latent Reasoning Models**. [![arXiv](https://img.shields.io/badge/arXiv-2510.07745-b31b1b.svg)](https://arxiv.org/abs/2510.07745) [![Paper](https://img.shields.io/badge/Paper-ACL-blue.svg)](https://aclanthology.org/2026.acl-long.2069/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/ModalityDance/LatentTTS) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/ModalityDance/latent-tts)

- **Encode, Think, Decode: Scaling test-time reasoning with recursive latent thoughts**. [![arXiv](https://img.shields.io/badge/arXiv-2510.07358-b31b1b.svg)](https://arxiv.org/abs/2510.07358) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=jBSye8M3FQ)

- **LaDiR**: "Latent Diffusion Enhances LLMs for Text Reasoning". [![arXiv](https://img.shields.io/badge/arXiv-2510.04573-b31b1b.svg)](https://arxiv.org/abs/2510.04573) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=z5cPEZ4n6i) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://machinelearning.apple.com/research/ladir) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/mk322/LaDiR) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Code--8B-yellow.svg)](https://huggingface.co/mk322/LaDiR-Code-8B) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Countdown--4-yellow.svg)](https://huggingface.co/mk322/LaDiR-CD4)

- **Mixture-of-Recursions: Learning Dynamic Recursive Depths for Adaptive Token-Level Computation**. [![arXiv](https://img.shields.io/badge/arXiv-2507.10524-b31b1b.svg)](https://arxiv.org/abs/2507.10524) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/8b08bbf8b420faa6eeb4020720582ec7-Abstract-Conference.html) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/raymin0223/mixture_of_recursions)

- **CODI**: "Compressing Chain-of-Thought into Continuous Space via Self-Distillation". [![arXiv](https://img.shields.io/badge/arXiv-2502.21074-b31b1b.svg)](https://arxiv.org/abs/2502.21074) [![Paper](https://img.shields.io/badge/Paper-EMNLP-blue.svg)](https://aclanthology.org/2025.emnlp-main.36/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/zhenyi4/codi) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/collections/zen-E/codi) [![Website](https://img.shields.io/badge/Website-GSM8k--Aug-blue.svg)](https://huggingface.co/datasets/zen-E/GSM8k-Aug) [![Website](https://img.shields.io/badge/Website-GSM8k--Aug--NL-blue.svg)](https://huggingface.co/datasets/zen-E/GSM8k-Aug-NL)

- **Reasoning with Latent Thoughts: On the Power of Looped Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-2502.17416-b31b1b.svg)](https://arxiv.org/abs/2502.17416) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=din0lGfZFd)

- **Inner Thinking Transformer: Leveraging Dynamic Depth Scaling to Foster Adaptive Internal Thinking**. [![arXiv](https://img.shields.io/badge/arXiv-2502.13842-b31b1b.svg)](https://arxiv.org/abs/2502.13842)

- **RINS**: "Recursive Inference Scaling: A Winning Path to Scalable Inference in Language and Multimodal Systems". [![arXiv](https://img.shields.io/badge/arXiv-2502.07503-b31b1b.svg)](https://arxiv.org/abs/2502.07503) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/9cf64a372841aee60c059923e3289048-Abstract-Conference.html)

- **Scaling up Test-Time Compute with Latent Reasoning: A Recurrent Depth Approach**. [![arXiv](https://img.shields.io/badge/arXiv-2502.05171-b31b1b.svg)](https://arxiv.org/abs/2502.05171) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/seal-rg/recurrent-pretraining) [![Paper](https://img.shields.io/badge/Paper-NeurIPS-blue.svg)](https://proceedings.neurips.cc/paper_files/paper/2025/hash/3b01972cf31e6fa0fe29e4b8b5c2a0a1-Abstract-Conference.html) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Huginn--0125-yellow.svg)](https://huggingface.co/tomg-group-umd/huginn-0125) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Data-yellow.svg)](https://huggingface.co/datasets/tomg-group-umd/huginn-dataset)

#### Earlier

- **Coconut**: "Training Large Language Models to Reason in a Continuous Latent Space". [![arXiv](https://img.shields.io/badge/arXiv-2412.06769-b31b1b.svg)](https://arxiv.org/abs/2412.06769) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=Itxz7S4Ip3) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/facebookresearch/coconut) [![Paper](https://img.shields.io/badge/Paper-COLM-blue.svg)](https://proceedings.colm.cc/paper_files/paper/2025/hash/ed032b08a8822c3635cdcd961012ce60-Abstract-Conference.html)
- **CoTFormer**: "A Chain-of-Thought Driven Architecture with Budget-Adaptive Computation Cost at Inference". [![arXiv](https://img.shields.io/badge/arXiv-2310.10845-b31b1b.svg)](https://arxiv.org/abs/2310.10845) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=7igPXQFupX) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/epfml/CoTFormer)

- **Universal Transformers**. [![arXiv](https://img.shields.io/badge/arXiv-1807.03819-b31b1b.svg)](https://arxiv.org/abs/1807.03819) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=HyzdRiR9Y7) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/tensorflow/tensor2tensor/blob/master/tensor2tensor/models/research/universal_transformer.py)

### 🚫 Excluded (Reasoning Models)

- text-based self-refinement methods
- branching or search over text outputs alone, including sampling or reranking
- diffusion or generative latent refinement not used for reasoning
- standard feedforward transformers without iterative computation

---

## 🎮 Interactive Agents

Agents that use iterative latent computation to decide how to act in an environment.

### 🦾 Vision-Language-Action Models

Vision-language-action systems that use iterative latent computation to choose actions.

- **PLAR**: "Look Ahead, Speak Once: Latent Reasoning Distilled from Privileged Solver Plans for Long-Horizon Visual Puzzles". [![arXiv](https://img.shields.io/badge/arXiv-2612.15943-b31b1b.svg)](https://arxiv.org/abs/2612.15943) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://amirabaskohi.github.io/PLAR/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/AmirAbaskohi/PLAR) [![HuggingFace](https://img.shields.io/badge/HuggingFace-4B-yellow.svg)](https://huggingface.co/AmirhosseinAbaskohi/PLAR-Qwen3-VL-4B-Thinking)

- **HR-AH**: "Hierarchical Reasoning Action Head for Tiny Vision-Language-Action Models". [![arXiv](https://img.shields.io/badge/arXiv-2611.29813-b31b1b.svg)](https://arxiv.org/abs/2611.29813)

- **PredVLA**: "Predictive Sensorimotor Modeling for Sub-Million-Parameter Robot Manipulation". [![arXiv](https://img.shields.io/badge/arXiv-2608.26673-b31b1b.svg)](https://arxiv.org/abs/2608.26673) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://hiroki-oist.github.io/PredVLA/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/hiroki-oist/PredVLA) [![Website](https://img.shields.io/badge/Website-Weights-blue.svg)](https://github.com/hiroki-oist/PredVLA/tree/main/checkpoints) [![Website](https://img.shields.io/badge/Website-Data-blue.svg)](https://github.com/hiroki-oist/PredVLA/tree/main/data)

- **LoopVLA**: "Learning Sufficiency in Recurrent Refinement for Vision-Language-Action Models". [![arXiv](https://img.shields.io/badge/arXiv-2605.09948-b31b1b.svg)](https://arxiv.org/abs/2605.09948)

- **RD-VLA**: "Recurrent-Depth VLA: Implicit Test-Time Compute Scaling of Vision-Language-Action Models via Latent Iterative Reasoning". [![arXiv](https://img.shields.io/badge/arXiv-2602.07845-b31b1b.svg)](https://arxiv.org/abs/2602.07845) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=hsIm52gD9p) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://rd-vla.github.io/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/rd-vla/rd-vla)

- **LaRA-VLA**: "Latent Reasoning VLA: Latent Thinking and Prediction for Vision-Language-Action Models". [![arXiv](https://img.shields.io/badge/arXiv-2602.01166-b31b1b.svg)](https://arxiv.org/abs/2602.01166) [![Paper](https://img.shields.io/badge/Paper-ICML-blue.svg)](https://proceedings.mlr.press/v306/bai26h.html) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://loveju1y.github.io/Latent-Reasoning-VLA/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/LoveJu1y/LaRA-VLA) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Bridge-yellow.svg)](https://huggingface.co/lovejuly/LaRA-VLA-bridge) [![HuggingFace](https://img.shields.io/badge/HuggingFace-LIBERO-yellow.svg)](https://huggingface.co/lovejuly/LaRA-VLA-libero) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Bridge%20Data-yellow.svg)](https://huggingface.co/datasets/lovejuly/bridge_orig_lerobot) [![HuggingFace](https://img.shields.io/badge/HuggingFace-LIBERO%20Data-yellow.svg)](https://huggingface.co/datasets/lovejuly/libero_lerobot_all)

### 🗺️ Model-Free Planning

Agents trained with reinforcement learning that exhibit planning-like behavior through iterative latent computation, without an explicit world model.

- **Planning as Emergent Behavior in Reinforcement Learning with Relational Hidden States**. [![arXiv](https://img.shields.io/badge/arXiv-2607.18589-b31b1b.svg)](https://arxiv.org/abs/2607.18589)

- **HRM-Agent**: "HRM-Agent: Training a recurrent reasoning model in dynamic environments using reinforcement learning". [![arXiv](https://img.shields.io/badge/arXiv-2510.22832-b31b1b.svg)](https://arxiv.org/abs/2510.22832) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://cerenaut.ai/2026/03/04/hrm-agent-using-the-hierarchical-reasoning-model-in-reinforcement-learning/)

- **Path Channels and Plan Extension Kernels: a Mechanistic Description of Planning in a Sokoban RNN**. [![arXiv](https://img.shields.io/badge/arXiv-2506.10138-b31b1b.svg)](https://arxiv.org/abs/2506.10138) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=aAshH4kQ1v) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/AlignmentResearch/learned-planner)

- **Interpreting Emergent Planning in Model-Free Reinforcement Learning**. [![arXiv](https://img.shields.io/badge/arXiv-2504.01871-b31b1b.svg)](https://arxiv.org/abs/2504.01871) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=DzGe40glxs) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://tuphs28.github.io/projects/interpplanning/) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/tuphs28/emergent-planning/tree/main)

- **Planning in a recurrent neural network that plays Sokoban**. [![arXiv](https://img.shields.io/badge/arXiv-2407.15421-b31b1b.svg)](https://arxiv.org/abs/2407.15421) [![OpenReview](https://img.shields.io/badge/OpenReview-Paper-8E44AD.svg)](https://openreview.net/forum?id=ORxjH9kTp8) [![Code](https://img.shields.io/badge/Code-Analysis-green.svg)](https://github.com/AlignmentResearch/learned-planner) [![Code](https://img.shields.io/badge/Code-Training-green.svg)](https://github.com/AlignmentResearch/train-learned-planner) [![HuggingFace](https://img.shields.io/badge/HuggingFace-Models-yellow.svg)](https://huggingface.co/AlignmentResearch/learned-planner)

- **An Investigation of Model-Free Planning**. [![arXiv](https://img.shields.io/badge/arXiv-1901.03559-b31b1b.svg)](https://arxiv.org/abs/1901.03559) [![Code](https://img.shields.io/badge/Code-Boxoban-green.svg)](https://github.com/google-deepmind/boxoban-levels) [![Paper](https://img.shields.io/badge/Paper-PMLR-blue.svg)](https://proceedings.mlr.press/v97/guez19a.html) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://sites.google.com/view/modelfreeplanning/home)

### ⏱️ Compute in RL

Studies of how internal compute affects agent performance and generalization.

- **AIC**: "Learning When to Think: Adaptive Internal Computation for Reinforcement Learning". [![arXiv](https://img.shields.io/badge/arXiv-2611.10822-b31b1b.svg)](https://arxiv.org/abs/2611.10822)

- **Looped Actor**: "Depth-Recurrent Reasoning Models for Reinforcement Learning". [![arXiv](https://img.shields.io/badge/arXiv-2609.37432-b31b1b.svg)](https://arxiv.org/abs/2609.37432) [![Code](https://img.shields.io/badge/Code-GitHub-green.svg)](https://github.com/camail-official/LoopedActor)

- **FlexLoop: Depth-Elastic Looped Policies for Adaptive Test-Time Computation in Deep RL**. [![arXiv](https://img.shields.io/badge/arXiv-2609.34488-b31b1b.svg)](https://arxiv.org/abs/2609.34488)

- **On the Role of Iterative Computation in Reinforcement Learning**. [![arXiv](https://img.shields.io/badge/arXiv-2602.05999-b31b1b.svg)](https://arxiv.org/abs/2602.05999) [![Website](https://img.shields.io/badge/Website-Link-blue.svg)](https://rajghugare19.github.io/computation-rl/index.html)
### 🚫 Excluded (Interactive Agents)

- model-based RL relying on explicit planning over learned world models
- External tree search over environment actions (e.g., MCTS).
- policies without iterative internal computation
- latent world models used purely for simulation

---

## 🔒 Inclusion Criteria

Papers on this list generally meet the following criteria:

1. **Repeatedly updates or extends latent state at inference time.**
2. **Shared or recurrent computation** across refinement steps
3. **Performance improves with additional internal compute**

---

## 🔗 Related Awesome Lists

Neighboring curated lists and resources on latent reasoning, implicit reasoning, efficient reasoning, and inference-time computation:

- **[Awesome Latent CoT](https://github.com/EIT-NLP/Awesome-Latent-CoT)**  
  Curated resources on latent chain-of-thought reasoning.

- **[Awesome LLM Implicit Reasoning](https://github.com/digailab/awesome-llm-implicit-reasoning)**  
  Papers and resources on implicit reasoning in language models.

- **[Awesome Efficient Reasoning](https://github.com/hemingkx/Awesome-Efficient-Reasoning)**  
  Efficient reasoning methods and inference-time scaling techniques.

- **[Awesome Inference-Time Scaling](https://github.com/ThreeSR/Awesome-Inference-Time-Scaling)**  
  Research on inference-time and test-time scaling.

- **[Awesome Latent Space](https://github.com/YU-deep/Awesome-Latent-Space)**  
  Broad collection of work on latent-space methods across modalities.

- **[Awesome World Models](https://github.com/knightnemo/Awesome-World-Models)**  
  Curated research on world models and latent dynamics.


---

## 🤝 Contributing

Contributions are very welcome!

If you know of a paper, project, implementation, or related resource that fits the scope of this repository, feel free to open a pull request or issue.

Please check the [inclusion criteria](#-inclusion-criteria) before suggesting additions.

If you are unsure whether something belongs, opening an issue for discussion is completely fine.

Please see [CONTRIBUTING.md](./CONTRIBUTING.md) for formatting guidelines.

---

## 📜 License

This work is licensed under the [Creative Commons Zero v1.0 Universal (CC0 1.0)](https://github.com/matinaghaei/awesome-latent-refinement/blob/main/LICENSE).
