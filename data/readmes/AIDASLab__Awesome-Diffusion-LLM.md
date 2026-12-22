# Awesome-Large-Language-Diffusion-Models

[![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
![Maintained](https://img.shields.io/badge/Maintained-2026-blue?style=flat-square)

A comprehensive and structured list of research papers about **Large-Language-Diffusion-Models (dLLMs)**.

> Last major update: December 2026 — added 162 papers and updated 106 existing paper venues through Dec 22.

[Browse the interactive paper catalog](https://aidaslab.github.io/Awesome-Diffusion-LLM/)

---

## ⚙️ Framework (Taxonomy)

1. [**Surveys & Useful Resources**](#1-surveys--useful-resources)
2. [**Core Methodologies**](#2-core-methodologies)
    - [Discrete & Masked Diffusion](#21-discrete--masked-diffusion)
    - [Continuous & Latent Space Diffusion](#22-continuous--latent-space-diffusion)
    - [AR-to-Diffusion Adaptation](#23-ar-to-diffusion-adaptation)
    - [Hybrid AR-Diffusion (Block / Forcing)](#24-hybrid-ar-diffusion-block--forcing)
3. [**Reasoning & Policy Optimization**](#3-reasoning--policy-optimization)
    - [Reasoning & Planning](#31-reasoning--planning)
    - [Alignment & RL](#32-alignment--reinforcement-learning)
4. [**Token Ordering & Generation Strategies**](#4-token-ordering--generation-strategies)
5. [**System Efficiency & Acceleration**](#5-system-efficiency--acceleration)
    - [Caching & Memory Strategy](#51-caching--memory-strategy)
    - [Decoding & Sampling](#52-decoding--sampling)
    - [Distillation, Quantization & Sparsity](#53-distillation-quantization--sparsity)
    - [Inference Frameworks & Systems](#54-inference-frameworks--systems)
    - [Speculative Decoding & Draft Verification](#55-speculative-decoding--draft-verification)
6. [**Multi-modal & Physical AI**](#6-multi-modal--physical-ai)
    - [Multi-modal dLLMs](#61-multi-modal-dllms)
    - [Vision-Language-Action (VLA)](#62-vision-language-action-vla)
    - [Autonomous Driving / World Models](#63-autonomous-driving--world-models)
7. [**Agentic & Tool-Use dLLMs**](#7-agentic--tool-use-dllms)
8. [**Theory, Guidance & Applications**](#8-theory-guidance--applications)
    - [Theory & Analysis](#81-theory--analysis)
    - [Guidance & Downstream Applications](#82-guidance--downstream-applications)
9. [**Seminal Diffusion Papers**](#9-seminal-diffusion-papers)

---

## 1. Surveys & Useful Resources

### 📚 Blogs & Reports
- [Gemini Diffusion](https://deepmind.google/models/gemini-diffusion/)
- [Mercury (Inception Labs)](https://www.inceptionlabs.ai/blog/introducing-mercury)
- [Dream-7B](https://hkunlp.github.io/blog/2025/dream/)
- [DreamOn](https://hkunlp.github.io/blog/2025/dreamon/)
- [LLaDA2.X (InclusionAI / Ant Group)](https://github.com/inclusionAI/LLaDA2.X)
- [W1-4B-dLLM (Whaletech AI)](https://huggingface.co/WhaletechAI/W1-4B-dLLM-Base) ([Demo](https://vibe.whaletech.ai/))
- [What are Diffusion Models? (Lilian Weng)](https://lilianweng.github.io/posts/2021-07-11-diffusion-models/)
- [Generative Modeling by Estimating Gradients (Yang Song)](https://yang-song.net/blog/2021/score/)
- [DiffusionGemma Explained (ML@Berkeley)](https://mlberkeley.substack.com/p/the-annotated-diffusiongemma)

### 📝 Survey & Perspective Papers
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [Representing Text for Continuous Diffusion Language Models](https://arxiv.org/abs/2612.08555) | 2026.12 | Arxiv | Surveys continuous text representations for diffusion training, generation, and decoding |
| [Diffusion Language Models: Foundations and Frontiers of Non-Autoregressive Language Generation](https://aclanthology.org/2026.aacl-tutorials.6/) | 2026.11 | AACL Tutorial | Introduces text diffusion formulations, training, and inference for NLP researchers |
| [Continuous-Space Diffusion and Flow Language Models: A Survey](https://www.preprints.org/manuscript/202611.1395) | 2026.11 | Preprints.org | Surveys latent representations, generative transitions, and readouts for text |
| [How To Build A Modern Diffusion Language Model](https://arxiv.org/abs/2610.33391) | 2026.10 | Arxiv | Explains practical decisions in building modern diffusion language models |
| [Homebrewed SLMs: Autoregressive and Masked Diffusion Language Models Built at Home for Portuguese](https://arxiv.org/abs/2610.40533) | 2026.10 | Arxiv | Documents training small autoregressive and masked diffusion models for Portuguese |
| [Diffusion Language Models for Mobile Edge Agentic AI: Foundations, Applications, and Challenges](https://arxiv.org/abs/2609.04778) | 2026.09 | Arxiv | Surveys diffusion language models for resource-constrained mobile agents |
| [Self-Orchestrating Language Models: Leveraging Semantic Dependence for Efficient Inference](https://arxiv.org/abs/2609.14850) | 2026.09 | Arxiv | Studies semantic dependence for efficient parallel language model inference |
| [Is Multimodal Speculative Decoding Ready for Diffusion-Based Parallel Drafting? A Survey and Empirical Diagnosis](https://arxiv.org/abs/2608.20743) | 2026.08 | Arxiv | Benchmarks parallel multimodal drafting across tree and verification strategies |
| [Accelerating Masked Diffusion Large Language Models: A Survey of Efficient Inference Techniques](https://arxiv.org/abs/2607.12829) | 2026.07 | IJCAI | Decomposes inference latency to compare masked diffusion acceleration techniques |
| [Discrete Diffusion Models: A Unified Framework from Tokenization to Generation](https://arxiv.org/abs/2607.13431) | 2026.07 | Arxiv | Unifies discrete diffusion through state-space design and tokenization |
| [A Tutorial on Diffusion Theory: From Differential Equations to Diffusion Models](https://arxiv.org/abs/2605.22586) | 2026.05 | Arxiv | Derives diffusion training objectives from stochastic differential equations |
| [Efficient Diffusion Language Models: A Comprehensive Survey](https://www.authorea.com/users/1021451/articles/1381451-efficient-diffusion-language-models-a-comprehensive-survey) | 2026.01 | EMNLP Findings | Surveys efficient architectures, training, and inference for diffusion language models |
| [Top 10 Open Challenges Steering the Future of Diffusion Language Model and Its Variants](https://arxiv.org/abs/2601.14041) | 2026.01 | Arxiv | Outlines infrastructure, reasoning, optimization, and multimodal research challenges |
| [Diffusion-based Large Language Models Survey](https://www.techrxiv.org/users/952417/articles/1321784-diffusion-based-large-language-models-survey) | 2025.08 | TechRxiv | Reviews diffusion language architectures, training objectives, and decoding methods |
| [A Survey on Parallel Text Generation: From Parallel Decoding to Diffusion Language Models](https://arxiv.org/pdf/2508.08712v2) | 2025.08 | Arxiv | Surveys parallel text generation from decoding accelerators to diffusion models |
| [A Survey on Diffusion Language Models](https://arxiv.org/abs/2508.10875) | 2025.08 | Arxiv | Reviews diffusion language model design, scaling, and open challenges |
| [Discrete Diffusion in Large Language and Multimodal Models: A Survey](https://arxiv.org/pdf/2506.13759) | 2025.06 | Arxiv | Surveys discrete diffusion architectures for language and multimodal generation |
| [A Survey of Diffusion Models in NLP](https://arxiv.org/abs/2305.14671) | 2023.05 | Arxiv | Reviews diffusion formulations and applications across natural language processing |
| [Diffusion Models for Non-autoregressive Text Generation: A Survey](https://arxiv.org/abs/2303.06574) | 2023.03 | IJCAI | Surveys early non-autoregressive text generation methods based on diffusion |

---

## 2. Core Methodologies

### 2.1 Discrete & Masked Diffusion
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [Joint Discrete Diffusion](https://arxiv.org/abs/2612.29437) | 2026.12 | ICLR | Models joint missing-token distributions with lightweight conditional random fields |
| [Don't Restart the Loop: Carrying State in Looped Diffusion Language Models](https://arxiv.org/abs/2612.24815) | 2026.12 | Arxiv | Carries hidden states across denoising steps and recurrent loop iterations |
| [Teaching Masked Diffusion Language Models to Say Nothing](https://arxiv.org/abs/2612.16095) | 2026.12 | Arxiv | Trains a null token to abstain within fixed masked templates |
| [Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling](https://arxiv.org/abs/2612.05460) | 2026.12 | Arxiv | Combines absorbing-mask diffusion with bidirectional RWKV recurrence for long-context generation |
| [On the Importance of Hidden-State Refinement in Masked Diffusion Language Models](https://arxiv.org/abs/2611.32416) | 2026.11 | Arxiv | Cross-step hidden-state refinement |
| [Empowering Masked Diffusion Models to Self-Correct with Leave-One-Out Transformers](https://arxiv.org/abs/2611.19127) | 2026.11 | NeurIPS | Improves leave-one-out denoisers and reduces masked diffusion loss variance |
| [Clover-35B-A3B-Preview Technical Report](https://arxiv.org/abs/2611.24636) | 2026.11 | Arxiv | Introduces a sparse 35B diffusion language model with a thinking mode |
| [dLoop: Looped Diffusion Language Models via Recurrent Latent Refinement](https://arxiv.org/abs/2611.26275) | 2026.11 | Arxiv | Looped latent refinement |
| [Know When to Hold 'em: Correct-Token Retention in Uniform-State Diffusion Language Models](https://arxiv.org/abs/2610.01275) | 2026.10 | ICLR | Trains uniform denoisers to retain correct tokens during iterative revision |
| [ALoDLM: Adaptively Looped Diffusion Language Models](https://arxiv.org/abs/2610.04198) | 2026.10 | ICLR | Adaptive recurrent architecture |
| [Trust but Verify: Designing Region-Inhomogeneous Forward Dynamics for Discrete Diffusion](https://arxiv.org/abs/2610.22380) | 2026.10 | NeurIPS Workshop | Uses different corruption rates for observed and missing tokens |
| [Multi-Stream Residual Computation in Diffusion Language Models](https://arxiv.org/abs/2610.18407) | 2026.10 | Arxiv | Routes token roles across separate residual streams during denoising |
| [Breaking Diffusion: Parallel Reasoning with Draft Refinement](https://arxiv.org/abs/2610.26542) | 2026.10 | Arxiv | Uniform corruption, draft refinement |
| [Learning to Couple: Context-Adaptive Joint Denoising for Diffusion Language Models](https://arxiv.org/abs/2610.25723) | 2026.10 | ICLR | Context-adaptive joint denoising |
| [Binary Discrete Diffusion: Candidate-Set Diffusion for Logic and Planning Tasks](https://arxiv.org/abs/2610.28543) | 2026.10 | ICLR | Represents partial uncertainty as evolving candidate sets at each token position |
| [Hierarchical Masked Diffusion Language Models](https://arxiv.org/abs/2610.29255) | 2026.10 | Arxiv | Hierarchical masked diffusion |
| [Looped Uniform Diffusion Language Models](https://arxiv.org/abs/2610.30066) | 2026.10 | Arxiv | Looped uniform diffusion |
| [Birth, Death and Diff: Insertion-Based Sequence Generation with Corrections](https://arxiv.org/abs/2610.34310) | 2026.10 | Arxiv | Insertion and deletion |
| [TDLM: Adaptive Temporal Integration for Diffusion Language Models](https://arxiv.org/abs/2610.36940) | 2026.10 | Arxiv | Lets unresolved tokens attend to their past denoiser states |
| [Sparse Text Diffusion under Dual Budgets: Context Connectivity and Expert Activation](https://arxiv.org/abs/2610.41487) | 2026.10 | Arxiv | Sparse attention and experts |
| [A Ticket from Marginals to Joints: Coupled-Noise Distillation for One-Step Block Generation in Diffusion Language Models](https://arxiv.org/abs/2609.06324) | 2026.09 | Arxiv | Distills correlated noise into coherent one-step token blocks |
| [Representation-based Masked Diffusion Model](https://arxiv.org/abs/2609.12382) | 2026.09 | EMNLP Findings | Conditions masked text denoising on learned sequence representations |
| [DA-DLM: Explicitly Modeling Token Dependencies in Diffusion Language Models](https://arxiv.org/abs/2609.15070) | 2026.09 | EMNLP | Models token dependencies with a position-oriented directed acyclic graph |
| [Register Tokens for Bounded-State Reasoning in Diffusion Language Models](https://arxiv.org/abs/2609.16372) | 2026.09 | Arxiv | Carries reasoning information across blocks through a bounded set of registers |
| [Circuit Hypernetworks for Quantum-Augmented Diffusion Language Models](https://arxiv.org/abs/2609.24657) | 2026.09 | Arxiv | Synthesizes token-specific quantum circuits within a masked diffusion model |
| [Less Uniform Discrete Diffusion is More Powerful and Scalable](https://arxiv.org/abs/2609.35817) | 2026.09 | EMNLP | Changes the uniform corruption process to improve discrete diffusion scaling |
| [Learning to Re-Draft: A Variational Stackelberg Game for Discrete Diffusion](https://arxiv.org/abs/2609.35166) | 2026.09 | Arxiv | Learns a semantic corruption process through a variational Stackelberg game |
| [E-MoE: Enhanced Mixture-of-Experts for Non-Factorized Diffusion Language Models](https://arxiv.org/abs/2609.37533) | 2026.09 | ICLR | Models parallel token dependencies through a non-factorized mixture of experts |
| [Time-Anchored Diffusion Language Models: Latent-Space Caching for Fast Generation](https://arxiv.org/abs/2609.37924) | 2026.09 | ICLR | Learns time-conditioned latent anchors for reuse during generation |
| [On Trajectory-Aware Training for Masked Diffusion Language Models](https://arxiv.org/abs/2609.37974) | 2026.09 | ICLR | Trains on model-generated denoising trajectories with differentiable updates |
| [Alpha Diffusion Language Models: Factorization Alone Is Not the Problem](https://arxiv.org/abs/2609.38066) | 2026.09 | ICLR | Replaces tokenwise cross-entropy with a sequence-level alpha loss |
| [Acceleration of Diffusion Language Model through Discrete Average Generator](https://arxiv.org/abs/2609.38364) | 2026.09 | Arxiv | Learns average continuous-time Markov generators to reduce sampling steps |
| [InfoDLM: an Information-Adaptive Framework for Discrete Diffusion Language Model Pretraining](https://proceedings.mlr.press/v306/jing26g.html) | 2026.09 | ICML | Learns an information-gain masking policy during discrete diffusion pretraining |
| [Semantic Diffusion Language Models via Low-Rank Corruption](https://openreview.net/forum?id=KJlx4wRnPJ) | 2026.09 | ICLR | Corrupts tokens using low-rank semantic substitution kernels during diffusion |
| [Error-Aware Flexible-Length Diffusion Language Model](https://openreview.net/forum?id=kBBg5ns9EU) | 2026.09 | ICLR | Learns insertion and deletion for flexible-length diffusion error correction |
| [Non-Markovian Uniform-State Diffusion Language Models](https://openreview.net/forum?id=USbMFtr7jD) | 2026.09 | ICLR | Designs non-Markovian couplings for uniform-state diffusion with shared optimal predictors |
| [Dependency-Structured Generation with Masked Diffusion Language Models](https://openreview.net/forum?id=ZZnPPrOTIA) | 2026.09 | ICLR | Models dependency-structured token generation with reveal prerequisite graphs |
| [Dependency-Aware Masking for Parallel Decoding in Masked Diffusion Language Models](https://openreview.net/forum?id=UVFPueQBHL) | 2026.09 | ICLR | Trains diffusion models with dependency-informed masking schedules |
| [Scaling Order Learning for Diffusion LLMs](https://openreview.net/forum?id=eJzqNAI5SN) | 2026.09 | ICLR | Learns example-dependent reveal-order distributions through variational diffusion training |
| [Rethinking Tokenization for Discrete Diffusion Language Models](https://openreview.net/forum?id=FJcQxyHcM7) | 2026.09 | ICLR | Analyzes tokenizer-induced factorization error and proposes weighted mutual-information merges |
| [LLaDA MoE v2: Scaling Mixture-of-Experts Diffusion Language Models](https://arxiv.org/abs/2608.03457) | 2026.08 | ICLR | Scales sparse diffusion pretraining to 30B parameters with 3B active |
| [MDLMPE: Distribution Aware Positional Encoding for Masked Diffusion Language Models](https://arxiv.org/abs/2608.03769) | 2026.08 | Arxiv | Designs positional encodings around masked diffusion's input distribution |
| [Retrofitting Linear Attention into Diffusion Language Models](https://arxiv.org/abs/2608.06628) | 2026.08 | Arxiv | Keeps exact within-block attention and applies linear attention to history |
| [Reducing Pretraining-Generation Mismatch in Diffusion Language Models](https://arxiv.org/abs/2608.09424) | 2026.08 | Arxiv | Preserves a clean prefix while denoising the suffix during training |
| [Tensor-Train Joint Modeling for Few-Step Discrete Diffusion](https://arxiv.org/abs/2607.03788) | 2026.07 | Arxiv | Uses tensor trains to model joint token distributions in few steps |
| [PreDiff-LM: Pretrained Discrete Masked Diffusion Language Modeling with Hybrid Attention](https://arxiv.org/abs/2607.25157) | 2026.07 | Arxiv | Adapts pretrained weights to masked diffusion with hybrid attention |
| [DiffusionGemma Technical Report](https://arxiv.org/abs/2608.00146) | 2026.07 | Arxiv | Refines 256-token blocks in parallel with a discrete diffusion language model |
| [Mean-to-Score Discrete Diffusion: Posterior-Mean Denoisers for Score Entropy](https://arxiv.org/abs/2607.21372) | 2026.07 | Arxiv | Converts clean-token posterior means to scores through exact kernel-dependent maps |
| [From Interface to Inference: Eliciting Any-Order Inference from Any-Order Models](https://arxiv.org/abs/2607.26504) | 2026.07 | NeurIPS Workshop | Uses insertion and latent-space diffusion to enable any-order inference |
| [Forward-Free Diffusion Language Models with BPTT-Free Looped Refinement](https://arxiv.org/abs/2606.08357) | 2026.06 | Arxiv | Trains recurrent denoising without a hand-designed forward process |
| [Semantic DLM+: Improving Diffusion Language Models through Bias-variance Trade-off in Transition Kernel Design](https://arxiv.org/abs/2606.15327) | 2026.06 | NeurIPS | Analyzes generalization trade-offs in designing semantic diffusion transition kernels |
| [VoidPadding: Let [VOID] Handle Padding in Masked Diffusion Language Models so that [EOS] Can Focus on Semantic Termination](https://arxiv.org/abs/2606.17999) | 2026.06 | Arxiv | Separates padding from semantic termination with a dedicated VOID token |
| [Sumi: Open Uniform Diffusion Language Model from Scratch](https://arxiv.org/abs/2606.19005) | 2026.06 | Arxiv | Pretrains an open 7B uniform diffusion language model from scratch |
| [Improved Large Language Diffusion Models](https://arxiv.org/abs/2606.25331) | 2026.06 | Arxiv | Scales fully bidirectional masked diffusion pretraining and instruction tuning |
| [Bifocal Diffusion Language Models: Asymmetric Bidirectional Context for Parallel Generation](https://arxiv.org/abs/2606.27732) | 2026.06 | Arxiv | Uses asymmetric bidirectional context to support cached parallel generation |
| [Drifting Objectives for Refining Discrete Diffusion Language Models](https://arxiv.org/abs/2605.19470) | 2026.05 | Arxiv | Adapts a drifting objective to differentiable categorical token predictions |
| [Learned Relay Representations for Forward-Thinking Discrete Diffusion Models](https://arxiv.org/abs/2605.22967) | 2026.05 | ICLR | Learns per-token recurrent latent relays across masked denoising steps |
| [Introspective Diffusion Language Models (I-DLM)](https://arxiv.org/abs/2604.11035) | 2026.04 | COLM | Verifies previous tokens while advancing parallel diffusion generation |
| [W1-4B-dLLM (WhaletechAI)](https://huggingface.co/WhaletechAI/W1-4B-dLLM-Base) | 2026.04 | HF Model | Releases a 4B masked diffusion checkpoint for text generation; [demo](https://vibe.whaletech.ai/) |
| [Expert-Choice Routing Enables Adaptive Computation in Diffusion Language Models](https://arxiv.org/abs/2604.01622) | 2026.04 | COLM | Adjusts expert-choice routing capacity by denoising timestep |
| [Rethinking Token Prediction: Tree-Structured Diffusion Language Model](https://arxiv.org/abs/2604.03537) | 2026.04 | Arxiv | Traverses a token tree to avoid full-vocabulary prediction |
| [Generalized Discrete Diffusion from Snapshots](https://arxiv.org/abs/2603.21342) | 2026.03 | Arxiv | Supports arbitrary discrete noising processes from observed corruption snapshots |
| [Diffutron: A Masked Diffusion Language Model for Turkish Language](https://arxiv.org/abs/2603.20466) | 2026.03 | Arxiv | Trains a compact masked diffusion model for Turkish |
| [LLaDA2.1: Speeding Up Text Diffusion via Token Editing](https://arxiv.org/abs/2602.08676) | 2026.02 | Arxiv | Trains block diffusion to fill masks and revise visible tokens |
| [Scaling Beyond Masked Diffusion Language Models](https://arxiv.org/abs/2602.15014) | 2026.02 | ICML | Measures scaling laws for uniform and interpolating discrete diffusion |
| [dLLM: Simple Diffusion Language Modeling](https://arxiv.org/abs/2602.22661) | 2026.02 | Arxiv | Unifies diffusion language model training, inference, and evaluation in one framework |
| [Beyond Hard Masks: Progressive Token Evolution for Diffusion Language Models](https://arxiv.org/abs/2601.07351) | 2026.01 | ACL | Replaces hard masks with evolving token distributions during denoising |
| [LLaDA2.0: Scaling Up Diffusion Language Models to 100B](https://arxiv.org/abs/2512.15745v1) | 2025.12 | Arxiv | Scales masked block diffusion to 16B and 100B MoE models |
| [DiffuMamba: High-Throughput Diffusion LMs with Mamba Backbone](https://arxiv.org/abs/2511.15927) | 2025.11 | ICML | Combines bidirectional Mamba with a masked diffusion objective |
| [TiDAR: Think in Diffusion, Talk in Autoregression](https://arxiv.org/abs/2511.08923v1) | 2025.11 | Arxiv | Drafts with diffusion and samples autoregressively in one forward pass |
| [C2DLM: Causal Concept-Guided Diffusion Large Language Models](https://arxiv.org/abs/2511.22146v1) | 2025.11 | ACL Findings | Guides diffusion attention using concept-level causal graphs from a teacher |
| [UltraLLaDA: Scaling Context to 128K](https://arxiv.org/abs/2510.10481) | 2025.10 | ICLR | Extends LLaDA to 128K context with diffusion-aware positional tuning |
| [Next Semantic Scale Prediction via Hierarchical Diffusion Language Models](https://arxiv.org/abs/2510.08632) | 2025.10 | NeurIPS | Models several semantic scales with hierarchical discrete diffusion |
| [Soft-Masked Diffusion Language Models](https://arxiv.org/abs/2510.17206v1) | 2025.10 | ICLR | Blends mask embeddings with previous top-token predictions |
| [Variational Masked Diffusion Models](https://arxiv.org/abs/2510.23606v1) | 2025.10 | Arxiv | Adds latent variables to capture dependencies between parallel updates |
| [Diffusion LLM with Native Variable Generation Lengths: Let [EOS] Lead the Way](https://arxiv.org/abs/2510.24605v1) | 2025.10 | Arxiv | Learns variable-length generation through native end-of-sequence prediction |
| [Masked Diffusion Models as Energy Minimization](https://arxiv.org/abs/2509.13866v1) | 2025.09 | NeurIPS | Interprets masked diffusion as discrete optimal-transport energy minimization |
| [Sequential Diffusion Language Models](https://arxiv.org/abs/2509.24007v1) | 2025.09 | EMNLP | Learns adaptive block lengths through next-sequence prediction |
| [LLaDA-MoE: A Sparse MoE Diffusion Language Model](https://arxiv.org/abs/2509.24389v1) | 2025.09 | Arxiv | Pretrains a sparse mixture-of-experts diffusion model from scratch |
| [Dream 7B: Diffusion Large Language Models](https://arxiv.org/abs/2508.15487v1) | 2025.08 | Arxiv | Scales masked diffusion to 7B with context-adaptive token noise scheduling |
| [LongLLaDA: Unlocking Long Context Capabilities in Diffusion LLMs](https://arxiv.org/abs/2506.14429v2) | 2025.06 | AAAI | Extends LLaDA context with training-free RoPE extrapolation |
| [Esoteric Language Models (Eso-LMs)](https://arxiv.org/pdf/2506.01928) | 2025.06 | ICML | Combines autoregressive and masked diffusion generation in a single model |
| [Edit Flows: Flow Matching with Edit Operations](https://arxiv.org/pdf/2506.09018) | 2025.06 | Arxiv | Generalizes masked diffusion with discrete insertions, deletions, and substitutions |
| [Anchored Diffusion Language Model (ADLM)](https://arxiv.org/abs/2505.18456) | 2025.05 | NeurIPS | Predicts informative anchor tokens before denoising the remaining positions |
| [Non-Markovian Discrete Diffusion with Causal Language Models](https://arxiv.org/abs/2502.09767v1) | 2025.02 | NeurIPS | Uses causal trajectory history to refine earlier discrete denoising states |
| [Large Language Diffusion Models (LLaDA)](https://arxiv.org/abs/2502.09992) | 2025.02 | NeurIPS | Pretrains and instruction-tunes an 8B masked diffusion language model |
| [Conditional MASK Discrete Diffusion Language Model](https://arxiv.org/abs/2411.06438) | 2024.11 | EMNLP | Combines conditional masked modeling with entropy-adaptive Gibbs sampling |
| [Scaling up Masked Diffusion Models on Text (SMDM)](https://arxiv.org/abs/2410.18514) | 2024.10 | ICLR | Scales masked text diffusion and introduces unsupervised classifier-free guidance |
| [Energy-Based Diffusion Language Models for Text Generation (EDLM)](https://arxiv.org/abs/2410.21357) | 2024.10 | ICLR | Adds sequence-level energy corrections to diffusion token predictions |
| [Simplified and Generalized Masked Diffusion for Discrete Data (MD4)](https://arxiv.org/pdf/2406.04329) | 2024.06 | NeurIPS | Reduces the masked diffusion objective to weighted cross-entropy |
| [Simple and Effective Masked Diffusion Language Models (MDLM)](https://arxiv.org/abs/2406.07524) | 2024.06 | NeurIPS | Simplifies absorbing-state diffusion with a substitution parameterization |
| [Your Absorbing Discrete Diffusion Secretly Models the Conditional Distributions of Clean Data (RADD)](https://arxiv.org/abs/2406.03736) | 2024.06 | ICLR | Unifies absorbing diffusion with time-independent clean-token conditionals |
| [Discrete Diffusion Modeling by Estimating the Ratios of the Data Distribution (SEDD)](https://proceedings.mlr.press/v235/lou24a.html) | 2023.10 | ICML | Learns discrete score ratios with score entropy |
| [Diffusion Language Models Can Perform Many Tasks with Scaling and Instruction-Finetuning](https://arxiv.org/abs/2308.12219) | 2023.08 | Arxiv | Scales masked pretraining and instruction tuning across language tasks |
| [David helps Goliath: Inference-Time Collaboration Between Small and Large Diffusion LMs](https://arxiv.org/abs/2305.14771) | 2023.05 | NAACL | Combines a general diffusion model with specialist models at inference |
| [TESS: Text-to-Text Self-Conditioned Simplex Diffusion](https://arxiv.org/abs/2305.08379) | 2023.05 | EACL | Self-conditions diffusion over the logit simplex for text generation |
| [A Reparameterized Discrete Diffusion Model for Text Generation](https://arxiv.org/abs/2302.05737) | 2023.02 | COLM | Reparameterizes discrete diffusion sampling to improve text generation |
| [DiffusionBERT: Improving Generative Masked Language Models](https://aclanthology.org/2023.acl-long.248.pdf) | 2022.11 | ACL | Adapts pretrained BERT to discrete diffusion for text generation |
| [DiffusER: Discrete Diffusion via Edit-based Reconstruction](https://arxiv.org/abs/2210.16886) | 2022.10 | ICLR | Denoises sequences through insertions, deletions, and substitutions |

### 2.2 Continuous & Latent Space Diffusion
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [PITA: Unified Multimodal Flow Modeling in Raw Pixel Space](https://arxiv.org/abs/2612.30448) | 2026.12 | Arxiv | Trains continuous text flows with detached discrete token readout supervision |
| [Into the Continuum: Efficient Semi-Continuous Diffusion LLMs](https://arxiv.org/abs/2612.16310) | 2026.12 | Arxiv | Refines continuous unresolved token states before confidence-based discrete commitment |
| [Unified Continuous Diffusion for Multimodal Modeling](https://arxiv.org/abs/2612.06732) | 2026.12 | Arxiv | Trains continuous language denoisers jointly with image generation from scratch |
| [Towards Training Your Language Flow Model from Scratch](https://arxiv.org/abs/2612.06003) | 2026.12 | Arxiv | Trains an 8B embedding-flow language model with variational flow matching |
| [Clock Diffusion: Efficient Semi-Autoregressive Continuous Diffusion Language Models](https://arxiv.org/abs/2610.00894) | 2026.10 | ICLR | Coordinates semi-autoregressive diffusion with block or sliding-window schedules |
| [Scaling and Distilling Text Embeddings for Better Diffusibility](https://arxiv.org/abs/2610.01016) | 2026.10 | ICLR | Text embedding geometry |
| [Hierarchical Continuous Diffusion Language Models](https://arxiv.org/abs/2610.02193) | 2026.10 | ICLR | Hierarchical continuous states |
| [Large Language Continuous Diffusion Models](https://arxiv.org/abs/2610.02665) | 2026.10 | ICLR | Denoises low-dimensional token embeddings using steerable ODE/SDE trajectories |
| [Denoising Hierarchical Representations: Joint Continuous Diffusion for Language Modeling](https://arxiv.org/abs/2610.08738) | 2026.10 | Arxiv | Hierarchical continuous representations |
| [Noise Your Prompt: Noising Conditioning Tokens in Continuous Diffusion Language Models](https://arxiv.org/abs/2610.09145) | 2026.10 | TMLR | Adds noise to conditioning prompts during continuous diffusion training |
| [Denoising Blocks, Not Tokens: Efficient Compressed Continuous Diffusion with Branching Token Realization](https://arxiv.org/abs/2610.09311) | 2026.10 | ICLR | Compressed block latents |
| [On the Design Space of Continuous Diffusion Language Models](https://arxiv.org/abs/2610.13834) | 2026.10 | ICLR | Continuous diffusion, discrete reveals |
| [Designing Transformers for Continuous Diffusion Language Models](https://arxiv.org/abs/2610.22330) | 2026.10 | Arxiv | Continuous denoiser architecture |
| [LLaCO: Continuous Diffusion for Large Language Models with Competition-Aware Semantic Scheduling](https://arxiv.org/abs/2610.32604) | 2026.10 | Arxiv | Schedules spherical text diffusion according to how token identity decays |
| [Spherical Brownian Diffusion for Language Modeling](https://arxiv.org/abs/2610.35101) | 2026.10 | ICLR | Spherical Brownian diffusion |
| [Repurposing Pre-trained LLMs as High Fidelity Continuous Text Autoencoders](https://arxiv.org/abs/2609.27248) | 2026.09 | Arxiv | Reuses pretrained decoder-only language models as continuous text autoencoders |
| [ELF-REG: Scaling Continuous Diffusion Language Models to Reasoning Tasks](https://arxiv.org/abs/2609.29102) | 2026.09 | Arxiv | Aligns denoiser features and jointly diffuses teacher representations |
| [One Latent, Many Tokens: Jointly Learning Compressed Embeddings for Efficient Language Diffusion](https://arxiv.org/abs/2609.33698) | 2026.09 | Arxiv | Jointly learns compressed text embeddings and their diffusion model |
| [Simplex Diffusion Models](https://arxiv.org/abs/2609.35553) | 2026.09 | ICLR | Diffuses probability vectors on the simplex to represent uncertainty over categories |
| [A Spectral Perspective on Continuous Diffusion Language Models](https://openreview.net/forum?id=9D0MMjtW7l) | 2026.09 | ICLR | Separates low- and high-frequency components during continuous text diffusion |
| [Simplex Relaxation for Discrete Diffusion](https://arxiv.org/abs/2608.10615) | 2026.08 | ICLR | Augments uniform categorical diffusion with auxiliary simplex-valued states |
| [AURORA-LM: Autoencoding Unified Representation for Continuous-Latent Diffusion Language Modeling](https://arxiv.org/abs/2608.02602) | 2026.08 | ICLR | Separates construction of decodable text latents from their diffusion dynamics |
| [Towards Closing the Autoregressive Gap via Entropy-Gated Continuous Bitstream Diffusion](https://arxiv.org/abs/2605.07013) | 2026.05 | NeurIPS | Jointly denoises fixed-width binary codes to generate discrete text tokens |
| [TextLDM: Language Modeling with Continuous Latent Diffusion](https://arxiv.org/abs/2605.07748) | 2026.05 | Arxiv | Trains a latent diffusion transformer over autoencoded text representations |
| [How to Train Your Latent Diffusion Language Model Jointly With the Latent Space](https://arxiv.org/abs/2605.07933) | 2026.05 | NeurIPS | Jointly trains the text encoder, diffusion prior, and text decoder |
| [BitLM: Unlocking Multi-Token Language Generation with Bitwise Continuous Diffusion](https://arxiv.org/abs/2605.11577) | 2026.05 | Arxiv | Denoises multiple binary token representations with a lightweight continuous head |
| [Language Generation as Optimal Control: Closed-Loop Diffusion in Latent Control Space](https://arxiv.org/abs/2605.14531) | 2026.05 | Arxiv | Formulates latent text denoising as closed-loop stochastic optimal control |
| [Continuous Diffusion Scales Competitively with Discrete Diffusion for Language](https://arxiv.org/abs/2605.18530) | 2026.05 | NeurIPS | Compares continuous and discrete diffusion scaling with matched architectures |
| [LangFlow: Continuous Diffusion Rivals Discrete in Language Modeling](https://arxiv.org/abs/2604.11748) | 2026.04 | NeurIPS | Derives an ODE-based flow-matching objective for text embedding diffusion |
| [Scaling Properties of Continuous Diffusion Spoken Language Models](https://arxiv.org/abs/2604.24416) | 2026.04 | Arxiv | Measures how spoken diffusion language models scale using phoneme distributions |
| [CoDAR: Continuous Diffusion Language Models are More Powerful Than You Think](https://arxiv.org/abs/2603.02547) | 2026.03 | EMNLP | Pairs continuous text denoising with context-sensitive autoregressive decoding |
| [Stop-Think-AutoRegress: Language Modeling with Latent Diffusion Planning](https://arxiv.org/abs/2602.20528) | 2026.02 | COLM | Plans in a continuous latent space before autoregressive text realization |
| [Coevolutionary Continuous Discrete Diffusion: Latent Reasoner](https://arxiv.org/abs/2510.03206) | 2025.10 | ICML | Couples latent reasoning with discrete diffusion over text tokens |
| [PLANNER: Generating Diversified Paragraph via Latent Language Diffusion Model](https://arxiv.org/abs/2306.02531) | 2023.06 | NeurIPS | Generates global semantic latents before autoregressive paragraph realization |
| [Likelihood-Based Diffusion Language Models (Plaid)](https://papers.nips.cc/paper_files/paper/2023/hash/35b5c175e139bff5f22a5361270fce87-Abstract-Conference.html) | 2023.05 | NeurIPS | Improves likelihood training through learned embeddings and noise schedules |
| [DINOISER: Diffused Conditional Sequence Learning by Manipulating Noises](https://arxiv.org/abs/2302.10025) | 2023.02 | TACL | Adjusts training noise ranges and amplifies source conditioning |
| [Latent Diffusion for Language Generation](https://proceedings.neurips.cc/paper_files/paper/2023/hash/b2a2bd5d5051ff6af52e1ef60aefd255-Abstract-Conference.html) | 2022.12 | NeurIPS | Denoises compact text-autoencoder latents before decoding to words |
| [Diffusion Glancing Transformer for Parallel Sequence to Sequence Learning](https://arxiv.org/abs/2212.10240) | 2022.12 | NAACL | Uses modality diffusion and residual glancing for parallel sequence generation |
| [Empowering Diffusion Models on the Embedding Space for Text Generation](https://arxiv.org/abs/2212.09412) | 2022.12 | NAACL | Improves embedding-space denoising with anchor loss and noise scheduling |
| [Text Generation with Diffusion Language Models: A Pre-training Approach with Continuous Paragraph Denoise](https://arxiv.org/abs/2212.11685) | 2022.12 | ICML | Pretrains a diffusion decoder to reconstruct corrupted paragraph embeddings |
| [SSD-LM: Semi-autoregressive Simplex-based Diffusion for Modular Control](https://aclanthology.org/2023.acl-long.647.pdf) | 2022.10 | ACL | Applies Gaussian diffusion over vocabulary logits and supports modular classifier guidance |
| [DiffuSeq: Sequence to Sequence Text Generation](https://arxiv.org/abs/2210.08933) | 2022.10 | ICLR | Generates target sequences with source-conditioned embedding diffusion |
| [Diffusion-LM Improves Controllable Text Generation](https://arxiv.org/abs/2205.14217) | 2022.05 | NeurIPS | Steers continuous token embeddings with differentiable attribute objectives |

### 2.3 AR-to-Diffusion Adaptation
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [TriAD: A Tri-Mode Autoregressive-Diffusion Language Model](https://arxiv.org/abs/2612.29567) | 2026.12 | Arxiv | Trains switchable low-rank adapters on frozen autoregressive checkpoints |
| [Focused Diffusion: Improving Diffusion Vision-Language Models through Modality-Aware Masking](https://arxiv.org/abs/2612.27166) | 2026.12 | Arxiv | Converts pretrained vision-language models with modality-aware token masking |
| [Into the Continuum: Efficient Semi-Continuous Diffusion LLMs](https://arxiv.org/abs/2612.16310) | 2026.12 | Arxiv | Converts a 7B autoregressive model using endpoint and interior denoising |
| [Autoregressive-to-Block-Diffusion Transfer Needs Its Anchor](https://arxiv.org/abs/2612.07364) | 2026.12 | Arxiv | Preserves a singleton attention anchor during autoregressive-to-block-diffusion conversion |
| [Distilling Language Knowledge Across Generative Processes](https://arxiv.org/abs/2612.03006) | 2026.12 | ICLR | Distills autoregressive sequence scores into bidirectional masked token reconstruction |
| [DiCALM: Converting Autoregressive Convolution-Attention Language Models into Discrete Diffusion Language Models](https://arxiv.org/abs/2611.33919) | 2026.11 | EACL | Converts LFM2 convolution–attention models to masked diffusion generation |
| [Context-Tower Conversion Preserves Generation While Freezing Retains Knowledge: Low-Budget AR-to-Diffusion Conversion of MoE LLMs](https://arxiv.org/abs/2610.02657) | 2026.10 | Arxiv | Low-budget AR conversion |
| [LED: Improving Masked Diffusion Language Models by Lookahead Editing](https://arxiv.org/abs/2610.23122) | 2026.10 | ICLR | Qwen conversion, lookahead editing |
| [HobbyLM: A Sparse Mixture-of-Experts Model Family on a Hobby Budget](https://arxiv.org/abs/2610.34582) | 2026.10 | Arxiv | Small MoE conversion |
| [BYOD: Build Your Own DLM - Efficient Autoregressive-to-Diffusion Language Model Conversion](https://arxiv.org/abs/2610.41574) | 2026.10 | Arxiv | Converts pretrained autoregressive models to diffusion with low-rank adapters |
| [dQwen3.5: Hybrid-Attention Diffusion Language Models](https://arxiv.org/abs/2609.20751) | 2026.09 | Arxiv | Adapts hybrid-attention Qwen3.5 checkpoints to diffusion generation |
| [DreamingGoose: Staged Distillation from Autoregressive Transformers to Bidirectional Recurrent Diffusion Language Models](https://arxiv.org/abs/2609.34253) | 2026.09 | Arxiv | Converts autoregressive transformers into bidirectional recurrent denoisers through staged distillation |
| [d-OPD: Future-Aware On-Policy Distillation for Block Diffusion Language Models](https://arxiv.org/abs/2609.35362) | 2026.09 | ICLR | Distills block denoisers using future-aware feedback on their own generations |
| [Scaling Order Learning for Diffusion LLMs](https://openreview.net/forum?id=eJzqNAI5SN) | 2026.09 | ICLR | Converts autoregressive checkpoints through learned-order continued diffusion pretraining |
| [UNIFUSION: Adapting Autoregressive Language Models into Discrete Diffusion under a Unified Reverse-Rate Objective](https://arxiv.org/abs/2607.24507) | 2026.07 | Arxiv | Continually pretrains GPT-2 checkpoints under a unified discrete reverse-rate objective |
| [DiffusionGemma Technical Report](https://arxiv.org/abs/2608.00146) | 2026.07 | Arxiv | Converts Gemma 4 with denoising fine-tuning, reinforcement learning, and sampler distillation |
| [Data-Efficient Autoregressive-to-Diffusion Language Models via On-Policy Distillation](https://arxiv.org/abs/2606.06712) | 2026.06 | Arxiv | Distills autoregressive teachers on samples from the diffusion student |
| [Nemotron-Labs-TwoTower: Diffusion Language Modeling with Pretrained Autoregressive Context](https://arxiv.org/abs/2606.26493) | 2026.06 | Arxiv | Pairs a frozen autoregressive context tower with a block denoiser |
| [Where Should Diffusion Enter a Language Model? Geometry-Guided Hidden-State Replacement](https://arxiv.org/abs/2605.14368) | 2026.05 | Arxiv | Uses hidden-state geometry to choose where diffusion enters a pretrained model |
| [Efficient-DLM: From Autoregressive to Diffusion Language Models, and Beyond in Speed](https://arxiv.org/abs/2512.14067v1) | 2025.12 | ICML | Revises attention and objectives for efficient autoregressive-to-diffusion conversion |
| [LLaDA2.0: Scaling Up Diffusion Language Models to 100B](https://arxiv.org/abs/2512.15745v1) | 2025.12 | Arxiv | Converts pretrained MoE models via a three-stage block-size schedule |
| [From Next-Token to Next-Block: Principled Adaptation Path](https://arxiv.org/abs/2512.06776) | 2025.12 | NeurIPS | Converts next-token predictors to next-block generators while retaining long-context capabilities |
| [SDAR: A Synergistic Diffusion-AutoRegression Paradigm](https://arxiv.org/abs/2510.06303) | 2025.10 | ACL Findings | Combines autoregressive training with parallel block denoising |
| [Dream 7B: Diffusion Large Language Models](https://arxiv.org/abs/2508.15487v1) | 2025.08 | Arxiv | Initializes from Qwen2.5-7B and adapts it with masked diffusion training |
| [TESS 2: A Large-Scale Generalist Diffusion Language Model](https://arxiv.org/abs/2502.13917) | 2025.02 | ACL | Adapts Mistral to instruction following with simplex diffusion |
| [Large Language Models to Diffusion Finetuning](https://arxiv.org/abs/2501.15781) | 2025.01 | ICML | Fine-tunes pretrained language models to scale inference with denoising steps |
| [Scaling Diffusion Language Models via Adaptation from Autoregressive Models (DiffuLLM)](https://openreview.net/forum?id=j1tSLYKwg8) | 2024.10 | ICLR | Adapts GPT-2 and Llama 2 to diffusion language modeling |

### 2.4 Hybrid AR-Diffusion (Block / Forcing)
> A new section: hybrids that interleave block-level AR with intra-block diffusion, or "forcing" approaches that retain causal masks for KV-cache reuse.

| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [FlexDLLM: Diffuse When Possible, Autoregress When Necessary](https://www.alphaxiv.org/abs/2612.flexdllm-diffusion-autoregressive-inference) | 2026.12 | ICLR | Trains switchable adapters for parallel denoising and state-conditioned autoregressive repair |
| [DiffAR: Intra-Block Autoregressive Decoding for Efficient Diffusion Language Models](https://arxiv.org/abs/2612.30417) | 2026.12 | Arxiv | Pairs bidirectional masked block encoding with causal token decoding |
| [TriAD: A Tri-Mode Autoregressive-Diffusion Language Model](https://arxiv.org/abs/2612.29567) | 2026.12 | Arxiv | Unifies autoregressive, standalone diffusion, and self-speculative generation in one backbone |
| [Cola2: Co-Adaptive Hierarchical Language Modeling with Continuous Semantic Compression and Balanced Discrete Generation](https://arxiv.org/abs/2610.31305) | 2026.10 | ICLR | Semantic latents, masked decoder |
| [Fast Block Diffusion Training via Multi-Mask Context Sharing](https://aclanthology.org/2026.emnlp-main.2034/) | 2026.10 | EMNLP | Shares clean context across multiple masked views during block diffusion training |
| [Unlocking Lossless Speedups in LLMs via Discrete Diffusion](https://arxiv.org/abs/2609.04010) | 2026.09 | Arxiv | Uses diffusion to sample multiple tokens from an autoregressive distribution |
| [Fixed State, Long Reach: What a Constant-Size Cache Buys Block Diffusion at Scale](https://arxiv.org/abs/2609.11998) | 2026.09 | ICLR | Compares recurrent, attention, and hybrid block denoisers with bounded state |
| [Zarya: A Hybrid Autoregressive--Masked Diffusion Language Model with Flexible Training and Dual-Mode Inference](https://arxiv.org/abs/2609.19868) | 2026.09 | Arxiv | Jointly trains masked diffusion and autoregressive objectives for dual-mode decoding |
| [Set Diffusion: Interpolating Token Orderings Between Autoregression and Diffusion for Fast and Flexible Decoding](https://arxiv.org/abs/2607.01775) | 2026.07 | ICML | Factorizes likelihood over flexible token sets with set-causal caching |
| [Training Hybrid Block Diffusion Language Models with Partial Bidirectionality](https://arxiv.org/abs/2607.02805) | 2026.07 | Arxiv | Restricts reverse Mamba scans to active blocks for exact caching |
| [Nemotron-Labs-Diffusion: A Tri-Mode Language Model Unifying Autoregressive, Diffusion, and Self-Speculation Decoding](https://arxiv.org/abs/2607.05722) | 2026.07 | EMNLP | Trains one decoder jointly for autoregression and masked diffusion |
| [FLARE: Diffusion for Hybrid Language Model](https://arxiv.org/abs/2606.01774) | 2026.06 | NeurIPS | Converts hybrid-attention language models to diffusion for efficient inference |
| [BlockGen: Flexible Blockwise Sequence Modeling with Hybrid Samplers](https://arxiv.org/abs/2606.02241) | 2026.06 | Arxiv | Supports masked and uniform denoising with flexible blockwise samplers |
| [SemBlock: Semantic Boundary Dynamic Blocks for Diffusion LLMs](https://arxiv.org/abs/2606.04964) | 2026.06 | Arxiv | Learns discourse-aware boundaries for dynamically sized decoding blocks |
| [Multi-Block Diffusion Language Models](https://arxiv.org/abs/2606.29215) | 2026.06 | EMNLP | Extends block denoising across several blocks through multi-block teacher forcing |
| [Adaptive Block Diffusion: Resolving Training-Inference Mismatch in Diffusion Language Models](https://arxiv.org/abs/2606.29275) | 2026.06 | Arxiv | Trains over varying prefix and window sizes to match inference |
| [Beyond Block Boundaries: Multi-Block Editing for Diffusion Large Language Models](https://arxiv.org/abs/2607.22663) | 2026.06 | Arxiv | Revises already decoded blocks using context from neighboring blocks |
| [Dynamic Chunking for Diffusion Language Models](https://arxiv.org/abs/2605.15676) | 2026.05 | Arxiv | Learns content-dependent semantic chunks in place of fixed positional blocks |
| [Triplet-Block Diffusion RWKV](https://arxiv.org/abs/2605.25969) | 2026.05 | EMNLP Findings | Combines recurrent RWKV modeling with bidirectional block denoising |
| [Breaking Block Boundaries: Anchor-based History-stable Decoding for Diffusion Large Language Models](https://arxiv.org/abs/2604.08964) | 2026.04 | ACL | Uses stable history anchors for dynamic decoding across block boundaries |
| [When to Commit? Towards Variable-Size Self-Contained Blocks for Discrete Diffusion Language Models](https://arxiv.org/abs/2604.23994) | 2026.04 | Arxiv | Commits variable-size blocks when they are sufficiently self-contained |
| [On the Trainability of Masked Diffusion Language Models via Blockwise Locality](https://arxiv.org/abs/2604.24832) | 2026.04 | NeurIPS Workshop | Introduces locality-aware blockwise objectives to stabilize ordered diffusion generation |
| [Swordsman: Entropy-Driven Adaptive Block Partition for Efficient Diffusion Language Models](https://arxiv.org/abs/2602.04399) | 2026.02 | ICML | Uses token entropy to set decoding block boundaries dynamically |
| [WeDLM: Reconciling Diffusion Language Models with Standard Causal Attention for Fast Inference](https://arxiv.org/abs/2512.22737v1) | 2025.12 | ICML | Uses standard causal attention for prefix-cache-friendly parallel denoising |
| [ReFusion: Diffusion LLM with Parallel Autoregressive Decoding](https://arxiv.org/abs/2512.13586v1) | 2025.12 | ICLR | Reorders token slots to interleave parallel denoising with causal decoding |
| [SDAR: Synergistic Diffusion-AutoRegression Paradigm](https://arxiv.org/abs/2510.06303) | 2025.10 | ACL Findings | Trains autoregressively while enabling parallel denoising within each block |
| [Encoder-Decoder Block Diffusion Language Models for Efficient Training and Inference (E2D2)](https://neurips.cc/virtual/2025/poster/119836) | 2025.10 | NeurIPS | Separates clean-prefix encoding from block denoising with an encoder–decoder |
| [Fast-dLLM v2: Efficient Block-Diffusion LLM](https://arxiv.org/pdf/2509.26328) | 2025.09 | ICLR | Trains block denoisers with complementary masks for bidirectional context |
| [D2F: Diffusion LLMs Can Do Faster-Than-AR Inference via Discrete Diffusion Forcing](https://arxiv.org/abs/2508.09192) | 2025.08 | ICLR | Trains blockwise generation with discrete diffusion forcing |
| [Blockwise SFT for Diffusion Language Models: Reconciling Bidirectional Attention and Autoregressive Decoding](https://arxiv.org/abs/2508.19529v1) | 2025.08 | Arxiv | Fine-tunes one masked block at a time against a clean prefix |
| [Block Diffusion: Interpolating Between Autoregressive and Diffusion Language Models (BD3-LM)](https://arxiv.org/abs/2503.09573) | 2025.03 | ICLR | Interpolates between autoregression and diffusion by denoising token blocks |
| [SSD-LM: Semi-autoregressive Simplex-based Diffusion for Modular Control](https://aclanthology.org/2023.acl-long.647.pdf) | 2022.10 | ACL | Generates text autoregressively in blocks with bidirectional denoising within each block |

---

## 3. Reasoning & Policy Optimization

### 3.1 Reasoning & Planning
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models](https://arxiv.org/abs/2612.30508) | 2026.12 | ICLR | Aggregates order-diverse diffusion reasoning trajectories with majority voting |
| [SKETCH-AND-ACT: Rethinking Planning for Diffusion Language Agents](https://arxiv.org/abs/2612.21593) | 2026.12 | Arxiv | Learns deferred-variable plan sketches and selectively revises resolved arguments |
| [GUIDE: Error-Guided Masking for Diffusion Refinement of Autoregressive Drafts](https://arxiv.org/abs/2612.16051) | 2026.12 | Arxiv | Uses judged error locations to remask and repair mathematical drafts |
| [Anchors Enhance Controllability and Reasoning of Diffusion Language Models](https://arxiv.org/abs/2610.15097) | 2026.10 | Arxiv | Learned reasoning anchors |
| [CaLR: Causal Latent Revision for Robust Diffusion Reasoning](https://arxiv.org/abs/2609.20981) | 2026.09 | Arxiv | Searches and revises reasoning trajectories in a constrained latent space |
| [LOCKR: A Hidden-State Trajectory-Guided Planner for Detecting and Repairing Stable-but-Wrong Lock-In in Diffusion Language Models](https://arxiv.org/abs/2609.27220) | 2026.09 | Arxiv | Detects and repairs reasoning lock-in using hidden-state trajectories |
| [Towards Efficient Reasoning: Learning Causal Shortcuts for Diffusion Language Models](https://arxiv.org/abs/2609.28272) | 2026.09 | EMNLP | Prioritizes causal shortcut tokens in a diffusion reasoning curriculum |
| [Reasoning with Continuous Latent Diffusion](https://arxiv.org/abs/2609.35694) | 2026.09 | Arxiv | Reasons through diffusion over continuous text embeddings |
| [Blackboard Intelligence Can Surpass Autoregressive on Globally Constrained Problems](https://arxiv.org/abs/2609.38806) | 2026.09 | ICLR | Tests editable inference on reasoning tasks with global constraints |
| [Escaping Confidence Trap: Evolutionary Decoding for Mathematical Reasoning in Diffusion LLMs](https://arxiv.org/abs/2608.00605) | 2026.08 | Arxiv | Evolves competing reasoning states during training-free diffusion decoding |
| [Semantic Reasoning Denoising: Correcting Language Model Reasoning with Semantic Operators](https://arxiv.org/abs/2608.22090) | 2026.08 | Arxiv | Revises natural-language reasoning traces with semantic Markov operators |
| [DCGC: Draft-Conditioned Global Correction for Complex Reasoning with Masked Diffusion Models](https://arxiv.org/abs/2608.25428) | 2026.08 | EMNLP | Conditions masked diffusion on an imperfect solution draft for global correction |
| [Prefix-Denoising Consistency: Test-Time Verification for Diffusion Language Models](https://arxiv.org/abs/2608.25311) | 2026.08 | Arxiv | Verifies diffusion completions through consistency with denoising conditioned on prefixes |
| [Multi-Turn Reflective Masking Elicits Reasoning in Mask Diffusion Models](https://arxiv.org/abs/2606.16700) | 2026.06 | Arxiv | Elicits reasoning through multi-turn reflective masking and lightweight post-training |
| [DreamReasoner-8B: Block-Size Curriculum Learning for Diffusion Reasoning Models](https://arxiv.org/abs/2606.19257) | 2026.06 | EMNLP | Trains a block diffusion reasoner with a block-size curriculum |
| [Diffusion-Proof: Recipe for Formal Theorem Proving Beyond Auto-Regressive Generation](https://arxiv.org/abs/2606.19315) | 2026.06 | EMNLP Findings | Trains and evaluates diffusion language models for formal proof generation |
| [Scheduling Thoughts: Learning the Order of Thought in Diffusion Language Models](https://arxiv.org/abs/2606.23567) | 2026.06 | ICML | Learns denoising orders that reduce mismatch with sequential reasoning |
| [Learnability-Informed Fine-Tuning of Diffusion Language Models](https://arxiv.org/abs/2605.22939) | 2026.05 | ICML | Uses a learnability schedule to select masks during supervised fine-tuning |
| [Reasoning or Rationalization? The Role of Justifications in Masked Diffusion Models for Fact Verification](https://arxiv.org/abs/2603.01190) | 2026.03 | Arxiv | Tests whether diffusion-generated justifications drive or rationalize fact-verification decisions |
| [Diffusion LLMs can think EoS-by-EoS](https://arxiv.org/abs/2603.05197) | 2026.03 | Arxiv | Uses extra end-of-sequence tokens to support diffusion reasoning |
| [LogicDiff: Logic-Guided Denoising Improves Reasoning in Masked Diffusion Language Models](https://arxiv.org/abs/2603.26771) | 2026.03 | Arxiv | Prioritizes unmasking positions according to their logical roles |
| [Test-Time Scaling with Diffusion Language Models via Reward-Guided Stitching](https://arxiv.org/abs/2602.22871) | 2026.02 | NeurIPS | Stitches candidate reasoning steps from parallel diffusion samples using rewards |
| [LaDiR: Latent Diffusion Enhances LLMs for Text Reasoning](https://arxiv.org/abs/2510.04573) | 2025.10 | ICLR | Refines latent reasoning representations with continuous diffusion |
| [Beyond Surface Reasoning: Unveiling Long CoT Capacity](https://arxiv.org/abs/2510.09544) | 2025.10 | Arxiv | Diagnoses long reasoning failures across three diffusion compute axes |
| [Coevolutionary Continuous Discrete Diffusion: Latent Reasoner](https://arxiv.org/abs/2510.03206) | 2025.10 | ICML | Couples continuous latent reasoning with discrete masked text diffusion |
| [On the Reasoning Abilities of Masked Diffusion Language Models](https://arxiv.org/abs/2510.13117v1) | 2025.10 | ICLR | Compares masked diffusion reasoning expressivity to padded looped transformers |
| [Planner and Executor: Collaboration between Discrete Diffusion And Autoregressive Models in Reasoning](https://arxiv.org/abs/2510.15244v2) | 2025.10 | Arxiv | Couples diffusion planners and autoregressive executors through text or latents |
| [Diffuse Thinking: Exploring Diffusion Language Models as Efficient Thought Proposers for Reasoning](https://arxiv.org/abs/2510.27469v1) | 2025.10 | ACL | Generates candidate thoughts with diffusion and evaluates them autoregressively |
| [Tree Reward-Aligned Search for TReASURe in Masked Diffusion Language Models](https://arxiv.org/abs/2509.23146v1) | 2025.09 | Arxiv | Searches partial denoising trajectories for reward-aligned completions |
| [d2: Improved Techniques for Training Reasoning dLLMs](https://www.arxiv.org/abs/2509.21474) | 2025.09 | ICML | Estimates masked diffusion likelihoods for reasoning-oriented reinforcement learning |
| [Thinking Inside the Mask: In-Place Prompting in dLLMs](https://arxiv.org/pdf/2508.10736) | 2025.08 | Arxiv | Places chain-of-thought prompts within the response and allows early exits |
| [Reinforced Context Order Recovery for Adaptive Reasoning](https://arxiv.org/pdf/2508.13070) | 2025.08 | Arxiv | Learns data-dependent token generation orders through reinforcement learning |
| [Reinforcing the Diffusion Chain of Lateral Thought](https://arxiv.org/abs/2505.10446) | 2025.05 | NeurIPS | Reinforces iterative refinement of diffusion chain-of-thought traces |
| [d1: Scaling Reasoning in dLLMs via RL](https://arxiv.org/abs/2504.12216) | 2025.04 | NeurIPS | Post-trains masked diffusion models for reasoning with supervision and reinforcement learning |
| [Beyond Autoregression: Discrete Diffusion for Complex Reasoning](https://arxiv.org/pdf/2410.14157) | 2024.10 | ICLR | Studies how discrete diffusion learns difficult reasoning subgoals |
| [Diffusion of Thought: Chain-of-Thought Reasoning in dLLMs](https://arxiv.org/abs/2402.07754) | 2024.02 | NeurIPS | Generates chain-of-thought reasoning traces through discrete diffusion |

### 3.2 Alignment & Reinforcement Learning
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [DARL: Efficient Document-to-Markup Generation via Look-Ahead Diffusion Trajectory Sampling](https://arxiv.org/abs/2612.30164) | 2026.12 | ECCV | Optimizes diffusion trajectories with immediate prefix and look-ahead preference rewards |
| [Iterative Value-Guided Tilting for Fine-Tuning Discrete Diffusion Models](https://arxiv.org/abs/2612.17203) | 2026.12 | Arxiv | Alternates black-box reward value estimation and discrete diffusion fine-tuning |
| [cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding](https://arxiv.org/abs/2612.11346) | 2026.12 | Arxiv | Optimizes causal diffusion policies using exact likelihoods of contiguous decoding trajectories |
| [ReLPO: Resolution-Lifted Policy Optimization for RL Post-Training of Autoregressive--Diffusion Language Models](https://arxiv.org/abs/2612.06768) | 2026.12 | ICLR | Lifts terminal rewards through hybrid diffusion and autoregressive resolution hierarchies |
| [Flux Learns to Write](https://arxiv.org/abs/2612.06439) | 2026.12 | Arxiv | Couples text reasoning and image regeneration rewards through cross-modal optimization |
| [Distilling Language Knowledge Across Generative Processes](https://arxiv.org/abs/2612.03006) | 2026.12 | ICLR | Distills student-generated completions using bidirectional-aware autoregressive sequence scores |
| [Train the Sampler You Run: Few-Step Masked Diffusion Language Models via Mixture-Likelihood Fine-Tuning](https://arxiv.org/abs/2611.02666) | 2026.11 | Arxiv | Fine-tunes denoisers against an importance-weighted bound on their sampler likelihood |
| [PBPO: Prefix-Block Policy Optimization for Diffusion Language Models](https://arxiv.org/abs/2611.07783) | 2026.11 | Arxiv | Prefix-block policy optimization |
| [FEROM: Frontier Endogenous Reveal-Order Marginal Policy Optimization for Masked Diffusion LMs](https://arxiv.org/abs/2611.10369) | 2026.11 | NeurIPS | Reveal-order marginal policy optimization |
| [See Every Block Once: Variance-Reduced Post-Training for Masked Diffusion Language Models](https://arxiv.org/abs/2611.17754) | 2026.11 | AACL | Block-stratified policy gradients |
| [SemMask: Semantic-Prioritized Progressive Masking for Diffusion Language Models](https://arxiv.org/abs/2611.19560) | 2026.11 | Arxiv | Semantic masking curriculum |
| [Beyond Replacement: Levenshtein Editing for Diffusion Language Models](https://arxiv.org/abs/2611.23750) | 2026.11 | Arxiv | Levenshtein edit post-training |
| [Rethinking Knowledge Distillation for Diffusion Language Models](https://arxiv.org/abs/2611.33670) | 2026.11 | NeurIPS | Knowledge distillation objectives |
| [IDRF: Inverse-Distilled Reward Fine-tuning of Masked Discrete Diffusion Models](https://arxiv.org/abs/2610.03641) | 2026.10 | ICLR | Fine-tunes few-step masked generators through inverse-distilled reward supervision |
| [Pivot-SD: Efficient Self-Distillation for Masked Diffusion Language Models](https://arxiv.org/abs/2610.03665) | 2026.10 | EMNLP | Self-distills selected high-impact commitments in denoising trajectories |
| [Stabilizing language models under continual learning via condition-anchored distillation](https://arxiv.org/abs/2610.06940) | 2026.10 | Arxiv | Replays old prompts with frozen-model targets to reduce forgetting |
| [Towards Unbiased On-Policy Distillation for Block Diffusion Language Models](https://arxiv.org/abs/2610.05373) | 2026.10 | ICLR | Stable on-policy distillation |
| [Representation-Space MMD for Diffusion Language Models](https://arxiv.org/abs/2610.06648) | 2026.10 | ICLR | Matches generated and reference distributions in frozen denoiser feature space |
| [Enhancing Diffusion Language Models with Autoregressive Post-Training Weights](https://arxiv.org/abs/2610.08108) | 2026.10 | ICLR | Training-free weight transfer |
| [JustOPD: On-Policy Distillation from Autoregressive to Diffusion Language Models](https://arxiv.org/abs/2610.17397) | 2026.10 | Arxiv | AR-to-diffusion policy distillation |
| [RL Post-Training Diffusion Language Models Along Their Own Generation Paths](https://arxiv.org/abs/2610.17266) | 2026.10 | ICLR | Uses potential-anchored rewards to align consecutive denoising transitions |
| [A Few More Tokens Ahead: Reinforcing Parallelism in Diffusion LLMs](https://arxiv.org/abs/2610.18200) | 2026.10 | Arxiv | RL for parallel decoding |
| [Match the Canvas, Not Just the Answer: Predictability-Aware SFT for Diffusion Language Models](https://arxiv.org/abs/2610.18001) | 2026.10 | ICLR | Selects supervised training canvases and targets by token predictability |
| [Outcome-Routed Distillation and Reinforcement Learning for Diffusion Language Models](https://arxiv.org/abs/2610.19271) | 2026.10 | NeurIPS Workshop | Routes training examples by outcome between distillation and reinforcement learning |
| [ForkGRPO: Efficient Exploration and Fine-Grained Credit Assignment for Diffusion Language Models](https://arxiv.org/abs/2610.19408) | 2026.10 | Arxiv | Segment-level credit assignment |
| [On-Policy Residual Learning for Diffusion Language Models](https://arxiv.org/abs/2610.20687) | 2026.10 | Arxiv | On-policy residual learning |
| [DTCA: Denoising Token Credit Assignment for Reinforcement Learning in Diffusion Language Models](https://arxiv.org/abs/2610.35201) | 2026.10 | Arxiv | Token-level RL credit |
| [Backpropagating Verifier Rewards Through Continuous Flow Language Models](https://arxiv.org/abs/2610.19080) | 2026.10 | ICLR | Backpropagates verifier rewards through learned critics of intermediate token embeddings |
| [CanvasAnneal: Curriculum Reinforcement Learning for Diffusion Language Models](https://arxiv.org/abs/2609.13060) | 2026.09 | Arxiv | Introduces a curriculum for reinforcement learning over diffusion canvases |
| [Informed Masking: Structure-Aware Perturbation for Reinforcement Learning in Diffusion Large Language Models](https://arxiv.org/abs/2609.25927) | 2026.09 | EMNLP Findings | Masks downstream tokens to construct better-posed reinforcement learning subproblems |
| [ForkLeft: Entropy-First Rollouts for Prefix-Aligned Autoregressive-to-Diffusion Distillation](https://arxiv.org/abs/2609.32448) | 2026.09 | Arxiv | Separates entropy-ordered student rollouts from prefix-aligned teacher supervision |
| [CT-OPD: Counterfactual Trace On-Policy Distillation for Diffusion Vision-Language Models](https://arxiv.org/abs/2609.32781) | 2026.09 | ICLR | Distills diffusion vision–language models using counterfactual denoising traces |
| [Fine-Tuning Diffusion Language Models with Context Selection and Target Weighting](https://arxiv.org/abs/2609.38385) | 2026.09 | ICLR | Selects informative revealed context and reweights targets during fine-tuning |
| [Exploring More, Reasoning Better: Stepwise Risk-Sensitive GRPO for Diffusion Language Models](https://arxiv.org/abs/2610.00661) | 2026.09 | Arxiv | Adapts risk-sensitive policy updates over the denoising trajectory |
| [Learning from Failures: Verified Edit Distillation for Variable-Length Diffusion Language Models](https://openreview.net/forum?id=CZ0WxNn3Ex) | 2026.09 | ICLR | Distills execution-verified repairs into length-changing diffusion edit operations |
| [Flexible Reveal-Orders for Reinforcement Learning of Masked Diffusion Language Models](https://openreview.net/forum?id=KuYnsTfsDe) | 2026.09 | ICLR | Learns flexible reveal orders for masked-diffusion reinforcement learning |
| [SwiftDLM: From Trajectory Imitation to Self-Exploration in Diffusion Language Models](https://openreview.net/forum?id=4YH7vRE8JL) | 2026.09 | ICLR | Rewards accurate and efficient denoising trajectories through reinforcement learning |
| [HiBlock: Learning Hierarchical Block-Size Policy for Cross-Domain Generalisation in Diffusion Large Language Models](https://openreview.net/forum?id=rvjI95E3hR) | 2026.09 | ICLR | Learns hierarchical block-size selection with group relative policy optimization |
| [Decoding Trajectory Forgetting: Continual Reinforcement Learning for Diffusion Large Language Models via Trajectory Alignment](https://openreview.net/forum?id=gjhxrKEbKg) | 2026.09 | ICLR | Aligns prior decoding trajectories during continual reinforcement learning to reduce forgetting |
| [Beyond On-Policy Exploration: Integrating External Policy Rollouts for Reinforcement Learning in Diffusion Language Models](https://arxiv.org/abs/2608.01717) | 2026.08 | Arxiv | Combines diffusion rollouts with length-controlled samples from external policies |
| [A Continuous-Time Reinforcement Learning Framework for Fine-Tuning Discrete Diffusion Models](https://arxiv.org/abs/2607.14522) | 2026.07 | Arxiv | Optimizes continuous-time discrete diffusion with nondifferentiable rewards |
| [Mask-Aware Policy Gradients for Diffusion Language Models](https://arxiv.org/abs/2607.15200) | 2026.07 | COLM | Accounts for masking decisions when estimating diffusion policy gradients |
| [d-OPSD: On-Policy Self-Distillation for Diffusion Language Models](https://arxiv.org/abs/2606.18195) | 2026.06 | NeurIPS | Self-distills diffusion models on student-generated trajectories; [Code](https://github.com/xingzhejun/d-opsd-code) |
| [Read the Trace, Steer the Path: Trajectory-Aware Reinforcement Learning for Diffusion Language Models](https://arxiv.org/abs/2606.04396) | 2026.06 | Arxiv | Reuses cached trace states to branch into alternative denoising paths |
| [Back on Track: Aligning Rewards and States for Reasoning in Diffusion Large Language Models](https://arxiv.org/abs/2606.08501) | 2026.06 | EMNLP Findings | Aligns process rewards and training states with denoising trajectories |
| [A2D2: Fine-Tuning Any-Length Discrete Diffusion for Adaptive Decoding](https://arxiv.org/abs/2606.13565) | 2026.06 | Arxiv | Jointly tunes insertion and denoising policies for variable-length generation |
| [SLIM-RL: Risk-Budgeted Random-Masking RL for Diffusion LLMs Without Trajectory Slicing](https://arxiv.org/abs/2607.00208) | 2026.06 | Arxiv | Trains on risk-budgeted rollouts with a trace-free random-masking objective |
| [dVLA-RL: Reinforcement Learning over Denoising Trajectories for Discrete Diffusion Vision-Language-Action Models](https://arxiv.org/abs/2606.23623) | 2026.06 | ICLR | Reinforcement-learns discrete action denoising trajectories for vision–language–action models |
| [DiPOD: Diffusion Policy Optimization without Drifting Apart](https://arxiv.org/abs/2606.13795) | 2026.06 | ICLR | Interleaves policy-gradient updates with on-policy ELBO self-distillation regularization |
| [Relative Score Policy Optimization for Diffusion Language Models](https://arxiv.org/abs/2605.10218) | 2026.05 | Arxiv | Reinforcement-learns using relative scores and verifiable rewards |
| [Adaptive Steering and Remasking for Safe Generation in Diffusion Language Models](https://arxiv.org/abs/2605.13043) | 2026.05 | ICLR | Adapts safety steering and remasking during inference |
| [Beyond Mode-Seeking RL: Trajectory-Balance Post-Training for Diffusion Language Models](https://arxiv.org/abs/2605.13935) | 2026.05 | Arxiv | Fits reward-tilted diffusion trajectories with a trajectory-balance objective |
| [DACA-GRPO: Denoising-Aware Credit Assignment for Reinforcement Learning in Diffusion Language Models](https://arxiv.org/abs/2605.16342) | 2026.05 | NeurIPS | Assigns denoising-progress credit and stratifies masking to improve GRPO likelihoods |
| [DARE: Diffusion Large Language Models Alignment and Reinforcement Executor](https://arxiv.org/abs/2604.04215) | 2026.04 | COLM | Provides an open framework for diffusion reinforcement learning and evaluation |
| [TRIMS: Trajectory-Ranked Instruction Masked Supervision for Diffusion Language Models](https://arxiv.org/abs/2604.00666) | 2026.04 | COLM | Fine-tunes masked models with supervision from ranked denoising trajectories |
| [Reinforcement Learning for Diffusion LLMs with Entropy-Guided Step Selection and Stepwise Advantages](https://arxiv.org/abs/2603.12554) | 2026.03 | NeurIPS | Selects denoising steps by entropy and assigns stepwise advantages |
| [Efficient and Stable Reinforcement Learning for Diffusion Language Models](https://arxiv.org/abs/2602.08905) | 2026.02 | Arxiv | Prunes spatial and temporal rollout contributions to stabilize reinforcement learning |
| [Agents of Diffusion: Enhancing Diffusion Language Models with Multi-Agent Reinforcement Learning for Structured Data Generation](https://arxiv.org/abs/2601.07152) | 2026.01 | AAMAS | Uses language-mediated reinforcement learning for collaborative structured generation |
| [Principled RL for Diffusion LLMs Emerges from a Sequence-Level Perspective](https://arxiv.org/abs/2512.03759v1) | 2025.12 | ICLR | Treats full-sequence generation as one action for policy optimization |
| [d-TreeRPO: Towards More Reliable Policy Optimization for Diffusion Language Models](https://arxiv.org/abs/2512.09675v1) | 2025.12 | ACL | Computes credit bottom-up over tree-structured denoising rollouts |
| [DiRL: An Efficient Post-Training Framework for Diffusion Language Models](https://arxiv.org/abs/2512.22234) | 2025.12 | Arxiv | Integrates efficient blockwise training and optimized inference for post-training |
| [DiFFPO: Training dLLMs to Reason Fast and Furious via RL](https://arxiv.org/pdf/2510.02212) | 2025.10 | Arxiv | Reinforcement-learns both reasoning quality and denoising speed |
| [AGRPO: Simple Policy Gradients for Reasoning with Diffusion Language Models](https://arxiv.org/abs/2510.04019) | 2025.10 | ICML | Amortizes policy-gradient learning across individual denoising steps |
| [Improving Reasoning via Group Diffusion Policy Optimization (GDPO)](https://arxiv.org/pdf/2510.08554) | 2025.10 | ICLR | Analyzes likelihood-bound variance to improve diffusion policy optimization |
| [Step-Aware Policy Optimization for Reasoning](https://arxiv.org/abs/2510.01544) | 2025.10 | ACL | Assigns process rewards to intermediate reasoning denoising states |
| [MRO: Enhancing Reasoning via Multi-Reward Optimization](https://arxiv.org/abs/2510.21473) | 2025.10 | NeurIPS | Combines step and outcome rewards to learn correlated token updates |
| [Enhancing Reasoning via Distribution Matching Policy Optimization](https://arxiv.org/abs/2510.08233) | 2025.10 | ICML | Optimizes reasoning policies by matching reward-weighted sequence distributions |
| [Boundary-Guided Policy Optimization for Memory-efficient RL](https://arxiv.org/abs/2510.11683) | 2025.10 | ACL | Optimizes a likelihood lower bound for memory-efficient reinforcement learning |
| [SPG: Sandwiched Policy Gradient for Masked Diffusion](https://arxiv.org/abs/2510.09541) | 2025.10 | ICLR | Uses upper and lower likelihood bounds to reduce policy-gradient bias |
| [Improving Discrete Diffusion Unmasking Policies Beyond Explicit Reference Policies](https://arxiv.org/abs/2510.05725) | 2025.10 | ICLR | Learns adaptive unmasking policies without an explicit reference policy |
| [Latent Refinement Decoding: Enhancing Diffusion-Based Language Models by Refining Belief States](https://arxiv.org/abs/2510.11052v2) | 2025.10 | NeurIPS | Refines latent belief states using predictive feedback during decoding |
| [Inpainting-Guided Policy Optimization for dLLMs](https://arxiv.org/abs/2509.10396) | 2025.09 | ICLR | Inserts partial reference reasoning traces during online reinforcement learning |
| [Taming Masked Diffusion via Consistency Trajectory RL](https://arxiv.org/abs/2509.23924) | 2025.09 | Arxiv | Reinforcement-learns consistent denoising trajectories with revised rollout schedules |
| [TR2-D2: Tree Search Guided Trajectory-Aware Fine-Tuning](https://arxiv.org/abs/2509.25171) | 2025.09 | Arxiv | Uses reward-guided tree search to fine-tune full diffusion trajectories |
| [Revolutionizing RL Framework for Diffusion Large Language Models](https://arxiv.org/pdf/2509.06949) | 2025.09 | ICLR | Post-trains diffusion models on preferred inference trajectories |
| [A2D: Any-Order, Any-Step Safety Alignment for Diffusion Language Models](https://arxiv.org/abs/2509.23286v1) | 2025.09 | ICLR | Trains token-level refusal across denoising steps and token orders |
| [DiffuGuard: How Intrinsic Safety is Lost and Found in Diffusion Large Language Models](https://arxiv.org/abs/2509.24296v1) | 2025.09 | ICLR | Recovers safer generations with training-free remasking and filtering |
| [RFG: Test-Time Scaling for Diffusion Large Language Model Reasoning with Reward-Free Guidance](https://arxiv.org/abs/2509.25604v1) | 2025.09 | ICLR | Derives a test-time reasoning guidance signal from model checkpoints |
| [Where to Start Alignment? Diffusion Large Language Model May Demand a Distinct Position](https://arxiv.org/abs/2508.12398v1) | 2025.08 | AAAI | Evaluates position-dependent safety and aligns diffusion generation accordingly |
| [MDPO: Overcoming the Training-Inference Divide](https://arxiv.org/abs/2508.13148) | 2025.08 | Arxiv | Matches the reinforcement learning objective to progressive inference refinement |
| [Reward-Weighted Sampling: Enhancing Non-Autoregressive Characteristics in Masked Diffusion LLMs](https://arxiv.org/abs/2509.00707) | 2025.08 | EMNLP | Uses external reward scores to guide iterative token sampling |
| [wd1: Weighted Policy Optimization for Reasoning](https://arxiv.org/pdf/2507.08838) | 2025.07 | ICLR | Optimizes a weighted likelihood without policy ratios |
| [Jailbreaking Large Language Diffusion Models: Revealing Hidden Safety Flaws in Diffusion-Based Text Generation](https://arxiv.org/abs/2507.19227v1) | 2025.07 | Arxiv | Evaluates jailbreak susceptibility in language diffusion models |
| [The Devil behind the mask: An emergent safety vulnerability](https://arxiv.org/pdf/2507.11097v1) | 2025.07 | ICLR | Studies safety vulnerabilities specific to masked diffusion generation |
| [LLaDA 1.5: Variance-Reduced Preference Optimization](https://arxiv.org/abs/2505.19223) | 2025.05 | ACL | Reduces likelihood-estimator variance for diffusion preference optimization |
| [Preference-Based Alignment of Discrete Diffusion Models](https://arxiv.org/abs/2503.08295) | 2025.03 | Arxiv | Adapts direct preference optimization to discrete diffusion Markov chains |

---

## 4. Token Ordering & Generation Strategies

| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [Sample the Order, Not the Token: Test-Time Scaling for Masked Diffusion Language Models](https://arxiv.org/abs/2612.30508) | 2026.12 | ICLR | Perturbs token reveal rankings to diversify test-time diffusion reasoning |
| [SHORE: Parallel Decoding of Masked Diffusion LLMs under Spatial Uncertainty](https://arxiv.org/abs/2612.20394) | 2026.12 | Arxiv | Paces generation horizons and separates uncertain duplicate token commitments |
| [DADR: Dependence-Aware Drafting and Revision for Sampling Text from Masked Diffusion Language Models](https://arxiv.org/abs/2612.18366) | 2026.12 | Arxiv | Builds dependence-aware commit sets and revises tokens through spaced sampling |
| [Lost in the Canvas: Suppress-Release Decoding Against Length-Induced Degeneration in Diffusion Language Models](https://arxiv.org/abs/2612.16437) | 2026.12 | AAAI | Suppresses distant token commitments before releasing them to prevent degeneration |
| [From Coupling to Adaptation: Proxy Guided Test-Time Decoding for Masked Diffusion Language Models](https://arxiv.org/abs/2612.14222) | 2026.12 | Arxiv | Adapts unmasking schedules using observable prediction and selection error proxies |
| [cd1: Reinforcing Causal Diffusion Language Models with Exact Likelihood Policy Optimization over Contiguous Parallel Decoding](https://arxiv.org/abs/2612.11346) | 2026.12 | Arxiv | Commits contiguous token runs to preserve dependencies in causal decoding |
| [RIPPLE: Exploiting Token Stability Propagation for Efficient Diffusion LLM Decoding](https://arxiv.org/abs/2612.09434) | 2026.12 | Arxiv | Commits stable neighboring tokens beyond the active decoding block |
| [Training-Free Correlation-Aware Parallel Decoding for Diffusion Language Models](https://arxiv.org/abs/2612.08309) | 2026.12 | Arxiv | Selects parallel commits using dependency penalties from hidden-state similarity |
| [Multi-Hop Attention Graph Sampling for Masked Diffusion LLMs](https://arxiv.org/abs/2612.06029) | 2026.12 | ICLR | Selects compatible tokens using multi-hop attention graph resistance |
| [PACT: Certifying What Is Written in Parallel Decoding of Diffusion Language Models](https://arxiv.org/abs/2611.04152) | 2026.11 | Arxiv | Certifies sampled token sets before committing updates in parallel |
| [VIGOR: Visual Gain Ordering for Hallucination Mitigation in Multimodal Discrete Diffusion Language Models](https://arxiv.org/abs/2611.05066) | 2026.11 | NeurIPS | Visual gain ordering |
| [Measured Coupling for Parallel Decoding in Diffusion Language Models](https://arxiv.org/abs/2611.08307) | 2026.11 | Arxiv | Measured token coupling |
| [Test-Time Scaling for Diffusion Language Models with Frequency-Aware Remasking](https://arxiv.org/abs/2611.10486) | 2026.11 | NeurIPS | Uses changes across denoising steps to guide exploration on difficult problems |
| [Learning When Diffusion Language Models Should Regenerate](https://arxiv.org/abs/2611.17320) | 2026.11 | Arxiv | Learned regeneration policy |
| [ReMaRL: Learning to Unmask and Remask in Frozen Diffusion Language Models](https://arxiv.org/abs/2611.22576) | 2026.11 | Arxiv | Reinforcement-learns when to unmask, retain, or remask tokens |
| [RES: Accelerating Diffusion Language Models with Rolling Entropy Sampling](https://arxiv.org/abs/2611.29066) | 2026.11 | Arxiv | Rolling entropy commitment |
| [Bayesian Entropy-based Reordering for Calibrated Diffusion Language Models](https://arxiv.org/abs/2610.05125) | 2026.10 | Arxiv | Bayesian token commitment |
| [Domino: Joint Unmasking via First-order Markov Chain for Few-Step Masked Diffusion](https://arxiv.org/abs/2611.18645) | 2026.10 | Arxiv | Joint Markov unmasking |
| [TIPS: A Tiny Inference-time Policy for Scaling in Diffusion Language Models](https://arxiv.org/abs/2610.22099) | 2026.10 | ICLR | Learned token commitment |
| [Balance-Aware Pivot Selection for Parallel Diffusion LLM Decoding](https://arxiv.org/abs/2610.26040) | 2026.10 | Arxiv | Reveals central pivots in contiguous masked spans to balance parallel decoding |
| [Random Remasking Scales Masked Diffusion Inference](https://arxiv.org/abs/2610.30744) | 2026.10 | Arxiv | Scales random remasking and trains denoisers on their own trajectory errors |
| [SetCommit: Coordinated Token Commitments for Few-Step Diffusion Language Model Decoding](https://arxiv.org/abs/2610.31120) | 2026.10 | Arxiv | Coordinated token commitment |
| [Learning When to Commit: Schedule Distillation for Fast Diffusion Language Models](https://arxiv.org/abs/2610.35804) | 2026.10 | ICLR | Commitment schedule distillation |
| [Cord: Confidence-Anchored Order Residual Decoding for Masked Diffusion Language Models](https://arxiv.org/abs/2610.39372) | 2026.10 | Arxiv | Learns prompt-conditioned deviations from confidence-based token reveal order |
| [From Truncation to Commitment: Persistent Context in Uniform Discrete Diffusion](https://arxiv.org/abs/2609.01043) | 2026.09 | NeurIPS Workshop | Carries confident token commitments across steps of uniform diffusion |
| [Early-Bird Decoding: Accelerating Diffusion LLMs with Learnable Block Sizes and Parallel Sampling](https://arxiv.org/abs/2609.16450) | 2026.09 | ICLR | Learns decoding block sizes and parallel token selection policies |
| [Low-Confidence Remasking Traps Flexibility: Realizing Arbitrary-Order Potential for Diverse Rollouts in Diffusion LLMs](https://arxiv.org/abs/2609.34509) | 2026.09 | ICLR | Diagnoses low-confidence remasking bias and diversifies arbitrary-order rollouts |
| [CoDR: Training-Free Confidence-Drift Remasking for Diffusion Language Models](https://arxiv.org/abs/2610.08833) | 2026.09 | EMNLP Findings | Remasks positions whose confidence drops as surrounding context changes |
| [Reliable Parallel Decoding in Masked Diffusion Language Models](https://arxiv.org/abs/2609.36452) | 2026.09 | Arxiv | Commits parallel tokens using layerwise stability and final confidence |
| [Fork-dLLM: Avoiding the Flexibility Trap in Diffusion Language Models](https://arxiv.org/abs/2609.39859) | 2026.09 | ICLR | Routes tokens between parallel decoding and autoregressive fallback |
| [ESWD: Entropy-Stratified Sliding-Window Decoding for Efficient Diffusion Language Models](https://ieeexplore.ieee.org/abstract/document/11716130/) | 2026.09 | IEEE TASLP | Uses token entropy to select updates within a sliding window |
| [Semantic Diffusion Language Models via Low-Rank Corruption](https://openreview.net/forum?id=KJlx4wRnPJ) | 2026.09 | ICLR | Reallocates token-revision timing with a predictor-corrector sampler |
| [Dependency-Aware Masking for Parallel Decoding in Masked Diffusion Language Models](https://openreview.net/forum?id=UVFPueQBHL) | 2026.09 | ICLR | Unmasks confidence-ranked independent sets from an attention-derived interaction graph |
| [Beyond Global Thresholds: Token-Level Calibrated Adaptive Parallel Decoding for Diffusion Language Models](https://openreview.net/forum?id=bm5Bvszv36) | 2026.09 | ICLR | Calibrates token-specific confidence to improve adaptive parallel commitment |
| [Contextual Commitment for Parallel Masked Diffusion Decoding](https://openreview.net/forum?id=BJw3PRAyUN) | 2026.09 | ICLR | Coordinates token commitment and provisional updates under a dependence budget |
| [MCMC-Guided Remasking for Discrete Diffusion: Bias-Controlled Parallel Inference](https://openreview.net/forum?id=injepGU6q2) | 2026.09 | ICLR | Balances remasking transitions and suppresses coupled-token update staleness |
| [Learning a Reusable Token-Commitment Policy for Diffusion Language Models](https://openreview.net/forum?id=y15RZMsTLJ) | 2026.09 | ICLR | Learns reusable token-commitment policies from future-stable proposals |
| [Context-Aware Cluster Decoding: Semantic Anchor-Driven Coherence in dMLLMs](https://arxiv.org/abs/2608.22367) | 2026.08 | EMNLP | Uses contextual semantic anchors to group parallel multimodal token reveals; [Code](https://github.com/zhaoyk-sysu/CACD-dMLLM) |
| [Ripple-Pivot Search: Active Parallel Decoding for Diffusion Large Language Models](https://arxiv.org/abs/2608.11742) | 2026.08 | ICLR | Searches for informative pivot positions and assignments before parallel decoding |
| [Dependency-Aware Revocable Decoding for Efficient Diffusion Large Language Model Inference](https://arxiv.org/abs/2608.26574) | 2026.08 | Arxiv | Tracks token dependencies to revoke unreliable parallel commitments |
| [Visual Information-Guided Parallel Decoding for Diffusion Multimodal Large Language Models](https://arxiv.org/abs/2608.26580) | 2026.08 | ICLR | Prioritizes parallel decoding positions that attend to visual tokens |
| [Information-Guided Frontier Decoding: Contextual Utility-Driven Commitment in dMLLMs](https://arxiv.org/abs/2608.26641) | 2026.08 | EMNLP Findings | Gates multimodal commitments using contextual utility, uncertainty, and structural risk |
| [TACG: Trajectory-Aware Commit Gating for Diffusion Language Model Decoding](https://arxiv.org/abs/2607.03236) | 2026.07 | Arxiv | Gates token commitment on stability across the denoising trajectory |
| [Don't Commit Alone: Joint Token Commitment in Diffusion Language Models](https://arxiv.org/abs/2607.04469) | 2026.07 | Arxiv | Delays token commitment until potentially dependent positions can commit jointly |
| [Reinforcing the Generation Order of Multimodal Masked Diffusion Models](https://arxiv.org/abs/2607.08056) | 2026.07 | Arxiv | Reinforcement-learns reveal order for multimodal generation and understanding |
| [ST-Veto: Spatio-Temporal Token Veto for Diffusion MLLMs via Taylor Prediction and Visual Grounding](https://arxiv.org/abs/2607.17884) | 2026.07 | ICML | Vetoes unstable or visually unsupported tokens during multimodal decoding |
| [Rethinking the Generation Order of Block Diffusion Language Models](https://arxiv.org/abs/2607.24306) | 2026.07 | ICLR | Analyzes a left-to-right decoding bias in block diffusion models |
| [Commit Locally, Exit Globally: Coordinating Adaptive Sampling and Early Exit in Diffusion Language Models](https://arxiv.org/abs/2607.28166) | 2026.07 | Arxiv | Coordinates local adaptive token reveals with sequence-wide early stopping |
| [Supportive Token Revealing for Fast Diffusion Language Model Decoding](https://arxiv.org/abs/2606.04236) | 2026.06 | AACL | Reveals additional tokens that support confident parallel decoding |
| [NAVIRA: Decoupled Stochastic Remasking for Masked Diffusion Language Models](https://arxiv.org/abs/2606.06031) | 2026.06 | Arxiv | Separates token unmasking from stochastic selection of remasking positions |
| [Re-evaluating Confidence Remasking in Masked Diffusion Language Models](https://arxiv.org/abs/2606.12232) | 2026.06 | NeurIPS | Finds confidence remasking gains mainly at longer block lengths |
| [Beyond Fully Random Masking: Attention-Guided Denoising and Optimization for Diffusion Language Models](https://arxiv.org/abs/2606.12273) | 2026.06 | ACL | Uses attention to guide token selection and diffusion reinforcement learning |
| [Who Should Lead Decoding Now? Tracking Reliable Trajectories for Ensembling Masked Diffusion Language Models](https://arxiv.org/abs/2606.16281) | 2026.06 | Arxiv | Ensembles models by tracking confidence along intermediate denoising trajectories |
| [Follow the Latent Roadmap: Navigating Revocable Decoding for Diffusion LLMs with Anchor Tokens](https://arxiv.org/abs/2606.16847) | 2026.06 | EMNLP | Revises provisional generations using cached anchor embeddings |
| [When to Plan, When to Polish: Noise Level as a Granularity Axis for Diffusion Language Models](https://arxiv.org/abs/2606.21802) | 2026.06 | Arxiv | Uses noise level to switch between coarse planning and fine revision |
| [Fast-dLLM++: Fréchet Profile Decoding for Faster Diffusion LLM Inference](https://arxiv.org/abs/2606.02955) | 2026.06 | NeurIPS | Selects parallel commits from the full sorted confidence profile |
| [Edit-Based Refinement for Parallel Masked Diffusion Language Models](https://arxiv.org/abs/2605.09603) | 2026.05 | ICML | Adds lightweight edit-based correction after parallel diffusion generation |
| [When Confidence Misleads: Suffix Anchoring and Anchor-Proximity Confidence Modulation for Diffusion Language Models](https://arxiv.org/abs/2605.28181) | 2026.05 | Arxiv | Uses suffix anchors to discourage premature termination and recalibrate confidence |
| [Locally Confident, Globally Stuck: The Quality-Exploration Dilemma in Diffusion Language Models](https://arxiv.org/abs/2604.00375) | 2026.04 | COLM | Shows low-confidence remasking can improve local quality while reducing diversity |
| [Remask, Don't Replace: Token-to-Mask Refinement in Masked Diffusion Language Models](https://arxiv.org/abs/2604.18738) | 2026.04 | Arxiv | Revises low-confidence predictions by returning them to the mask state |
| [D5P4: Partition Determinantal Point Process for Diversity in Parallel Discrete Diffusion Decoding](https://arxiv.org/abs/2603.19146) | 2026.03 | Arxiv | Uses a partitioned determinantal point process to diversify decoding beams |
| [DOS: Dependency-Oriented Sampler for Masked Diffusion Language Models](https://arxiv.org/abs/2603.15340) | 2026.03 | ACL Findings | Uses inter-token dependencies to select parallel denoising updates |
| [Diffusion Language Models Are Natively Length-Aware](https://arxiv.org/abs/2603.06123) | 2026.03 | NeurIPS Workshop | Analyzes how masked diffusion decides output length through end tokens |
| [Adaptation to Intrinsic Dependence in Diffusion Language Models](https://arxiv.org/abs/2602.20126) | 2026.02 | Arxiv | Adapts unmasking schedules to unknown dependencies in the target distribution |
| [Improving Sampling for Masked Diffusion Models via Information Gain](https://arxiv.org/abs/2602.18176) | 2026.02 | ICML | Selects token updates using expected information gain |
| [Improving Diffusion Language Model Decoding through Joint Search in Generation Order and Token Space](https://arxiv.org/abs/2601.20339) | 2026.01 | EMNLP | Jointly searches token assignments and generation order using denoising likelihoods |
| [Diffusion Language Model Inference with Monte Carlo Tree Search](https://arxiv.org/abs/2512.12168v1) | 2025.12 | Arxiv | Uses Monte Carlo tree search to initialize denoising trajectories |
| [Optimizing Decoding Paths in Masked Diffusion Models by Quantifying Uncertainty](https://arxiv.org/abs/2512.21336v1) | 2025.12 | NeurIPS | Scores intermediate uncertainty with denoising entropy to optimize sampling paths |
| [Unlocking the Potential of Diffusion Language Models through Template Infilling](https://arxiv.org/abs/2510.13870) | 2025.10 | ACL 2026 Oral | Generates a template, then fills its open positions with diffusion; [code](https://github.com/JunHoo-Lee/Template-Infilling) |
| [Don't Let It Fade: Preserving Edits via Token Timestep Allocation](https://arxiv.org/abs/2510.26200) | 2025.10 | NeurIPS | Freezes important edit tokens early through token-specific timestep schedules |
| [Finish First, Perfect Later: Test-Time Token-Level Cross-Validation for Diffusion Large Language Models](https://arxiv.org/abs/2510.05090v1) | 2025.10 | Arxiv | Cross-validates candidate tokens to refine an initially completed sequence |
| [Improving Discrete Diffusion Unmasking Policies Beyond Explicit Reference Policies](https://arxiv.org/abs/2510.05725) | 2025.10 | ICLR | Optimizes token reveal order without explicit reference schedules |
| [Parallel Sampling from Masked Diffusion Models via Conditional Independence Testing](https://arxiv.org/abs/2510.21961v1) | 2025.10 | ICLR | Tests conditional independence before revealing tokens in parallel |
| [Don't Settle Too Early: Self-Reflective Remasking for Diffusion Language Models](https://arxiv.org/abs/2509.23653v1) | 2025.09 | ICLR | Enables diffusion models to remask and revise committed tokens |
| [Any-Order Flexible Length Masked Diffusion](https://arxiv.org/pdf/2509.01025) | 2025.08 | ICLR | Supports flexible output lengths and arbitrary unmasking orders |
| [Review, Remask, Refine (R3): Process-Guided Block Diffusion](https://arxiv.org/pdf/2507.08018v1) | 2025.07 | ICML MOSS | Reviews and remasks uncertain blocks without additional model training |
| [Block Diffusion: Interpolating Between Autoregressive and Diffusion LMs](https://arxiv.org/abs/2503.09573) | 2025.03 | ICLR | Models blockwise generation as a bridge between autoregression and diffusion |
| [Train for the Worst, Plan for the Best: Understanding Token Ordering](https://arxiv.org/pdf/2502.06768) | 2025.02 | ICML | Studies when adaptive decoding order bypasses difficult token subproblems |
| [AR-Diffusion: Auto-Regressive Diffusion Model for Text Generation](https://arxiv.org/abs/2305.09515) | 2023.05 | NeurIPS | Uses position-dependent noise to impose a left-to-right generation bias |

---

## 5. System Efficiency & Acceleration

### 5.1 Caching & Memory Strategy
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [Lock Settled Tokens: Accelerating Continuous Diffusion Language Models by Decoupling State Evolution from Recomputation](https://arxiv.org/abs/2612.32271) | 2026.12 | Arxiv | Locks stable continuous token states to reuse Transformer computation |
| [TideCache: Training-free KV Caching for Insertion-Deletion Editing in Diffusion Language Models](https://arxiv.org/abs/2612.26137) | 2026.12 | AAAI | Corrects rotary cache positions after diffusion token insertions and deletions |
| [HiDraft: Long Context Speculative Decoding with Hierarchical Drafter KV](https://arxiv.org/abs/2612.14420) | 2026.12 | Arxiv | Offloads unselected draft KV pages and overlaps selected-page retrieval with verification |
| [Rider: Effective Acceleration of Rollback-Capable Diffusion Language Models](https://arxiv.org/abs/2612.07680) | 2026.12 | Arxiv | Reuses stable key-value states while supporting token rollback and revision |
| [Temporal Expert Caching for Accelerating Inference in MoE Diffusion Language Models](https://arxiv.org/abs/2611.36634) | 2026.11 | NeurIPS Workshop | Reuses expert weights across denoising steps with stable routing |
| [Mask-Guided KV Cache Eviction in Block Diffusion Language Models](https://arxiv.org/abs/2610.06996) | 2026.10 | Arxiv | KV selection and eviction |
| [TraceQuery: learning what to recompute from full-denoising trajectory in diffusion language models](https://arxiv.org/abs/2610.33008) | 2026.10 | Arxiv | Predicts which positions to recompute from observed denoising trajectories |
| [Adaptive DHiSparse: Speculative Decoding over a Load-Adaptive KV Hierarchy](https://arxiv.org/abs/2610.13708) | 2026.10 | Arxiv | Load-adaptive KV residency |
| [CoTA++: Understanding the Repeat Curse in dMLLMs from an Information Flow Perspective](https://arxiv.org/abs/2610.23290) | 2026.10 | Arxiv | Decode-aware cache refresh |
| [SampKV: Saliency-Aware Mixed-Precision KV Cache for Efficient Diffusion Language Model Inference](https://aclanthology.org/2026.emnlp-main.1968/) | 2026.10 | EMNLP | Keeps salient key–value states at higher precision in diffusion caches |
| [Flash-dLLM: IO-Aware KV Caching and Parallel Decoding for Fast, Memory-Efficient Diffusion LLMs](https://arxiv.org/abs/2609.26796) | 2026.09 | NeurIPS | Combines I/O-aware key–value caching and fused kernels for parallel decoding |
| [SPIRA: Sparse Pre-RoPE Informed Routing Attention for Diffusion Language Models](https://openreview.net/forum?id=ysMKN82UUO) | 2026.09 | ICLR | Shares sparse prefix retrieval across masked queries using pre-RoPE routing |
| [REPRISE: Efficient Long-Context Diffusion Inference via Distillation through Reused KV Caches](https://openreview.net/forum?id=69ScEMmTG7) | 2026.09 | ICLR | Reuses sparse prompt caches with separate prompt and generation refresh schedules |
| [Archer: Adaptive Reuse of Cached Hidden States for Efficient Rollback in Diffusion Language Models](https://arxiv.org/abs/2608.08086) | 2026.08 | Arxiv | Reuses hidden states during rollback in revocable diffusion decoding |
| [LaCache: Exact Caching and Precision-Adaptive Inference for Diffusion Large Language Models](https://arxiv.org/abs/2607.16339) | 2026.07 | Arxiv | Combines exact cache reuse with adaptive inference precision |
| [Prefilling-dLLM: Predictive Prefilling for Long-Context Inference in Diffusion Language Models](https://arxiv.org/abs/2606.10537) | 2026.06 | EMNLP | Caches prefix chunks and retrieves the most relevant during decoding |
| [HERALD: High-Throughput Block Diffusion LLM Serving via CPU-GPU Cooperative KV Cache Retrieval](https://arxiv.org/abs/2606.21633) | 2026.06 | Arxiv | Offloads block diffusion caches and retrieves sparse attention states cooperatively |
| [Affix Cache for Diffusion Large Language Models](https://arxiv.org/abs/2608.26140) | 2026.06 | ICLR | Reuses cached prefix, infix, and suffix spans across requests |
| [Polestar: Drift-Aware Cache Calibration and Token Commitment for Efficient Inference of Diffusion LLMs](https://arxiv.org/abs/2607.14107) | 2026.05 | NeurIPS | Calibrates cache reuse by representation drift and commits stable tokens early; [Code](https://github.com/gt-synergy-lab/Polestar) |
| [PulseCol: Periodically Refreshed Column-Sparse Attention for Accelerating Diffusion Language Models](https://arxiv.org/abs/2605.20813) | 2026.05 | Arxiv | Accelerates denoising with periodically refreshed column-sparse attention |
| [Enabling KV Caching of Shared Prefix for Diffusion Language Models (BiCache)](https://arxiv.org/abs/2606.07571) | 2026.05 | EMNLP | Reuses stable shallow-layer key–value states across requests with shared prefixes |
| [LoSA: Locality Aware Sparse Attention for Block-Wise Diffusion Language Models](https://arxiv.org/abs/2604.12056) | 2026.04 | ICML | Reuses stable prefix attention and sparsifies attention for changing tokens |
| [MetaState: Persistent Working Memory for Discrete Diffusion Language Models](https://arxiv.org/abs/2603.01331) | 2026.03 | COLM | Adds persistent recurrent working memory to a frozen diffusion model |
| [DyLLM: Efficient Diffusion LLM Inference via Saliency-based Token Selection and Partial Attention](https://arxiv.org/abs/2603.08026) | 2026.03 | ICML | Computes only salient token states using partial attention |
| [EntropyCache: Decoded Token Entropy Guided KV Caching for Diffusion Language Models](https://arxiv.org/abs/2603.18489) | 2026.03 | NeurIPS | Uses entropy of newly decoded tokens to trigger cache refreshes |
| [Stop the Flip-Flop: Context-Preserving Verification for Fast Revocable Diffusion Decoding (COVER)](https://arxiv.org/abs/2602.06161) | 2026.02 | ICML | Verifies provisional tokens with leave-one-out checks in one forward pass |
| [Focus-dLLM: Accelerating Long-Context Diffusion LLM Inference via Confidence-Guided Context Focusing](https://arxiv.org/abs/2602.02159) | 2026.02 | ACL | Sparsifies long-context attention while preserving salient tokens and attention sinks |
| [MAGE: All-[MASK] Block Already Knows Where to Look in Diffusion LLM](https://arxiv.org/abs/2602.14209) | 2026.02 | NeurIPS | Predicts sparse attention positions from the initial all-mask block |
| [Mosaic: Unlocking Long-Context Inference for Diffusion LLMs via Global Memory Planning and Dynamic Peak Taming](https://arxiv.org/abs/2601.06562) | 2026.01 | ICML | Plans inference memory globally and manages peaks during long-context denoising |
| [Residual Context Diffusion Language Models](https://arxiv.org/abs/2601.22954) | 2026.01 | ICML | Recycles contextual information from discarded tokens across denoising iterations |
| [WeDLM: Reconciling Diffusion Language Models with Standard Causal Attention for Fast Inference](https://arxiv.org/abs/2512.22737v1) | 2025.12 | ICML | Uses causal attention to reuse prefix caches during parallel decoding |
| [Attention Is All You Need for KV Cache in dLLMs](https://arxiv.org/abs/2510.14973) | 2025.10 | ICLR | Uses attention to decide when and where to refresh caches |
| [Attention Sinks in Diffusion Language Models](https://arxiv.org/abs/2510.15731) | 2025.10 | ACL Findings | Studies how attention sinks emerge in masked diffusion language models |
| [d^2Cache: Accelerating via Dual Adaptive Caching](https://arxiv.org/abs/2509.23094) | 2025.09 | ICLR | Selects key–value states to refresh with two adaptive caching stages |
| [Fast-dLLM v2: Efficient Block-Diffusion LLM](https://arxiv.org/pdf/2509.26328) | 2025.09 | ICLR | Caches past blocks and partially denoised sub-blocks at separate levels |
| [dLLM-Cache: Accelerating Diffusion Large Language Models with Adaptive Caching](https://arxiv.org/abs/2506.06295v1) | 2025.05 | ICML | Caches prompts at long intervals and selectively refreshes response states |
| [dKV-Cache: The Cache for Diffusion Language Models](https://arxiv.org/pdf/2505.15781) | 2025.05 | NeurIPS | Delays and conditions cache reuse on token representation stability |
| [FlashDLM: Accelerating Diffusion Language Model Inference via Efficient KV Caching and Guided Diffusion](https://arxiv.org/abs/2505.21467) | 2025.05 | ICLR | Reuses stable key–value projections and guides denoising to accelerate inference |
| [Fast-dLLM: Training-free Acceleration via KV Cache + Parallel Decoding](https://arxiv.org/abs/2505.22618) | 2025.05 | ICLR | Combines approximate blockwise cache reuse with confidence-based parallel decoding |
### 5.2 Decoding & Sampling
| Paper Title | Year | Venue | Remark |
| :--- | :---: | :---: | :--- |
| [FlexDLLM: Diffuse When Possible, Autoregress When Necessary](https://www.alphaxiv.org/abs/2612.flexdllm-diffusion-autoregressive-inference) | 2026.12 | ICLR | Switches from parallel diffusion to autoregressive refinement for highly coupled tokens |
| [AdaELF: Adaptive Sampling for Efficient Embedded Language Flows via Convergence-Aware Early Stopping and $\hat{x}_0$-Decoding](https://arxiv.org/abs/2612.23806) | 2026.12 | AAAI | Stops ELF sampling early using drift in predicted clean embeddings |
| [Blurring the Block Boundaries: Overlapping Block Denoising for Efficient Diffusion Language Models](https://arxiv.org/abs/2611.14387) | 2026.11 | Arxiv | Overlapping block denoising |
| [Mask-Pattern Position Augmentation: Training-Free Long-Context Extrapolation for Diffusion LLMs](https://arxiv.org/abs/2611.15029) | 2026.11 | Arxiv | Training-free context extrapolation |
| [Closing Performance Gap for Diffusion Language Models under Low Inference Budgets](https://arxiv.org/abs/2611.25763) | 2026.11 | Arxiv | Refines editable checkpoints through updated-context refill and trajectory recovery |
| [One Schedule Does Not Fit All: Adaptive Inference Schedules for Diffusion Language Models](https://arxiv.org/abs/2611.25895) | 2026.11 | Arxiv | Calibrates denoising budgets by task under an explicit error guarantee |
| [Adaptive Second-Order Solvers for Fast Stochastic Diffusion Sampling](https://arxiv.org/abs/2610.03034) | 2026.10 | Arxiv | Adaptive stochastic solver |
| [A Step in the Right Place: Understanding and Optimizing Timestep Placement in Continuous Diffusion Language Models](https://arxiv.org/abs/2610.15527) | 2026.10 | ICLR | Continuous timestep schedules |
| [PIG: Parallel Inconsistency Guidance for Accelerating Diffusion Language Models](https://arxiv.org/abs/2610.17375) | 2026.10 | ICLR | Parallel inconsistency guidance |
| [Batch-Paced: Fixed-Budget Batch Decoding in Discrete Diffusion Language Models](https://arxiv.org/abs/2610.17917) | 2026.10 | Arxiv | Batch compute allocation |
| [HaloBlock: Faster and Better Decoding for Diffusion Large Language Models](https://arxiv.org/abs/2610.17948) | 2026.10 | Arxiv | Entropy-aware block decoding |
| [One Block Ahead: Promoting Sampler State in Diffusion Language Models](https://arxiv.org