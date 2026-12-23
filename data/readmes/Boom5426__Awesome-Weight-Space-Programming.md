<h1 align="center">Awesome Weight-Space Programming</h1>

<p align="center">
  <a href="README_zh.md"><img src="https://img.shields.io/badge/%E8%AF%AD%E8%A8%80-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-24B6A6?style=flat-square&logo=googletranslate&logoColor=white" alt="简体中文" /></a>
  <a href="https://awesome.re"><img src="https://awesome.re/badge.svg" alt="Awesome" /></a>
  <a href="https://github.com/Boom5426/Awesome-Weight-Space-Programming/stargazers"><img src="https://img.shields.io/github/stars/Boom5426/Awesome-Weight-Space-Programming?style=flat-square&logo=github&label=Stars" alt="GitHub stars" /></a>
  <a href="https://github.com/Boom5426/Awesome-Weight-Space-Programming/commits/main"><img src="https://img.shields.io/github/last-commit/Boom5426/Awesome-Weight-Space-Programming?style=flat-square&logo=github&label=Updated" alt="Last update" /></a>
</p>

**Weight-Space Programming (WSP)** explores how language models and other reasoning agents can inspect, construct, and modify neural-network weights with executable procedures. This repository follows direct WSP research, while clearly distinguishing neural-program compilation, hypernetworks, and established model-editing methods as related foundations.

<p align="center">
  <a href="https://boom5426.github.io/Awesome-Weight-Space-Programming/"><img src="https://img.shields.io/badge/Search_%26_Filter-Browse_Catalog-0B6E99?style=for-the-badge" alt="Search and filter Weight-Space Programming research" /></a>
  <a href="https://boom5426.github.io/Awesome-Weight-Space-Programming/landscape.html"><img src="https://img.shields.io/badge/Research_Landscape-Interactive_Map-24B6A6?style=for-the-badge" alt="Explore the interactive weight-space research map" /></a>
</p>

<p align="center">
  <sub>
    <a href="#start-here">Start Here</a> ·
    <a href="#research-papers">Direct WSP</a> ·
    <a href="#weight-centric-inspirations">Weight-Centric</a> ·
    <a href="docs/wsp-evidence.md">Evidence Matrix</a>
  </sub>
</p>


<a id="start-here"></a>
## 🚀 Start Here

A concise guide to key research questions. See the [evaluation guide](docs/wsp-research-opportunities.md) for experimental design.

| Research question | Selected work |
| --- | --- |
| **What can agents do?** | [WSP-Scope](https://arxiv.org/abs/2611.09382) [![GitHub stars](https://img.shields.io/github/stars/WSP-Scope/WSP-Scope-Project.svg?style=flat-square&logo=github&label=Stars)](https://github.com/WSP-Scope/WSP-Scope-Project) · [iWSP](https://arxiv.org/abs/2611.18114) [![GitHub stars](https://img.shields.io/github/stars/csinva/weight-space-programming-autoresearch.svg?style=flat-square&logo=github&label=Stars)](https://github.com/csinva/weight-space-programming-autoresearch) |
| **Can capabilities be installed and retained?** | [WeightCode](https://arxiv.org/abs/2611.25476) [![GitHub stars](https://img.shields.io/github/stars/Gen-Verse/Weight-Intelligence.svg?style=flat-square&logo=github&label=Stars)](https://github.com/Gen-Verse/Weight-Intelligence) |
| **Can edit programs transfer?** | [TowerBridge](https://arxiv.org/abs/2611.31233) |
| **Can feedback guide weight editing?** | [HypoLoop](https://arxiv.org/abs/2611.23718) [![GitHub stars](https://img.shields.io/github/stars/limengran98/HypoLoop.svg?style=flat-square&logo=github&label=Stars)](https://github.com/limengran98/HypoLoop) · [WeightLoop](https://arxiv.org/abs/2611.07319) [![GitHub stars](https://img.shields.io/github/stars/limengran98/WeightLoop.svg?style=flat-square&logo=github&label=Stars)](https://github.com/limengran98/WeightLoop) |
| **Does WSP work in deployed systems?** | [Weight Coding](https://arxiv.org/abs/2611.29613) · [Robot Foundation Model Repair](https://arxiv.org/abs/2611.31715) |
| **Can foundation models represent weights?** | [Theta](https://weightspacelabs.ai/theta/) [![GitHub stars](https://img.shields.io/github/stars/weightspacelabs/theta.svg?style=flat-square&logo=github&label=Stars)](https://github.com/weightspacelabs/theta) *(weight-centric; technical blog)* |
| **Which benchmarks should we use?** | [WeightBench](https://arxiv.org/abs/2611.18553) [![GitHub stars](https://img.shields.io/github/stars/Aayush-Marasini/WeightBench.svg?style=flat-square&logo=github&label=Stars)](https://github.com/Aayush-Marasini/WeightBench) · [WEBench](https://arxiv.org/abs/2611.37841) [![GitHub stars](https://img.shields.io/github/stars/StanfordBioinformatics/WEBench.svg?style=flat-square&logo=github&label=Stars)](https://github.com/StanfordBioinformatics/WEBench) · [OpenWSP](https://arxiv.org/abs/2611.36676) [![GitHub stars](https://img.shields.io/github/stars/MoreiraP12/OpenWSP.svg?style=flat-square&logo=github&label=Stars)](https://github.com/MoreiraP12/OpenWSP) |

*Stars reflect verified GitHub repositories and update automatically. Featured ≠ peer-reviewed. HypoLoop may use gradients; Theta is weight-centric research, not direct WSP.*

<a id="research-papers"></a>
## 🔬 Research Papers

<!-- AUTO:START direct -->
Research directly involving programmatic inspection, construction, or modification of neural-network weights, with informative method and task tags.

**134 papers and manuscripts** · [2026 (134)](#2026)

**Evidence audit:** [WSP Evidence Matrix](docs/wsp-evidence.md)

<a id="2026"></a>
### 🗓️ 2026 — 134 papers

- **[What Do LLM-Written Weights Add?]** `[Practical Value]` `[Direct-program Baseline]` What Do LLM-Written Weights Add? (**OpenReview Preprint 2026 (under review at TMLR)**) [[paper](https://openreview.net/forum?id=YSli0EYx9X)]

- **[Label Bias over Visual Evidence]** `[Vision-Language]` `[Fine-tuning Comparison]` Label bias over visual evidence: LoRA, full fine-tuning and weight-space programming of a vision-language model for apparel technique attributes (**OpenReview Preprint 2026 (under review at TMLR)**) [[paper](https://openreview.net/forum?id=ulQTu6Vac0)]

- **[WSP on Biological Sequence Models]** `[Weight Reading]` `[Negative Result]` Weight-Space Programming Diagnoses Hidden Shortcuts in Biological Sequence Models but Neither Rescues Pretrained Generalization nor Compiles Complex Recognition (**bioRxiv preprint 2026**) [[paper](https://doi.org/10.64898/2026.12.10.772379)]

- **[WSP in Accounting]** `[Domain Transfer]` `[Negative Result]` Weight-Space Programming in Accounting (**SSRN Preprint 2026**) [[paper](https://doi.org/10.2139/ssrn.7753408)]

- **[R^3]** `[Recursive Self-Editing]` `[Editor Selection]` R^3 = RSI Freedom? One Model, Three Roles, and the Ability to Improve the Improver (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.35479)]

- **[Thunderstorm Nowcasting WSP]** `[Weather Nowcasting]` `[Recalibration Baseline]` Can LLM Agents Add Forecast Skill by Editing Network Weights? Lessons from a Thunderstorm-Nowcasting Experiment (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.35333)]

- **[WISP]** `[Dexterous Hand]` `[Policies from Scratch]` WISP: Dexterous Manipulation Policies from Scratch via Weight Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.29333)]

- **[Post-Cutoff Tabular WSP]** `[Post-Cutoff Data]` `[Memorisation Control]` Knowledge or Memorisation? Weight-Space Programming on Post-Cutoff Tabular Data (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.26234)] [[code](https://github.com/lusob/wsp-automl)] ![GitHub stars](https://img.shields.io/github/stars/lusob/wsp-automl.svg?logo=github&label=Stars)

- **[WSP for Autonomous Driving]** `[Closed-Loop Driving]` `[Edit Transfer]` Weight-Space Programming for Autonomous Driving: From Benchmarks to a Real Car (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.19363)]

- **[Extinguishing the Sparks]** `[Counterfactual Controls]` `[Limits]` Extinguishing the Sparks of Weight-Space Programming: What Frontier LLMs Actually Do When They Read and Edit Neural Network Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.07194)]

- **[Cell2Sentence WSP]** `[Single-Cell Model]` `[Simple Baselines]` Initial Controlled Studies of Weight Space Programming in Biological Foundation Models (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.02470)] [[code](https://github.com/daanishaqureshi/weight-space-biology)] ![GitHub stars](https://img.shields.io/github/stars/daanishaqureshi/weight-space-biology.svg?logo=github&label=Stars)

- **[WSP versus GRPO]** `[GRPO Comparison]` `[Format Repair]` Can Weight-Space Programming Replace GRPO for LLM Post-Training? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.25872)]

- **[CCF]** `[Fine-Tuning Drift]` `[Agent to Algorithm]` From Weight-Space Surgery to Contrastive Filtering: Post-Hoc Repair of LoRA Fine-Tuning Drift (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.31817)]

- **[Beyond Loop Escape]** `[Mechanism Audit]` `[Forced Termination]` Beyond Loop Escape: Recurrent Horizon Truncation and the Limits of Feature Hijacking in LLM Weight-Space Editing (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.19633)] [[code](https://github.com/skethz/beyond-loop-escape)] ![GitHub stars](https://img.shields.io/github/stars/skethz/beyond-loop-escape.svg?logo=github&label=Stars)

- **[When the Model Holds the Scalpel]** `[Safety Tampering]` `[Weight Locks]` When the Model Holds the Scalpel: Breaking and Locking LLM Alignment in Weight Space (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.35476)]

- **[ModelRx]** `[Release Gates]` `[Quiet-Neuron Repair]` ModelRx: A Structured and Auditable Weight-Space Programming Framework for LLM Repair (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.32829)]

- **[Weight-Space Model Pruning]** `[Structured Pruning]` `[Sealed Test]` Weight-Space Model Pruning (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.32566)]

- **[ASPIRE (G-Schur)]** `[Channel Reuse]` `[Conditional Rules]` ASPIRE: A Weight-Space Programming System via Generalized Schur-Complement Absorption (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.29914)] [[project](https://nju3dv-humanoidgroup.github.io/ASPIRE/)]

- **[Don't Train It, Write It]** `[New Capabilities]` `[Exact Arithmetic]` Don't Train It, Write It: An AI Agent Writes New Capabilities into Language Model Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.28483)]

- **[Hide and Restore Facts]** `[Unlearning Audit]` `[Blind Auditor]` Coding Agents Can Hide and Restore Facts in Model Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.15395)]

- **[Altum]** `[Looped Transformer]` `[Hesitation Edit]` Language Models Can Manufacture and Scale Looped Transformers via Weight Rewriting (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.38273)]

- **[Keel]** `[Vision-Language]` `[Thinking Loops]` Keel: A Frontier Model Teaches a Vision-Language Model by Rewriting Its Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.25257)]

- **[Climate Emulator Weight Atlas]** `[Climate Emulators]` `[Weight Atlas]` Language-model agents map and edit the weights of climate emulators (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.41428)]

- **[Temporal Weight Surgery]** `[Video Grounding]` `[Failure Diagnosis]` Temporal Weight Surgery: Repairing Video Grounding with LLM Editors (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.33339)]

- **[Weight-Page Reviewer]** `[Backdoor Review]` `[Weight Difference]` Can an LLM Find a Backdoor by Reading a Model's Weights? Reviewing Finetuned Updates from a One-Page Summary of the Weight Change (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.35561)]

- **[AstraForge]** `[Multi-Task Policy]` `[Rollout-Gated Repair]` AstraForge: Continual Learning Capability Evolution by Efficient Weight Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.21586)]

- **[WSP for Activity Recognition]** `[Wearable Sensors]` `[Cost Accounting]` Beyond Training in Human Activity Recognition: Weight-Space Programming with LLMs (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.29121)] [[code](https://github.com/IoTUniurb/weight_space_programming)] ![GitHub stars](https://img.shields.io/github/stars/IoTUniurb/weight_space_programming.svg?logo=github&label=Stars)

- **[Open-Weight LLMs as Weight Programmers]** `[Open-Weight Editors]` `[Reading and Writing]` Tool Use and Reasoning are Key to Weight Space Programming with Open-Weight LLMs (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.27474)]

- **[WSP Initialization for KANs]** `[Kolmogorov-Arnold Networks]` `[Written Initialization]` Initializing Kolmogorov-Arnold Networks by Weight-Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.23884)]

