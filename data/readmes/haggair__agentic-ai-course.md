<p align="center"><img src="assets/banner.png" alt="Agentic AI: From First Principles to Production" width="100%"></p>

<p align="center">
  <a href="https://haggair.github.io/agentic-ai-course/"><img src="https://img.shields.io/badge/website-course%20page-E07B39" alt="Course website"></a>
  <a href="https://arxiv.org/abs/2606.24937"><img src="https://img.shields.io/badge/book-arXiv%3A2606.24937-b31b1b" alt="Book on arXiv"></a>
  <a href="https://github.com/haggair/agentic-ai-book"><img src="https://img.shields.io/badge/code-companion%20notebooks-1F3B5B" alt="Companion notebooks"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-CC%20BY--SA%204.0-E07B39" alt="License: CC BY-SA 4.0"></a>
  <img src="https://img.shields.io/badge/lectures-35-3A8D5C" alt="35 lectures">
  <a href="https://github.com/haggair/agentic-ai-course/stargazers"><img src="https://img.shields.io/github/stars/haggair/agentic-ai-course?style=social" alt="GitHub stars"></a>
</p>

# Agentic AI: From First Principles to Production

Lecture slides by [Haggai Roitman](https://sites.google.com/view/haggai-roitman/home) for a full course on building agentic AI systems, from the transformer up to production multi-agent deployments. The course follows the book [*The Hitchhiker's Guide to Agentic AI: From Foundations to Systems*](https://arxiv.org/abs/2606.24937) (version 1.5) chapter by chapter, so every deck has a matching chapter you can read for the full treatment, derivations and references.

The central idea of the course is that good agentic systems come from understanding the whole pipeline, not one layer of it. The lectures therefore move in dependency order: the model, how it is trained, how it reasons, how it is measured, and finally how it acts. One running example, the **Guardian Angel System (GAS)**, a multi-agent system for continuous supervision of diabetic patients, ties the parts together; many lectures add a piece to it.

## How to use this repository

- **Prefer a web page?** The same course, with search, is at **[haggair.github.io/agentic-ai-course](https://haggair.github.io/agentic-ai-course/)**.
- **Click a lecture title** to open the slides in GitHub's PDF viewer, or use **download** for a local copy. All decks are 16:9 PDFs.
- **Click the book chapter** to jump straight to that chapter in the arXiv PDF of the book.
- **Click the notebook link** to open the matching runnable notebook in the [companion code repository](https://github.com/haggair/agentic-ai-book). The notebooks need no GPU and no API key (the default backend is Ollama with open-weight models).
- New to the field? Go in order. Already comfortable with LLM training? Read [Lecture 00](#start) and [Lecture 17](#part-v) and then pick any Part V topic.
- For self-study, the book also has a [138-question quiz bank with answers](https://arxiv.org/pdf/2606.24937v4#page=712) and a [quick reference](https://arxiv.org/pdf/2606.24937v4#page=778).

## Course map

```mermaid
flowchart LR
  S["Start here<br/>L00"] --> P1["I. Foundations<br/>L01 to L03"] --> P2["II. RL methods for LLMs<br/>L04 to L14"] --> P3["III. Reasoning<br/>L15"] --> P4["IV. Evaluation<br/>L16"] --> P5["V. Agentic AI<br/>L17 to L32"] --> P6["VI. Wrap-up<br/>L33, Appendix A"]
  style S fill:#FCEBDD,stroke:#E07B39
  style P5 fill:#FCEBDD,stroke:#E07B39
```

**Jump to:** [Start here](#start) · [Part I](#part-i) · [Part II](#part-ii) · [Part III](#part-iii) · [Part IV](#part-iv) · [Part V](#part-v) · [Part VI](#part-vi)

<a id="start"></a>

## Start here

The course thesis, the six-part map, and the Guardian Angel System (GAS), the multi-agent running example used throughout.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **00** | [**Course Overview and the Guardian Angel System**](slides/Lecture_00_Course_Overview_and_the_Guardian_Angel_System.pdf) | course map; from Deep Blue to reasoning models; the Guardian Angel System (GAS) running example; running the code | [Preface, Intro](https://arxiv.org/pdf/2606.24937v4#page=32) | [capstone](https://github.com/haggair/agentic-ai-book/tree/main/capstone_gas) | [download](slides/Lecture_00_Course_Overview_and_the_Guardian_Angel_System.pdf?raw=true)<br/><sub>40 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-i"></a>

## Part I: Foundations <sub>(book Ch. 1 to 3)</sub>

The LLM substrate: how transformers work, how GPUs train and serve them, and the reinforcement learning basics everything later builds on.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **01** | [**LLM Architecture and Optimization Methods**](slides/Lecture_01_LLM_Architecture_and_Optimization_Methods.pdf) | tokenization; transformers; Flash Attention; pretraining and SFT; LoRA; MoE; decoding; compression; speculative decoding; safety | [Ch. 1](https://arxiv.org/pdf/2606.24937v4#page=56) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part1_foundations/ch01_llm_architecture) | [download](slides/Lecture_01_LLM_Architecture_and_Optimization_Methods.pdf?raw=true)<br/><sub>117 slides</sub> |
| **02** | [**Systems Foundations for LLMs**](slides/Lecture_02_Systems_Foundations_for_LLMs.pdf) | GPU architecture for LLM training; vLLM and PagedAttention | [Ch. 2](https://arxiv.org/pdf/2606.24937v4#page=133) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part1_foundations/ch02_systems_foundations) | [download](slides/Lecture_02_Systems_Foundations_for_LLMs.pdf?raw=true)<br/><sub>48 slides</sub> |
| **03** | [**Introduction to Reinforcement Learning**](slides/Lecture_03_Introduction_to_Reinforcement_Learning.pdf) | MDPs; Bellman equations; TD and Q-learning; REINFORCE; actor-critic; GAE; reward shaping | [Ch. 3](https://arxiv.org/pdf/2606.24937v4#page=149) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch03_intro_rl) | [download](slides/Lecture_03_Introduction_to_Reinforcement_Learning.pdf?raw=true)<br/><sub>54 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-ii"></a>

## Part II: RL Methods for LLMs <sub>(book Ch. 4 to 14)</sub>

Alignment and training: PPO, DPO, GRPO and their variants, reward models, SFT, infrastructure at scale, agentic training and synthetic curricula.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **04** | [**RL Foundations for Language Models**](slides/Lecture_04_RL_Foundations_for_Language_Models.pdf) | text generation as an MDP; the RLHF pipeline; roadmap of Part II | [Ch. 4](https://arxiv.org/pdf/2606.24937v4#page=164) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch04_rl_for_lms) | [download](slides/Lecture_04_RL_Foundations_for_Language_Models.pdf?raw=true)<br/><sub>32 slides</sub> |
| **05** | [**PPO: Proximal Policy Optimization**](slides/Lecture_05_PPO_Proximal_Policy_Optimization.pdf) | deriving the PPO update; rollouts; PPO for RLHF; TRL implementation and hyperparameters | [Ch. 5](https://arxiv.org/pdf/2606.24937v4#page=168) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch05_ppo) | [download](slides/Lecture_05_PPO_Proximal_Policy_Optimization.pdf?raw=true)<br/><sub>48 slides</sub> |
| **06** | [**DPO: Direct Preference Optimization**](slides/Lecture_06_DPO_Direct_Preference_Optimization.pdf) | derivation and gradient analysis; when DPO fails; choosing beta; DPO variants | [Ch. 6](https://arxiv.org/pdf/2606.24937v4#page=178) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch06_dpo) | [download](slides/Lecture_06_DPO_Direct_Preference_Optimization.pdf?raw=true)<br/><sub>53 slides</sub> |
| **07** | [**GRPO: Group Relative Policy Optimization**](slides/Lecture_07_GRPO_Group_Relative_Policy_Optimization.pdf) | group size and zero signal; DAPO; GSPO; Dr. GRPO; SAPO; TIS/MIS; ScaleRL, CISPO | [Ch. 7](https://arxiv.org/pdf/2606.24937v4#page=193) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch07_grpo) | [download](slides/Lecture_07_GRPO_Group_Relative_Policy_Optimization.pdf?raw=true)<br/><sub>66 slides</sub> |
| **08** | [**Preference Optimization Variants**](slides/Lecture_08_Preference_Optimization_Variants.pdf) | online DPO; KTO; best-of-N; choosing an alignment method; limits of alignment | [Ch. 8](https://arxiv.org/pdf/2606.24937v4#page=211) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch08_preference_variants) | [download](slides/Lecture_08_Preference_Optimization_Variants.pdf?raw=true)<br/><sub>48 slides</sub> |
| **09** | [**System One Models: Decision Intelligence**](slides/Lecture_09_System_One_Models_Decision_Intelligence.pdf) | System 1 vs. System 2; calibration; RLCR; Jev and RLCD; contrastive LMs; decision models as rerankers | [Ch. 9](https://arxiv.org/pdf/2606.24937v4#page=223) | · | [download](slides/Lecture_09_System_One_Models_Decision_Intelligence.pdf?raw=true)<br/><sub>42 slides</sub> |
| **10** | [**Reward Model Training**](slides/Lecture_10_Reward_Model_Training.pdf) | Bradley-Terry; architectures and training tricks; process vs. outcome rewards; RLVR; listwise rewards | [Ch. 10](https://arxiv.org/pdf/2606.24937v4#page=228) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch09_reward_models) | [download](slides/Lecture_10_Reward_Model_Training.pdf?raw=true)<br/><sub>45 slides</sub> |
| **11** | [**SFT Best Practices and Techniques**](slides/Lecture_11_SFT_Best_Practices_and_Techniques.pdf) | packing; chat templates; completion-only masking; data mixing; forgetting; SFT and the RL ceiling | [Ch. 11](https://arxiv.org/pdf/2606.24937v4#page=237) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch10_sft) | [download](slides/Lecture_11_SFT_Best_Practices_and_Techniques.pdf?raw=true)<br/><sub>43 slides</sub> |
| **12** | [**System Architecture and Infrastructure at Scale**](slides/Lecture_12_System_Architecture_and_Infrastructure_at_Scale.pdf) | four-model memory; parallelism; generation bottleneck; weight sync; fault tolerance; cost | [Ch. 12](https://arxiv.org/pdf/2606.24937v4#page=247) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part2_rl_methods/ch11_infrastructure) | [download](slides/Lecture_12_System_Architecture_and_Infrastructure_at_Scale.pdf?raw=true)<br/><sub>77 slides</sub> |
| **13** | [**LLM Agentic Training**](slides/Lecture_13_LLM_Agentic_Training.pdf) | trajectory buffers; agentic RL techniques; harness distillation; interactive environments; multi-harness RL | [Ch. 13](https://arxiv.org/pdf/2606.24937v4#page=274) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part3_reasoning/ch12_agentic_training) | [download](slides/Lecture_13_LLM_Agentic_Training.pdf?raw=true)<br/><sub>93 slides</sub> |
| **14** | [**Synthetic Data Engines and Automated Curricula for Agentic RL**](slides/Lecture_14_Synthetic_Data_Engines_and_Automated_Curricula_for_Agentic_RL.pdf) | task and environment synthesis; programmatic verifiers; failure-driven curricula; self-play; preventing collapse | [Ch. 14](https://arxiv.org/pdf/2606.24937v4#page=313) | · | [download](slides/Lecture_14_Synthetic_Data_Engines_and_Automated_Curricula_for_Agentic_RL.pdf?raw=true)<br/><sub>49 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-iii"></a>

## Part III: Reasoning <sub>(book Ch. 15)</sub>

How RL produces reasoning models, and how test-time compute trades off against training.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **15** | [**RL for Large Reasoning Models**](slides/Lecture_15_RL_for_Large_Reasoning_Models.pdf) | test-time scaling; DeepSeek-R1; o1/o3; QwQ; reasoning scaling laws; on-policy self-distillation | [Ch. 15](https://arxiv.org/pdf/2606.24937v4#page=326) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part3_reasoning/ch13_reasoning_models) | [download](slides/Lecture_15_RL_for_Large_Reasoning_Models.pdf?raw=true)<br/><sub>88 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-iv"></a>

## Part IV: Evaluation <sub>(book Ch. 16)</sub>

Measuring LLMs and agents honestly: metrics, LLM-as-Judge, contamination and agentic evaluation.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **16** | [**LLM Evaluation**](slides/Lecture_16_LLM_Evaluation.pdf) | evaluation design; synthetic eval data; ranking, generation and agentic metrics; LLM-as-Judge; pitfalls | [Ch. 16](https://arxiv.org/pdf/2606.24937v4#page=357) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part4_evaluation/ch14_llm_evaluation) | [download](slides/Lecture_16_LLM_Evaluation.pdf?raw=true)<br/><sub>68 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-v"></a>

## Part V: Agentic AI <sub>(book Ch. 17 to 32)</sub>

Everything an agent needs to work in the real world: knowledge (RAG, memory, context), control (harnesses, loops, graphs, patterns), interfaces (MCP, skills, A2A) and systems (multi-agent, frameworks, AgentOps, UI).

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **17** | [**Introduction to Agentic AI**](slides/Lecture_17_Introduction_to_Agentic_AI.pdf) | chatbot vs. agent; five challenges; layered architecture; A/T/C/S role taxonomy | [Ch. 17](https://arxiv.org/pdf/2606.24937v4#page=378) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch15_intro_agentic) | [download](slides/Lecture_17_Introduction_to_Agentic_AI.pdf?raw=true)<br/><sub>36 slides</sub> |
| **18** | [**Retrieval-Augmented Generation (RAG)**](slides/Lecture_18_Retrieval_Augmented_Generation_RAG.pdf) | retrieval methods; chunking; advanced RAG; REFRAG; agentic RAG; evaluation; production | [Ch. 18](https://arxiv.org/pdf/2606.24937v4#page=383) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch16_rag) | [download](slides/Lecture_18_Retrieval_Augmented_Generation_RAG.pdf?raw=true)<br/><sub>77 slides</sub> |
| **19** | [**Agentic Memory Systems**](slides/Lecture_19_Agentic_Memory_Systems.pdf) | memory taxonomy and architectures; memory operations; multi-agent memory; RL-trained memory; evaluation | [Ch. 19](https://arxiv.org/pdf/2606.24937v4#page=409) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch17_memory) | [download](slides/Lecture_19_Agentic_Memory_Systems.pdf?raw=true)<br/><sub>81 slides</sub> |
| **20** | [**Context Engineering and Enterprise Semantics**](slides/Lecture_20_Context_Engineering_and_Enterprise_Semantics.pdf) | context assembly pipelines; semantic layers; ontologies and knowledge graphs; shared world models; governance | [Ch. 20](https://arxiv.org/pdf/2606.24937v4#page=438) | · | [download](slides/Lecture_20_Context_Engineering_and_Enterprise_Semantics.pdf?raw=true)<br/><sub>49 slides</sub> |
| **21** | [**Agent Harness: Context Management and Orchestration**](slides/Lecture_21_Agent_Harness_Context_Management_and_Orchestration.pdf) | context windows; prompt architecture; tool execution; orchestration; state; error recovery | [Ch. 21](https://arxiv.org/pdf/2606.24937v4#page=449) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch18_harness) | [download](slides/Lecture_21_Agent_Harness_Context_Management_and_Orchestration.pdf?raw=true)<br/><sub>82 slides</sub> |
| **22** | [**Loop Engineering**](slides/Lecture_22_Loop_Engineering.pdf) | loops as inference-time RL; loop patterns; verification and termination engineering; cognitive escalation | [Ch. 22](https://arxiv.org/pdf/2606.24937v4#page=481) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch19_loop_engineering) | [download](slides/Lecture_22_Loop_Engineering.pdf?raw=true)<br/><sub>65 slides</sub> |
| **23** | [**Graph Engineering**](slides/Lecture_23_Graph_Engineering.pdf) | graph primitives and topologies; state in graphs; graphs vs. loops; LangGraph; failure modes | [Ch. 23](https://arxiv.org/pdf/2606.24937v4#page=500) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch20_graph_engineering) | [download](slides/Lecture_23_Graph_Engineering.pdf?raw=true)<br/><sub>53 slides</sub> |
| **24** | [**Agent Design Patterns**](slides/Lecture_24_Agent_Design_Patterns.pdf) | workflow and autonomous patterns; pattern selection; security and red teaming; agent gateways | [Ch. 24](https://arxiv.org/pdf/2606.24937v4#page=514) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch21_design_patterns) | [download](slides/Lecture_24_Agent_Design_Patterns.pdf?raw=true)<br/><sub>46 slides</sub> |
| **25** | [**Agentic Environments and Benchmarks**](slides/Lecture_25_Agentic_Environments_and_Benchmarks.pdf) | environment design; OpenEnv; custom environments; benchmark comparison; non-deterministic evaluation | [Ch. 25](https://arxiv.org/pdf/2606.24937v4#page=526) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch22_environments) | [download](slides/Lecture_25_Agentic_Environments_and_Benchmarks.pdf?raw=true)<br/><sub>67 slides</sub> |
| **26** | [**Model Context Protocol (MCP)**](slides/Lecture_26_Model_Context_Protocol_MCP.pdf) | architecture and primitives; protocol spec; tool discovery; security model; MCP for agent training | [Ch. 26](https://arxiv.org/pdf/2606.24937v4#page=551) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch23_mcp) | [download](slides/Lecture_26_Model_Context_Protocol_MCP.pdf?raw=true)<br/><sub>65 slides</sub> |
| **27** | [**Agent Skills**](slides/Lecture_27_Agent_Skills.pdf) | skill architectures; skill lifecycle; registries and marketplaces; self-evolving agents; skills vs. fine-tuning | [Ch. 27](https://arxiv.org/pdf/2606.24937v4#page=573) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch24_agent_skills) | [download](slides/Lecture_27_Agent_Skills.pdf?raw=true)<br/><sub>40 slides</sub> |
| **28** | [**Agent-to-Agent Communication (A2A)**](slides/Lecture_28_Agent_to_Agent_Communication_A2A.pdf) | the A2A protocol; communication patterns; discovery and routing; coordination; A2A vs. MCP; trust | [Ch. 28](https://arxiv.org/pdf/2606.24937v4#page=582) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch25_a2a) | [download](slides/Lecture_28_Agent_to_Agent_Communication_A2A.pdf?raw=true)<br/><sub>73 slides</sub> |
| **29** | [**Multi-Agent Systems**](slides/Lecture_29_Multi_Agent_Systems.pdf) | architectures and coordination; role design; multi-agent RL; testing; BDI meets LLMs | [Ch. 29](https://arxiv.org/pdf/2606.24937v4#page=606) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch26_multi_agent) | [download](slides/Lecture_29_Multi_Agent_Systems.pdf?raw=true)<br/><sub>80 slides</sub> |
| **30** | [**Agent Development Frameworks**](slides/Lecture_30_Agent_Development_Frameworks.pdf) | agent lifecycle; major frameworks; testing; observability; deployment patterns; framework comparison | [Ch. 30](https://arxiv.org/pdf/2606.24937v4#page=637) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch27_frameworks) | [download](slides/Lecture_30_Agent_Development_Frameworks.pdf?raw=true)<br/><sub>93 slides</sub> |
| **31** | [**Durable Agent Runtimes and Production AgentOps**](slides/Lecture_31_Durable_Agent_Runtimes_and_Production_AgentOps.pdf) | failure model; durable execution; chaos engineering; release engineering; FinOps; SLOs and incidents | [Ch. 31](https://arxiv.org/pdf/2606.24937v4#page=675) | · | [download](slides/Lecture_31_Durable_Agent_Runtimes_and_Production_AgentOps.pdf?raw=true)<br/><sub>50 slides</sub> |
| **32** | [**Agentic UI Frameworks**](slides/Lecture_32_Agentic_UI_Frameworks.pdf) | UI paradigms; generative UI; streaming; human-in-the-loop design; accessibility and trust | [Ch. 32](https://arxiv.org/pdf/2606.24937v4#page=688) | [notebook](https://github.com/haggair/agentic-ai-book/tree/main/part5_agentic/ch28_agentic_ui) | [download](slides/Lecture_32_Agentic_UI_Frameworks.pdf?raw=true)<br/><sub>64 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

<a id="part-vi"></a>

## Part VI: Wrap-up and Reference <sub>(book Ch. 35, App. A)</sub>

Where the field is heading, plus the math refresher (linear algebra, calculus, probability, information theory) to consult whenever a derivation needs it.

| # | Lecture | Key topics | Book | Code | Slides |
|:-:|---|---|:-:|:-:|:-:|
| **33** | [**Conclusion and Future Directions**](slides/Lecture_33_Conclusion_and_Future_Directions.pdf) | the arc of the course; learning and reasoning ahead; oversight limits; ecosystems and trust; society | [Ch. 35](https://arxiv.org/pdf/2606.24937v4#page=788) | · | [download](slides/Lecture_33_Conclusion_and_Future_Directions.pdf?raw=true)<br/><sub>38 slides</sub> |
| **A** | [**Mathematical Background**](slides/Lecture_A_Mathematical_Background.pdf) | linear algebra; calculus and autodiff; probability and statistics; information theory | [App. A](https://arxiv.org/pdf/2606.24937v4#page=845) | · | [download](slides/Lecture_A_Mathematical_Background.pdf?raw=true)<br/><sub>38 slides</sub> |

<p align="right"><a href="#agentic-ai-from-first-principles-to-production">back to top</a></p>

## About the book

*The Hitchhiker's Guide to Agentic AI: From Foundations to Systems* by [Haggai Roitman](https://sites.google.com/view/haggai-roitman/home) is a practitioner's reference covering the full stack of agentic AI, from first principles to production deployment. It is freely available on arXiv: [https://arxiv.org/abs/2606.24937](https://arxiv.org/abs/2606.24937). Companion code with runnable notebooks and the complete GAS capstone lives at [haggair/agentic-ai-book](https://github.com/haggair/agentic-ai-book).

If you use these slides or the book, please cite:

```bibtex
@misc{roitman2026agentic,
  title         = {The Hitchhiker's Guide to Agentic AI: From Foundations to Systems},
  author        = {Roitman, Haggai},
  year          = {2026},
  eprint        = {2606.24937},
  archivePrefix = {arXiv},
  primaryClass  = {cs.AI},
  doi           = {10.48550/arXiv.2606.24937},
  url           = {https://arxiv.org/abs/2606.24937}
}
```

## License

These slides are released under the same license as the book, the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0). You may share and adapt them for any purpose, including commercially, as long as you give appropriate credit, link to the license, indicate if changes were made, and distribute your adaptations under the same license. The full legal text is in [LICENSE](LICENSE).

Suggested attribution: *"Agentic AI: From First Principles to Production" lecture slides by Haggai Roitman, based on The Hitchhiker's Guide to Agentic AI (arXiv:2606.24937), licensed under CC BY-SA 4.0.*
