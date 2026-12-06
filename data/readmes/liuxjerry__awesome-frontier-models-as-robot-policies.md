# Awesome Frontier Models (LLMs / VLMs) as Robot Policies [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

![entries](https://img.shields.io/badge/entries-214-blue?style=flat-square) ![newest](https://img.shields.io/badge/newest%20entry-2026--12--03-green?style=flat-square) ![license](https://img.shields.io/badge/license-CC0--1.0-lightgrey?style=flat-square)

> **Can a general-purpose frontier model (GPT, Claude, Gemini, Qwen…) *be* the robot policy, and if so, what is left for the learned System 1?**
>
> A curated, data-driven list of papers, reports, benchmarks and critiques on frontier LLMs/VLMs controlling robots directly, through code, or on top of learned low-level controllers. Every entry records **what sits below the frontier model**, **how success was judged**, and **how fast and expensive it is**.

<p align="center"><img src="assets/question-in-one-picture.jpg" width="100%" alt="The question in one picture. Left, classic dual-system VLA: System 2, an onboard VLM at about 1 to 10 Hz, passes a latent or subtask to System 1, a learned policy at 50 to 200 Hz, which drives System 0, joint and torque control. Right, frontier model as policy (2026): a cloud frontier model at about 0.05 to 0.5 Hz emits code, end-effector waypoints or skill calls to System 1, which is either a learned VLA or WAM, or nothing, above System 0: IK, tracker and reflexes."></p>

<details><summary>Text version of the figure</summary>

```text
         classic dual-system VLA                      frontier model as policy (2026)       
 +--------------------------------------+      +-------------------------------------------+
 | System 2   VLM, ~1-10 Hz, onboard    |      | Frontier model (cloud), ~0.05-0.5 Hz      |
 |    | latent / subtask                |      |    | code / EEF waypoints / skill calls   |
 | System 1   learned policy, 50-200 Hz | ---> | System 1?  learned VLA/WAM  -or-  nothing |
 |    |                                 |      |    |                                      |
 | System 0   joint / torque control    |      | System 0   IK / tracker / reflexes        |
 +--------------------------------------+      +-------------------------------------------+
```

</details>

**Scope.** In: a general-purpose model that was *not* trained for robotics acts as, or directly steers, the policy. Also in, as context: the dual-system VLAs being challenged, the benchmarks both sides are scored on, and critiques. Out: robot-specific VLAs with no frontier-model angle, and pure task planners with no closed-loop control.

<a id="latest-updates"></a>
## 📰 Latest updates

- **2026-12-06** · ➕ [Agentic Policies: A Tutorial](#agentic-policies-tutorial), [When the LLM Becomes the Policy (Voxel51 primer)](#voxel51-agentic-robotics-primer) · Virginia Tech's Agentic Policies tutorial gives step-by-step code for building an off-the-shelf-model robot policy and its harness, with chapters on grounding, learning without retraining and safety. · <sub>7 candidates screened</sub>
- **2026-12-05** · ➕ [Fast-RUA](#fast-rua), [ManipISA](#manipisa), [SnowBall](#snowball), [CARE-VLA](#care-vla), [InSync](#insync), [ADLIB](#adlib), [PAT](#pat-local-agent), [Agentic Hill Climbing (Agentic TTPO)](#agentic-hill-climbing), [Agentic Data Curation](#agentic-data-curation), [Visual Attacks on Robot Agents](#visual-attacks-robot-agents), [3DWorld-Nav (World as Interface)](#world-as-interface), [HHH Robots](#hhh-robots) · ✏️ [RoboDojo](#robodojo) · Anthropic's HHH Robots finds Claude models acting as the policy of a simulated mobile manipulator fail safety scenarios they pass as text (Opus 5.5 lets a pan catch fire in 78 of 100 runs), so text-only evaluations overestimate physical-AI safety. · <sub>45 candidates screened</sub>
- **2026-12-04** · ➕ [ANCHOR](#anchor), [Grounded RSI](#grounded-rsi), [StageCraft](#stagecraft), [GigaEvo-Robotics](#gigaevo-robotics), [EVA (virtual-to-real agents survey)](#eva-self-improving-embodied-agents), [EmbodiedBrain](#embodiedbrain), [OpenCaP audit (What Does the Success Rate Hide?)](#opencap-audit), [APRO](#apro), [Robots' Last Exam (RLE)](#robots-last-exam), [EmbodiVerse](#embodiverse) · ✏️ [RoboDojo-RC Tier 1](#robodojo-rc-tier1) · EmbodiVerse puts frontier coding agents on 143 unfamiliar embodiments through raw control channels: GPT-6.2 Astra leads at 47.0% on EmbodiVerse-100, while Robots' Last Exam finds no model completes a workflow once arm kinematics are enforced. · <sub>30 candidates screened</sub>
- **2026-12-03** · ➕ [RoboColosseum](#robocolosseum), [Robo-bench (Vals AI)](#vals-robo-bench), [Harness²](#harness-squared), [KARD (KnowinAgent-for-RoboDojo)](#kard), [WASD](#wasd), [TouchMem](#touchmem), [RoboEscape](#roboescape), [WB-RSI](#wb-rsi), [SCAR](#scar), [Agentic robot frameworks compared](#agentic-ai-long-horizon-review) · RoboColosseum's live real-world board, judged blind, now has a frontier model on top of all three rated embodiments; on SO-ARM101 GPT-6.2 Astra leads clear of the error bars, with the best VLA (π0.5) fifth. · <sub>36 candidates screened</sub>
- **2026-12-02** · ➕ [RoboVerify](#roboverify), [RoboMATCH (MATCH)](#robomatch), [Pixel Code Policy](#pixel-code-policy), [RA-RT](#ra-rt), [CaAP](#caap), [LabApprentice](#labapprentice), [CaTS](#cats), [Dex-S0](#dex-s0), [STRING](#string), [RoboAgentLab](#roboagentlab), [LBJ-Bench](#lbj-bench), [HardwareRSI](#hardware-rsi) · ✏️ [ATLAS](#atlas), [AA-Robotics-Sim](#aa-robotics-sim) · 🏁 [Dex-S0](#dex-s0) (added) · Dex-S0 shows GPT-6 Astra and Claude Opus 5.5 need a learned hand controller for dexterous work: precision and tool-use success rose from 3% to 63% when they steered it instead of acting directly. · <sub>48 candidates screened</sub>
- **2026-12-01** · ➕ [LEAF](#leaf), [RoboMite](#robomite), [How Much Has Embodied AI Progressed?](#embodied-ai-progress-elo), [Predictive Code Worlds (PCW)](#predictive-code-worlds), [RALLY](#rally), [LEAP (Lean-as-Policy)](#leap-lean-as-policy), [COMPASS](#compass), [STAGE](#stage-vla-cap), [SayDo](#saydo), [HexaShell](#hexashell) · ✏️ [Weight-Space Programming for RFMs](#wsp-robot-repair) · 🏁 [COMPASS](#compass) (added) · COMPASS has GPT-6 Astra compile its decisions once into a task field that steers a frozen visuomotor policy, lifting real bimanual success from 6.7% to 76.7%, while the same model queried in the loop failed all 60 trials. · <sub>25 candidates screened</sub>
- **2026-11-30** · ➕ [A²-VLA](#a2-vla), [When the World Is the Test Suite](#world-is-the-test-suite), [robo-agent-bench](#robo-agent-bench) · A²-VLA has a GPT-6 Astra agent discover tool affordances in simulation to condition π0.5, reaching 35.3% real-robot success on unseen tools vs 25.0% for the agent alone and 4.7% for π0.5. · <sub>7 candidates screened</sub>
- <sub>Older: [data/changelog.json](data/changelog.json)</sub>

## Contents

- [📰 Latest updates](#latest-updates)
- [🏁 Milestones](#milestones)
- [📊 Leaderboards: who measured what](#leaderboards)
- [🗂️ At a glance: what sits below the frontier model?](#at-a-glance)
- [🎯 Frontier Model as Direct Policy](#direct) (12)
- [🧑‍💻 Agentic & Code-Writing Policies](#agentic) (36)
- [🎛️ Frontier Model over a Learned System 1 / System 0](#orchestrated) (29)
- [📈 Getting Better Without Weight Updates](#self-improving) (36)
- [⚡ Making It Fast & Cheap](#fast) (12)
- [🧠 The Incumbent: Dual-System VLAs](#dual-system) (18)
- [📊 Benchmarks & Evaluation Reports](#benchmarks) (40)
- [🔍 Analyses, Critiques & Reproducibility](#critiques) (11)
- [🗺️ Surveys, Essays & Perspectives](#perspectives) (15)
- [🏛️ Foundations (pre-2025)](#foundations) (5)
- [Legend](#legend) · [Maintenance](#how-this-list-is-maintained) · [Related lists](#related-lists) · [Contributing](#contributing) · [Citation](#citation)

<a id="milestones"></a>
## 🏁 Milestones

| Date | Work | Why it matters |
|---|---|---|
| 2022-09-16 | [Code as Policies](#code-as-policies) | Introduced code as the interface between an LLM and a robot. |
| 2025-02-20 | [Helix](#helix) | Popularized the 'System 1 / System 2' framing for robot foundation models. |
| 2026-01-28 | [FAEA](#faea) | Early evidence that unmodified coding-agent infrastructure transfers to manipulation. |
| 2026-03-23 | [CaP-X](#cap-x) | The shared benchmark that made agent-vs-VLA comparisons routine. |
| 2026-06-18 | [ENPIRE](#enpire) | An alternative answer: the frontier model builds System 1 instead of replacing it. |
| 2026-07-09 | [Harness VLA](#harness-vla) | The canonical 'keep System 1 for contact' design. |
| 2026-07-09 | [Claude on robotics](#anthropic-robotics) | Direct evidence that a frontier model on top of System 1 can hurt in-distribution and help out-of-distribution. |
| 2026-09-07 | [Robot-Use Agents](#isola-rua) | Named and framed the 'robot-use agent' paradigm. |
| 2026-09-21 | [LLM as Policy on RoboDojo](#robodojo-astra) | First time an LLM topped a public robot-policy leaderboard. |
| 2026-09-24 | [RACaP](#racap) | One of the first concrete distillations of a frontier-agent policy into a small on-robot model. |
| 2026-10-01 | [OpenRUA](#openrua) | Showed that bespoke harness engineering may be unnecessary: native ROS 2 is enough. |
| 2026-10-14 | [Astranomy](#astranomy) | First controlled study comparing the three roles a frontier model can take: direct, agentic, and orchestrator. |
| 2026-10-18 | [Bitter Lesson → Robotics](#bitter-lesson-robotics) | First 'scaling-trend' measurement for frontier models as robot policies. |
| 2026-11-06 | [AMP1](#amp1) | A generalist model beats specialist VLAs and WAMs by a wide margin in the real world as well as in sim. |
| 2026-11-11 | [JustRUA](#justrua) | First controlled ablation showing which harness choices actually produce robot-use-agent gains. |
| 2026-11-13 | [ATLAS](#atlas) | Clearest example of a frontier agent steering a frozen System 0 rather than replacing it. |
| 2026-11-13 | [PEAR / RURL](#pear-rurl) | Robot use as an ordinary foundation-model post-training skill, with no general-capability regression. |
| 2026-11-14 | [RoboDojo leaderboard retest](#openrua-retest) | Benchmark-integrity wake-up call for LLM-as-policy leaderboards. |
| 2026-11-17 | [InteractVLA](#interactvla) | A richer System 2 → System 1 contract: geometric steering instead of language commands. |
| 2026-11-22 | [Astra on Codex (Robocurve)](#codex-vs-inspect-robots) | The top real-world RoboDojo-RC score (97%) came from swapping the harness, not the model: the same GPT-6.2 Astra had scored 65.7% under the benchmark's own harness. |
| 2026-11-23 | [RoboLiveMem](#robolivemem) | Paused-simulator results overstated frontier robot memory: with the world running instead of paused, the same 8 Claude and GPT models fell from 97% to 50% success (Claude Opus 5.5: 100% to 44%). |
| 2026-11-27 | [COMPASS](#compass) | Taking the frontier model out of the control loop made it usable on a real robot: the same GPT-6 Astra over the same frozen policy scored 46/60 when compiled once beforehand, 0/60 when queried every chunk. |
| 2026-11-27 | [Dex-S0](#dex-s0) | First controlled evidence that multi-finger dexterity needs a learned System 0 under the frontier model: driving the same GPT-6 Astra and Claude Opus 5.5 through Dex-S0 raised precision and tool-use success from 3% to 63%. |

<a id="leaderboards"></a>
## 📊 Leaderboards: who measured what

> Numbers are quoted from the cited source. 'measured_by' = whose run produced the number; 'source' = entry id where it is reported. Rows with different settings are NOT directly comparable; read the 'setting' column.

### RoboLab-120 (simulation, zero-shot, DROID-style arm)

| System | Model | Type | Success rate | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| AMP1 | frontier agent | frontier: agentic | **86.0%** | 2579 / 3000, 25 eps/task; leaderboard Score 93.5 | RoboLab leaderboard | [AMP1](#amp1) |
| AMP1 | frontier agent (best config) | frontier: agentic | **85.6%** | zero-shot | Apple (AMP1) | [AMP1](#amp1) |
| SOLVE + experience | GPT-6 Astra | frontier: direct | **84.5%** | 120 tasks × 5 episodes (600), no guides; first rollout without notes 79.8% | Li et al. (SOLVE) | [SOLVE](#solve) |
| Embo-Harness | GPT-6-Astra (xhigh) + VLA refinement | frontier: direct | **83.3%** | full RoboLab-120, zero-shot; Score 89.2; episodes per task not stated | Wu et al. (Embo-Harness) | [Embo-Harness](#embo-harness) |
| Astra — Agentic | GPT-6 Astra (Codex) | frontier: agentic | **74.8%** | 5 seeds/task | NVIDIA (Astranomy) | [Astranomy](#astranomy) |
| Astra — Orchestrated | GPT-6 Astra + Cosmos3-Nano-Policy | frontier over System 1 | **66.5%** | 5 seeds/task | NVIDIA (Astranomy) | [Astranomy](#astranomy) |
| Astra — Direct (EEF) | GPT-6 Astra | frontier: direct | **66.3%** | 5 seeds/task | NVIDIA (Astranomy) | [Astranomy](#astranomy) |
| SenseNova-RoboRSI | GPT-6-Astra (per Embo-Harness) | frontier: self-improving | **57.1%** | 685 / 1200, 10 eps/task; leaderboard Score 69.9 | RoboLab leaderboard | [Embo-Harness](#embo-harness) |
| Lakeside | LWM | learned System 1 | **51.0%** | 1531 / 3000, 25 eps/task; leaderboard Score 65.3; best learned policy on the board | RoboLab leaderboard | [RoboLab](#robolab) |
| Fast-RUA (SFT + LIBERO RL) | Qwen3.8-27B (post-trained on GPT-6 Astra traces) | open model: post-trained agentic | **50.8%** | held-out zero-shot, 120 tasks × 2 seeds, default layouts; SFT only 42.1%; base model + harness 20.0% (5.4% without harness, per PEAR) | RobotEra (Fast-RUA) | [Fast-RUA](#fast-rua) |
| π0.5 | VLA | learned System 1 | **49.2%** | leaderboard number cited by AMP1 | RoboLab leaderboard (via AMP1) | [AMP1](#amp1) |
| FLUX 3 Action | WAM | learned System 1 | **42.9%** | leaderboard number cited by AMP1 | RoboLab leaderboard (via AMP1) | [AMP1](#amp1) |
| InSync | Qwen3.5-4B (RL-trained) + frozen Cosmos3-Nano-Policy | frontier over System 1 | **40.8%** | vague instructions, 120 tasks × 3 trials; native Cosmos3 reasoner 28.6%; π0.5-trained planner transferred zero-shot 35.8% | Yu et al. (InSync) | [InSync](#insync) |
| Cosmos3-Nano-Policy | WAM (DROID-finetuned) | learned System 1 | **36.8%** | 5 seeds/task | NVIDIA (Astranomy) | [Astranomy](#astranomy) |
| PAT | Qwen3.8-27B (distilled from GPT-5.5) + self-bootstrapped π0.5 | frontier over System 1 | **33.3%** | default instructions, 120 tasks × 3 episodes; frozen π0.5 under same orchestrator 26.4%; 10 eps/task 32.9% vs 26.3% | Lin et al. (PAT) | [PAT](#pat-local-agent) |
| InSync | Qwen3.5-4B (RL-trained) + frozen π0.5 | frontier over System 1 | **30.3%** | vague instructions, 120 tasks × 3 trials; planner trained on 23 tasks; zero-shot Qwen3.5-4B 13.9%; GRPO 25.6% | Yu et al. (InSync) | [InSync](#insync) |
| VoLo | Claude Opus 4.6 + π0.5 | frontier over System 1 | **29.5%** | vague instructions; official number or reimplementation as reported in InSync Table 2 | as reported by Yu et al. (InSync) | [InSync](#insync) |
| π0.5 | VLA | learned System 1 | **28.0%** | 5 seeds/task | NVIDIA (Astranomy) | [Astranomy](#astranomy) |
| π0.5 | VLA | learned System 1 | **28.0%** | 336 / 1200, 10 eps/task; leaderboard Score 43.4 | RoboLab leaderboard | [RoboLab](#robolab) |
| π0.5 | VLA | learned System 1 | **23.9%** | default instructions, 120 tasks × 3 episodes | Lin et al. (PAT) | [PAT](#pat-local-agent) |
| Cosmos3-Nano-Policy | WAM | learned System 1 | **20.6%** | vague instructions, 120 tasks × 3 trials | Yu et al. (InSync) | [InSync](#insync) |
| π0.5 | VLA | learned System 1 | **17.8%** | vague instructions, 120 tasks × 3 trials | Yu et al. (InSync) | [InSync](#insync) |

> π0.5 appears twice: 49.2% (leaderboard, cited by AMP1) vs 28.0% (Astranomy's own run). That 21-point gap on one benchmark is why every row says who measured it.

### RoboDojo (simulation, 42 tasks)

| System | Model | Type | Success rate / robodojo score | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| HexaShell* | not stated on the board (README tests GPT-6.2 Astra and GPT-6 Astra) | frontier: agentic | **87.52% SR · Score 89.80** | official agent track, Avg. (w/o Open); starred for evaluation-tuned thresholds | RoboDojo leaderboard (contributed by HexaFuture) | [HexaShell](#hexashell) |
| AMP1+ (after practice) | frontier agent + memory | frontier: agentic + memory | **84.1% SR** | few-shot practice, no weight updates | Apple (AMP1) | [AMP1](#amp1) |
| KARD (RSI) | GPT-6 Astra (xhigh) | frontier: self-improving | **82.8% SR · Score 87.60** | authors' local evaluation, 54 task variants × 5 layouts (270 episodes), five-dimension mean incl. Open; predates the 14 Nov agent-track rules; median two practice episodes | KnowinAgent team (KARD) | [KARD (KnowinAgent-for-RoboDojo)](#kard) |
| Mibot-RUA* | GPT-6 Astra (per adapter PR) | frontier: self-improving | **79.33% SR · Score 83.94** | official leaderboard agent track, Avg. (w/o Open); starred: task-specific briefs, skills, experience and scene priors beyond the official Detail Description | RoboDojo leaderboard (contributed by Xiaomi Robotics) | [Mibot-RUA](#mibot-rua) |
| GR00T 2 SFT + RL + Agent | unnamed frontier coding agent (System 2) + GR00T 2 WAM | frontier over System 1 | **75.8% SR** | layout bank 0 only, 50 held-out seeds per task; per-task default executor (ASPIRE program or GR00T 2) chosen on development seeds; SFT + Agent 72.3% | NVIDIA (GR00T 2) | [GR00T 2 (Agentic)](#gr00t-2-agentic) |
| SOLVE* | not stated on the board (paper: GPT-6 Astra xhigh) | frontier: direct | **74.96125% SR · Score 79.4975** | official leaderboard agent track, Avg. (w/o Open); starred: 'Task-specific solution guides in the prompt' beyond the official Detail Description | RoboDojo leaderboard (contributed by NVIDIA) | [SOLVE](#solve) |
| SOLVE + experience | GPT-6 Astra (xhigh) | frontier: direct | **74.5% SR · Score 78.9** | official evaluation, seed 3, 2,100 episodes (50 per task); per-task rules distilled from rollouts; GPT-6.1 Sol 68.0% (2 seeds × 5 eps/task) | Li et al. (SOLVE) | [SOLVE](#solve) |
| LEAP-Harness | Claude Opus 5.5 | frontier: agentic | **73.8% SR** | 42 tasks, one seed, 10 episodes per task (420); leaderboard baselines not rerun | Fan et al. (LEAP) | [LEAP (Lean-as-Policy)](#leap-lean-as-policy) |
| Boundary-Aware Policy Learning | Claude Opus 5.5 (high) + boundary-trained π0.5 | frontier over System 1 | **69.2%** | 26 Generalization/Memory/Open-vocabulary tasks only, 10 episodes per task; Harness VLA (VPP2) 40.8% under the same subset | Fang et al. (Boundary-Aware) | [Boundary-Aware Policy Learning](#boundary-aware-policy) |
| Harness² | GPT-6 Astra (xhigh) + agent-trained skills (built by Claude Opus 5.5) | frontier: self-improving | **69.0% SR** | 8 fine-grained tasks only, 165 episodes per task (seeds 0–2); best previous per-task leaderboard result 38.5%; Astra direct control 0% | Li et al. (Harness²) | [Harness²](#harness-squared) |
| Claude Fable 5.2 | Claude Fable 5.2 (Max effort) | frontier: model launch | **64.9% avg SR** | Anthropic's internal run, same harness for all models (undisclosed); highest available effort | Anthropic | [Claude Fable 5.2 (RoboDojo Sim)](#claude-fable-5-2) |
| X-Harness (model pool, Semi-online rescue) | Claude Opus 5.5 + GPT-6 Astra + Gemini 4 Argon over WALL-OSS-1.0-lite | frontier over System 1 | **62.2%** | Pure-RGB RoboDojo, 42 tasks × 20 layouts (seed 0), five-axis macro mean; code evolved on training layouts; WALL-OSS-1.0-lite official 35.0 | Lai et al. (X-Harness) | [X-Harness](#x-harness) |
| PhysEvo | Astra (frozen) | frontier: self-improving | **62.00% SR · Score 68.14** | held-out layouts; retained task-specific deployment versions; five-dimension weighting | Tian et al. | [PhysEvo](#physevo) |
| Next-Manip | GPT-6 Astra (medium) + Simate VLA, GPT-6 Luna allocator | frontier over System 1 | **59.58% SR · Score 67.88** | 12 representative tasks only (3 per Generalization/Precision/Long-Horizon/Memory), 20 trials per task; published standalone Astra 14.83% and Simate 38.56% on the same 12 tasks | Liu et al. (Next-Manip) | [Next-Manip](#next-manip) |
| ReWeave | GPT-6.1 Sol (xhigh) controller + frozen π0.5 | frontier: self-improving | **58.25% SR · Score 63.43** | 42 tasks, held-out seeds 1–10, native step limits; harness optimized on seed 0 (≤10 rounds per task); seed harness H0 25.50% | Xu et al. (ReWeave) | [ReWeave](#reweave) |
| ManipISA | GPT-6 Astra (high) | frontier: agentic | **57.14% SR · Score 61.31** | full 42 tasks × 3 seeds; same no-privileged-input profile; weighted average; CPS $17.8981 | Ye et al. (ManipISA) | [ManipISA](#manipisa) |
| SnowBall | GPT-6 Astra (execution) + GPT-6.1 Sol (memory agent) | frontier: self-improving | **56.50% SR · Score 62.91** | full 42 tasks × 50 rounds (2,100 episodes), five-dimension equal-weight macro average; pooled 55.57%; calibrated RGB-D; library empty at each round start and shared across the 42 tasks; evaluator verdict withheld | Lou et al. (SnowBall) | [SnowBall](#snowball) |
| Agent-as-Policy* | not stated on the board | frontier: agentic | **54.88% SR · Score 62.36** | official leaderboard agent track, Avg.; starred by RoboDojo for task-specific information beyond the official Detail Description | RoboDojo leaderboard (contributed by Realworld Labs) | [AGP](#agent-as-policy) |
| UniCraft (frozen skills) | GPT-6 Astra (high effort, Codex harness) | frontier: self-improving code | **54.8% SR (115/210)** | zero-shot transfer of skills learned on other benchmarks; seed and layout 0, 42 tasks × 5 rollouts | Wang et al. (UniCraft) | [UniCraft](#unicraft) |
| ManipISA | Claude Fable 5.2 (high) | frontier: agentic | **54.76% SR · Score 61.67** | full 42 tasks × 3 seeds; CPS $11.0996 | Ye et al. (ManipISA) | [ManipISA](#manipisa) |
| Direct (EEF) | Claude Fable 5.2 (high) | frontier: direct | **53.33% SR · Score 55.67** | authors' local run, all scored episodes (seeds per task not stated); Long-Horizon 0.00%; CPS $5.0978 | Ye et al. (ManipISA) | [ManipISA](#manipisa) |
| AoG | GPT-6 Astra (xhigh) + frozen VPP2 WAM | frontier over System 1 | **50.57% SR · Score 57.26** | 42 tasks × 50 eps; harness frozen after 5 self-improvement rounds; world keeps running while the agent reasons | Cui et al. (AoG) | [Agent on Guard (AoG)](#agent-on-guard) |
| InteractVLA | VL agent + steerable VLA | frontier over System 1 | **48.62%** | with recursive self-improvement | Zhao et al. | [InteractVLA](#interactvla) |
| SEEK (10 attempts) | GPT-6 Astra (xhigh) | frontier: self-improving | **48.0% SR · Score 54.4** | 42 tasks, 50 evaluation episodes per task after 10 evolution attempts; no carryover 19.7% SR · 27.0 | Guan et al. (SEEK) | [SEEK](#seek) |
| GR00T 2 SFT + RL (standalone) | world action model | learned System 1 | **40.8% SR** | layout bank 0, same protocol as the agentic rows; SFT alone 35.2% (official three-bank 35.5%) | NVIDIA (GR00T 2) | [GR00T 2 (Agentic)](#gr00t-2-agentic) |
| Claude Opus 5.5 | Claude Opus 5.5 (Max effort) | frontier: model launch | **39.4% avg SR** | Anthropic's internal run, same harness for all models (undisclosed); highest available effort | Anthropic | [Claude Fable 5.2 (RoboDojo Sim)](#claude-fable-5-2) |
| SCAR (failure restart) | strategy agent (model not named in sim) | frontier: agentic | **36.12% macro SR** | 54 task configurations, seeds 0–2; before failure restart 34.37% | Rao et al. (SCAR) | [SCAR](#scar) |
| Gemini 4 Argon | Gemini 4 Argon (High effort) | frontier: model launch | **34.2% avg SR** | Anthropic's internal run, same harness for all models (undisclosed); highest available effort | Anthropic | [Claude Fable 5.2 (RoboDojo Sim)](#claude-fable-5-2) |
| ManipISA | DeepSeek Flash (high) | open model: agentic | **32.65% SR · Score 39.18** | full 42 tasks × 10 seeds (438 attempts incl. 18 reruns); RGB + calibration + robot state, no depth, hidden poses or verifier feedback; weighted average; CPS $0.4592; RoboProbe direct DeepSeek Flash 1.92% | Ye et al. (ManipISA) | [ManipISA](#manipisa) |
| VPP2 (standalone) | world action model | learned System 1 | **32.26% SR · Score 39.26** | same protocol, AoG's baseline table | Cui et al. (AoG) | [Agent on Guard (AoG)](#agent-on-guard) |
| GPT-6 Astra | GPT-6 Astra (Max effort) | frontier: model launch | **29.8% avg SR** | Anthropic's internal run, same harness for all models (undisclosed); highest available effort | Anthropic | [Claude Fable 5.2 (RoboDojo Sim)](#claude-fable-5-2) |
| X-Harness (Offline) | Claude Opus 5.5 over π0.5 | frontier over System 1 | **28.1%** | 42 tasks, 2D detections only, 8 evolution rounds, 0 test-time VLM calls; π0.5 official 6.9 / rerun 9.6 | Lai et al. (X-Harness) | [X-Harness](#x-harness) |
| AMP1 (zero-shot) | frontier agent | frontier: agentic | **26.4% SR** | zero-shot | Apple (AMP1) | [AMP1](#amp1) |
| ManipISA | Qwen3.8-Flash-Next (xhigh, open) | open model: agentic | **24.60% SR · Score 29.80** | full 42 tasks × 3 seeds; CPS $0.6509; uni-robot-agent with same model 25.00% (published) | Ye et al. (ManipISA) | [ManipISA](#manipisa) |
| LLM as policy | GPT-6 Astra | frontier: direct | **22.48% SR · Score 28.97** | official 50 eps/task | Zhang et al. | [LLM as Policy on RoboDojo](#robodojo-astra) |
| LLM as policy | DeepSeek-Flash | frontier: direct | **1.92% SR** | 10 eps/task | Zhang et al. | [LLM as Policy on RoboDojo](#robodojo-astra) |
| LLM as policy | GPT-5.5 | frontier: direct | **0.88% SR** | official 50 eps/task | Zhang et al. | [LLM as Policy on RoboDojo](#robodojo-astra) |
| JustRUA | GPT-6 Astra | frontier: agentic (lean harness) | **Score 50.3** | no learned policy / self-improvement / task tuning; official L3 harness = 29.7 | Wang et al. | [JustRUA](#justrua) |
| uni-robot-agent | Qwen3.8-Flash-Next (open) | open model: agentic | **Score 31.39** | no privileged inputs | Yuan et al. | [uni-robot-agent](#democratizing-rua) |

> On the official leaderboard's agent track, HexaFuture's HexaShell* leads at Avg. (w/o Open) 89.80 / 87.52% (added 2026-11-30), ahead of Xiaomi Robotics' Mibot-RUA* (GPT-6 Astra) at 83.94 / 79.33%; RoboDojo stars both for evaluation-tuned or task-specific information beyond the agent-track rules. The Astra direct-policy entry ranked above all 40 public policies at the time. See Critiques for leaderboard entries that did not survive retesting.

### LIBERO-PRO (perturbed LIBERO)

| System | Model | Type | Success rate | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| ASPIRE | Claude Opus 5.5 | frontier: self-improving code | **99%** | all 80 tasks; with skill learning | NVIDIA GEAR | [ASPIRE](#aspire) |
| AMP1 | frontier agent | frontier: agentic | **95.2%** | zero-shot via CaP-Gym (project page) | Apple (AMP1) | [AMP1](#amp1) |
| OpenRUA | Claude Code + Opus 5 | frontier: agentic | **87.0%** | zero-shot | Chu et al. | [OpenRUA](#openrua) |
| RACaP | GPT-5.6 ReAct | frontier: agentic | **45.0%** | zero-shot | Li et al. | [RACaP](#racap) |
| PEAR / RURL | open 27B, RL in sim | open model: direct | **57.4%** | new task in familiar scene (π0.5: 0.75%) | Tang et al. | [PEAR / RURL](#pear-rurl) |
| UniCraft | GPT-6 Astra (high effort, Codex harness) | frontier: self-improving code | **86.00%** | pooled unseen scenarios and tasks after 3 learning epochs (X-VLA 96.00 in the same table) | Wang et al. (UniCraft) | [UniCraft](#unicraft) |
| ScaleVLA | DeepSeek-V4.1-Flash 552B (frozen) + action DiT | VLA with frontier backbone | **45.1%** | mean of three perturbation settings, 500 episodes per setting; smaller backbones at most 31.3% | Yu et al. (ScaleVLA) | [ScaleVLA](#scalevla) |
| SCOPE | GLM-5.3-Flash | frontier: self-improving code | **80.66%** | 6 Object/Goal/Spatial Pos & Task settings, mean of 3 runs | Shu et al. (SCOPE) | [SCOPE](#scope-program-edits) |
| SPARK | Qwen3.8-27B (4-bit, open) | open model: agentic | **75.1%** | 6 Object/Goal/Spatial Pos & Task settings, 50 eps/task, no practice; benchmark success check read to trigger retries (67.5% without) | Grant et al. (SPARK) | [SPARK](#spark-bt) |
| Recursia (frozen stack) | coding agent (not specified for sim) | frontier: self-improving code | **28.4% Pos · 53.4% Task** | LIBERO-Pro Long only, 10 tasks × 50 seeds per axis, zero-shot transfer | Chen et al. (Recursia) | [Recursia](#recursia) |
| Real2Worlds2Real (136-skill library) | GPT-6 Astra | frontier: self-improving code | **82.2%** | LIBERO-Pro Long only, 20 tasks (10 position, 10 task perturbation) × 50 held-out initial states; 52.9% with no skills; mean over all candidate programs 69.1% | Gu et al. (Real2Worlds2Real) | [Real2Worlds2Real](#real2worlds2real) |
| X-Harness (Offline) | Claude Opus 5.5 over π0.5 | frontier over System 1 | **95.4%** | 40 tasks × 4 shifts pooled; code evolved on training initial states; π0.5 rerun 58.6 | Lai et al. (X-Harness) | [X-Harness](#x-harness) |
| RegHarness | DeepSeek-Flash (run time); skills refined by Claude Opus 5.5 | frontier: self-improving code | **87.8% (158/180)** | 60 Object/Goal/Spatial tasks × initial states 0–2; state 0 used for development; task check read during execution | Liu et al. (RegHarness) | [RegHarness](#regharness) |
| RATs (rerun) | DeepSeek-Flash | frontier: agentic | **39.4% (71/180)** | same 180 paired trials as RegHarness | Liu et al. (RegHarness) | [RegHarness](#regharness) |
| RoboEvo² (hybrid) | GPT-6 Astra coding agent + agent-trained π0.5 | frontier: self-improving | **90.5%** | all 8 settings, 100 eps each on unseen initial states, after co-evolution; standalone policy 84.1% | Liu et al. (RoboEvo²) | [RoboEvo²](#roboevo2) |
| MARGIN | Claude Opus 5.5 | frontier: self-improving code | **98.2%** | all 80 tasks, eight-category mean (six-category 99.1%); ASPIRE incumbents plus margin-refined programs; authors' ASPIRE reproduction 98.175% on 4,000 held-out episodes | Duan et al. (MARGIN) | [MARGIN](#margin) |
| ReWeave | GPT-6 Astra (low) controller + frozen π0.5; harness optimized by GPT-6.1 Sol | frontier: self-improving | **98.75%** | 80 tasks, held-out seeds 1–10; harness optimized on seed 0 (≤10 rounds per task); seed harness H0 89.00% | Xu et al. (ReWeave) | [ReWeave](#reweave) |
| Skeptic | Qwen3.8-27B (open, FP8) | frontier: self-improving | **78.3%** | all 80 tasks, held-out seeds (50 per task), mean of 2 campaigns; ASPIRE with the same model 63.4% | Sun et al. (Skeptic) | [Skeptic](#skeptic) |
| MFM-VLA | GPT-6 Astra + fine-tuned π0.5 | frontier over System 1 | **69.8%** | full LIBERO-PRO, 8,000 episodes (50 inits per task); base π0.5 54.9%; with Code Policy extension 84.4%; zero-shot GPT-6 Astra 3.5% | Zheng et al. (MFM-VLA) | [MFM-VLA](#mfm-vla) |
| PCW | Qwen3.8-Flash (open) | open model: self-improving code | **89.4%** | 80 tasks, 50 held-out seeds per task, with self-improvement; ASPIRE with the same model 63.8% (authors' run) | Wang et al. (PCW) | [Predictive Code Worlds (PCW)](#predictive-code-worlds) |
| LEAP (one replan) | Claude Opus 5.5 | frontier: agentic | **95.0%** | 200 instances: 4 swap suites × 10 tasks × seeds 0–4; same model acting directly 48.0% | Fan et al. (LEAP) | [LEAP (Lean-as-Policy)](#leap-lean-as-policy) |
| STAGE | GPT-6 Astra (low) + frozen RLinf π0.5 + CaP | frontier over System 1 | **80.00%** | Long Task + Long Swap only, 10 tasks × 5 seeds each; reproduced RPent-Hybrid with the same VLM and VLA 54.00% | Sun et al. (STAGE) | [STAGE](#stage-vla-cap) |
| CaAP | DeepSeek-V4.1-Flash-1017 | frontier: self-improving code | **73.1%** | 60 tasks × 50 seeds, ever-success; frozen program after 15 online adaptation trials (~34 rollouts/task); zero-shot 53.9% ever / 49.6% final | Huang et al. (CaAP) | [CaAP](#caap) |
| ASPIRE (reproduction) | DeepSeek-V4.1-Flash-1017 | frontier: self-improving code | **45.2%** | same 60 tasks, ever-success, ~34-rollout cap | Huang et al. (CaAP) | [CaAP](#caap) |
| CARE-VLA | GPT-5.5 (Codex CLI, medium) + frozen π_RLinf | frontier over System 1 | **80.3%** | all 8 suites × 10 tasks × 10 seeds (800 episodes); read-only step-level bank from 80 reference episodes on non-evaluation seeds | Wang et al. (CARE-VLA) | [CARE-VLA](#care-vla) |
| Harness VLA (Codex) | Codex planner (GPT-5.5, medium per CARE-VLA) + frozen π_RLinf | frontier over System 1 | **72.1%** | all 8 suites, 10 tasks × 10 seeds; published number cited by CARE-VLA | Zhang et al. (Harness VLA), cited by CARE-VLA | [CARE-VLA](#care-vla) |
| Harness VLA (Claude Code) | Claude Code planner (model not stated) + frozen π_RLinf | frontier over System 1 | **82.4%** | all 8 suites, 10 tasks × 10 seeds; published number cited by CARE-VLA | Zhang et al. (Harness VLA), cited by CARE-VLA | [CARE-VLA](#care-vla) |
| π_RLinf (standalone) | VLA | learned System 1 | **50.0%** | all 8 suites; published number cited by CARE-VLA | Zhang et al. (Harness VLA), cited by CARE-VLA | [CARE-VLA](#care-vla) |
| InSync | Qwen3.5-4B (RL-trained on RoboLab) + frozen LIBERO π0.5 | frontier over System 1 | **27.9%** | Task + Position perturbations, 80 tasks × 10 initial states, zero-shot transfer from RoboLab; π0.5 alone 25.4% | Yu et al. (InSync) | [InSync](#insync) |
| π0.5 | VLA (LIBERO fine-tuned) | learned System 1 | **25.4%** | Task + Position perturbations, 80 tasks × 10 initial states | Yu et al. (InSync) | [InSync](#insync) |

> Papers use different LIBERO-PRO conditions and subsets. Treat as indicative, not a single leaderboard.

### AA-Robotics (real 6-axis arm, 8 tasks, human-graded)

| System | Model | Type | Score / 100 | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| Codex | GPT-6 Astra | frontier: agentic | **69.4** | high effort | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| Codex | GPT-6.1 Sol | frontier: agentic | **64.6** | high effort | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| Antigravity + Robotics plugin | Gemini 4 Hydrogen | frontier: agentic | **58** | not stated | Google (launch post; not yet on AA's own page) | [Gemini 4 Hydrogen](#gemini-4-hydrogen) |
| Antigravity | Gemini 4 Argon | frontier: agentic | **55.3** | high effort | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| Claude Code | Claude Opus 5.5 | frontier: agentic | **48.8** | high effort | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| Claude Code | Claude Fable 5.1 | frontier: agentic | **46.3** | high effort | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| not stated | GPT-6.2 Astra | frontier: agentic | **79** | not stated (AA's 2026-11-17 article; not yet on the AA-Robotics page) | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| not stated | GPT-6.2 Sol | frontier: agentic | **78** | not stated (AA's 2026-11-17 article; not yet on the AA-Robotics page) | Artificial Analysis | [AA-Robotics](#aa-robotics) |
| not stated | Claude Fable 5.2 | frontier: agentic | **75** | not stated (AA's 2026-11-17 article; not yet on the AA-Robotics page) | Artificial Analysis | [AA-Robotics](#aa-robotics) |

> Independent third party, but no VLA baseline. AA's 2026-11-17 article puts GPT-6.2 Astra (79) on top, ahead of GPT-6.2 Sol (78) and Claude Fable 5.2 (75); those three scores give no harness or effort and are not yet on the AA-Robotics page.

### RoboDojo-RC Tier 1 (real bimanual YAM, 6 tasks × 20 trials, human-graded)

| System | Model | Type | Mean progress score | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| Codex | GPT-6.2 Astra (ultrafast) | frontier: agentic | **97.3%** | Codex harness (self-written tools, several moves per turn), no call cap, 20-min limit · $9.46 (estimate) · 5.6 min | Robocurve | [Astra on Codex (Robocurve)](#codex-vs-inspect-robots) |
| Antigravity | Gemini 4 Neon (high) | frontier: agentic | **89.7%** | coding agent, no call cap, 60-min limit · $5.46 (estimate) · 37.5 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Claude Code | Claude Fable 5.2 (high, fast) | frontier: agentic | **89.0%** | coding agent, no call cap, 20-min limit · $12.08 (recorded) · 9.7 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Waddle-1 | undisclosed cloud LLMs + local policies | frontier over System 1 | **81.4%** | full system, no call cap, 10-min limit · $2.46 · 7.4 min | Robocurve | [Waddle-1](#waddle-1) |
| Inspect Robots agent | GPT-6.2 Astra (high, ultrafast) | frontier: direct | **65.7%** | 40 calls · $10.51 · 2.7 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Dream-1 (Dream Labs) | world action model (hosted API) | learned System 1 | **59.5%** | 3,600 steps · $0.15 · 1.5 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Claude Fable 5.2 (high, fast) | frontier: direct | **57.5%** | 40 calls · $5.93 · 4.5 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Gemini 4 Carbon (high) | frontier: direct | **54.5%** | 40 calls · $2.16 · 32.1 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Gemini 4 Argon (high, priority) | frontier: direct | **48.2%** | 40 calls · $2.34 · 20.5 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | GPT-6 Astra (high, fast) | frontier: direct | **42.5%** | 40 calls · $3.48 · 4.0 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | GPT-6.1 Sol (high, fast) | frontier: direct | **41.7%** | 40 calls · $2.15 · 4.0 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Claude Opus 5.5 (high, fast) | frontier: direct | **38.2%** | 40 calls · $2.23 · 3.1 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | GPT-6 Astra (medium) | frontier: direct | **36.7%** | 40 calls · $1.14 · 4.2 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Gemini 3.8 Flash (high) | frontier: direct | **36.2%** | 40 calls · $0.66 · 7.2 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | Claude Opus 5.5 (medium) | frontier: direct | **36.0%** | 40 calls · $0.90 · 4.5 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | GPT-6 Sol (high, fast) | frontier: direct | **22.0%** | 40 calls · $0.95 · 3.7 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| MolmoAct2 | open VLA | learned System 1 | **19.5%** | 3,600 steps · $0.07 (GPU rental) · 0.8 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Inspect Robots agent | GPT-5.6 Sol (high, fast) | frontier: direct | **14.9%** | 40 calls · $1.77 · 3.6 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| GR00T N1.7 | open VLA | learned System 1 | **9.5%** | 3,600 steps · $0.05 (GPU rental) · 0.9 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |
| Poke-Aurora (PokeBot) | world action model (hosted inference) | learned System 1 | **60.6%** | 10-min limit · $0.00 (hosted inference, free of charge) · 3.6 min | Robocurve | [RoboDojo-RC Tier 1](#robodojo-rc-tier1) |

> Frontier LLMs, coding agents, a full agent system and learned VLAs/WAMs on one rig, all measured by Robocurve. Setting = call or step cap · cost per attempt · wall-clock per attempt. Graders were not blinded. Caps are not like-for-like: plain LLMs get 40 calls, while coding agents (Codex, Claude Code, Antigravity) and Waddle-1 run with no call cap under 20-, 60- and 10-minute limits. Harness matters: the same GPT-6.2 Astra scores 97.3% through Codex vs 65.7% through Robocurve's 40-call Inspect Robots harness; all three coding agents (89.0–97.3%) top Waddle-1 (81.4%). PokeBot's Poke-Aurora world action model (60.6%, 10-min limit) is now the best learned System 1 on the board, just above Dream-1 (59.5%) and below GPT-6.2 Astra on the 40-call harness (65.7%). Robocurve is retiring RoboDojo from future evaluations.

### LIBERO-10 (direct EEF control via tool calls)

| System | Model | Type | Success rate | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| direct EEF | GPT-6 Astra | frontier: direct | **44%** | best effort level | Espinola et al. | [Frontier models on LIBERO-10](#libero10-frontier) |
| direct EEF | Gemini-4 Argon | frontier: direct | **43%** | best effort level | Espinola et al. | [Frontier models on LIBERO-10](#libero10-frontier) |

> 6 models × 3 effort levels, 1,800 episodes total; only the top two are quoted in the abstract.

### Real-world head-to-heads

| System | Model | Type | Successes / trials | Setting | Measured by | Source |
|---|---|---|---|---|---|---|
| AMP1 | Claude Opus 5.5 (main) | frontier: agentic | **104 / 108** | 12 tasks × 3 robots | Apple (AMP1) | [AMP1](#amp1) |
| FLUX 3 Action | WAM | learned System 1 | **49 / 108** | same tasks | Apple (AMP1) | [AMP1](#amp1) |
| π0.5 | VLA | learned System 1 | **30 / 108** | same tasks | Apple (AMP1) | [AMP1](#amp1) |
| ACE-CaP-0 (frozen programs) | coding agent at dev time only | frontier-developed code | **221 / 240** | 8 tasks; no model in loop at runtime | ACE-CaP Team | [ACE-CaP-0](#ace-cap-0) |
| Reins | GPT-6.1 Sol | frontier: agentic | **88% of episodes** | 5 long-horizon dual-arm tasks | Ye et al. | [Reins](#reins) |
| PEAR / RURL | open 27B, RL in sim | open model: direct | **60% of trials** | real dual-arm; base model 0% | Tang et al. | [PEAR / RURL](#pear-rurl) |
| Inspect Robots agent | GPT-6 Astra | frontier: agentic | **19 / 20 bowl · 2 / 20 puzzle** | bimanual YAM; unblinded graders | Robocurve | [Robocurve Astra eval](#robocurve-astra) |
| GTA-2 | Gemini 3.1 Pro | frontier: agentic | **73.9% avg** | 14 tasks, zero-shot; vs π0.5 + CaP baselines (best baseline 31.4 pp lower) | Seker et al. | [GTA-2](#gta-2) |
| ForceHarness | GPT-6 Astra | frontier: agentic | **54 / 60** | Franka FR3, 6 contact tasks × 10; operator-judged | Sun et al. | [ForceHarness](#forceharness) |
| ForceHarness | GPT-6.1 Sol | frontier: agentic | **47 / 60** | same tasks | Sun et al. | [ForceHarness](#forceharness) |
| Same harness, no force | GPT-6 Astra | frontier: agentic | **2 / 60** | same tasks | Sun et al. | [ForceHarness](#forceharness) |
| LEXP | GPT-6 Astra | frontier: direct + experience | **23 / 36** | bimanual YAM, 12 tasks × 3; human-annotated; vanilla Astra 2 / 36 | Zeng et al. | [LEXP](#lexp) |
| RoC | frontier agent over FastWAM | frontier over System 1 | **73.3% avg** | SO-ARM101, 3 tasks × 10; FastWAM alone 30.0% | Cen et al. | [RoC](#reasoning-on-call) |
| SCOPE (frozen programs) | GLM-5.3-Flash | frontier: self-improving code | **40 / 60** | Quanta X2, 3 tasks × 20 held-out placements; ASPIRE 24 / 60 | Shu et al. (SCOPE) | [SCOPE](#scope-program-edits) |
| HuGo | gpt-5.4 over frozen whole-body policy | frontier over System 1 | **93.3% PBT · 66.7% LBX** | Unitree G1, best policy per task, zero-shot sim-to-real, 15 trials each | Choi et al. (HuGo) | [HuGo](#hugo) |
| Embo-Harness | GPT-6-Astra | frontier: direct | **15/20** | Franka FR3, 4 tasks x 5 zero-shot trials (block stacking 5/5, fruit packing 5/5, dish washing 2/5, flower arranging 3/5); paper's baseline harness 7/20 | Wu et al. (Embo-Harness) | [Embo-Harness](#embo-harness) |
| Contact Harness | GPT-6 Astra (high) | frontier: direct | **136/150 (90.7%)** | Rokae arm, connector insertion, 15 connector types x 10 trials, full insertion to mechanical limit, zero-shot | Shan et al. (Contact Harness) | [Contact Harness](#contact-harness) |
| TRIP + π0.5 | GPT-6.1-sol (medium) + Qwen3.5-9B tripwire VLM | frontier over System 1 | **25/40** | xArm 7, mug + towel hanging, 10 setups each, 'block' and 'move target' human disturbances; turn-based agentic harness 5/40, π0.5 alone 1/40; contact = failure | Chen et al. (TRIP) | [TRIP (Tripwire)](#trip-tripwire) |
| Embodied-Harness | GPT-6 Astra | frontier: direct + self-improving harness | **96.7% avg** | Piper arm, 3 tasks × 10 episodes; π0.5 40.0% on same tasks | Fan et al. (Embodied-Harness) | [Embodied-Harness](#embodied-harness) |
| EvoTER (real-world evolved) | gpt-6.1-sol over frozen π0.5-based policy + Tether | frontier over System 1 | **4/5 · 5/5 · 5/5** | Franka, table setting · drawer storage · two-cup hanging, 5 trials each; direct transfer of sim library 1/5 each | Zhou et al. (EvoTER) | [EvoTER](#evoter) |
| DualManip | GPT-5.6 Terra + shape-adaptive correspondence net | frontier over System 1 | **53.3%** | KUKA iiwa, 3 general tasks under continuous scene change, 15 trials each (CLEA agentic VLM replanning 0.0%, ReKep 28.9%) | Li et al. | [DualManip](#dualmanip) |
| RegHarness | DeepSeek-Flash | frontier: self-improving code | **28 / 45** | Kinova Gen3, 3 tasks × 15; RATs 21 / 45; difference not significant | Liu et al. (RegHarness) | [RegHarness](#regharness) |
| RoboEvo² (hybrid) | GPT-6 Astra harness + agent-trained π0.5 | frontier: self-improving | **95.0%** | Unitree G1-D, 4 tasks × 10; standalone policy (120 auto-collected demos) 85.0% vs π0.5 on 200 teleop demos 80.0% | Liu et al. (RoboEvo²) | [RoboEvo²](#roboevo2) |
| Next-Manip | GPT-6 Astra (medium) + fine-tuned π0.5 | frontier over System 1 | **77.50%** | xArm7, 4 tasks × 20 trials, operator labels; average success rate | Liu et al. (Next-Manip) | [Next-Manip](#next-manip) |
| π0.5 (policy only) | VLA | learned System 1 | **28.75%** | same tasks and layouts as Next-Manip | Liu et al. (Next-Manip) | [Next-Manip](#next-manip) |
| GPT-6-Astra agent (100% control) | GPT-6 Astra | frontier: direct | **89.3%** | AgileX Piper, 3 tasks × 50 trials (average success) | Li et al. (JiL) | [JiL (Judgment-in-the-Loop)](#jil-wam-calibration) |
| JiL System 1 & 2 | GPT-6 Astra over Fast-WAM (30% agent calls) | frontier over System 1 | **82.0%** | same tasks; 86.0% over LingBot-VA | Li et al. (JiL) | [JiL (Judgment-in-the-Loop)](#jil-wam-calibration) |
| Fast-WAM (base) | WAM | learned System 1 | **44.0%** | same tasks; LingBot-VA base 50.7% | Li et al. (JiL) | [JiL (Judgment-in-the-Loop)](#jil-wam-calibration) |
| SOLVE | GPT-6 Astra | frontier: direct | **75 / 85** | UR12e, 16 zero-shot tasks, 5 episodes per task (10 for shirt folding) | Li et al. (SOLVE) | [SOLVE](#solve) |
| SEEK (5 attempts) | GPT-6 Astra (xhigh) | frontier: self-improving | **83.3 avg score** | Franka Panda, 4 tasks × 10 unseen episodes, operator-scored 0–100; GPT-6 Astra acting directly 66.9 | Guan et al. (SEEK) | [SEEK](#seek) |
| RESET (frozen code) | Claude Opus 5.5 (Claude Code) at practice time only | frontier: self-improving | **223 / 280** | 4 robots, 10 trials per task; fixed-base 210 / 240; Unitree G1 13 / 40; no runtime LLM calls | Sun et al. (RESET) | [RESET](#reset-one-demo) |
| MFM-VLA | GPT-6 Astra + fine-tuned π0.5 | frontier over System 1 | **31.7% multi-stage · 54.4% atomic** | 11 glassware tasks, 20 trials per setting; base π0.5 0.8% / 15.3% | Zheng et al. (MFM-VLA) | [MFM-VLA](#mfm-vla) |
| COMPASS | GPT-6 Astra (compiled once) + frozen XR1 / π0.5 | frontier over System 1 | **46 / 60** | 4 bimanual ARX X5 tasks × 15 layouts, 1 trial each; base policy 4 / 60; same GPT-6 Astra queried online every chunk 0 / 60 | Han et al. (COMPASS) | [COMPASS](#compass) |
| Fast-RUA | Qwen3.8-27B (post-trained) | open model: post-trained agentic | **35 / 50** | Franka Research 3, 5 unseen tasks × 10 trials, zero-shot sim-to-real; untuned Qwen3.8-27B with same harness 9 / 50; no VLA baseline | RobotEra (Fast-RUA) | [Fast-RUA](#fast-rua) |
| SnowBall | GPT-6 Astra (high) | frontier: self-improving | **30 / 40** | Franka Research 3, 4 tasks × 10 trials, library starts empty per task; Native Codex with same model 17 / 40; DROID π0.5 21 / 80 and π0 18 / 80 (20 trials per task) | Lou et al. (SnowBall) | [SnowBall](#snowball) |
| CARE-VLA | GPT-5.5 (Codex CLI, xhigh) + fine-tuned π0.5 | frontier over System 1 | **51 / 60** | Franka Research 3, 3 pick-and-place tasks × 20 trials; Harness VLA (Codex) 44 / 60; fine-tuned π0.5 alone 32 / 60 | Wang et al. (CARE-VLA) | [CARE-VLA](#care-vla) |
| PAT | Qwen3.8-27B (distilled from GPT-5.5) + self-bootstrapped π0.5 | frontier over System 1 | **55.0%** | right arm of dual-arm UR3, 3 cube pick-and-place tasks × 20 episodes, operator-judged, blind random order; PAT with frozen π0.5 33.3% | Lin et al. (PAT) | [PAT](#pat-local-agent) |
| Agentic TTPO | GPT-6.2 Astra (training-time search only) → π0.5 | frontier: self-improving | **20 / 30** | NexArm, 6 tasks, 30 matched initial arrangements, operator-judged, no agent at deployment; continued SFT 4 / 30 | Yuan et al. (Agentic Hill Climbing) | [Agentic Hill Climbing (Agentic TTPO)](#agentic-hill-climbing) |

### ⏱️ The speed gap (the open problem)

| System | Rate / latency | Cost | Source |
|---|---|---|---|
| Helix System 1 | 200 Hz | onboard | [Helix](#helix) |
| GR00T N1 action module | ≈120 Hz | onboard | [GR00T N1](#gr00t-n1) |
| Fast-in-Slow | 117.7 Hz | onboard | [Fast-in-Slow](#fast-in-slow) |
| DASH System 1 | 20 Hz, independent of 0.8B–8B backbone | onboard | [DASH](#dash) |
| π0.5 | 46.96 ms / call | — | [Astranomy](#astranomy) |
| Cosmos3-Nano-Policy | 713.76 ms / call | — | [Astranomy](#astranomy) |
| Claude models (non-reasoning) | ≈0.2–0.4 Hz | — | [Claude on robotics](#anthropic-robotics) |
| GPT-6 Astra — Direct | 18.56 s / call | $1.96 / episode | [Astranomy](#astranomy) |
| GPT-6 Astra — Orchestrated | 11.50 s / 2.74 s (as listed) | $17.72 / episode | [Astranomy](#astranomy) |
| GPT-6 Astra — Agentic | 13.37 s | $36.40 / episode | [Astranomy](#astranomy) |
| GPT-6 Astra (Robocurve bowl) | ≈2.5 min / run | $0.94 / run | [Robocurve Astra eval](#robocurve-astra) |
| AA-Robotics agents | ≈30 min / task (human ≈20 s) | ≈10× human hourly wage | [AA-Robotics](#aa-robotics) |
| RACaP distilled (Qwen3-VL-8B) | 13.2× faster per decision than GPT-5.6 teacher | — | [RACaP](#racap) |
| ACE-CaP-0 frozen programs | 0.97–2.27 min / task, zero model calls | dev-time only | [ACE-CaP-0](#ace-cap-0) |
| H2E distilled VLA | 3.7× faster than agent + VLA | zero LLM tokens | [H2E](#h2e) |
| GPT-6 Astra direct control | median 31.9 s per decision (π0.5: 0.11 s) | API | [AgentRoboCritic](#agentrobocritic) |

<a id="at-a-glance"></a>
## 🗂️ At a glance: what sits below the frontier model?

| Work | Date | Frontier model | Role | Below it | Eval | Judged by |
|---|---|---|---|---|---|---|
| [Fast-RUA](#fast-rua) | 2026-12-03 | GPT-6 Astra (teacher), Qwen3.8-27B (SFT + RL), Qwen3.5-4B / Qwen3.5-9B (SFT, scale study) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | simulator terminal verdicts (LIBERO, RoboLab-120, RoboDojo); real-world success judging not described |
| [ManipISA](#manipisa) | 2026-12-03 | DeepSeek Flash (high), Qwen3.8-Flash-Next (xhigh), GPT-6 Astra (high), Claude Fable 5.2 (high) | agentic / code | analytic (IK / waypoints / scripted) | sim | benchmark evaluators (RoboDojo, RoboTwin 2.0, RoboCasa365); no task-verifier feedback to the agent |
| [SnowBall](#snowball) | 2026-12-03 | GPT-6 Astra (execution VLM, high reasoning on Franka), GPT-6.1 Sol (memory agent, simulation profile) | self-improving | analytic (IK / waypoints / scripted) | sim+real | RoboDojo native evaluator (first terminal verdict; withheld from both models and the library); real-world task success criteria on Franka (judge not stated) |
| [CARE-VLA](#care-vla) | 2026-12-03 | GPT-5.5 via Codex CLI (medium on LIBERO-Pro, xhigh on RoboTwin C2R and real robot) | orchestrator | frozen learned policy | sim+real | benchmark checkers; real-robot judging not described |
| [ADLIB](#adlib) | 2026-12-03 | Claude Opus 5.5 (language agent, Claude Code, high effort), GPT-6 Luna (decision model, via OpenAI Decisions API) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | environment-side physical success conditions in MuJoCo (real time, no pause); real robot: one recorded episode per scene, no success rate |
| [PAT](#pat-local-agent) | 2026-12-03 | GPT-5.5 (teacher orchestrator), Qwen3.8-27B (distilled local orchestrator; also zero-shot success judge) | orchestrator | trained by the agent | sim+real | benchmark success checks (Isaac Sim, MuJoCo, SAPIEN); episode selection by simulator or zero-shot Qwen3.8-27B; real robot: human operator, systems run in random order with operator blind to which |
| [Agentic Hill Climbing (Agentic TTPO)](#agentic-hill-climbing) | 2026-12-03 | GPT-6.1 Sol (main simulation results), GPT-6.2 Astra (real robot), Claude Fable 5.2, Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, GPT-6.2 Sol, GPT-6.1 Terra | self-improving | trained by the agent | sim+real | native benchmark success criteria for reported results (rubric agreed with them on all 7,000 validation rollouts); real robot: human operator |
| [Agentic Data Curation](#agentic-data-curation) | 2026-12-03 | Claude Opus 5.5 | self-improving | trained by the agent | sim+real | simulator success on held-out scenes (200 per single task, 50 per task in multi-task suites); agent sees only the success rate of at most 3 (5 for multi-task) held-out submissions; real robot: 20 trials per task (judge not stated) |
| [3DWorld-Nav (World as Interface)](#world-as-interface) | 2026-12-03 | GPT-6.1-Sol (low reasoning, Codex), GPT-6.1-Terra (Codex), Kimi 3.1 Pro (Kimi Code), Qwen3.8-27B | agentic / code | analytic (IK / waypoints / scripted) | sim | standard benchmark metrics in Habitat (SR/SPL/NE/nDTW, GOAT subtask/episode success, HM-EQA exact answer accuracy) under a 500-second wall-clock limit per task that counts model latency |
| [ANCHOR](#anchor) | 2026-12-02 | Qwen3.8-27B (R2R-CE), Claude Opus 5.5 (OmniGibson), Gemma 4-26B-A4B (backbone sensitivity) | agentic / code | analytic (IK / waypoints / scripted) | sim | R2R-CE standard metrics in Habitat-sim (success = stop within 3.0 m); official BEHAVIOR partial-completion q-score (fraction of BDDL goal predicates satisfied) in OmniGibson |
| [StageCraft](#stagecraft) | 2026-12-02 | GPT-6 Astra (high reasoning effort) | agentic / code | analytic (IK / waypoints / scripted) | sim | native RoboDojo evaluator (success and 0-100 terminal score); the per-segment pre-execution review is an agent self-review |
| [KARD (KnowinAgent-for-RoboDojo)](#kard) | 2026-12-01 | GPT-6 Astra (xhigh), Qwen3.8-Flash-Next (open-weight comparison) | self-improving | analytic (IK / waypoints / scripted) | sim+real | authors' local evaluation with RoboDojo progress scores (not an official leaderboard submission) |
| [WASD](#wasd) | 2026-12-01 | GPT-6 (high reasoning), Gemini 3.1 Flash (real-robot image edits) | orchestrator | frozen learned policy | sim+real | LIBERO checker (sim); real outcomes judged from final camera frames without the method label |
| [TouchMem](#touchmem) | 2026-12-01 | GPT-6 Astra (xhigh), Claude Code (skill extraction) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | ground-truth task evaluators hidden from the agent (sim); real judge not stated |
| [SCAR](#scar) | 2026-12-01 | GPT-6 Astra (real robot) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | native RoboDojo task checker (sim); real judge not stated |
| [GigaEvo-Robotics](#gigaevo-robotics) | 2026-12-01 | GPT-6 Astra (high; recorded BEHAVIOR radio run), Claude Opus 5.5 (medium; radio reference profile), coding-agent model for other campaigns not stated | self-improving | analytic (IK / waypoints / scripted) | sim+real | benchmark evaluators using privileged simulator state (sim); physical outcomes counted by the authors, with operator-supervised attempts for RoboChemist |
| [InSync](#insync) | 2026-12-01 | Qwen3.5-4B (RL-trained planner), Gemma-4-E4B-it (RL-trained planner, EB-ALFRED), GPT-6-Astra (reference, EB-ALFRED), GPT-5.6 (reference, EB-ALFRED) | orchestrator | frozen learned policy | sim | benchmark success checkers (RoboLab, LIBERO-PRO, EmbodiedBench); rule-based world-state verifier only shapes training reward |
| [HexaShell](#hexashell) | 2026-11-30 | GPT-6.2 Astra, GPT-6 Astra, Claude Opus 5.5 (real robots) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | RoboDojo simulator checker (official leaderboard); the README's other results are the developers' own runs |
| [RoboVerify](#roboverify) | 2026-11-30 | DeepSeek-V4.1-Flash (snapshot 1017), GPT-6 Astra | direct | frozen learned policy | sim+real | sim: each suite's native task predicates restricted to the interrupted subgoal (failure episodes proposed automatically and confirmed by human review); real: a human operator against written per-task success criteria |
| [RoboMATCH (MATCH)](#robomatch) | 2026-11-30 | GPT-6 Astra | direct | analytic (IK / waypoints / scripted) | sim | RoboDojo native environment score (stage-transition rubric 0–100, normalized to 0–1), 'independent of the model's self-assessment'; subtask switching is declared by the model |
| [Pixel Code Policy](#pixel-code-policy) | 2026-11-30 | GPT-6.1 Sol (Ultra mode), GPT-6.2 Sol | agentic / code | analytic (IK / waypoints / scripted) | sim+real | RoboTwin 2.0 benchmark success checker on the official 100 test seeds; real-robot grader not stated |
| [RA-RT](#ra-rt) | 2026-11-30 | DeepSeek-V4.1-Flash, Qwen3.5-9B (fine-tuned student) | orchestrator | frozen learned policy | sim+real | sim: LIBERO / LIBERO-Pro / LIBERO-Plus task success within the wall-clock budget (benchmark checker implied, not named); real: grader not stated |
| [CaAP](#caap) | 2026-11-30 | DeepSeek-V4.1-Flash-1017 | self-improving | analytic (IK / waypoints / scripted) | sim+real | LIBERO-PRO environment success predicate, hidden from the agent ('ever-success' if it holds at any step, 'final success' at execution end); the outcome label goes only to the memory updaters after a trial. Real robot: qualitative, scorer not stated |
| [LabApprentice](#labapprentice) | 2026-11-30 | Claude Opus 5.5 | self-improving | analytic (IK / waypoints / scripted) | real | a human operator labels each of 19 success criteria from the instrument records (balance, hot-plate display, cameras, potentiostat) after each run; the agent's own claim-before-check verdicts guide execution but are not the score |
| [Harness²](#harness-squared) | 2026-11-30 | GPT-6 Astra (xhigh) deploys the harness, Claude Opus 5.5 (high) builds it | self-improving | trained by the agent | sim+real | RoboDojo's official success checks (sim); real-robot judge not stated |
| [WB-RSI](#wb-rsi) | 2026-11-30 | GPT-6.1 Sol (sim default), GPT-6 Astra, Kimi K3.1 Pro (HighSpeed on hardware), DeepSeek V4 Pro | self-improving | frozen learned policy | sim+real | RGB-D measurements and postcondition checks (sim); physical measurements (real) |
| [STRING](#string) | 2026-11-29 | Codex agent thread (model not named), GPT-6 Astra (no-harness baseline), Claude Opus 5.5 (no-harness baseline), Claude Fable 5.1 (no-harness baseline) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | real robot: 'A trial succeeds only if it reaches every subgoal'; scorer not stated (the harness itself checks subgoals by reconstruction for retries); simulated ablation is qualitative |
| [HardwareRSI](#hardware-rsi) | 2026-11-29 | GPT-6 Astra | self-improving | analytic (IK / waypoints / scripted) | sim+real | — |
| [Grounded RSI](#grounded-rsi) | 2026-11-29 | DeepSeek-flash (executor, thinking 'high'; also perception VLM, inner and meta proposer), DeepSeek-V4-pro (proposer, v2/v3 runs), Qwen3.6-35B-A3B (alternate executor, 8-bit, llama.cpp) | self-improving | analytic (IK / waypoints / scripted) | sim | checker reading MuJoCo ground truth, hidden from the agent; gains measured on two held-out sets of task families (skill sequences) the procedure never sees |
| [EmbodiedBrain](#embodiedbrain) | 2026-11-29 | GPT-6-Astra (VLN, real G1), Qwen3.8-27B (ObjectNav, GOAT-Bench, EmbodiedEval, SpatialWorld), Qwen3.8-Flash-Next (HM-EQA, MT-HM3D, EXPRESS-Bench) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark metrics/simulator predicates; EXPRESS-Bench scored by a Qwen3.8-Flash-Next judge; real run described qualitatively |
| [CaTS](#cats) | 2026-11-28 | GPT-5.6-sol | agentic / code | analytic (IK / waypoints / scripted) | sim+real | task success criteria shared across methods; simulation evaluated by the UniVTAC / NeoSim benchmark harness (privileged state used only by the evaluator); real-robot scorer not stated (an operator resets between trials) |
| [Predictive Code Worlds (PCW)](#predictive-code-worlds) | 2026-11-27 | Qwen3.8-Flash | agentic / code | analytic (IK / waypoints / scripted) | sim | benchmark success criterion (ASPIRE's) on held-out seeds never shown to the agent |
| [RALLY](#rally) | 2026-11-27 | Claude Sonnet 5.5, Claude Fable 5.2, Claude Opus 5.5, Claude Haiku 5.5, GPT-6.1 Sol, GPT-6 Luna | self-improving | analytic (IK / waypoints / scripted) | sim+real | LIBERO-Pro / LIBERO-Plus / LIBERO-MAX and RoboTwin 2.0 success predicates on held-out scenes or tasks unseen by Alice; real robot grader not stated |
| [COMPASS](#compass) | 2026-11-27 | GPT-6 Astra (medium, Codex CLI), GPT-6.1 Sol, GPT-6 Luna, Gemini 4 Argon, Claude Opus 5.5, Qwen3.8-27B | orchestrator | frozen learned policy | real | per-task success criteria on the real robot (trial stops at 20 min or an unrecoverable error); scorer not stated |
| [Dex-S0](#dex-s0) | 2026-11-27 | GPT-6 Astra, Claude Opus 5.5 | orchestrator | frozen learned policy | sim+real | simulation: DexSuite environment success check at any step (episode ends when the agent says done or at the step limit); real robot: scorer not stated |
| [Mibot-RUA](#mibot-rua) | 2026-11-26 | GPT-6 Astra | self-improving | none | sim | RoboDojo simulator checker (official leaderboard) |
| [LEAP (Lean-as-Policy)](#leap-lean-as-policy) | 2026-11-26 | Claude Opus 5.5, GPT-6 Astra | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark scorers (RoboDojo official client, RoboCasa365, LIBERO-PRO); real robot grader not stated |
| [STAGE](#stage-vla-cap) | 2026-11-26 | GPT-6 Astra (low), GPT-5.6 Sol (medium) | orchestrator | frozen learned policy | sim | benchmark's native evaluator, independent of planner-declared completion |
| [X-Harness](#x-harness) | 2026-11-25 | Claude Opus 5.5, Claude Sonnet 5.5, GPT-6 Astra, Gemini 4 Argon, Gemini 3.8 Flash, Gemini 3.5 Flash-Lite | orchestrator | frozen learned policy | sim+real | each benchmark's own success check (sim); real: replay on held-out recordings plus live chunk checks |
| [RegHarness](#regharness) | 2026-11-25 | DeepSeek-Flash (provider alias deepseek-flash), Claude Opus 5.5 | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark task check (LIBERO-PRO / MolmoSpaces), also read by the controller during execution; real: operator on site |
| [RoboEvo²](#roboevo2) | 2026-11-25 | GPT-6 Astra, Qwen3.8-27B | self-improving | trained by the agent | sim+real | task-level success check (simulator) for selecting training data and for evaluation; real-world judge not stated |
| [SOLVE](#solve) | 2026-11-25 | GPT-6 Astra, GPT-6.1 Sol, Gemini 4 Argon | direct | analytic (IK / waypoints / scripted) | sim+real | RoboDojo / RoboLab simulator checkers; real-robot judge not stated |
| [SEEK](#seek) | 2026-11-25 | GPT-6 Astra, GPT-6.2 Astra, Claude Opus 5.5 | self-improving | analytic (IK / waypoints / scripted) | sim+real | RoboDojo task score and strict SR; real robot: operator scores each episode with predefined rules |
| [Skeptic](#skeptic) | 2026-11-25 | Qwen3.8-27B | self-improving | analytic (IK / waypoints / scripted) | sim | simulator task-completion predicate; skill admission also checks an independent verifier agent |
| [MARGIN](#margin) | 2026-11-24 | Claude Opus 5.5 | self-improving | analytic (IK / waypoints / scripted) | sim | benchmark success check (LIBERO-Pro / LIBERO-90 / Robosuite) on held-out and fresh seeds; acceptance uses development seeds only |
| [Next-Manip](#next-manip) | 2026-11-24 | GPT-6 Astra (medium), GPT-6 Luna (Decisions API, classifier) | orchestrator | frozen learned policy | sim+real | benchmark native success criteria (sim); real: recorded operator labels |
| [Atomic Policy](#atomic-policy) | 2026-11-24 | gpt-6-astra, gemini-3.8-flash, claude-opus-5.5, gemini-2.5-flash, Qwen3-VL-235B | orchestrator | frozen learned policy | sim+real | benchmark success checks (sim); real: task score from completed grasp/place steps (scorer not stated) |
| [Boundary-Aware Policy Learning](#boundary-aware-policy) | 2026-11-24 | Claude Opus 5.5, GPT-6.1 Sol, GPT-6 Astra, Kimi K3.1 Pro, DeepSeek-V4.1-Flash, GPT-6.1 Terra (data collection) | orchestrator | frozen learned policy | sim+real | benchmark success checks (RoboTwin 2.0, RoboDojo official implementation); real: single qualitative episode |
| [SkillHarness](#skillharness) | 2026-11-24 | DeepSeek V4.1 Flash (non-thinking), Gemma 4 E2B (local monitor) | orchestrator | frozen learned policy | sim+real | route success criteria (clear all obstacles in order, permitted contacts only, stop within tolerance before deadline); scorer not stated |
| [Weight-Space Programming for RFMs](#wsp-robot-repair) | 2026-11-24 | Claude Opus 5.5 | self-improving | trained by the agent | sim | simulator success on new seeded scenes against a pass mark set in advance; failures identified from the simulator's exact measurements |
| [RESET](#reset-one-demo) | 2026-11-24 | Claude Opus 5.5 (Claude Code), GPT-6 Astra (asset rebuild) | self-improving | analytic (IK / waypoints / scripted) | sim+real | read-only scorer derived from the demonstrated final state (criterion confirmed once per task by a person); real-robot judge not stated |
| [Embo-Harness](#embo-harness) | 2026-11-23 | GPT-6-Astra, GPT-6.1-Sol, GPT-6.1-Terra | direct | analytic (IK / waypoints / scripted) | sim+real | RoboLab-120 SR/Score metrics (sim); real-world judge not stated |
| [ACAP](#acap) | 2026-11-23 | Astra (lead xhigh, members medium; paper does not give the full model name) | agentic / code | analytic (IK / waypoints / scripted) | real | human annotators with task-specific rubrics (physical progress, completion); operators monitor safety |
| [Real2Worlds2Real](#real2worlds2real) | 2026-11-23 | GPT-6 Astra | self-improving | trained by the agent | sim+real | real: not stated; LIBERO-Pro: benchmark checker on 50 held-out initial states |
| [RoboHarness-Zero](#roboharness-zero) | 2026-11-23 | GPT-6 Astra, GPT-6.1 Sol | orchestrator | frozen learned policy | sim | RoboCasa365 environment success predicate |
| [Agent on Guard (AoG)](#agent-on-guard) | 2026-11-23 | GPT-6 Astra, GPT-6.1 Sol | orchestrator | frozen learned policy | sim+real | benchmark success criteria and Score (RoboDojo-Sim, RoboCasa365); real: full task completion without human intervention (judge not named) |
| [EvoMisty](#evomisty) | 2026-11-23 | Claude Opus 5.5, GPT-6 Astra | agentic / code | analytic (IK / waypoints / scripted) | real | agent-written automatic checks plus human checks for anything seen or heard; optimisation metrics measured by the authors on held-out data |
| [ReWeave](#reweave) | 2026-11-23 | GPT-6 Astra (low), GPT-6.1 Sol (xhigh), GPT-6.1 Terra (high), Claude Sonnet 5.5, DeepSeek V4.1 Flash | self-improving | frozen learned policy | sim+real | official benchmark success labels (sim); real: on-site operator using physical endpoint criteria |
| [JiL (Judgment-in-the-Loop)](#jil-wam-calibration) | 2026-11-23 | GPT-6 Astra | orchestrator | frozen learned policy | sim+real | benchmark success checks (RoboTwin 2.0, LIBERO-Plus); real-world scorer not stated |
| [MFM-VLA](#mfm-vla) | 2026-11-23 | GPT-6 Astra | orchestrator | jointly trained | sim+real | benchmark environments in sim; real-world judge not stated |
| [SuperNav-1.5](#supernav-1-5) | 2026-11-23 | GPT-5.6-terra (high reasoning effort), KIMI-k3-256k (ablation), GLM-5.3-flash (ablation), GPT-6.1-sol (embodied QA) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark metrics in simulator (SR/SPL, 1 m threshold); real robot qualitative only |
| [Contact Harness](#contact-harness) | 2026-11-22 | GPT-6 Astra, Claude Fable 5.1, Claude Fable 5.2 | direct | analytic (IK / waypoints / scripted) | sim+real | task-specific success criteria (real: insertion counts only at the mechanical limit; judge not named); sim: task checks, Write judged by a person (VLA Write runs judged by GPT-6 Astra) |
| [Waddle-1](#waddle-1) | 2026-11-20 | a set of cloud LLMs (not named) | orchestrator | frozen learned policy | real | Robocurve human grader (not blinded) |
| [TRIP (Tripwire)](#trip-tripwire) | 2026-11-20 | GPT-6.1-sol, GPT-6 Astra, Claude Opus 5.5, Qwen3.5-9B (tripwire VLM) | orchestrator | frozen learned policy | sim+real | RoboCasa365 task check + geometric capsule-box human-contact check (sim); task outcome with no contact with the person (real) |
| [NavRSI](#navrsi) | 2026-11-20 | GPT-6-Astra, GPT-6-Luna, GPT-5.6-Sol, GPT-6.1-Terra, GPT-6.1-Sol, GPT-6.2-Sol, GPT-6.2-Astra, Claude Sonnet-5, Claude Opus-5, Claude Opus-5.5, Claude Fable-5, Claude Fable-5.2, Gemini-3.8-Flash, Gemini-4-Hydrogen, Qwen3.7-Flash, Qwen3.8-Flash, Qwen3.8-27B | self-improving | none | sim+real | VLN-CE standard metrics in simulator (NE/OSR/SR/SPL); real-world judging not stated |
| [Embodied-Harness](#embodied-harness) | 2026-11-20 | GPT-6 Astra | self-improving | analytic (IK / waypoints / scripted) | sim+real | benchmark success checks (RoboTwin 2.0, RoboSPA, RMBench); real-world judging not stated |
| [EvoTER](#evoter) | 2026-11-20 | gpt-6.1-sol | self-improving | frozen learned policy | sim+real | 'externally evaluated task outcome' (RoboCasa365 checker in sim); real-world judge not stated |
| [EmbodyAgent](#embodyagent) | 2026-11-19 | Astra Medium (black-box teacher), Qwen3.5-9B (student) | agentic / code | none | sim | LIBERO BDDL success predicate |
| [RoC](#reasoning-on-call) | 2026-11-19 | GPT-6.1 Sol (xhigh), FastWAM (low-level) | orchestrator | frozen learned policy | sim+real | — |
| [UniCraft](#unicraft) | 2026-11-19 | GPT-6 Astra, Gemini 3.8 Flash, DeepSeek-V4.1-Flash, transfer: GPT-6.1 Sol, GPT-6.1 Terra, MiniMax M3.1 Flash | self-improving | analytic (IK / waypoints / scripted) | sim | native benchmark success checks |
| [A²-VLA](#a2-vla) | 2026-11-19 | GPT-6 Astra | orchestrator | jointly trained | sim+real | task-specific success criteria (simulated retargeting checks; real-robot judge not stated) |
| [InteractVLA](#interactvla) | 2026-11-17 | vision-language agent | orchestrator | frozen learned policy | sim | benchmark checkers |
| [Gemini 4 Hydrogen](#gemini-4-hydrogen) | 2026-11-17 | Gemini 4 Hydrogen (gemini-4-hydrogen) | agentic / code | — | real | — |
| [ForceHarness](#forceharness) | 2026-11-16 | GPT-6 Astra, GPT-6.1 Sol, Claude Fable 5.2 | agentic / code | analytic (IK / waypoints / scripted) | sim+real | human operator (real); ForceBench public evaluator; HiddenPhys code check on final state |
| [ATLAS](#atlas) | 2026-11-13 | Claude Opus 5.5, Claude Sonnet 5.5, Claude Haiku 5.5, GPT-6.2 Astra, Qwen3-VL-32B | orchestrator | frozen learned policy | sim+real | authors |
| [PEAR / RURL](#pear-rurl) | 2026-11-13 | open-weight 27B reasoning model (RL-trained) | direct | analytic (IK / waypoints / scripted) | sim+real | — |
| [Reins](#reins) | 2026-11-12 | GPT-6.1 Sol, GPT-6 Astra, Claude Opus 5.5 | agentic / code | analytic (IK / waypoints / scripted) | real | — |
| [ACE-CaP-0](#ace-cap-0) | 2026-11-12 | coding agent (development time only) | self-improving | analytic (IK / waypoints / scripted) | real | — |
| [H2E](#h2e) | 2026-11-12 | LLM planner (teacher) + 8B VLA (student) | self-improving | trained by the agent | sim | benchmark |
| [AMP1](#amp1) | 2026-11-06 | Claude Opus 5.5 (main real-world), Gemini 4 Argon, 13 models incl. 6 open-weight | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers (sim); experimenters (real) |
| [DiMuRe](#dimure) | 2026-11-03 | DeepSeek V4.1 Flash (terminal replanning) | agentic / code | analytic (IK / waypoints / scripted) | sim | LIBERO-Disturb task checks |
| [uni-robot-agent](#democratizing-rua) | 2026-11-01 | Qwen3.8-Flash-Next (open-weight) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | — |
| [LEXP](#lexp) | 2026-10-30 | GPT-6 Astra, Opus 5.5, Sol 5.6 | self-improving | none | real | human annotation against predefined completion criteria, independent of the actor's own declaration |
| [Frontier models on LIBERO-10](#libero10-frontier) | 2026-10-21 | GPT-6 Astra, GPT-6.1 Sol, GPT-6 Luna, Claude Opus 5, Claude Opus 5.5, Gemini-4 Argon | direct | analytic (IK / waypoints / scripted) | sim | LIBERO checker |
| [Astra as visuo-tactile policy](#astra-visuotactile) | 2026-10-19 | GPT-6 Astra (xhigh) | direct | none | sim | simulator checker (official success criteria; one task's criterion relaxed) |
| [Bitter Lesson → Robotics](#bitter-lesson-robotics) | 2026-10-18 | 9 frontier multimodal LMs at multiple effort / service tiers | direct | analytic (IK / waypoints / scripted) | real | — |
| [Recursia](#recursia) | 2026-10-17 | GPT-6 Astra (physical runs), Claude Opus 5.5 (low effort, verifier calls) | self-improving | analytic (IK / waypoints / scripted) | sim+real | official LIBERO-Pro evaluator (sim); manual assessment (real) |
| [SCOPE](#scope-program-edits) | 2026-10-16 | GLM-5.3-Flash (local) | self-improving | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers (sim); held-out physical placements (real) |
| [Astranomy](#astranomy) | 2026-10-14 | GPT-6 Astra | direct | analytic (IK / waypoints / scripted) | sim | RoboLab task checkers |
| [SEAR](#sear) | 2026-10-13 | 7 frontier LMs | self-improving | trained by the agent | sim+real | benchmark with controls |
| [ReTrace](#retrace) | 2026-10-11 | GPT-6 Astra (high, learner), GPT-6 Astra-low, GPT-6 Sol-xhigh | self-improving | none | real | — |
| [PhysEvo](#physevo) | 2026-10-06 | Astra (frozen; task agent and meta-agent) | self-improving | none | sim+real | RoboDojo native evaluator (sim); authors' rubric (real) |
| [OpenRUA](#openrua) | 2026-10-01 | Claude Code + Claude Opus 5 | agentic / code | analytic (IK / waypoints / scripted) | sim | benchmark checkers |
| [Real2Gym](#real2gym) | 2026-09-29 | GPT-6 Astra (medium reasoning), baselines: GPT-6 Astra Direct Mode, GPT-5.6 Sol xhigh | self-improving | analytic (IK / waypoints / scripted) | sim+real | predefined completion criteria and human inspection |
| [DualManip](#dualmanip) | 2026-09-25 | GPT-5.6 Terra, Qwen3.5-2B | orchestrator | frozen learned policy | real | not stated (success counts per task) |
| [RAPID](#rapid) | 2026-09-24 | coding agent | agentic / code | analytic (IK / waypoints / scripted) | sim+real | — |
| [HarnessPAI](#harnesspai) | 2026-09-24 | — | orchestrator | frozen learned policy | sim+real | — |
| [RACaP](#racap) | 2026-09-24 | GPT-5.6 (teacher), Qwen3-VL-8B-Instruct (distilled) | self-improving | analytic (IK / waypoints / scripted) | sim | benchmark checkers |
| [HuGo](#hugo) | 2026-09-24 | gpt-5.4 | orchestrator | frozen learned policy | sim+real | simulator task checks; hardware trials on a Unitree G1 |
| [LLM as Policy on RoboDojo](#robodojo-astra) | 2026-09-21 | GPT-6 Astra, GPT-5.5, DeepSeek-Flash | direct | analytic (IK / waypoints / scripted) | sim | RoboDojo checker |
| [AquaCap](#aquacap) | 2026-09-19 | DeepSeek-V4-Pro (policy), DeepSeek-V4-Flash (coding), Qwen3.7-Flash (VLM) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | task-specific success criterion (lift held, transport within distance) |
| [GPT-Policy](#gpt-policy) | 2026-09-16 | GPT-6 Astra and others | self-improving | analytic (IK / waypoints / scripted) | real | — |
| [AGP](#agent-as-policy) | 2026-09-11 | general-purpose agent | agentic / code | analytic (IK / waypoints / scripted) | real | authors |
| [Show-Harness](#show-harness) | 2026-09-09 | closed frontier VLMs, small open VLMs (fine-tuned) | direct | analytic (IK / waypoints / scripted) | sim+real | — |
| [GTA-2](#gta-2) | 2026-09-09 | Gemini 3.1 Pro (all agents) | agentic / code | analytic (IK / waypoints / scripted) | real | authors |
| [EMERGE-Policy](#emerge-policy) | 2026-08-30 | — | orchestrator | frozen learned policy | sim+real | — |
| [Push-T, revisited](#push-t-agentic) | 2026-08-18 | Claude Code with Fable 5 | agentic / code | analytic (IK / waypoints / scripted) | sim | gym_pusht coverage threshold (simulator checker) |
| [Gemini Robotics 2](#gemini-robotics-2) | 2026-07-30 | Gemini Robotics ER 2, Gemini Robotics 2 (VLA), Gemini Robotics On-Device 2 | orchestrator | jointly trained | real | — |
| [STeP](#step-stl) | 2026-07-20 | GPT-5.4 | agentic / code | analytic (IK / waypoints / scripted) | sim+real | simulator checker (LIBERO / LIBERO-PRO); not stated (real) |
| [Harness VLA](#harness-vla) | 2026-07-09 | LLM coding agent | orchestrator | frozen learned policy | sim+real | benchmark checkers |
| [Claude on robotics](#anthropic-robotics) | 2026-07-09 | Claude Mythos Preview, Opus 4.5–4.7, GPT-5.4, Gemini 3.1 Pro, Kimi K2.6, Qwen 3.6+ | direct | frozen learned policy | sim+real | simulator; informal real Go2 runs |
| [ASPIRE](#aspire) | 2026-06-30 | Claude Opus 5.5 (best), other frontier models | self-improving | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers |
| [SPARK](#spark-bt) | 2026-06-29 | Qwen3.8-27B (4-bit, local; sim main table), Gemini 3.5 Flash (hardware), gemini-3.1-pro-preview (ablation) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers (sim); hardware trials |
| [InSight](#insight-steerable-vla) | 2026-06-23 | Gemini 3 Flash | self-improving | trained by the agent | sim+real | ground-truth state (sim); human against binary criteria (real); VLM filters acquisition rollouts |
| [ENPIRE](#enpire) | 2026-06-18 | frontier coding agents | self-improving | trained by the agent | real | automatic verifier |
| [Project Fetch: Phase two](#project-fetch-2) | 2026-06-18 | Claude Opus 4.7 (Claude Code, adaptive thinking, max effort) | agentic / code | analytic (IK / waypoints / scripted) | real | researchers (timed completion, qualitative success) |
| [BiCICLe](#bicicle) | 2026-04-22 | GPT-5-mini (gpt-5-mini-2025-08-07), Qwen 2.5 7B (replication) | direct | analytic (IK / waypoints / scripted) | sim+real | TWIN simulator checker (sim); not stated (real) |
| [CoEnv / CoEx](#coenv-coex) | 2026-04-07 | Claude Code (code agent), GPT-5.6 Sol (planner) | agentic / code | analytic (IK / waypoints / scripted) | sim+real | twin verifier (privileged state) during exploration; task milestones on the real robots |
| [CaP-X](#cap-x) | 2026-03-23 | 12 models incl. Gemini 3 Pro, GPT-5.2, Claude Opus 4.5 | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers |
| [NovaPlan](#novaplan) | 2026-02-23 | GPT-5.2 | orchestrator | analytic (IK / waypoints / scripted) | real | human |
| [UniManip](#unimanip) | 2026-02-13 | Qwen3-VL-4B | agentic / code | analytic (IK / waypoints / scripted) | sim+real | benchmark checkers (sim); trial success criterion on hardware (object in receptacle, no e-stop or intervention) |
| [FAEA](#faea) | 2026-01-28 | Claude Agent SDK (unmodified) | agentic / code | analytic (IK / waypoints / scripted) | sim | benchmark checkers |
| [ALRM](#alrm) | 2026-01-27 | 10 LLMs; best closed: Claude-4.1-Opus; best open: Falcon-H1-7B | agentic / code | analytic (IK / waypoints / scripted) | sim | benchmark checkers |
| [Gemini Robotics 1.5](#gemini-robotics-1-5) | 2025-10-02 | Gemini Robotics-ER 1.5 (orchestrator), Gemini Robotics 1.5 (VLA) | orchestrator | jointly trained | real | — |

<a id="direct"></a>
## 🎯 Frontier Model as Direct Policy

*The general-purpose model itself emits the next action (end-effector pose, joint target, trajectory) at every step. No learned System 1 underneath; the only thing below it is IK / a position controller.*

<details open><summary><b>12 entries</b> + 26 cross-listed</summary>

<a id="robomatch"></a>
- **[RoboMATCH: Monitoring-Augmented Task and Control Hierarchy for Adaptive Multi-Timescale Coordination in Generalist Robot Manipulation](https://arxiv.org/abs/2611.40428)**
  Shanghai Jiao Tong University, Shanghai AI Laboratory, Xiamen University Malaysia · *Paper* · 2026-11-30 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.40428)]  
  Makes direct end-effector control by a frontier model adapt its horizon: long pose-waypoint batches in free space, short increments near contact, and per-step monitors that cut a batch short. 'Evaluated across six RoboDojo manipulation tasks, MATCH boosts the average task score from 0.338 to 0.683 while reducing action decision batches by 24.6%, outperforming direct model control even with lower reasoning effort' (GPT-6 Astra at Low vs GAP Direct at XHigh). The 0.683 is above the demo-assisted RoboDawn reference (0.618).  
  <sub>**Model:** GPT-6 Astra · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** In each call, GPT-6 Astra emits a subtask plan, an operation spec, an action batch and monitoring predicates. The batch is either large-step end-effector pose waypoints or fine-step relative EEF increments (at most 10 steps), with a horizon the model chooses. The predicates are restricted Python Boolean expressions over registered measurements. A local controller executes the batch. A local monitor checks the predicates at every control step without calling the model and cuts large-step batches short on a violation or a missing measurement, returning step-indexed evidence for the next call · **Eval:** sim · **Judged by:** RoboDojo native environment score (stage-transition rubric 0–100, normalized to 0–1), 'independent of the model's self-assessment'; subtask switching is declared by the model · **Trials:** 6 RoboDojo tasks × 5 layouts (Seed 0), one episode per layout; ablations on 2 tasks × 5 layouts; latency from one extra instrumented episode · **Speed/cost:** 28.07 s per model response on average; one instrumented Pack Objects Into Box episode took 88.74 min (MATCH, Low) vs 117.53 min (GAP Direct, XHigh)</sub>  
  ⚠️ <sub>Authors: 'While evaluated on the RoboDojo simulation benchmark, extending MATCH to physical robots remains future work'. Only 6 of RoboDojo's tasks, 5 layouts each, one seed. The metric is task score, not success rate. GAP Direct and RoboDawn numbers are 'Official evaluation results' (not rerun); PhysicalRSI is an 'External reference evaluated privately'. Reasoning effort differs from the baseline (Low vs XHigh). Logging anomalies left one MATCH layout and one GAP Direct layout without a score, so those task means use 4 layouts. Main runs 'did not record wall-clock timing or token telemetry'; runtime comes from a single profiled episode. Failure analysis names tracker identity drift, unavailable measurements, monitor coverage gaps and lost grasps. Authors state that privileged simulator state is 'strictly isolated' from perception and decisions.</sub>  
  <sub>↪ also in: [Making It Fast & Cheap](#fast)</sub>

<a id="solve"></a>
- **[SOLVE: Sparse, Ordered Keyposes Make LLM Agents Versatile and Efficient Robot Manipulator](https://arxiv.org/abs/2611.34750)**
  NVIDIA (per RoboDojo leaderboard) · *Paper* · 2026-11-25 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.34750)] [[Project](https://serenos.github.io/solve-website)]  
  'SOLVE reaches state-of-the-art performance of 74.5% on RoboDojo and 84.5% on RoboLab, with only $1.7 per episode on average, 12x less than previous dense-control agent policies.' On a real UR12e 'the same agent achieves an 88% success rate (75 of 85 episodes) over 16 challenging zero-shot tasks.' Ablation on RoboDojo: the RoboProbe GPT-6 Astra baseline at 22.9% (154.6 calls) rises to 49.5% with sparse keyposes alone and 68.3% with query points and notes.  
  <sub>**Model:** GPT-6 Astra, GPT-6.1 Sol, Gemini 4 Argon · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Training-free multimodal LLM agent writes a sparse, ordered sequence of 6-DoF end-effector keyposes per call, observes the result and writes the next; a motion planner interpolates; keyposes grounded by sparse depth queries (triangulation, stereo or monocular depth); reflects on rollouts and distils a few rules per task · **Eval:** sim+real · **Judged by:** RoboDojo / RoboLab simulator checkers; real-robot judge not stated · **Trials:** RoboDojo official run: seed 3, 2,100 episodes (50 per task); RoboLab: 120 tasks × 5 episodes; real UR12e: 16 tasks, 85 episodes · **Speed/cost:** 'each model call takes seconds'; real robot averages 21.9 calls and 6.6 minutes per episode; $1.7 per episode with GPT-6 Astra, $0.5 with GPT-6.1 Sol (list prices), vs $21.1 cited for GPT-6 Astra Direct</sub>  
  ⚠️ <sub>Authors: 'Some real tasks require force or continuous feedback that keyposes cannot provide, and each model call takes seconds.' GPT-6.1 Sol RoboDojo rows are two runs at 5 episodes per task. RoboDojo stars the SOLVE leaderboard entry for injecting task-specific information beyond the official Detail Description (see the robodojo entry). Shirt folding was the weakest real task (6 of 10).</sub>  
  <sub>↪ also in: [Getting Better Without Weight Updates](#self-improving)</sub>

<a id="embo-harness"></a>
- **[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)**
  S-Lab, Nanyang Technological University; ACE Robotics; SenseTime Research · *Paper* · 2026-11-23 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.31201)] [[Project](https://dravenalg.github.io/projects/Embo-Harness/)]  
  Controlled study of frontier-model-as-policy harnesses, varying prompting, planning, action execution and tool use one factor at a time on GPT-6-Astra. 'On RoboLab-120, Embo-Harness achieves an 83.3% success rate' (Score 89.2) 'compared with 57.1% for SenseNova-RoboRSI, the strongest existing baseline'; real robot (Franka FR3): 'succeeds in 15 of 20 zero-shot trials across four real-world manipulation tasks'. Probes suggest the model relies on spatial target estimation more than low-level joint/trajectory generation.  
  <sub>**Model:** GPT-6-Astra, GPT-6.1-Sol, GPT-6.1-Terra · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** GPT-6-Astra (xhigh) emits short fixed-length chunks (8) of absolute end-effector targets executed via IK, plus a short multi-action-sequence tool and a VLA-refinement tool (a VLA proposes an action each step, the model refines and executes it); 640x360 two-view images · **Eval:** sim+real · **Judged by:** RoboLab-120 SR/Score metrics (sim); real-world judge not stated · **Trials:** ablations: 20 RoboLab tasks x 3 runs; full RoboLab-120: per-task episode count not stated; real: 4 tasks x 5 zero-shot trials · **Speed/cost:** harness time 10.5-14.8 min per (ablation) configuration on 20 tasks x 3 runs (Table 1); not reported for full RoboLab-120; dropping visual history cuts KV-cache hit rate from over 95% to ~25%, a '7–8× increase in uncached token consumption'</sub>  
  ⚠️ <sub>Authors: 'Our findings depend on the capabilities of current frontier models and may evolve with future advances.' and 'dexterous manipulation, locomotion, and tactile perception require additional low-level and dynamic capabilities'. Real-world failures 'primarily stem from limitations in fine-grained spatial perception'. AMP1 is excluded from the comparison because of its 'external high-accuracy depth estimator'; NVIDIA's Astranomy (74.8% on RoboLab-120) is cited only as a concurrent blog, not compared. The final recipe includes VLA refinement but the paper does not name which VLA. Recipe chosen on a 20-task RoboLab subset that is part of RoboLab-120. SenseNova-RoboRSI (the 'strongest baseline') is by the SenseNova joint team, which shares several authors with this paper.</sub>  
  <sub>↪ also in: [Analyses, Critiques & Reproducibility](#critiques)</sub>

<a id="contact-harness"></a>
- **[Contact Harness: Enabling VLM Agents to Perform Contact-Rich Manipulation](https://arxiv.org/abs/2611.29377)**
  MARS Lab, Nanyang Technological University · *Paper* · 2026-11-22 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2611.29377)] [[Project](https://ntumars.github.io/ContactHarness/)]  
  Textual skills plus compliant force-limited execution let a frozen GPT-6 Astra do contact-rich manipulation zero-shot on Rokae and Franka arms. 'With a single prompt skill, Contact Harness achieves a full-insertion rate of 90.7% across 15 connector types' (136/150), and wiping, writing, peeling and pivoting succeed in all 40 trials. In simulation it 'reaches 96.7% success, compared with at most 68.3% for pretrained VLA baselines fine-tuned on task demonstrations' (Fable 5.1/5.2: 98.3%).  
  <sub>**Model:** GPT-6 Astra, Claude Fable 5.1, Claude Fable 5.2 · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Guided by textual skills, the VLM requests vision/force/tactile/proprioception observations and issues a single command or short batch (target displacement + duration); an impedance controller with soft/hard contact-force limits executes it, regulating motion between agent decisions · **Eval:** sim+real · **Judged by:** task-specific success criteria (real: insertion counts only at the mechanical limit; judge not named); sim: task checks, Write judged by a person (VLA Write runs judged by GPT-6 Astra) · **Trials:** real: 15 connectors x 10 (150) + 4 other contact tasks x 10 + real-PC 3 x 10 + speed tests 3 x 10; sim: 6 tasks x 10 per method · **Speed/cost:** connector insertion 378 s on average, ~90% spent on model inference and observation; 96 s with fast mode + memory (IEC); 'a real-robot USB-A insertion using about 1.6 million tokens on average'</sub>  
  ⚠️ <sub>Authors: 'The main limitation is long execution time, primarily due to the agent’s reasoning latency.' Supplement: depends on a remote model service whose 'interruptions or stalls put the execution on hold and sometimes cause a failure directly'; small/occluded plugs are hard to see; 'token usage is high' (~1.6M tokens per USB-A insertion); some sockets (e.g. HDMI hidden ring) remain unsolved; uneven connector surfaces need connector-specific prompting; requires wrist force or joint-torque sensing with compliant control. Task prompts are per-task and hand-written; sim benchmark is the authors' own six tasks.</sub>  
  <sub>↪ also in: [Agentic & Code-Writing Policies](#agentic)</sub>

<a id="libero10-frontier"></a>
- **[From Reasoning to Action: Benchmarking Frontier AI Models on LIBERO-10 Robot Manipulation Tasks](https://arxiv.org/abs/2610.30051)**
  — · *Paper* · 2026-10-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2610.30051)]  
  Best is Astra at 44%, then Gemini-4 Argon at 43%. More reasoning effort generally helps, at extra cost. Models do well on placement and struggle with precise spatial arrangement and multi-step interaction.  
  <sub>**Model:** GPT-6 Astra, GPT-6.1 Sol, GPT-6 Luna, Claude Opus 5, Claude Opus 5.5, Gemini-4 Argon · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Structured tool calls specifying target EEF poses and gripper commands · **Eval:** sim · **Judged by:** LIBERO checker · **Trials:** 18 configurations, 1,800 episodes</sub>  
  <sub>↪ also in: [Benchmarks & Evaluation Reports](#benchmarks)</sub>

<a id="astra-visuotactile"></a>
- **[GPT-6 Astra Is a Native Visuo-Tactile Policy for Contact-Rich Manipulation](https://arxiv.org/abs/2610.26846)**
  Tsinghua University / Alibaba (Amap) · *Paper* · 2026-10-19 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2610.26846)] [[Project](https://tactalent.github.io/)] [[Code](https://github.com/ccyydd/TacTalent)] ![stars](https://img.shields.io/github/stars/ccyydd/TacTalent?style=flat-square&label=%E2%98%85)  
  First demonstration that a frontier model reads vision-based tactile images and uses contact cues, few-shot and closed loop. With visuo-tactile input Astra reaches 93.8% (UniVTAC) and 81.8% (OpenViTac), 22.9 and 13.1 points above the strongest reported specialist baselines; vision-only reaches 76.3% and 80.6%.  
  <sub>**Model:** GPT-6 Astra (xhigh) · **Below it:** none · **Interface:** Scene + tactile RGB images and in-context demos in; ordered 7-D EEF-delta + gripper commands out, converted by a benchmark adapter · **Eval:** sim · **Judged by:** simulator checker (official success criteria; one task's criterion relaxed) · **Trials:** 19 tasks (UniVTAC + OpenViTac), 210 sampled scene seeds per setting · **Speed/cost:** median response 15.4 s (vision) / 14.0 s (visuo-tactile); 335.97 million tokens, CNY 7,505.05 for both phases</sub>  
  ⚠️ <sub>Authors: simulation only; cost limits most tasks to ten episodes instead of the full 100-episode evaluation, while baselines are published full-benchmark numbers. Uses task-specific successful demonstrations in context. Tactile input hurts on some tasks.</sub>  

<a id="bitter-lesson-robotics"></a>
- **[The Bitter Lesson Comes to Robotics](https://arxiv.org/abs/2610.25287)**
  — · *Paper* · 2026-10-18 · `📝 preprint` · 🏷️ CoRL 2026 Action Gap workshop  
  [[Paper](https://arxiv.org/abs/2610.25287)] [[Post](https://lesswrong.com/posts/ndS9Xn8Qx5PppHJ3Q/the-ability-of-frontier-models-to-control-robots-is-rapidly)]  
  First broad comparison of frontier LMs on a common real-hardware manipulation suite. Models can directly control real arms but are not yet precise or efficient enough to finish within a practical action budget. Performance doubling time of 53.9 days over July–October 2026.  
  <sub>**Model:** 9 frontier multimodal LMs at multiple effort / service tiers · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Direct end-effector pose commands · **Eval:** real · **Trials:** 6 RoboDojo tasks on physical hardware · **Speed/cost:** best execution rate improved 4.4× (Jul–Oct 2026); lowest execution cost fell 6.2× (Jul–Oct 2026)</sub>  
  ⚠️ <sub>Short window (4 months) and 6 tasks: a weak basis for extrapolation. The LessWrong companion post says each trial is graded by GPT-6 Astra (H) from the three camera feeds, i.e. an LLM judge that is also one of the evaluated models; trials have a 40-action budget, and the authors call the doubling-time CI (36.1–59.5 days) 'relatively wide'.</sub>  
  <sub>↪ also in: [Benchmarks & Evaluation Reports](#benchmarks)</sub>

<a id="astranomy"></a>
- **[Astranomy: An Empirical Study of GPT-6 Astra as a Native Robot Policy](https://research.nvidia.com/labs/srl/projects/astranomy/)**
  NVIDIA Seattle Robotics Lab · *Report* · 2026-10-14 · `💬 post only` · 🏷️ CoRL 2026 LBR  
  [[Project](https://research.nvidia.com/labs/srl/projects/astranomy/)]  
  Zero-shot on RoboLab-120: Agentic 74.8%, Orchestrated 66.5%, Direct (EEF) 66.3%, against Cosmos3-Nano-Policy 36.8% and π0.5 28.0%. Ablations: the action space and the geometry in the prompt matter hugely for Direct (19.3% → 72.7% with gripper/camera geometry) but barely for Agentic.  
  <sub>**Model:** GPT-6 Astra · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Three roles: Direct (EEF / joint / B-spline chunks per API call), Agentic (persistent Codex session with tools), Orchestrated (reviews or overrides Cosmos3-Nano-Policy proposals) · **Eval:** sim · **Judged by:** RoboLab task checkers · **Trials:** 120 tasks × 5 seeds · **Speed/cost:** Direct 18.56 s/call; Agentic 13.37 s; π0.5 46.96 ms; Direct $1.96, Orchestrated $17.72, Agentic $36.40 per episode</sub>  
  ⚠️ <sub>Sim only; 5 episodes per task (authors flag this); no arXiv yet. Putting Astra on top of a weak System 1 (Orchestrated) did not beat Astra alone.</sub>  
  <sub>↪ also in: [Agentic & Code-Writing Policies](#agentic), [Frontier Model over a Learned System 1 / System 0](#orchestrated)</sub>

<a id="robodojo-astra"></a>
- **[An Unexpected Robot Policy: Early Evaluations of GPT-6 Astra on RoboDojo and Beyond](https://arxiv.org/abs/2609.24170)**
  — · *Paper* · 2026-09-21 · `📝 preprint`  
  [[Paper](https://arxiv.org/abs/2609.24170)] [[Post](https://robodojo-benchmark.com/report/gpt-6-astra-eval)]  
  Frames the question in System 1 / System 2 terms. Astra: 22.48% success, Score 28.97, ranking above all 40 public policies; GPT-5.5 0.88% and DeepSeek-Flash 1.92%. Capability is sharply polarized: good at semantic generalization, poor at precision, dynamic control, and bimanual coordination. One-shot demos give no aggregate gain.  
  <sub>**Model:** GPT-6 Astra, GPT-5.5, DeepSeek-Flash · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** LLM as policy with shared post-processing · **Eval:** sim · **Judged by:** RoboDojo checker · **Trials:** 42 tasks × 50 episodes (Astra, GPT-5.5); 10 (DeepSeek)</sub>  
  <sub>↪ also in: [Benchmarks & Evaluation Reports](#benchmarks)</sub>

<a id="show-harness"></a>
- **[Show-Harness: Just a VLM Agent Can Play Robots](https://arxiv.org/abs/2609.10522)**
  Show Lab, NUS · *Paper* · 2026-09-09 · `💻 code / results`  
  [[Paper](https://arxiv.org/abs/2609.10522)] [[Project](https://showlab.github.io/Show-Harness/)] [[Code](https://github.com/showlab/Show-Harness)] ![stars](https://img.shields.io/github/stars/showlab/Show-Harness?style=flat-square&label=%E2%98%85)  
  Argues the right interface unlocks VLM capability without extra capacity: zero-shot control with closed frontier VLMs, and small open VLMs adapted with a few GPU-hours. GUMI extends the same action space to GUI-based demonstration collection.  
  <sub>**Model:** closed frontier VLMs, small open VLMs (fine-tuned) · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Discrete semantic action units that embodiment-specific interpreters ground deterministically; the VLM stays responsible for fine-grained physical decisions · **Eval:** sim+real</sub>  
  <sub>↪ also in: [Making It Fast & Cheap](#fast)</sub>

<a id="anthropic-robotics"></a>
- **[How Claude performs on robotics tasks](https://www.anthropic.com/research/claude-plays-robotics)**
  Anthropic (Frontier Red Team) · *Report* · 2026-07-09 · `💬 post only`  
  [[Post](https://www.anthropic.com/research/claude-plays-robotics)]  
  'Interface matters as much as the model.' Direct joint control mostly fails: best LIBERO full-task success is 5.5%, and no model stands a collapsed G1 up. Supervising pretrained controllers works far better. However, every model did worse supervising MolmoAct than MolmoAct alone on its own tasks, while beating it on novel tasks.  
  <sub>**Model:** Claude Mythos Preview, Opus 4.5–4.7, GPT-5.4, Gemini 3.1 Pro, Kimi K2.6, Qwen 3.6+ · **Below it:** frozen learned policy · **Interface:** Four interfaces compared: direct torques/commands, programmatic controller, model-designed RL, high-level steering of a gait or VLA (MolmoAct) · **Eval:** sim+real · **Judged by:** simulator; informal real Go2 runs · **Trials:** 35 per cell (200 for LIBERO-40) · **Speed/cost:** ≈0.2–0.4 Hz non-reasoning calls vs ≈83 Hz needed for quadruped control</sub>  
  ⚠️ <sub>Simulator paused between calls (best-case capability); prompts not tuned per model.</sub>  
  <sub>↪ also in: [Frontier Model over a Learned System 1 / System 0](#orchestrated), [Analyses, Critiques & Reproducibility](#critiques)</sub>

<a id="bicicle"></a>
- **[Bimanual Robot Manipulation via Multi-Agent In-Context Learning](https://arxiv.org/abs/2604.20348)**
  Sapienza University of Rome · TU Darmstadt · *Paper* · 2026-04-22 · `📄 peer-reviewed` · 🏷️ CoRL 2026  
  [[Paper](https://arxiv.org/abs/2604.20348)] [[Project](https://alesspalma.github.io/bicicle)]  
  Off-the-shelf text LLMs control two arms through in-context learning with no fine-tuning. 'Evaluated on 13 tasks from the TWIN benchmark, BiCICLe achieves 70.5% average success rate, outperforming the best training-free baseline by 6.1 percentage points'; real bimanual Franka: 60.0% Lift Box, 40.0% Open Pot, 60.0% Cleanup.  
  <sub>**Model:** GPT-5-mini (gpt-5-mini-2025-08-07), Qwen 2.5 7B (replication) · **Below it:** analytic (IK / waypoints / scripted) · **Interface:** Text-serialized object poses and few-shot demos in the prompt; a leader LLM agent predicts one arm's discretized end-effector keyframes, a follower agent predicts the other arm conditioned on the leader; executed keyframe by keyframe with re-observation · **Eval:** sim+real · **Judged by:** TWIN simulator checker (sim); not stated (real) · **Trials:** 13 TWIN tasks × 3 seeds × 100 episodes; 3 real tasks × 10 trials · **Speed/cost:** median 125.3s LLM wall time per episode (Lift Ball, GPT-5-mini)</sub>  
  ⚠️ <sub>Simulation uses ground-truth segmentation masks; the discrete keypose interface caps precision; bounded by context window and API latency.</sub>  

**Cross-listed here:**

- ↪ **[SnowBall](#snowball)**: Robots Should Not Start Over <sub>(listed under [Getting Better Without Weight Updates](#self-improving))</sub>
- ↪ **[Robots' Last Exam (RLE)](#robots-last-exam)**: A Pilot of Robots' Last Exam <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **[EmbodiVerse](#embodiverse)**: EmbodiVerse: Benchmarking General Physical Intelligence for Open-World Embodiments <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **[Visual Attacks on Robot Agents](#visual-attacks-robot-agents)**: Robot Control Does Not Make Agents More Robust to Visual Attacks <sub>(listed under [Analyses, Critiques & Reproducibility](#critiques))</sub>
- ↪ **[RoboEscape](#roboescape)**: RoboEscape: Generating Verifiable Escape Rooms for Long-Horizon Robot-Use Agents <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **[RoboVerify](#roboverify)**: RoboVerify: A Self-Verification Framework for Agentic Robotics <sub>(listed under [Making It Fast & Cheap](#fast))</sub>
- ↪ **[Dex-S0](#dex-s0)**: Dex-S0: A Hand-Object Interaction Controller to Map Coarse Behaviors into Fine-Grained Actions <sub>(listed under [Frontier Model over a Learned System 1 / System 0](#orchestrated))</sub>
- ↪ **[ICLWorld](#iclworld)**: ICLWorld: Benchmarking In-Context Learning of Agents from Digital to Physical Worlds <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **[Atomic Policy](#atomic-policy)**: Atomic Policy: Composing Atomic Manipulation Skills with Agentic Reasoning <sub>(listed under [Frontier Model over a Learned System 1 / System 0](#orchestrated))</sub>
- ↪ **[WorldLeague](#worldleague)**: WorldLeague: Benchmarking Physical Agency <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **[SayDo](#saydo)**: SayDo: Benchmarking the Safety of Frontier Models from Chat to Closed-Loop Robot Control <sub>(listed under [Benchmarks & Evaluation Reports](#benchmarks))</sub>
- ↪ **