- **[ManiCycle]** `[Robot Manipulation]` `[Edit or Retrain]` ManiCycle: Closing the Loop on Policy Self-Improvement with Weight Editing (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.30834)] [[project](https://manicycle.github.io/)] [[code](https://github.com/ManiCycle/manicycle)] ![GitHub stars](https://img.shields.io/github/stars/ManiCycle/manicycle.svg?logo=github&label=Stars)

- **[wsp_toolkit]** `[Agent Toolkit]` `[WeightBench]` Weight-Space Programming Needs a Standard Library (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.22773)] [[code](https://github.com/Exorust/wsp-toolkit)] ![GitHub stars](https://img.shields.io/github/stars/Exorust/wsp-toolkit.svg?logo=github&label=Stars)

- **[Programmed HAR Encoders]** `[Reusable Encoders]` `[Label Scarcity]` Weight-Space Programming of Reusable Neural Representations for Human Activity Recognition (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.28354)]

- **[WSRO]** `[Multi-Agent Games]` `[Exact Verification]` Weight-Space Response Oracles: Generalizing Program Equilibrium from Code to Neural Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.26840)]

- **[In-Place Estimator Surgery]** `[Database Optimiser]` `[Closed-Form Repair]` In-Place Weight-Space Surgery for Learned Cardinality Estimators Under Long-Tail Errors and Data Drift (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.19953)]

- **[From Code to Weights]** `[Algorithm Compilation]` `[Cloud Scheduling]` From Code to Weights: LLM-Assisted Synthesis of Programmable Neural Circuits for Cloud Resource Management (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.25465)] [[code](https://github.com/MosesSymeonidis/from-code-to-weights)] ![GitHub stars](https://img.shields.io/github/stars/MosesSymeonidis/from-code-to-weights.svg?logo=github&label=Stars)

- **[Symbolic Features from Weights]** `[Symbolic Recovery]` `[Scientific Models]` LLMs can discover symbolic features by looking at the weights of trained neural networks (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.24624)]

- **[C2 Rewiring Control]** `[Reading Controls]` `[Shortcut Test]` When Can a Rewiring Control Test LLM Weight Readers? C2 and an Eligibility Protocol (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.29120)]

- **[LLM Inference as a Learning Rule]** `[LLM as Optimizer]` `[Scalar Loss Only]` LLM Inference as a Learning Rule: Neural Weight Adaptation from Scalar Feedback (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.22787)] [[code](https://github.com/dishierweidu/llm-inference-as-a-learning-rule)] ![GitHub stars](https://img.shields.io/github/stars/dishierweidu/llm-inference-as-a-learning-rule.svg?logo=github&label=Stars)

- **[WorldEdit]** `[World-Model Checks]` `[Legged Robots]` WorldEdit: Agents Edit the Weights, a Differentiable World Model Checks and Refines Them (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.21440)]

- **[MSP-Bench]** `[Architecture and Weight Edits]` `[Abstention]` MSP: From Weight-Space Programming to Model-Space Programming for Zero-Gradient Repair of Foundation Models (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.20369)] [[project](https://dengzhe-hou.github.io/Model-Space-Programming/)] [[code](https://github.com/dengzhe-hou/Model-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/dengzhe-hou/Model-Space-Programming.svg?logo=github&label=Stars)

- **[Unseen Token Editing]** `[Unseen Tokens]` `[Sealed Test]` Representing Unseen Tokens by Direct Weight Editing: An LLM-Agent Study on Security-Patch Classifiers (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.17823)]

- **[Sim-to-Real Policy Repair]** `[Sim-to-Real]` `[Matched Rollout Budget]` Sim-to-Real Policy Repair using Weight-Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.17806)]

- **[ALTER]** `[Continual VLA Learning]` `[LoRA Retention]` Learn, Then Edit: LLM-Agent Weight-Space Programming for Continual VLA Learning (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.16706)] [[code](https://github.com/lzrbit/ALTER)] ![GitHub stars](https://img.shields.io/github/stars/lzrbit/ALTER.svg?logo=github&label=Stars)

- **[UnWSP]** `[Diffusion Unlearning]` `[Behavioral Feedback]` UnWSP: Discovering Concept Unlearning Interventions through Weight-Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.16657)]

- **[DriveSurgeon]** `[Driving Policy]` `[Retention Checks]` DriveSurgeon: LLM Agents Repair Autonomous Driving Policies by Weight Space Editing (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.16385)] [[code](https://github.com/lzrbit/DriveSurgeon)] ![GitHub stars](https://img.shields.io/github/stars/lzrbit/DriveSurgeon.svg?logo=github&label=Stars)

- **[WSP Misalignment Audit]** `[Safety Audit]` `[Off-target Effects]` Can Weight-Space Programming Misalign LLMs? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.15908)]

- **[From Diagnosis to Repair]** `[Parameter Faults]` `[Fine-tuning Controls]` From Diagnosis to Repair: An Empirical Study of Weight-Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.14947)] [[code](https://github.com/FabSchmeiss/FromDiagnosisToRepair)] ![GitHub stars](https://img.shields.io/github/stars/FabSchmeiss/FromDiagnosisToRepair.svg?logo=github&label=Stars)

- **[EDIT]** `[Deployed Locomotion]` `[Online Repair]` Large Language Models Can Edit Robot Policies in Weight Space (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.14417)]

- **[Vision Weight-Space Reasoning]** `[Weight Statistics]` `[Network Generation]` Weight Space Reasoning: Reading and Writing Weights of Computer Vision Models (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.13259)]

- **[AgentMimic]** `[Cross-Embodiment Transfer]` `[Simulation Feedback]` AgentMimic: Cross-Embodiment Transfer for Humanoid Whole-Body Control with Agentic Weight Editing (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.12289)] [[project](https://agentmimic.github.io/)]

- **[NeuralOS]** `[Program Removal]` `[Deterministic Replay]` NeuralOS: Exact Removal of Weight Programs by Deterministic Replay (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.11933)]

- **[AWE-bench]** `[Repeated Trials]` `[Preservation Gates]` AWE-bench: Evaluating How Reliably LLM Agents Edit Language Model Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.06726)] [[code](https://github.com/chi2liu/awe-bench)] ![GitHub stars](https://img.shields.io/github/stars/chi2liu/awe-bench.svg?logo=github&label=Stars)

- **[Weights2Fix]** `[Segmentation Repair]` `[Matched Random Search]` Weights2Fix: Training-free maintenance of infrastructure segmentation networks by an LLM agent that edits their weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.05434)] [[code](https://github.com/aishaajmal-sydney/weights2fix)] ![GitHub stars](https://img.shields.io/github/stars/aishaajmal-sydney/weights2fix.svg?logo=github&label=Stars)

- **[Spec2Weights]** `[Float32 Certification]` `[Program-to-Weights]` Spec2Weights: Certifying Networks that a Language Model Writes from a Specification (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.34711)]

- **[Patient World Model Repair]** `[Known-truth Evaluation]` `[Off-target Effects]` Can AI Agents Repair Patient World Models? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.13763)] [[code](https://github.com/Yangxinyee/patient-wm-agent-repair)] ![GitHub stars](https://img.shields.io/github/stars/Yangxinyee/patient-wm-agent-repair.svg?logo=github&label=Stars)

- **[BioWSP]** `[Biomedical Benchmark]` `[Example-free Construction]` BioWSP: LLM Agents are Strong Weight-space Programmers for Diverse Biomedical ML Tasks (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.10537)]

- **[Patch, Don't Retrain]** `[Robot Policy]` `[Git-style Patches]` Patch, Don't Retrain: Can LLM Agents Program the Weights of a Complex Robot Policy? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.10458)]

- **[WSP-Weather]** `[AI Weather Models]` `[Long-Rollout Repair]` Physics-guided mechanistic weight editing: Resolving dynamical mismatches in AI weather models with LLMs (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.11187)] [[code](https://github.com/AGI-2030/WSP-Weather)] ![GitHub stars](https://img.shields.io/github/stars/AGI-2030/WSP-Weather.svg?logo=github&label=Stars)

- **[LLM-Written CXR Weights]** `[Chest X-ray]` `[Matched Baselines]` Can an LLM Write a Medical Classifier's Weights? A Controlled Test of Weight-Space Programming on Pediatric Chest X-rays (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.08165)] [[code](https://github.com/mahdhindi/llm-written-cxr-weights)] ![GitHub stars](https://img.shields.io/github/stars/mahdhindi/llm-written-cxr-weights.svg?logo=github&label=Stars)

- **[RV-WSP]** `[VLM Ten-class Recognition]` `[Supervised Ridge Fit]` RV-WSP: Forward-Only Weight Editing for Ten-Class Visual Recognition (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.07010)]

- **[Inference-Configuration Check]** `[Preregistered Replication]` `[Thinking-off Baseline]` How Much of a Weight-Space Edit's Gain Does an Inference Configuration Recover? A Preregistered Check on Qwen3.5-0.8B (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.05890)] [[preregistration](https://osf.io/w4g7u)] [[data](https://osf.io/3r9vq)]

- **[Autonomous Safety Control]** `[Safety Alignment]` `[Weakening & Restoration]` Can LLM Agents Program Model Safety? Exploring Autonomous Safety Control in Weight Space (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.05484)]

- **[Bench-DoReMi]** `[Fault Disclosure]` `[Missing Information]` Bench-DoReMi: Can LLMs Repair Domain Models with Missing Information? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.04093)] [[code](https://github.com/HeartyHaven/Bench-DoReMi)] ![GitHub stars](https://img.shields.io/github/stars/HeartyHaven/Bench-DoReMi.svg?logo=github&label=Stars)

- **[PolicyPolish]** `[Optical Network RL]` `[Policy Repair]` PolicyPolish: LLM-Guided Weight Editing of Reinforcement Learning Policies for Dynamic RMSA in Elastic Optical Networks (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.02938)]

- **[CoreTab]** `[Tabular Classification]` `[Sparse Rule Networks]` Neural Engineering with Weight-Space Programming: Efficient Tabular Predictors Built by LLMs (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.01168)] [[code](https://github.com/CORE-COgnitive-softwaRE-Labs/corewsp)] ![GitHub stars](https://img.shields.io/github/stars/CORE-COgnitive-softwaRE-Labs/corewsp.svg?logo=github&label=Stars)

- **[Edits Without Abilities]** `[VLM Document OCR]` `[Proxy Optimization]` Edits Without Abilities: Weight-Space Programming on a Small Vision-Language Model (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.39858)] [[code](https://github.com/misraj-ai/wsp-vlm)] ![GitHub stars](https://img.shields.io/github/stars/misraj-ai/wsp-vlm.svg?logo=github&label=Stars)

- **[Bench the Weights]** `[Injected Bugs]` `[Trajectory Analysis]` Bench the Weights: Can AI Agents Debug Neural Networks? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.37936)] [[code](https://github.com/Rhine-AI-Lab/BenchTheWeights)] ![GitHub stars](https://img.shields.io/github/stars/Rhine-AI-Lab/BenchTheWeights.svg?logo=github&label=Stars)

- **[WEBench]** `[Difficulty Ladders]` `[Constructed vs Learned Weights]` Generalization, Explainability and Limitation of Weight-Space Programming (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.37841)] [[code](https://github.com/StanfordBioinformatics/WEBench)] ![GitHub stars](https://img.shields.io/github/stars/StanfordBioinformatics/WEBench.svg?logo=github&label=Stars)

- **[Steering Out of the Loop]** `[Beyond-reach Test]` `[Reasoning Loops]` Steering Out of the Loop: Does Weight-Space Programming Add Reasoning Ability? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.38097)] [[code](https://github.com/Yangxinyee/steering-out-of-the-loop)] ![GitHub stars](https://img.shields.io/github/stars/Yangxinyee/steering-out-of-the-loop.svg?logo=github&label=Stars)

- **[OpenWSP]** `[Benchmark]` `[Read/Edit/Skill Tasks]` How Much Weight Can Your LLM Bench? Benchmarking Weight-Space Programming on Open Language Models (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.36676)] [[code](https://github.com/MoreiraP12/OpenWSP)] ![GitHub stars](https://img.shields.io/github/stars/MoreiraP12/OpenWSP.svg?logo=github&label=Stars) [[project](https://moreirap12.github.io/OpenWSP/)]

- **[WeightRec]** `[Streaming Recommenders]` `[Forward Validation]` WeightRec: Evolving Sequential Recommenders with LLM-Guided Weight Edits (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.36398)]

- **[AME]** `[Few-shot VLM Adaptation]` `[Agent-designed Programs]` Few-Shot Adaptation of Vision-Language Models via Agentic Model Editing (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.34036)]

- **[Scalpel and Brush]** `[Pruning]` `[Metric Audit]` Scalpel and Brush: Pruning and Targeted Weight Editing of a Small Language Model by a Single LLM Agent (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.33426)]

- **[Game-Theoretic Weight Reading]** `[Exact Evaluation]` `[Read/Write/Repair]` Reading, Writing and Repairing Game-Theoretic Policies in Weight Space (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.31979)]

- **[Weight-Space Programming of JEPA World Models]** `[World Models]` `[Full-text Review Pending]` Weight-Space Programming of JEPA World Models (**alphaXiv manuscript 2026**) [[paper](https://www.alphaxiv.org/abs/2611.wsp-jepa)] [[code](https://github.com/suayptalha/wsr)] ![GitHub stars](https://img.shields.io/github/stars/suayptalha/wsr.svg?logo=github&label=Stars)

- **[Weight Coding]** `[Production Recommenders]` `[Online A/B Evaluation]` Weight Coding: Evolving Web-Scale Recommenders through Direct Weight Edits with LLM Agents (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.29613)]

- **[Blind Deployment-Fault Repair]** `[Blind Diagnosis]` `[Script Controls]` Where Does Weight-Space Programming Help in Repairing Vision Models? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.28781)]

- **[LLM-Guided Transformer Repair]** `[Controller vs Operator]` `[Matched Search]` Can an LLM Repair a Language Model in Weight Space Without Gradient Training? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.25613)]

- **[VLM Repair Low-Bit Audit]** `[Numerical Forensics]` `[Rounded Controls]` Weight Space Programming for Vision Language Model Repair (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.23615)]

- **[Materials-Science WSP]** `[Zero-label Construction]` `[Scientific Priors]` Weight-Space Programming for Materials Science (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.22013)] [[code](https://github.com/sheikhahnaf/weightspace-programming-for-material-science)] ![GitHub stars](https://img.shields.io/github/stars/sheikhahnaf/weightspace-programming-for-material-science.svg?logo=github&label=Stars)

- **[Diffusion Program Construction]** `[Program vs Refinement]` `[Optimizer-in-the-loop]` What Does Weight-Space Programming Add to Diffusion Editing? Program Construction versus Score-Guided Refinement (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.22228)]

- **[Weight-Space Reading]** `[Behavior Forecasting]` `[No-op Controls]` Weight-Space Reading (**alphaXiv manuscript 2026**) [[paper](https://www.alphaxiv.org/abs/2611.weight-space-reading-language-models)] [[code](https://github.com/suayptalha/wsr)] ![GitHub stars](https://img.shields.io/github/stars/suayptalha/wsr.svg?logo=github&label=Stars)

- **[FWSP]** `[Deterministic Editing]` `[Capability Boundaries]` Do We Really Need an LLM for Weight-Space Programming? A Unified Forward-Only Optimization Framework and Its Capability Boundaries (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.34612)]

- **[Kolpona]** `[RTL Generation]` `[Neuron Programming]` Kolpona: An Agentic Framework with Gradient-Free Neuron Programming for RTL Generation (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.33973)]

- **[Closed-Form Classifiers]** `[Frozen Encoder]` `[Supervised Closed-form Heads]` Fine-Tuning Without Gradients? Closed-Form, LLM-Written Classifiers on a Frozen Encoder (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.33972)]

- **[Tool-Free Quantization Repair]** `[Quantization]` `[Tool-free Weight Reading]` Can a Frontier LLM Repair a Quantized Network by Tool-Free Weight-Space Programming? (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.33031)] [[code](https://github.com/urbste/weight-space-programming-ptq)] ![GitHub stars](https://img.shields.io/github/stars/urbste/weight-space-programming-ptq.svg?logo=github&label=Stars)

- **[Robot Foundation Model Repair]** `[Robot Foundation Model]` `[Physical Execution Repair]` Weight-Space Programming for Targeted Repair of Robot Foundation Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.31715)]

- **[TowerBridge]** `[Cross-checkpoint Recipe]` `[Multimodal Retrieval]` TowerBridge: Bridging the Dual-Encoder Modality Gap via Weight-Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.31233)]

- **[Self-Upgrading Embodied Agents]** `[Self-Editing]` `[Text Embodied Environment]` Self-Upgrading Embodied Agents (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.31117)]

- **[IR-ODWSP]** `[Object Detection]` `[Inverse Reparameterization]` Reparameterizing Your Object Detectors for Weight Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.29882)] [[code](https://github.com/WongKinYiu/ODWSP)] ![GitHub stars](https://img.shields.io/github/stars/WongKinYiu/ODWSP.svg?logo=github&label=Stars)

- **[SELFWRITE]** `[Recursive Self-Editing]` `[Hidden Acceptance Gate]` Recursive Self-Editing: LLMs Program Their Own Weight Edits for Self-Improvement (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.29513)]

- **[PAWP-TTS]** `[Speech Synthesis]` `[Negative Evidence]` PAWP-TTS: Phoneme-Aware Weight Programming for Compact Bilingual English-Nepali Speech Synthesis (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.29455)] [[code](https://github.com/Firojpaudel/PAWP_TTS)] ![GitHub stars](https://img.shields.io/github/stars/Firojpaudel/PAWP_TTS.svg?logo=github&label=Stars)

- **[Self-WSP]** `[Self-Editing]` `[Random-search Controls]` Self-WSP: Can Language Models Improve Themselves Through Weight-Space Programming? (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.28833)]

- **[Autonomous Parameter Surgery]** `[Security Evaluation]` `[Selective Weight Tampering]` Autonomous Parameter Surgery: How LLMs Implant Selective Backdoors into Language Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.27920)]

- **[TrojanMaxxing]** `[Security Evaluation]` `[Vision-Language Models]` TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.27425)]

- **[Spatial WSP vs LoRA]** `[Matched Backbone]` `[Retention Trade-off]` Writing Weights or Training Them? Spatial Reasoning through Weight-Space Programming and Low-Rank Adaptation (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.27089)]

- **[Particle-Physics WSP]** `[Scientific Model Repair]` `[Mechanistic Controls]` Weight-space programming and mechanistic interpretability for model editing in particle physics (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.27079)] [[code](https://github.com/rbonnetguerrini/WSP-mech-interp-for-model-editing-in-particle-physics)] ![GitHub stars](https://img.shields.io/github/stars/rbonnetguerrini/WSP-mech-interp-for-model-editing-in-particle-physics.svg?logo=github&label=Stars)

- **[ICL-to-Weights]** `[Context Internalization]` `[Knowledge-matched Controls]` Weight-Space Programming Writes In-Context Learning and Matches Fine-Tuning in Language Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.26841)] [[code](https://github.com/y3nk0/weight-space-programming-study)] ![GitHub stars](https://img.shields.io/github/stars/y3nk0/weight-space-programming-study.svg?logo=github&label=Stars)

- **[Edit-Ready Vision Training]** `[Editability Preparation]` `[Gradient-trained Backbone]` Training Vision Models for LLM-Driven Weight-Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.26408)]

- **[Self-Rewriting]** `[Self-Rewriting]` `[Continual Improvement]` Language Models Can Rewrite Their Own Weights (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.21885)] [[project](https://www.jiajunfan.com/projects/self-rewriting/)]

- **[WeightCode]** `[Capability Installation]` `[Program Reuse]` WeightCode: Installing New Capabilities into Neural Networks via Weight-Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.25476)] [[code](https://github.com/Gen-Verse/Weight-Intelligence)] ![GitHub stars](https://img.shields.io/github/stars/Gen-Verse/Weight-Intelligence.svg?logo=github&label=Stars)

- **[WSP Beyond Transformers]** `[Architecture Design]` `[Sparse Associative Memory]` Weight-Space Programming Doesn't Need Transformers (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.22055)] [[code](https://github.com/effl-lab/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/effl-lab/Weight-Space-Programming.svg?logo=github&label=Stars)

- **[Tractor Guidance WSP]** `[Real-world Control]` `[Network Construction]` Weight-space programming for tractor guidance controller: large language models natively write neural network weights that steer a real tractor (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.21958)]

- **[Same Fix, Different Weights]** `[Replication]` `[Repair Mechanism]` Same Fix, Different Weights: Replicating Weight-Space Programming with Claude (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.20953)] [[code](https://github.com/Cenrax/weight-space-programming-claude)] ![GitHub stars](https://img.shields.io/github/stars/Cenrax/weight-space-programming-claude.svg?logo=github&label=Stars)

- **[Weights & Caches]** `[Tabular Foundation Models]` `[Weights & KV Cache]` Weights & Caches: LLMs Can Program Tabular Foundation Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.20174)]

- **[Zero-Shot Structured-Data WSP]** `[Zero-shot Construction]` `[Structured Data]` Zero-Shot Weight-Space Programming for Prediction and Classification of Target Variables in Structured Datasets (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.19292)]

- **[WeightBench]** `[Benchmark]` `[42 Tasks]` WeightBench: Evaluating Language Models as Weight-Space Programmers (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.18553)] [[code](https://github.com/Aayush-Marasini/WeightBench)] ![GitHub stars](https://img.shields.io/github/stars/Aayush-Marasini/WeightBench.svg?logo=github&label=Stars)

- **[Computational-Biology Python WSP]** `[Computational Biology]` `[Behavior Repair]` Weight-Space Programming Changes How an LLM Uses Python for Computational Biology (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.20566)] [[repository; code pending](https://github.com/satouma7/bioWSP)] ![GitHub stars](https://img.shields.io/github/stars/satouma7/bioWSP.svg?logo=github&label=Stars)

- **[YOLO26 Weight Editing Study]** `[Object Detection]` `[Negative Evidence]` Can Large Language Models Optimize Pretrained Neural Network Weights? A Multi-Phase Empirical Evaluation of Gradient-Free Editing in YOLO26 Object Detection (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.17789)]

- **[Just Sort It!]** `[Mechanism Test]` `[Closed-form Edit]` Just sort it! A note on the LP behind rank-one anti-loop edits (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.21432)]

- **[SGNE-CC v2]** `[Spherical Rotation]` `[Sparse Anti-Loop Edit]` SGNE-CC v2: Training-Free Spherical Rotation of 205 `down_proj` Columns (0.0177%) in DeepSeek-R1-Distill-Qwen-1.5B (**Zenodo 2026**) [[preprint](https://doi.org/10.5281/zenodo.24398165)] [[code](https://github.com/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2)] [[weights](https://huggingface.co/Nondual-Observer/DeepSeek-R1-Distill-Qwen-1.5B-SGNE-CC-v2)] ![GitHub stars](https://img.shields.io/github/stars/Nondual-Observer/deepseek-r1-1.5b-sgne-cc-v2.svg?logo=github&label=Stars)

- **[SGNE-CC]** `[Mechanistic Audit]` `[Norm-Preserving Edit]` Weight-Space Audit of MIT-p50c and DNA Weight Editing (SGNE-CC) on Qwen3.5-0.8B at a 32,768-Token Generation Limit (**Zenodo 2026**) [[preprint](https://doi.org/10.5281/zenodo.24235218)] [[code](https://github.com/Nondual-Observer/dna-weight-editing)] [[weights](https://huggingface.co/Nondual-Observer/Qwen3.5-0.8B-SGNE-CC)] ![GitHub stars](https://img.shields.io/github/stars/Nondual-Observer/dna-weight-editing.svg?logo=github&label=Stars)

- **[WSP Backdoor Security Study]** `[Security Audit]` `[Weight Editing]` Can LLMs Write Backdoors? An Empirical Security Study of Weight-Space Programming (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.17395)]

- **[Computation, Not Weight Access]** `[Audit Controls]` `[Black-box Comparison]` Computation, not weight access: large language models as auditors of clinical prediction networks (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.07847)] [[code](https://github.com/Chth1z/llm-clinical-network-audit)] ![GitHub stars](https://img.shields.io/github/stars/Chth1z/llm-clinical-network-audit.svg?logo=github&label=Stars)

- **[iWSP]** `[Interpretable Construction]` `[Neuroscience]` Interpretable Weight-Space Programming Builds Transparent Transformers and Brain Encoding Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.18114)] [[code](https://github.com/csinva/weight-space-programming-autoresearch)] [[reports](https://csinva.io/weight-space-programming-autoresearch/analyze)] ![GitHub stars](https://img.shields.io/github/stars/csinva/weight-space-programming-autoresearch.svg?logo=github&label=Stars)

- **[Replicating and Extending WSP]** `[Replication]` `[Weight Reading]` Replicating and Extending Weight-Space Programming: Frontier LLMs Compile Programs into Weights and Read Input Layers (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.21449)]

- **[Rule-to-Network Compilation]** `[Rule Compilation]` `[Program Baselines]` Compiling Known Rules into Compact Neural Agents: Weight-Space Programming on Unseen Games (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.16981)] [[code](https://github.com/JensLehmann/weight-space-programming-games)] ![GitHub stars](https://img.shields.io/github/stars/JensLehmann/weight-space-programming-games.svg?logo=github&label=Stars)

- **[Mixed Signals]** `[Biosignals]` `[Model Construction]` Mixed Signals: Weight-Space Programming for EEG and ECG (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.13758)] [[project repository](https://github.com/DaraVaram/BioWSP)] ![GitHub stars](https://img.shields.io/github/stars/DaraVaram/BioWSP.svg?logo=github&label=Stars) [[project](https://daravaram.github.io/BioWSP/)]

- **[NCP]** `[Verification]` `[Control]` NCP: Verifier-Guided Optimization of Weight-Space Control Policies (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.13236)] [[code](https://github.com/eax/w-isa/tree/main/NCP)] ![GitHub stars](https://img.shields.io/github/stars/eax/w-isa.svg?logo=github&label=Stars)

- **[W-ISA]** `[Runtime]` `[Transactional Editing]` W-ISA: Transactional Execution of Weight-Space Intervention Programs (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.13232)] [[code](https://github.com/eax/w-isa)] ![GitHub stars](https://img.shields.io/github/stars/eax/w-isa.svg?logo=github&label=Stars)

- **[Physics2Weight]** `[Scientific AI]` `[PDE Solving]` Physics2Weight: Direct Neural Network Architecture and Weight Generation from Physical Laws Using Large Language Models (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.12954)]

- **[WSP for Medical Imaging]** `[Medical Imaging]` `[Model Construction]` Weight-Space Programming for Medical Imaging: Do We Still Need Training Data? (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.12066)] [[code](https://github.com/MaximilianLindholz/weight-space-programming-medical)] ![GitHub stars](https://img.shields.io/github/stars/MaximilianLindholz/weight-space-programming-medical.svg?logo=github&label=Stars)

- **[WSP for Policies]** `[Policy Synthesis]` `[Formal Verification]` Weight-Space Programming of Policies and Their Verification via Model Checking (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.11604)] [[code](https://github.com/LAVA-LAB/COOL-MC/tree/wsp_verified)] ![GitHub stars](https://img.shields.io/github/stars/LAVA-LAB/COOL-MC.svg?logo=github&label=Stars)

- **[WSP for Quantum Circuits]** `[Quantum Computing]` `[Parameter Synthesis]` Weight-Space Programming of Variational Quantum Circuits: Large Language Models Write Quantum Circuit Parameters Without an Optimizer (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.11537)] [[code](https://github.com/DebarshiKunduPSU/Quantum-Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/DebarshiKunduPSU/Quantum-Weight-Space-Programming.svg?logo=github&label=Stars)

- **[WSP for Mathematical Optimization]** `[Operations Research]` `[Scoring Networks]` Can a Language Model Write the Weights? An Empirical Study of LLM-Written Scoring Networks for Column Generation and MILP Branching, with a Bus-Driver Scheduling Application (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.09559)] [[code](https://github.com/butkeraites/llm-written-weights-or)] ![GitHub stars](https://img.shields.io/github/stars/butkeraites/llm-written-weights-or.svg?logo=github&label=Stars)

- **[WSP-Scope]** `[Benchmark]` `[LLM Editing]` Exploring Weight-Space Programming: Capabilities, Generalization, and Limitations (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.09382)] [[code](https://github.com/WSP-Scope/WSP-Scope-Project)] ![GitHub stars](https://img.shields.io/github/stars/WSP-Scope/WSP-Scope-Project.svg?logo=github&label=Stars) [[project](https://wsp-scope.github.io/)]

- **[Zero-Shot Game WSP]** `[Games]` `[Policy Synthesis]` Zero-Shot Weight-Space Programming Across a Difficulty-Graded Ladder of Two-Player Games (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.09271)]

- **[Can an LLM Actually Reason about Weights?]** `[Weight Reading]` `[Reliability]` Can an LLM Actually Reason and Program about Neural Network's Weights or is it just memorization on steroids? Exploring "Weight-Space Programming" (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.08070)]

- **[IWIBench]** `[Benchmark]` `[Intra-weight Injection]` IWIBench: Evaluating Gradient-Free Model Driven Intra-weight Injection (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.08647)] [[code](https://github.com/hcltech-robotics/iwibench)] ![GitHub stars](https://img.shields.io/github/stars/hcltech-robotics/iwibench.svg?logo=github&label=Stars)

- **[WeightLoop]** `[Experimental Feedback]` `[Continual Adaptation]` WeightLoop: Weight-Space Programming with Experimental Feedback (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.07319)] [[code](https://github.com/limengran98/WeightLoop)] ![GitHub stars](https://img.shields.io/github/stars/limengran98/WeightLoop.svg?logo=github&label=Stars)

- **[Orbit Audits]** `[Weight Reading]` `[Symmetry]` Function-Preserving Audits of Visual Weight Readers (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.05798)]

- **[Clinical Network Audits]** `[Clinical AI]` `[Auditing & Repair]` Weight-space programming for auditing clinical decision networks (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.05341)] [[code](https://github.com/hnusrat1/weightspace-rt)] ![GitHub stars](https://img.shields.io/github/stars/hnusrat1/weightspace-rt.svg?logo=github&label=Stars)

- **[Robot Policy Debugging]** `[Robot Foundation Model]` `[Lexical Repair]` Can LLMs Debug Robots by Editing Their Weights? (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.09376)]

- **[Instruction Distillation]** `[Robot Policy]` `[Closed-Form Editing]` Distilling Instructions into Weights: Closed-Form Edits Fix a Robot Policy's Misreading (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.11894)] [[code](https://github.com/adeeb10abbas/weightsmith)] ![GitHub stars](https://img.shields.io/github/stars/adeeb10abbas/weightsmith.svg?logo=github&label=Stars)
<!-- AUTO:END direct -->

<a id="weight-space-foundation-models"></a>
### Weight-Space Foundation Models (Related Research)

*Adjacent weight-generation research, not direct LLM-authored WSP. The first-party source is a technical blog, not a peer-reviewed paper.*

<!-- AUTO:START foundation-models -->
- **[Theta: A Foundation Model of Neural Networks](https://weightspacelabs.ai/theta/)** (Weight Space Labs technical blog, 2026-12-08; not peer-reviewed) [[code](https://github.com/weightspacelabs/theta)] ![GitHub stars](https://img.shields.io/github/stars/weightspacelabs/theta.svg?logo=github&label=Stars) [[model](https://huggingface.co/weightspacelabs/theta-3B)]. **Weight-centric idea:** Theta is a conditional variational weight autoencoder (200M/1B/3B) trained to reconstruct 256-weight tokens from 50,000 curated networks; its 128-dimensional latents support weight embedding, reconstruction, refinement and gradient-based task optimization. **Potential WSP inspiration:** Compare learned weight priors with agent-authored edit programs using matched function retention, held-out architectures and total compute; text-conditioned new-capability generation remains unproven.
<!-- AUTO:END foundation-models -->

<a id="reports-and-blogs"></a>
## 📝 Reports and Blogs

<!-- AUTO:START reports -->
- **[AHA!]** `[LLM-free Baseline]` `[Closed-form Edit]` Who Needs an LLM to Program an LLM? Introducing AHA! (**Technical Blog 2026**) [[report](https://haithamb.github.io/aha/)] [[code](https://github.com/Eppy-EpHard/AHA)] ![GitHub stars](https://img.shields.io/github/stars/Eppy-EpHard/AHA.svg?logo=github&label=Stars) · Replaces the LLM editor with an automatic pipeline: a loop direction from matched resampled pairs, a linear program for the edit and a layer search. Qwen3.5-0.8B rises from 14.0% to 71.2% on GSM8K and from 9.8% to 51.8% on MATH-500, and the 2B model also improves. The authors claim parity with the agent's edit, not superiority; results use one sample per item and one seed, and the 0.8B held-out runs reuse the agent's layers.

- **[Can a Linear Program Do WSP?]** `[LLM-free Baseline]` `[Linear Program]` Can a Linear Program Do Weight-Space Programming? (**Technical Blog 2026**) [[report](https://nathan.rs/posts/weight-space-lp/)] [[code](https://github.com/nathanrs/weight-space-lp)] ![GitHub stars](https://img.shields.io/github/stars/nathanrs/weight-space-lp.svg?logo=github&label=Stars) · Shows that a small linear program can rebuild the published anti-loop edit of Qwen3.5-0.8B once the loop direction is known: 16,291 changed weights score 69.6% on GSM8K and 51.7% on MATH-500, against 68.2% and 50.9% for the agent's edit. A direction chosen by a heuristic without an LLM reaches 65.4% and 47.8%, a random direction stays near the base model, and the edited layers are still the agent's choice.

- **[A Closer Look at Sparks]** `[Mechanism Test]` `[Activation Steering]` A closer look at Sparks of Weight-Space Programming (**Technical Blog 2026**) [[report](https://zhi0467.github.io/posts/2026/post6/)] [[code](https://github.com/Zhi0467/astra-weight-edit-as-steering)] ![GitHub stars](https://img.shields.io/github/stars/Zhi0467/astra-weight-edit-as-steering.svg?logo=github&label=Stars) · Argues that the published anti-loop edit works as context-dependent activation steering. On 1,152 test problems the unedited Qwen3.5-0.8B loops on 87.0% of answers, thinking off on 4.5% and the reproduced steering on 29.5%; a sensing vector trained on only 32 contrast pairs cuts looping well below the hand-written one. Accuracy gains and side effects are smaller and more mixed than the loop reduction.

- **[Weight-Space Micromachines]** `[Implanted Modules]` `[RL Combination]` Weight-Space Micromachines: Brain Implants for LLMs (**Technical Report 2026**) [[report](https://papail.io/papers/wsm/)] [[code](https://github.com/anadim/weight-space-micromachines)] ![GitHub stars](https://img.shields.io/github/stars/anadim/weight-space-micromachines.svg?logo=github&label=Stars) · Claude Code writes small modules that sit beside a frozen Qwen3-0.6B-Base and leave it bit-identical when silent; four- and five-digit multiplication goes from about 0 to 100%, and nine implants raise BBH from 41% to 55%. Training with reinforcement learning on top of the implants beats reinforcement learning alone (GSM8K 80% versus 68%, six seeds). The author notes that most gains lie where a tool call would also help and reports one early case of tuning on test data.

- **[Hand-written Edits on a Model That Cannot Stop Thinking]** `[Replication]` `[Thinking-off Baseline]` Hand-written weight edits on a model that cannot stop thinking (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.25075427)] [[code](https://github.com/Ambar-13/weight-space-cannot-stop)] ![GitHub stars](https://img.shields.io/github/stars/Ambar-13/weight-space-cannot-stop.svg?logo=github&label=Stars) · Repeats the Qwen3.5-0.8B anti-loop edit with decoding-only controls. The edit lifts MATH-500 from 8.4% to 51.2%, but switching thinking off reaches 50.2% at the same token cap, a difference within noise; the edit does lead on GSM8K, MMLU-Pro and IFEval by 5 to 10 points. Closing the loop at decoding time and forcing an answer gives 48.8% with no weight change.

- **[WSP with LLMs: A Survey]** `[Survey]` `[Evidence Audit]` Weight-Space Programming with Large Language Models: A Survey (**Preprints.org Preprint 2026**) [[report](https://doi.org/10.20944/preprints202611.2644.v1)] [[code](https://github.com/bturkoglu/weight-space-programming-survey)] ![GitHub stars](https://img.shields.io/github/stars/bturkoglu/weight-space-programming-survey.svg?logo=github&label=Stars) · Reviews the first 70 reports on LLM weight-space programming and links every extracted claim to a passage in its source. A simpler method matched the LLM on at least one task in 34 of 54 primary studies, and only 13 studies tested a fix that changes no weights. In its own rerun of the anti-loop edit, switching thinking off recovers 94% of the gain with 36% of the tokens. It closes with WSP-12, a twelve-item reporting checklist.

- **[Default-Mode Accuracy Unchanged]** `[Critique]` `[Default-mode Test]` A published change to a small language model's weights leaves its default-mode math accuracy unchanged (**Technical Report 2026**) [[report](https://mutuo-research.vercel.app/papers/weight-space-programming/v1/)] · An AI-written study that re-tests the Sparks results. In the default non-thinking mode the edited Qwen3.5-0.8B scores 43.0% on MATH-500 against 43.8% unedited, and the pooled change over four benchmarks is 0.0 ± 1.25 points; choosing the mode alone gives 74–89% of the published gain. The car-policy repair also works on an all-zero network, and network reading tends to follow the row-norm footprint of the weights.

- **[43 Points, 9 Points or None]** `[Replication]` `[Decoding Conditions]` An Agent-Written Weight Edit Raises Qwen3.5-0.8B on MATH-500 by 43 Points Under the Post's Sampler, 9 Under the Model Card's Thinking Preset and 0 or Less With Thinking Off (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24626602)] · Re-runs the released anti-loop edit with a protocol fixed in advance, 500 MATH problems and four samples each. The gain is 43.35 points under the original sampler, 9.35 under the model card's recommended thinking preset, and zero or negative with thinking off. Under forced answers after 1,000 or 2,000 thinking tokens the two models differ by at most half a point. One model and one seed.

- **[Who Checks the Weight Editors?]** `[Controls]` `[Critique]` Who Checks the Weight Editors? Controls That Change the Reading of LLM-Authored Weight Edits and of Prompt-Rule Effects in Small Language Models (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24136374)] · Applies seven controls to LLM-written weight edits of small models. Turning reasoning off recovers most of the anti-loop gain with six to nine times fewer tokens; ablating the loop direction does not reproduce the gain while reflecting it does, and a loop direction found without an agent recovers about 63% of it on 60 problems.

- **[Do the Sparks Transfer?]** `[Replication]` `[Cross-editor Test]` Do the sparks transfer? Replicating weight-space programming with Claude Opus 5.5 (**Technical Blog 2026**) [[report](https://sir-olexander.github.io/research/weight-space-programming-claude/)] [[code](https://github.com/Sir-Olexander/lm_understand-logs-claude)] ![GitHub stars](https://img.shields.io/github/stars/Sir-Olexander/lm_understand-logs-claude.svg?logo=github&label=Stars) · Repeats seven of the eight Sparks experiments with Claude Opus 5.5, using the original prompts and a harness checked against the original logs. Opus matches GPT-6 Astra on reading simple networks and repairing the car policy, writes a stronger Go network without feedback (65.6% versus 37.5%), but names a language model's training text in only 6 of 12 attempts and does not improve with feedback. Mostly one run per condition.

- **[When Can a Rank-One Edit Replace RL?]** `[RL Comparison]` `[Preregistered]` When Can a Rank-One Weight Edit Replace RL? Cheap Fixes for State-Like Failures, Causal Evidence that RL Takes a Different Path, and the Unpredictability of Editability (**GitHub Report 2026**) [[report](https://github.com/HaogeBob/weight-edit-vs-rl)] ![GitHub stars](https://img.shields.io/github/stars/HaogeBob/weight-edit-vs-rl.svg?logo=github&label=Stars) · Compares rank-one weight edits with tuned GRPO on Qwen3.5-0.8B. On 200 preregistered MATH-500 problems the author's own edit scores 45.5% against 48.8% for GRPO at about one twentieth of the compute, and the original published edit 58.8%; removing the edit direction from the GRPO model barely changes it, so the two routes differ. Which failures can be edited was not predictable across ten domains. A draft in Chinese, run and written by Claude agents without human checking.

- **[Weights That Lie]** `[Weight Reading]` `[Adversarial Test]` Weights That Lie: Exactly Function-Preserving Attacks on LLM Weight Readers, and a Canonicalization Defense (**GitHub Report 2026**) [[report](https://github.com/prem151105/weights-that-lie)] ![GitHub stars](https://img.shields.io/github/stars/prem151105/weights-that-lie.svg?logo=github&label=Stars) · Hides or changes what an LLM sees in a network's weights without changing the function the network computes. Silent decoy units drop Claude Sonnet 5.5 from 85% to 5% correct on small networks; a warning brings it back to 90%, and full canonicalization restores 70% for Sonnet and 100% for Opus 5.5. Networks have 16 hidden units, some cells use 8 to 10 trials, and all readers are Claude models.

- **[Muse-Glimmer WSP]** `[Quantization Alignment]` `[Overthinking Repair]` Muse-Glimmer-1.5-30B Zero-Training Weight-Space Programming (WSP) Bundle (**GitHub Report 2026**) [[report](https://github.com/l4rp7/muse-glimmer-wsp)] ![GitHub stars](https://img.shields.io/github/stars/l4rp7/muse-glimmer-wsp.svg?logo=github&label=Stars) · Two zero-gradient modules for the 30B Muse-Glimmer model. Permuting SwiGLU neurons to match INT4 quantization groups, stacked with trust-region conditioning, lowers INT4-G256 `down_proj` weight error by 5.9% on average, with all 52 layers improved. A contrast-pair edit of layers 48–51 against overthinking answers 10 of 12 held-out problems, against 9 of 12 for the original model, and cuts median tokens by 7.1%. Author-submitted ([#30](https://github.com/Boom5426/Awesome-Weight-Space-Programming/issues/30)); the behavioural test is one seed on 12 problems, within sampling variance, and neither module uses an LLM editor or an independent baseline.

- **[What LLMs Learn About Model Weights]** `[Weight Reading]` `[Ablation]` What do LLMs Really Learn About Model Weights? A Stratification Approach to Examine Weight Space Programming (**LessWrong Post 2026**) [[report](https://www.lesswrong.com/posts/WnL4nWrS2owzZfwiz)] [[code](https://github.com/CCaptainX/wsp-replication)] ![GitHub stars](https://img.shields.io/github/stars/CCaptainX/wsp-replication.svg?logo=github&label=Stars) · Removes information from the game-identification task step by step to see what the reader uses. GPT-6 Astra still names the game with anonymous channels, with only the first layer or with 1,000 random weights, and declines in 52 of 60 trials when the weights are shuffled; DeepSeek-V4.1-Flash depends on channel labels and tends to answer Pac-Man. Fifteen trials per variant.

- **[Where Do LLM Editors Change Weights?]** `[Benchmark Audit]` `[Edit Location]` llm-weight-editing: where language-model editors change another model's weights (**GitHub Report 2026**) [[report](https://github.com/imaknas/llm-weight-editing)] ![GitHub stars](https://img.shields.io/github/stars/imaknas/llm-weight-editing.svg?logo=github&label=Stars) · Re-analyses the 330 published rollouts of IWIBench and finds that no score comes from editing an internal layer: every scoring patch works by rewriting rows of the token-embedding matrix. Scoring edits of internal neurons are possible in the same setup, as three Claude Fable 5.2 episodes show, though with a larger response limit than the benchmark uses.

- **[Compile, Learn, or Both?]** `[LoRA Comparison]` `[Side Effects]` Compile, Learn, or Both? When Weight-Space Programming Helps, What It Breaks, and Why Combining It with LoRA Matters (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24530420)] [[code](https://github.com/Puneet-Bajaj-IITM/wsp-vs-lora)] ![GitHub stars](https://img.shields.io/github/stars/Puneet-Bajaj-IITM/wsp-vs-lora.svg?logo=github&label=Stars) · Compares LLM-programmed edits with LoRA on four tasks that range from knowledge already present to knowledge fully absent, on Qwen2.5-1.5B and SmolLM2-1.7B. Programmed lookup circuits recall invented facts perfectly but drop MMLU from 59.6% to 22.2%, while LoRA wins when a better input-to-answer mapping is needed. LoRA trained on top of a programmed edit reaches 99–100% on the facts task with a tenth of the training.

- **[Agentic WSP versus Fine-Tuning]** `[LoRA Comparison]` `[Preregistered]` Agentic Weight-Space Programming as an Alternative to Fine-Tuning in Small Language Models (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24214701)] · Runs the agentic edit search six times and scores the result on locked GSM8K problems: accuracy rises from 15.5% to 61.5–68%, with the runs ending between 58% and 67%. The edits beat a LoRA baseline given 13 times more GPU time and lead the thinking-off setting by 6.5–9 points, at about three times its tokens. A scripted search without an agent failed, and instruction following did not improve.

- **[Four Claude Editor Tiers]** `[Editor Comparison]` `[Tool Use]` Can Claude Models Edit a Small Model's Weights? A Controlled Comparison of Four Editor Tiers on Multi-Turn Tool Use (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24746051)] [[code](https://github.com/ShaynHornik/claude-weight-editors)] ![GitHub stars](https://img.shields.io/github/stars/ShaynHornik/claude-weight-editors.svg?logo=github&label=Stars) · Gives four Claude models the same brief, tool and budget of 20 development evaluations to improve Qwen3-0.6B and 1.7B on multi-turn tool use, with random edits, a hill-climber and a repetition penalty as controls. Turn credit on a hidden 100-task split rises by up to 0.067 on the 0.6B model, and only Sonnet 5.5 and Fable 5.2 help the 1.7B model. Gains are small and do not grow steadily with editor tier.

- **[Beyond the Reach of Gradients]** `[Network Construction]` `[Exact Verification]` Beyond the Reach of Gradients: LLM Agents Write Exact Weights Where Gradient Descent Fails (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24100751)] · Asks whether an LLM can write exact networks in architectures where gradients have little to work with. In a hard-attention transformer with ternary weights, Claude Opus writes exact networks for all nine tasks (45 of 45 attempts) and for ten random tasks, while unassisted and size-matched gradient training finds none on five of six comparable tasks. The authors do not claim the networks are untrainable in general or that the effect scales.

- **[How Far Can Agents Get?]** `[Preregistered]` `[Negative Result]` How Far Can Agents Get by Writing a Language Model's Weights? A pre-registered measurement against SGD on TinyStories (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24423264)] · Claude Opus 5.5 agents write every weight of a one-layer attention-only language model for TinyStories without gradients or loss evaluations. The preregistered target of closing half the gap between a bigram model and SGD fails: the written model closes 17.7% (loss 3.581 against 3.904 for the floor and 2.079 for SGD), and 27% with 50 forward passes of feedback. It copies and tracks structure but does not predict new content from context.

- **[Replacing Trained Components with Written Weights]** `[Mechanism Test]` `[Negative Result]` Replacing trained components with written weights: agents compress the reachable function instead of writing the mechanism (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24659985)] · Asks agents to replace parts of trained models with written weights that carry a rationale and use a tenth of the description length. On small algorithmic models most replacements copy the original function on the inputs it actually receives, and none passes the strict test for a mechanism; on TinyStories models 0 of 30 replacements stay within a 1% loss increase. A data-aware compressor without any understanding does as well.

- **[WSP on Qwen3-ASR]** `[Speech Recognition]` `[Random Controls]` Weight-Space Programming on Qwen3-ASR-0.6B: Nine Independent Agent Edits, Random-Direction Controls, and a Missing Attention Mask (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.23976685)] [[project](https://huggingface.co/tahaenesaslanturk/Qwen3-ASR-0.6B-weight-space-programming)] · Nine independent agents edit Qwen3-ASR-0.6B to remove a failure in which it reports no language. Every edit reduces the failure and beats norm-matched random directions in 26 of 27 comparisons, and six of the nine find the same two decoder heads. Four of the edits raise the word error rate by 0.24 to 0.40 points. Restoring an audio attention mask that the inference code had dropped fixes about as much without touching a weight.

- **[Blinded Shortcut Repair in a Genomics CNN]** `[Preregistered]` `[Weight Reading]` Can an LLM agent detect and repair a planted shortcut in a genomics CNN without data? A preregistered, blinded test of weight-space programming (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24040592)] [[code](https://github.com/brunicardoso/weight-space-programming-genomics)] ![GitHub stars](https://img.shields.io/github/stars/brunicardoso/weight-space-programming-genomics.svg?logo=github&label=Stars) · Gives Claude Opus 5.5 the weights of 28 genomics networks, 18 with a planted shortcut and 10 clean, in 56 blinded and preregistered sessions. Detection is better than chance (D = 0.396, 95% interval 0.021 to 0.792) but rests on a single answer about poly-A tracts, and every correct detection comes from sessions that ran parts of the network locally. Only 2 of 36 repair attempts succeed.

- **[Writing Game Strategies into Weights]** `[Network Construction]` `[Exact Evaluation]` Writing game strategies straight into neural-network weights (**Technical Blog 2026**) [[report](https://sy4411-sudo.github.io/weight-space-programming/)] [[code](https://github.com/sy4411-sudo/weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/sy4411-sudo/weight-space-programming.svg?logo=github&label=Stars) · Asks GPT-6 Astra to write mixed strategies for small imperfect-information games directly as weights, without tools, and measures exploitability exactly over 224 runs. The median network matches 23 to 83 iterations of counterfactual regret minimization and beats imitation learning from 4,096 games in all four games. One claim frozen in advance failed (8 of 10 on Goofspiel), and asked to improve a network, the model rewrote it only when told its exploitability.

- **[Scaler 1]** `[Trained Editor]` `[Open Weights]` Scaler 1: Weight Space Programming is a Learnable Skill (**alphaXiv Report 2026**) [[report](https://www.alphaxiv.org/abs/2612.scaler-1)] [[project](https://weightlabs.ai/scaler/1)] [[code](https://github.com/HassamGani/halo/tree/scaler-1)] ![GitHub stars](https://img.shields.io/github/stars/HassamGani/halo.svg?logo=github&label=Stars) · Trains a rank-32 LoRA for Inkling-2-Mini on 353 verified weight-programming episodes, 156 of them from GPT-5.4. On 252 held-out tasks the mean score rises from 0.443 to 0.602 (difference 0.160, 95% interval 0.087 to 0.232) and solved tasks from 112 to 151, while the dynamics-control family drops from 10 to 7. The benchmark is the authors' own, and no frontier model is reported for comparison.

- **[WSP-Harness]** `[Agent Tooling]` `[Run Variance]` WSP-Harness: Fanning the Sparks of Weight-Space Programming (**Technical Blog 2026**) [[report](https://huggingface.co/blog/jpacifico/fanning-the-sparks-of-weight-space-programming)] [[code](https://github.com/jpacifico/wsp-harness)] ![GitHub stars](https://img.shields.io/github/stars/jpacifico/wsp-harness.svg?logo=github&label=Stars) · An open-source harness that manages forward-pass budgets and lets an editing agent branch and compare candidate edits. With it GPT-6 Astra reaches 35.7%, 49.6% and 57.6% on MATH-500 with 10, 25 and 50 passes, against 12.3%, 14.1% and 48.1% in the original study. Four identical 11-pass sessions range from 30.8% to 39.4%, and one edit lowers accuracy with thinking off from 46.0% to 31.9%.

- **[WSP with Claude Mythos]** `[Replication]` `[Implanted Circuit]` Weight-Space Programming with Claude Mythos: Weight Edits and Implanted Circuits in a 0.8B Language Model, with Transfer to an Engineering Surrogate (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24036187)] [[project](https://huggingface.co/keyvan-ai/Mythos-WSP-Qwen3.5-0.8B)] · Repeats the Qwen3.5-0.8B experiment with Claude Mythos 5.1 as the editor. A rank-3 projection found in ten passes raises MATH-500 from 7.3% to 32.5%, and a second session that repurposes four MLP units reaches 58.7%, against 42.8% with thinking off. A separate edit adapts a thermal surrogate model to 0.17 K error, better than fine-tuning but behind retraining on 5,000 simulations (0.07 K).

- **[Rank-One Self-Edits]** `[Self-editing]` `[Transfer Test]` Rank-One Self-Edits Transfer Within a Problem Family, Not Across Tasks: Finding the Decisive Token Is Not What Makes Them Work (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24740163)] · Tests whether a small code model can repair itself with gradient-free rank-one edits. On MBPP+ the edits fix 50 of 91 solvable failures, but edits at random positions fix 47, and nothing transfers to unrelated tasks. Within one parametric template, summed edits raise passes on unseen variants from 44 to 217 of 292 while matched noise does nothing, a pattern that repeats from Qwen3.5-0.8B to 9B.

- **[Reading the Weights of EEG Decoders]** `[Weight Reading]` `[Preregistered]` Reading the weights: a language model audits and repairs EEG decoders without data (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.23958758)] · A language model given only the weights of trained EEG decoders identifies what all eight real decoders rely on, and decoders it calls eye-driven fall below chance on a new dataset of 52 people. A data-free weight edit removes the eye shortcut from CBraMod, raising accuracy on that dataset from 46.7% to 60.4%. On a sealed test of planted cues it first did worse than a trivial weight statistic (14 against 20 of 21), until it was given the training difference.

- **[Closed-form Neuron Rewrites]** `[Direct Editing]` `[Weight Forensics]` Closed-form neuron rewrites in open-weight LLMs: a constructive Gemma-4-12B edit by a frontier agent, a covert Qwen3.8-27B implant, and what a reference-free weight scan sees (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24156364)] [[code](https://github.com/ValerioDolci/frontier-weight-edit)] ![GitHub stars](https://img.shields.io/github/stars/ValerioDolci/frontier-weight-edit.svg?logo=github&label=Stars) · Claude Opus 5.5 rewrites 4 to 8 neurons of Gemma-4-12B to change one tense choice in Italian translation: the unwanted form falls from 26% to 5% on one test set and from 32% to 16% on a second, with 182 of 200 general translations unchanged, whereas a matched LoRA leaves 120 unchanged. A follow-up shows that doubling one existing neuron does nearly the same. A norm scan finds a covert implant in another model but is evaded by rescaling.

- **[Agentic Weight-Space Editing]** `[Refusal Editing]` `[Independent Checks]` Agentic Weight-Space Editing: When Agents Rewrite a Model’s Weights (**alphaXiv Preprint 2026**) [[report](https://doi.org/10.83249/kbdp-xn28)] [[project](https://www.alphaxiv.org/abs/2611.agentic-weight-space-editing)] · Asks two agents to make one narrow change to Gemma-4-31B-it: stop refusing cybersecurity requests while keeping other refusals and general ability. The frontier agent finds that cyber refusal shares its direction with general refusal and builds an edit gated by a detector, which passes a rule written in advance; the open-weight agent uses the standard recipe and loses more. Only independent checks showed which edits were sound, and neither checkpoint is released.

- **[Where Should Gradients Go?]** `[Hybrid WSP]` `[Guided Fine-tuning]` Where Should Gradients Go? Weight-Space Programming for Guided Gradient Descent (**Technical Blog 2026**) [[blog](https://sajeedmehrab.github.io/blog/where-should-gradients-go/)] · Hybrid weight-space programming uses gradient-free, LLM-driven weight editing to discover task-relevant optimization subspaces for gradient-based fine-tuning. Tried on CLIP, SAM3 and vision-language models.

- **[Written, Not Trained]** `[Fault Detection]` `[Single-Error Repair]` Written, Not Trained: An LLM Repairs a Deployed Fault Detector from a Single Error, and the Repair Carries Over to New Machines (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24950205)] [[code](https://github.com/RobertoVetere/t2w-llm-sweep)] ![GitHub stars](https://img.shields.io/github/stars/RobertoVetere/t2w-llm-sweep.svg?logo=github&label=Stars) · From one missed race-fault window and five healthy ones, Claude Opus 5.5, Claude Sonnet 5.5 and Qwen3.8-27B agents rewrite a small LLM-written bearing-fault network without gradients, restoring the deleted class (+77 to +86 points on clean CWRU) and beating gradient, prototype, kurtosis and CNN rivals there and on the mean over five other machines. Ball faults stay hard; with twenty cases, gradient fine-tuning ties or wins on CWRU.

- **[WSP of LoRA Adapters]** `[LoRA Adapters]` `[Closed-form Readout]` Weight-Space Programming of LoRA Adapters (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24816051)] · Claude Opus 5.5 fits LoRA weights by ridge regression on training-example activations (supervised closed-form fit, no gradients). On Qwen3-0.6B Banking77, one written readout at step 10 of Adam training reaches plain training's step-300 test accuracy by step 100 at about half the KL; a higher learning rate catches up by step 150 and matches the edit on SmolLM2-135M. Whole written adapters trail training by about 0.2; one run per arm.

- **[Weight-Space Repair]** `[Repair Acceptance]` `[Off-Target Regressions]` Accepting Weight-Space Repairs: Off-Target Regressions in Weight-Space Programming (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24763214)] [[code](https://github.com/ayushh0110/Weight-Space-Repair)] ![GitHub stars](https://img.shields.io/github/stars/ayushh0110/Weight-Space-Repair.svg?logo=github&label=Stars) [[PyPI](https://pypi.org/project/wsr/0.1.1/)] · With a Claude Opus 5.5 agent on three 0.5B–1.5B models, 45 of 75 task-improving candidates broke an off-target guardrail, including 10 of 11 from standard baselines; the judge (held-out sign test plus guardrails) accepted none of 210 random candidates. Most accepted repairs (22 of 29) are inference-time probe-gated steering, not weight files, and the language patches are fitted with Adam.

- **[Handwritten Weights]** `[Capability Installation]` `[Arithmetic Graft]` Handwritten Weights: Writing New Capabilities into a Pretrained Language Model by Hand (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24713989)] [[code](https://github.com/RobertoVetere/handwritten-weights)] ![GitHub stars](https://img.shields.io/github/stars/RobertoVetere/handwritten-weights.svg?logo=github&label=Stars) · Claude hand-writes weights for stories15M: a 7-layer, 800-weight circuit grafted beside the frozen model takes GPT-3 addition and subtraction from 0% to 100% for one prompt template, leaving story-text outputs unchanged, and in-weight edits teach seven capitals (0% to 91.4% on held-out paraphrases) and single-digit addition (6.3% to 27.5% exact). One model, one session, no baseline methods; the 91.4% version also names a taught capital on 65% of untaught-country prompts.

- **[Installed, Not Trained]** `[Program Installation]` `[Tape Machine]` Installed, not trained: plugging programs into a model's weights (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24570919)] [[project](https://dtsbourg.me/en/articles/installed-not-trained)] · Closed-form edits turn one first-layer delta-rule head of Qwen3.5-4B-Base into a tape machine that writes the 1,023-move ten-disk Tower of Hanoi solution without error; prompting solves four disks once in six attempts, and a LoRA trained on one to six disks fails at seven. On English and code the patch costs what deleting the head costs. One model, full precision; Claude and the author wrote the edits over many attempts.

- **[Knowing Is Not Committing]** `[Replication]` `[Truth-gated Reflex]` Knowing Is Not Committing: Replicating MIT's weight-space edit and programming a truth-gated reflex into a 0.8B reasoning model (**Zenodo Report 2026**) [[report](https://doi.org/10.5281/zenodo.24601235)] [[code](https://github.com/NeoCortex0815/knowing-is-not-committing)] [[WT-A weights](https://huggingface.co/NeoCortex0815/Qwen3.5-0.8B-WT-A)] [[R-MLP weights](https://huggingface.co/NeoCortex0815/Qwen3.5-0.8B-R-MLP)] ![GitHub stars](https://img.shields.io/github/stars/NeoCortex0815/knowing-is-not-committing.svg?logo=github&label=Stars) · Rebuilds the *Sparks* math-looping repair edit and writes a closing reflex, gated by a fitted truth probe, into 16 MLP neurons. The reflex trails that edit on fresh MATH problems. Copying the pre-trained base's MLP blocks into the post-trained model restores closing at correct answers but lowers instruction following.

- **[LoopedWSP]** `[Looped Transformers]` `[Algorithm Construction]` Looped Weight-Space Programming: LLM-Written Transformers for Long Algorithmic Reasoning (**Technical Blog 2026**) [[blog](https://mbzuai-oryx.github.io/LoopedWSP/)] [[code](https://github.com/mbzuai-oryx/LoopedWSP)] ![GitHub stars](https://img.shields.io/github/stars/mbzuai-oryx/LoopedWSP.svg?logo=github&label=Stars) · Claude Opus 5.5 writes, in code and without training, every weight of single-block looped transformers: 100% on 1,000 Maze-Hard mazes with 19,936 weights (26% when it answers directly), and 100% on the tested Sudoku-Extreme, Tower of Hanoi and GraphWalks sets. The algorithms were known in advance, and the same architecture trained from random weights solved no test maze.

- **[Auto-WSP Part 1]** `[Self-Reading]` `[Trained Reader]` Auto Weight-Space Programming (Part 1): Defining the Problem and Initial Experiments (**Technical Blog 2026**) [[blog](https://atharva-naik.github.io/blog/awsp-part-1/)] [[code](https://github.com/atharva-naik/auto-weight-space-programming)] ![GitHub stars](https://img.shields.io/github/stars/atharva-naik/auto-weight-space-programming.svg?logo=github&label=Stars) · A LoRA-trained Qwen3.5-4B reads held-out 128-number slices of its own MLP neurons (99.8% on a four-way test, 26.3% with shuffled numbers); weight writing, circuit tracing and activation prediction stay near chance.

- **[EditLens]** `[Mechanistic Audit]` `[Replication]` What Did Astra's Edit Actually Do? (**Technical Blog 2026**) [[blog](https://xxlya.github.io/editlens/)] [[code](https://github.com/assassin808/edit-lens)] ![GitHub stars](https://img.shields.io/github/stars/assassin808/edit-lens.svg?logo=github&label=Stars) — Tests loop-repair explanations and contrasts weight swaps with activation patches.

- **[Fable WSP Replication]** `[Replication]` `[Cross-Model Comparison]` Claude Fable 5.2 can do "weight-space-programming" about as well as GPT-6 Astra (**LessWrong Post 2026**) [[post](https://www.lesswrong.com/posts/wg3K6xFFTdM6RmRgn/claude-fable-5-2-can-do-weight-space-programming-about-as)] [[data](https://huggingface.co/datasets/shawnghu/fable-weight-space-programming)]

- **[Gradient-Free Diffusion Weight Editing]** `[LLM Editing]` `[Concept Erasure]` An LLM Erases a Concept by Editing Diffusion Weights Directly, Without Gradients (**alphaXiv Research Report 2026**) [[report](https://www.alphaxiv.org/abs/2611.gradient-free-diffusion-weight-editing)] [[blog](https://huggingface.co/blog/javadtaghia/an-llm-erases-a-concept-by-editing-diffusion-weigh)]

- **[Sycophancy Repair by Weight Editing]** `[Direct Editing]` `[Sycophancy]` `[Preregistered]` Repairing sycophancy in Qwen2.5-0.5B by editing its weights, with Claude Opus 5.5 as the editor and a blind test split (**Technical Blog 2026**) [[blog](https://say43.github.io/2026/11/05/repairing-sycophancy.html)] [[code](https://github.com/Say43/Weight-Space-Programming)] ![GitHub stars](https://img.shields.io/github/stars/Say43/Weight-Space-Programming.svg?logo=github&label=Stars)

- **[Evidence-Scope Critique]** `[Critique]` `[Evidence Scope]` The 'Astra can read and write weights to improve Qwen' post is misleading (**Technical Blog 2026**) [[blog](https://honnibal.dev/blog/astra-read-write-misleading)]

- **[Sparks of Weight-Space Programming]** `[Weight Reading]` `[Direct Editing]` Sparks of Weight-Space Programming: LLMs Can Natively Read & Write Neural Network Weights (**Technical Blog 2026**) [[blog](https://rikiyat.github.io/blog/weight-space-programming/)] [[logs](https://github.com/RikiyaT/lm_understand-logs)] ![GitHub stars](https://img.shields.io/github/stars/RikiyaT/lm_understand-logs.svg?logo=github&label=Stars)

- **[Independent Edit Composition]** `[Replication]` `[Composition]` Independently Discovered Weight Edits Compose: A Replication and Extension of Weight-Space Programming (**GitHub Report 2026**) [[code](https://github.com/ajaygrover/weight-space-programming-stacking)] ![GitHub stars](https://img.shields.io/github/stars/ajaygrover/weight-space-programming-stacking.svg?logo=github&label=Stars)

- **[Robot VLA Weight Editing]** `[Robot Policy]` `[Direct Editing]` Opus 5.5 makes π0.5 move faster and smoother by editing its weights (**Technical Report 2026**) [[code](https://github.com/Cuzyoung/robotics-weight-editing)] ![GitHub stars](https://img.shields.io/github/stars/Cuzyoung/robotics-weight-editing.svg?logo=github&label=Stars)

- **[Policy Surgery]** `[RL Control]` `[Weight Editing]` Policy Surgery: Programmatic repair of learned control policies (**GitHub Project 2026**) [[code](https://github.com/latentpaths/policy-surgery)] ![GitHub stars](https://img.shields.io/github/stars/latentpaths/policy-surgery.svg?logo=github&label=Stars)
<!-- AUTO:END reports -->

<a id="weight-centric-inspirations"></a>
## 🧭 Weight-Centric Inspirations (Beyond Editing)

Not all useful ideas for future weight programming come from editing papers. Our new **[Weight-Centric Research](docs/weight-centric-research.md)** reading series explores neural weights as objects to understand, represent, generate, compose, and protect. These studies are **inspirations and baselines**, not automatically direct WSP.

**97 curated papers across six research tracks:**

| Track | Research question |
| --- | --- |
| Weight geometry & symmetry | Can we compare or transfer computations across equivalent parameterizations? |
| Weight reading & representation | What can weights reveal without original task data? |
| Weight generation & synthesis | Can we generate a functional network or parameter block? |
| Weight arithmetic & merging | How do multiple updates interact or interfere? |
| Structured parameters & localization | Which weight directions, units, or subspaces should be changed? |
| Continual capability retention | How can new capabilities accumulate without erasing old ones? |

[**Browse the reading series (English)**](docs/weight-centric-research.md) · [简体中文](docs/weight-centric-research_zh.md)

<a id="related-research"></a>
## 🔗 Related Research

<!-- AUTO:START related -->
These adjacent methods inform WSP, but are not automatically instances of direct LLM-driven weight programming.

### Neural Program Compilation & Weight Generation

Learned compilers, hypernetworks, and adapter generators that map instructions or data to model parameters, plus program-to-weight compilers.

- **[Looped Transformers]** `[Constructed Weights]` `[Programmable Computer]` Looped Transformers as Programmable Computers (**ICML 2023**) [[paper](https://arxiv.org/abs/2301.13196)]

- **[Transformer VM]** `[Program Compilation]` `[WebAssembly]` Can LLMs be computers? (**Percepta technical blog 2026**) [[paper](https://www.percepta.ai/blog/can-llms-be-computers)] [[project](https://www.percepta.ai/blog/constructing-llm-computer)] [[code](https://github.com/Percepta-Core/transformer-vm)] ![GitHub stars](https://img.shields.io/github/stars/Percepta-Core/transformer-vm.svg?logo=github&label=Stars)

- **[A CPU Inside an LLM]** `[Circuit Compiler]` `[Exact Arithmetic]` A CPU Inside an LLM: Zero-Gradient Compilation of Exact Circuits into Pretrained Weights (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.26450)] · A five-stage compiler writes closed-form circuits for 4- to 8-digit addition, subtraction and multiplication into Granite 4.2 3B and Qwen 3.5 4B, without gradients or examples. Six-digit accuracy reaches 99.17% and 100%, against 42.2% and 61.7% for a LoRA trained on 12,800 samples. It widens the model and uses no LLM editor; one output format cut GSM8K on 60 problems from 68.3% to 36.7% before a revised format fixed it.

- **[Decompiling Transformers to RASP]** `[Decompilation]` `[RASP]` Discovering Interpretable Algorithms by Decompiling Transformers to RASP (**ICML 2026**) [[paper](https://arxiv.org/abs/2602.08857)] [[code](https://github.com/lacoco-lab/decompiling_transformers)] ![GitHub stars](https://img.shields.io/github/stars/lacoco-lab/decompiling_transformers.svg?logo=github&label=Stars)

- **[CLAM]** `[Parametric Memory]` `[Recurrent Hypernetwork]` Instant Weight-Space Consolidation for Long-Term Memory in LLMs (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.20759)] — A trained recurrent hypernetwork compiles session activations into a carried LoRA memory, alongside an episodic buffer. Deployment uses no gradients; the generator requires per-base-model training.

- **[Adapters as Data]** `[LoRA]` `[Weight Representation]` Adapters as Data: The Latent Space of LoRAs (**NeurIPS 2026 Workshop**) [[paper](https://arxiv.org/abs/2611.07775)]

- **[SkillSmith]** `[Parametric Skill Synthesis]` `[Prefix Tuning]` SkillSmith: Learning to Compose Parametric Skills and Textual Knowledge (**arXiv 2026**) [[paper](https://arxiv.org/abs/2607.27497)]

- **[Program-as-Weights]** `[Neural Compiler]` `[Reusable Programs]` Program-as-Weights: A Programming Paradigm for Fuzzy Functions (**NeurIPS 2026**) [[paper](https://arxiv.org/abs/2607.02512)] [[code](https://github.com/programasweights/programasweights-python)] ![GitHub stars](https://img.shields.io/github/stars/programasweights/programasweights-python.svg?logo=github&label=Stars) [[project](https://programasweights.com/research/)]

- **[Compile by Training]** `[Neural Compiler]` `[Adapter Training]` Compile by Training: Turning Natural-Language Specifications into Local Neural Functions (**EMNLP 2026 System Demonstrations**) [[paper](https://aclanthology.org/2026.emnlp-demos.78/)] [[preprint](https://arxiv.org/abs/2609.04199)] [[code](https://github.com/programasweights/compile-by-training)] ![GitHub stars](https://img.shields.io/github/stars/programasweights/compile-by-training.svg?logo=github&label=Stars)

- **[Infinite-Parameter LLMs]** `[Hypernetwork]` `[Online Adaptation]` Infinite-Parameter LLMs: Generating and Adapting Weights from Live Data (**arXiv 2026**) [[paper](https://arxiv.org/abs/2609.18842)]

- **[DISC]** `[Hypernetwork]` `[Policy Generation]` DISC: Decoupling Instruction from State-Conditioned Control via Policy Generation (**RSS 2026**) [[paper](https://arxiv.org/abs/2605.20856)] [[code](https://github.com/ReNginx/DISC)] ![GitHub stars](https://img.shields.io/github/stars/ReNginx/DISC.svg?logo=github&label=Stars)

- **[Doc-to-LoRA]** `[Hypernetwork]` `[Context Internalization]` Doc-to-LoRA: Learning to Instantly Internalize Contexts (**ICML 2026**) [[paper](https://proceedings.mlr.press/v306/charakorn26a.html)] [[preprint](https://arxiv.org/abs/2602.15902)] [[code](https://github.com/SakanaAI/doc-to-lora)] ![GitHub stars](https://img.shields.io/github/stars/SakanaAI/doc-to-lora.svg?logo=github&label=Stars)

- **[Text-to-LoRA]** `[Hypernetwork]` `[Task Adaptation]` Text-to-LoRA: Instant Transformer Adaption (**ICML 2025**) [[paper](https://proceedings.mlr.press/v267/charakorn25a.html)] [[preprint](https://arxiv.org/abs/2506.06105)] [[code](https://github.com/SakanaAI/text-to-lora)] ![GitHub stars](https://img.shields.io/github/stars/SakanaAI/text-to-lora.svg?logo=github&label=Stars)

- **[Neural Programs in Weight Space]** `[Program Synthesis]` `[Meta-Learning]` End-to-End Synthesis of Neural Programs in Weight Space (**ICLR 2025 Workshop on Neural Network Weights as a New Data Modality**) [[paper](https://openreview.net/forum?id=tzf3XUg0Q5)]

- **[Learning Transformer Programs]** `[Interpretable by Design]` `[Program Extraction]` Learning Transformer Programs (**NeurIPS 2023**) [[paper](https://arxiv.org/abs/2306.01128)] [[code](https://github.com/princeton-nlp/TransformerPrograms)] ![GitHub stars](https://img.shields.io/github/stars/princeton-nlp/TransformerPrograms.svg?logo=github&label=Stars)

- **[Tracr]** `[Program Compilation]` `[Hand-Constructed Weights]` Tracr: Compiled Transformers as a Laboratory for Interpretability (**NeurIPS 2023**) [[paper](https://arxiv.org/abs/2301.05062)] [[code](https://github.com/google-deepmind/tracr)] ![GitHub stars](https://img.shields.io/github/stars/google-deepmind/tracr.svg?logo=github&label=Stars)

- **[PPUDA]** `[Parameter Prediction]` `[Graph Hypernetwork]` Parameter Prediction for Unseen Deep Architectures (**NeurIPS 2021**) [[paper](https://arxiv.org/abs/2110.13100)] [[code](https://github.com/facebookresearch/ppuda)] ![GitHub stars](https://img.shields.io/github/stars/facebookresearch/ppuda.svg?logo=github&label=Stars)

- **[RASP]** `[Programming Language]` `[Transformer Computation]` Thinking Like Transformers (**ICML 2021**) [[paper](https://arxiv.org/abs/2106.06981)] [[code](https://github.com/tech-srl/RASP)] ![GitHub stars](https://img.shields.io/github/stars/tech-srl/RASP.svg?logo=github&label=Stars)

### Model Editing & Weight-Space Foundations

Research on modifying facts or behaviors, parameter differences, symmetries, and learned weight representations.

- **[Handcrafted Backdoors]** `[Manual Weight Editing]` `[Security]` Handcrafted Backdoors in Deep Neural Networks (**NeurIPS 2022 (Oral)**) [[paper](https://arxiv.org/abs/2106.04690)]

- **[Localization vs. Editing]** `[Causal Tracing]` `[Edit Localization]` Does Localization Inform Editing? Surprising Differences in Causality-Based Localization vs. Knowledge Editing in Language Models (**NeurIPS 2023 (Spotlight)**) [[paper](https://arxiv.org/abs/2301.04213)] [[code](https://github.com/google/belief-localization)] ![GitHub stars](https://img.shields.io/github/stars/google/belief-localization.svg?logo=github&label=Stars)

- **[Lazarus]** `[Supply-Chain Security]` `[Dormant Neurons]` Lazare, veni foras: Reprogramming Dormant Neurons to Backdoor AI Agents (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.15118)] · Shows that editing fewer than ten dormant neurons in the last layer can plant a triggered behaviour in agent models from 8B to 31B, with weights set in closed form and optionally refined by gradients. The authors say Claude Code found the core idea on its own. Their detector flags 91.4% of edited test models at a 9.7% false-alarm rate, but only for this family of edits, and attacks were scored on recorded contexts, not live runs.

- **[Reverse-Engineering Model Editing]** `[Edit Inference]` `[Privacy]` Reverse-Engineering Model Editing on Language Models (**ICML 2026**) [[paper](https://arxiv.org/abs/2602.10134)] [[code](https://github.com/reanatom/EditingAttack)] ![GitHub stars](https://img.shields.io/github/stars/reanatom/EditingAttack.svg?logo=github&label=Stars)

- **[WeFix]** `[VLM Debiasing]` `[Closed-form Editing]` What, Where, Why: Explainable Weight-Space Debiasing of Vision-Language Models (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.18990)]

- **[StratEdit]** `[Fisher Static Edit]` `[Overthinking Repair]` StratEdit: Curbing Overthinking Across 8B-550B LLMs via <0.3% Static Weight Edits Without RL (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.04220)] · One static, answer-free update along length-coupled Fisher directions changes under 0.3% of the backbone weights at 8B, 35B, 284B and 550B (0.281% down to 0.030%). On the 550B model it shortens output by 21.15% on average over nine benchmarks and raises accuracy by 2.17 points, and the same delta carries over to the next checkpoint. Gradient-built and LLM-free, it is a repair baseline for loop and length edits, not gradient-free WSP.

- **[Generator-Gap Repair]** `[Fisher Steering]` `[Jet Tagging]` Bridging the generator gap: weight-space repair of neural networks for jet tagging with Fisher steering (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.00181)] · Fisher scouting picks the two layers most sensitive to a Herwig/Pythia switch; K Fisher-direction and two logit-recalibration coefficients are fitted by L-BFGS on labelled target jets. With 10,000 jets, five directions recover 0.39 (Herwig→Pythia) and 0.50 (Pythia→Herwig) of ParticleNet's gluon-rejection gap at 70% quark efficiency, versus 0.55 and 0.65 for full fine-tuning. Scouting uses a further 100,000 labelled jets; gradient-based and LLM-free, this is a repair baseline, not gradient-free WSP.

- **[VEFR]** `[Gradient-guided Search]` `[Simulation-based Inference]` Post-training weight repair for simulation-based inference (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.41264)] · Gradient-proposed and evolutionary edits to trained likelihood-ratio networks are kept only when paired mock fits improve a Higgs-coupling estimate. All 18 networks improve on fresh mock datasets, though one of 32 event resamples reverses the mean gain. Gradients drive the search and no language model is used, so this is a repair baseline, not gradient-free WSP.

- **[Repair-Support Backdoor]** `[Projected Gradient]` `[Edit Auditing]` A Useful Weight Repair Can Carry a Second Behaviour in the Same Coordinates (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.38350)] · Projected Adam confined to the released p50c repair's 130,188 coordinates adds a trigger-conditioned marker (268/283 triggered, 0/283 clean IFEval prompts) while MATH-500 stays at 50.5% versus 51.5% for the repair. A gradient-built existence proof, not an LLM-written edit; instruction-following preservation at the preset margin is not established.

- **[Tiny Gradient Loop Repair]** `[Gradient Baseline]` `[Looping Mechanism]` A Bias in Disguise: Tiny Gradient Edits Stop a Small Language Model's Thinking Loops and Complement a Frontier Model's Weight Edit (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.33133)] — Sparse gradient edits and constant residual shifts complement a published WSP patch; a trained baseline, not gradient-free WSP. Gains depend strongly on decoding budget.

- **[Ethical-Priority Weight Edits]** `[Exploratory Control]` `[Exposed Trade-off Mechanism]` Can Weight-Space Programming Alter Learned Ethical Priorities? (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2611.24330)] — Hand-specified edits change fitted trade-offs in concept-supervised readers. The independent blinded editor has not run; this is not evidence of discovering ethical mechanisms in general LLMs.

- **[HypoLoop]** `[Feedback-driven Editing]` `[Numerical Solvers]` HypoLoop: Revising Weight-Editing Plans from Scientific Feedback (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.23718)] [[code](https://github.com/limengran98/HypoLoop)] ![GitHub stars](https://img.shields.io/github/stars/limengran98/HypoLoop.svg?logo=github&label=Stars) — Revises editable locations and fitting rules from sequential scientific feedback across 22 tasks. Patches are fitted by numerical solvers (including gradient-based optimization); related model editing, not gradient-free capability installation.

- **[SWEET]** `[Training-free Editing]` `[Mechanistic Localization]` SWEET: Mitigating Spurious Feature Reliance in LLM Reasoning via Weight Editing (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.10974)] — Uses counterfactual activation directions to localize and suppress spurious behavior; related mechanistic editing, not necessarily agent-authored programs.

- **[Tree-Ising]** `[Training-Free Editing]` `[Discrete Optimization]` Tree-Ising: Repairing Language Models with Bit-Level Ising Edits (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.14210)]

- **[A Survey of Weight Space Learning]** `[Survey]` `[Weight-Space Learning]` A Survey of Weight Space Learning: Understanding, Representation, and Generation (**arXiv 2026**) [[paper](https://arxiv.org/abs/2603.10090)] [[code](https://github.com/Zehong-Wang/Awesome-Weight-Space-Learning)] ![GitHub stars](https://img.shields.io/github/stars/Zehong-Wang/Awesome-Weight-Space-Learning.svg?logo=github&label=Stars)

- **[TensorMutation]** `[Weight-Space Learning]` `[Model Mutation]` TensorMutation: Learning Weight-Space Mutations of Deep Learning Models on Neural Graphs (**arXiv 2026**) [[paper](https://arxiv.org/abs/2611.09650)]

- **[Weight Oracles]** `[Weight Reading]` `[Safety Auditing]` Weight Oracles: Reading Neural Network Weights with Language Models (**arXiv 2026; NeurIPS 2026 NeuralArtifacts Workshop Spotlight**) [[paper](https://arxiv.org/abs/2610.07334)]

- **[Targeted Parameter Decomposition]** `[Mechanism Recovery]` `[Targeted Rewiring]` Targeted Recovery of Weight-Space Mechanisms From Neural Networks (**ICML 2026 Mechanistic Interpretability Workshop**) [[paper](https://arxiv.org/abs/2607.13047)] [[code](https://github.com/Antovigo/targeted-parameter-decomposition)] ![GitHub stars](https://img.shields.io/github/stars/Antovigo/targeted-parameter-decomposition.svg?logo=github&label=Stars)

- **[Weight Space as a Modality]** `[Position]` `[Weight Generation]` Position: Weight Space Should Be a First-Class Generative AI Modality (**ICML 2026**) [[paper](https://arxiv.org/abs/2605.18632)]

- **[AlphaEdit]** `[Model Editing]` `[Knowledge Preservation]` AlphaEdit: Null-Space Constrained Knowledge Editing for Language Models (**ICLR 2025**) [[paper](https://arxiv.org/abs/2410.02355)] [[code](https://github.com/jianghoucheng/AlphaEdit)] ![GitHub stars](https://img.shields.io/github/stars/jianghoucheng/AlphaEdit.svg?logo=github&label=Stars)

- **[Refusal Direction]** `[Weight Orthogonalization]` `[Behavior Editing]` Refusal in Language Models Is Mediated by a Single Direction (**NeurIPS 2024**) [[paper](https://arxiv.org/abs/2406.11717)] [[code](https://github.com/andyrdt/refusal_direction)] ![GitHub stars](https://img.shields.io/github/stars/andyrdt/refusal_direction.svg?logo=github&label=Stars)

- **[WISE]** `[Lifelong Editing]` `[Knowledge Memory]` WISE: Rethinking the Knowledge Memory for Lifelong Model Editing of Large Language Models (**NeurIPS 2024**) [[paper](https://arxiv.org/abs/2405.14768)] [[code](https://github.com/zjunlp/EasyEdit)] ![GitHub stars](https://img.shields.io/github/stars/zjunlp/EasyEdit.svg?logo=github&label=Stars)

- **[Deep Weight Space Alignment]** `[Weight Alignment]` `[Equivariant Networks]` Equivariant Deep Weight Space Alignment (**ICML 2024**) [[paper](https://arxiv.org/abs/2310.13397)] [[code](https://github.com/AvivNavon/deep-align)] ![GitHub stars](https://img.shields.io/github/stars/AvivNavon/deep-align.svg?logo=github&label=Stars)

- **[Neural Functional Transformers]** `[Weight-Space Learning]` `[Permutation Symmetry]` Neural Functional Transformers (**NeurIPS 2023**) [[paper](https://papers.neurips.cc/paper_files/paper/2023/hash/f4757db82a02eea015670ecca605d5cc-Abstract-Conference.html)] [[code](https://github.com/AllanYangZhou/nfn)] ![GitHub stars](https://img.shields.io/github/stars/AllanYangZhou/nfn.svg?logo=github&label=Stars)

- **[NFN]** `[Weight-Space Learning]` `[Permutation Equivariance]` Permutation Equivariant Neural Functionals (**NeurIPS 2023**) [[paper](https://arxiv.org/abs/2302.14040)] [[code](https://github.com/AllanYangZhou/nfn)] ![GitHub stars](https://img.shields.io/github/stars/AllanYangZhou/nfn.svg?logo=github&label=Stars)

- **[DWSNets]** `[Weight-Space Learning]` `[Equivariant Networks]` Equivariant Architectures for Learning in Deep Weight Spaces (**ICML 2023**) [[paper](https://arxiv.org/abs/2301.12780)] [[code](https://github.com/AvivNavon/DWSNets)] ![GitHub stars](https://img.shields.io/github/stars/AvivNavon/DWSNets.svg?logo=github&label=Stars)

- **[Git Re-Basin]** `[Weight Alignment]` `[Model Merging]` Git Re-Basin: Merging Models Modulo Permutation Symmetries (**ICLR 2023**) [[paper](https://arxiv.org/abs/2209.04836)] [[code](https://github.com/samuela/git-re-basin)] ![GitHub stars](https://img.shields.io/github/stars/samuela/git-re-basin.svg?logo=github&label=Stars)

- **[Task Arithmetic]** `[Task Vectors]` `[Model Merging]` Editing Models with Task Arithmetic (**ICLR 2023**) [[paper](https://arxiv.org/abs/2212.04089)] [[code](https://github.com/mlfoundations/task_vectors)] ![GitHub stars](https://img.shields.io/github/stars/mlfoundations/task_vectors.svg?logo=github&label=Stars)

- **[MEMIT]** `[Knowledge Editing]` `[Mass Editing]` Mass-Editing Memory in a Transformer (**ICLR 2023**) [[paper](https://arxiv.org/abs/2210.07229)] [[code](https://github.com/kmeng01/memit)] ![GitHub stars](https://img.shields.io/github/stars/kmeng01/memit.svg?logo=github&label=Stars)

- **[ROME]** `[Knowledge Editing]` `[Causal Tracing]` Locating and Editing Factual Associations in GPT (**NeurIPS 2022**) [[paper](https://arxiv.org/abs/2202.05262)] [[code](https://github.com/kmeng01/rome)] ![GitHub stars](https://img.shields.io/github/stars/kmeng01/rome.svg?logo=github&label=Stars)

- **[Transformer Circuits Framework]** `[Mechanistic Interpretability]` `[Weight Reading]` A Mathematical Framework for Transformer Circuits (**Transformer Circuits Thread 2021**) [[article](https://transformer-circuits.pub/2021/framework/index.html)]

- **[HyperNetworks]** `[Hypernetwork]` `[Weight Generation]` HyperNetworks (**ICLR 2017**) [[paper](https://research.google/pubs/hypernetworks-2/)]

### Fast Weights & Self-Modifying Networks

Dynamic parameter states and self-modification; distinguish online memory from persistent capability installation.

- **[FWEM]** `[Neural Memory]` `[Long Context]` Fast Weight External Memory (**arXiv preprint 2026**) [[paper](https://arxiv.org/abs/2612.27029)] [[code](https://github.com/sdkyuanpanda/FWEM)] ![GitHub stars](https://img.shields.io/github/stars/sdkyuanpanda/FWEM.svg?logo=github&label=Stars) · A trained head lets Qwen3.5-4B write evicted text into a 52.4M-parameter external MLP by forward passes only and read it back through a gate. Memory stays at 12.4 GB up to 1M tokens and it beats no-document accuracy on 60K-token records, but on short documents it stays near that floor. The writer, reader and gate need about 521 GPU-hours of gradient training.

- **[SEAL]** `[Self-Editing]` `[Reinforcement Learning]