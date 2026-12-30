<!-- mcp-name: io.github.hu-zlatan/embodied-ai-radar -->
# Embodied AI Radar · 具身智能雷达

**A bilingual (English / [中文](README.zh-CN.md)), always-fresh map of embodied AI and robot learning.**
Hand-verified papers, code, datasets, simulators and hardware with one-line takeaways — plus every new robotics paper on arXiv, fetched and tagged by topic every day.

### 🌐 [Open the website → embodied-ai-radar.com](https://embodied-ai-radar.com/)

[![Website](https://img.shields.io/badge/website-live-0f6fde)](https://embodied-ai-radar.com/)
[![Glama MCP Server](https://img.shields.io/badge/MCP-Glama-10b981)](https://glama.ai/mcp/servers/hu-zlatan/embodied-ai-radar)
[![Daily arXiv intake](https://github.com/hu-zlatan/embodied-ai-radar/actions/workflows/intake.yml/badge.svg)](https://github.com/hu-zlatan/embodied-ai-radar/actions/workflows/intake.yml)
[![Verified links](https://github.com/hu-zlatan/embodied-ai-radar/actions/workflows/verify.yml/badge.svg)](https://github.com/hu-zlatan/embodied-ai-radar/actions/workflows/verify.yml)
[![License: MIT + CC BY 4.0](https://img.shields.io/badge/license-MIT%20%2B%20CC%20BY%204.0-lightgrey)](LICENSE-DATA.md)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshot-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshot-light.png">
  <img alt="Screenshot of the Embodied AI Radar website" src="docs/screenshot.png">
</picture>

**Live scale:** 2,070+ curated entries across 12 topics, 5,890+ recent arXiv papers, 890+ tracked open-source repositories, 33 venues, and 44 research labs — updated daily.

**CoRL 2026 (Nov 9–12, Austin):** the [program guide](https://embodied-ai-radar.com/venues/corl-2026-program.html) lists all 687 accepted papers by session and poster number, with filters and arXiv/code links, plus the 32 workshops.

**New to the field?** Follow the [reading path](https://embodied-ai-radar.com/start.html): 10 steps from RL and imitation basics through visuomotor policies, VLA models, simulation, locomotion and world models to hardware you can build — 41 hand-picked entries, each with a bilingual takeaway.

## Why this one

- **Verified.** Every curated arXiv ID is checked against arXiv and every link is checked by CI, weekly.
- **Fresh.** A GitHub Action pulls new cs.RO papers (plus robotics papers from cs.CV / cs.LG / cs.AI / cs.CL) every day and tags them by topic — they appear on the site without anyone touching the repo.
- **Fast & ergonomic UI.** Press `⌘K` / `Ctrl+K` / `/` from any page for instant global search, switch between manual light & dark themes, toggle **Cards / Compact** high-density browsing, read papers in a two-column workbench, and copy BibTeX or Markdown in one click — all zero-dependency static HTML/CSS/JS.
- **Searchable.** Instant search and filters (topic · robot type: arm, hand, humanoid, legged, drone… · accepted venue such as CoRL, NeurIPS, IROS · curated vs. daily · has code) on a fast static site that works on phones. Papers accepted at a venue also get a page per conference, e.g. [CoRL 2026](https://embodied-ai-radar.com/venues/corl-2026.html) ([all venues](https://embodied-ai-radar.com/venues/index.html)), and every robot type has its own page and Atom feed, e.g. [humanoid](https://embodied-ai-radar.com/robots/humanoid.html) · [dexterous hand](https://embodied-ai-radar.com/robots/hand.html) · [quadruped](https://embodied-ai-radar.com/robots/legged.html). You can also browse by lab or company, e.g. [NVIDIA](https://embodied-ai-radar.com/labs/nvidia.html) · [Stanford](https://embodied-ai-radar.com/labs/stanford.html) · [Shanghai AI Lab](https://embodied-ai-radar.com/labs/shanghai-ai-lab.html) ([all labs](https://embodied-ai-radar.com/labs/index.html)).
- **Signal, not just volume.** Each paper shows the GitHub stars of its code and, when it made [Hugging Face Daily Papers](https://huggingface.co/papers), its community upvotes (▲) — sort search by either, or browse the segmented trending shelf (HF Upvoted · Rising 7d · Most Starred) right on the home page.
- **Code tracker.** [Every curated repo](https://embodied-ai-radar.com/code.html) on one page: GitHub stars, stars gained this week, last update and detected license, with filters by topic and license.
- **Reusable & Agent-ready.** Download the full curated index as [`curated.json`](https://embodied-ai-radar.com/curated.json) or [`curated.csv`](https://embodied-ai-radar.com/curated.csv) (CC BY 4.0). For AI coding and research agents: [`llms.txt`](https://embodied-ai-radar.com/llms.txt) · [`latest.md`](https://embodied-ai-radar.com/latest.md) · [sharded JSON API](https://embodied-ai-radar.com/api/v1/manifest.json) · [Agent Skill (`SKILL.md`)](skill/SKILL.md) · [zero-dependency MCP server](scripts/radar_mcp.py).
- **Bilingual.** Every curated entry has a one-line takeaway in English and Chinese; the site has an EN / 中文 toggle.
- **Citable.** Every arXiv paper on the site supports one-click BibTeX and Markdown copy, and [`curated.bib`](https://embodied-ai-radar.com/curated.bib) bundles all curated papers (built from arXiv metadata). Every curated entry also has its own two-column shareable workbench page, e.g. [LEAP Hand](https://embodied-ai-radar.com/e/arxiv-2309-06440.html).

| What | How often |
|---|---|
| Daily arXiv feed ([site](https://embodied-ai-radar.com/feed.html) · [Atom](https://embodied-ai-radar.com/feed.xml); one Atom feed per topic, e.g. [VLA](https://embodied-ai-radar.com/topics/vla.xml)) | every day, automatically |
| Curated index (below and on the site) · agent picks from the daily feed ([Atom](https://embodied-ai-radar.com/picks.xml), a few a day, bilingual) | several times a week |
| [Weekly digest](digest/) | weekly |

## AI Agents & MCP Server

Embodied AI Radar ships a **zero-dependency stdio MCP server** (`scripts/radar_mcp.py`, Python 3.10+ stdlib only) alongside [`llms.txt`](https://embodied-ai-radar.com/llms.txt), [`latest.md`](https://embodied-ai-radar.com/latest.md), [sharded JSON API](https://embodied-ai-radar.com/api/v1/manifest.json), and [`skill/SKILL.md`](skill/SKILL.md). Listed on [Glama MCP Directory](https://glama.ai/mcp/servers/hu-zlatan/embodied-ai-radar).

- **Tools**: `radar_search` (bilingual EN/ZH search across 2,000+ curated & daily arXiv papers), `radar_trending` (latest picks, HF Daily Papers & rising repos), `radar_paper_detail` (fast lookup via monthly `/api/v1/by-arxiv/<YYMM>.json` shards), and `radar_daily_feed` (daily arXiv `cs.RO` intake).

**Claude Desktop / Cursor / Claude Code (`mcp.json`) — local script (zero install):**
```json
{
  "mcpServers": {
    "embodied-ai-radar": {
      "command": "python3",
      "args": ["/path/to/embodied-ai-radar/scripts/radar_mcp.py"]
    }
  }
}
```

**Or via `uvx` (once published to PyPI) / Gemini CLI extension:**
```bash
# Run via uvx
uvx embodied-ai-radar-mcp

# Install as a Gemini CLI extension
gemini extensions install https://github.com/hu-zlatan/embodied-ai-radar
```

## Topics

VLA & robot foundation models · manipulation & dexterous hands · tactile sensing · locomotion & humanoids · world models · navigation & embodied agents · perception, SLAM & 3D mapping · planning, control & safety · sim-to-real & simulators · datasets & benchmarks · hardware & open-source robots.

## Curated index

**Editor's rating:** ⭐⭐⭐ must-read (at most one per topic) · ⭐⭐ highly recommended · ⭐ recommended · no star = worth knowing. Each topic lists the rated entries first, then the newest picks; **All N entries** opens the complete list. Generated from [`data/curated/`](data/curated) — edit the YAML, not these lists.

<!-- radar:start -->

[VLA & Robot Foundation Models](#vla) · [Manipulation & Dexterous Hands](#manipulation) · [Tactile & Visuotactile Sensing](#tactile) · [Locomotion & Humanoids](#locomotion) · [World Models](#world-models) · [Navigation & Embodied Agents](#navigation) · [Perception, SLAM & 3D Mapping](#perception) · [Planning, Control & Safety](#control) · [Robot Learning: RL & Imitation](#learning) · [Sim-to-Real & Simulators](#sim) · [Datasets & Benchmarks](#datasets) · [Hardware & Open-Source Robots](#hardware)

<a id="vla"></a>
### VLA & Robot Foundation Models

_Vision-language-action models and generalist robot policies._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/vla.html)

- ⭐⭐⭐ **[π0: A Vision-Language-Action Flow Model for General Robot Control](https://arxiv.org/abs/2410.24164)** (2024) — A VLM backbone with a flow-matching action expert, trained across many robots, doing long dexterous tasks like laundry folding. · [code](https://github.com/Physical-Intelligence/openpi)
- ⭐⭐ **[$η_0$: On the Emergence of Robot Use Capabilities in Agentic Models](https://arxiv.org/abs/2612.40976)** (2026) — 27B agentic RUA via unified OpenETA interface: sim-only SFT (2,083 LIBERO demos) lifts RoboCasa 25.0%->50.4%; full model hits 88.5% LIBERO, 81.0% task-shift LIBERO-Pro (vs 0-0.8% VLAs), and 29/30 real Franka trials. · [code](https://github.com/OpenMOSS/OpenETA) · [project](https://openmoss.ai/OpenETA/index.html)
- ⭐⭐ **[A Pragmatic VLA Foundation Model](https://arxiv.org/abs/2601.18692)** (2026) — LingBot-VLA: an Apache-2.0 foundation model trained on about 20,000 hours of real data from nine dual-arm setups, tested on four platforms with 100 tasks each; code, base model and benchmark data are released. · [code](https://github.com/Robbyant/lingbot-vla) · [project](https://technology.robbyant.com/lingbot-vla)
- ⭐⭐ **[Bringing π₀.₅ to 60 Hz: Real-Time Inference for Dynamic Dexterous Manipulation](https://arxiv.org/abs/2612.42549)** (2026) — Pushes π₀.₅ to 60 Hz replanning on one RTX 5090 (9.64 ms inference, 25.2 ms tracking latency) via single-clock sync and a low-latency arm controller, hitting 99.7% across 23,414 bimanual throw-and-catch cycles.
- ⭐⭐ **[DirectAct: Action Experts Can Just Predict the Action Chunk without Denoising](https://arxiv.org/abs/2612.29037)** (2026) — Predicts full action chunks directly from zero embeddings without iterative denoising, speeding up VLA/WAM action experts 7.7-9.5x with parity on LIBERO, RoboTwin, and real Franka tasks. · [code](https://github.com/iPPLab/DirectAct)
- ⭐⭐ **[Embo-Harness: Towards Understanding Frontier-Model-as-Policy Harness](https://arxiv.org/abs/2611.31201)** (2026) — Studies four harness components (prompting, planning, execution, tool use) and distills a recipe favoring native visual reasoning over handcrafted priors. 83.3% on RoboLab-120 (+26.2); 15/20 zero-shot real trials. · [code](https://github.com/DravenALG/Embo-Harness) · [project](https://dravenalg.github.io/projects/Embo-Harness/)
- ⭐⭐ **[From Pixels to Actions - Towards Native Vision-Language-Action Policies](https://arxiv.org/abs/2611.06918)** (2026) — NEO-VLA drops the visual encoder: images and language evolve in one backbone and a flow-matching action expert reads several depths. Layer probing shows action signals often peak before the final visual layer. · [code](https://github.com/EvolvingLMMs-Lab/NEO) · [project](https://weichenfan.github.io/NEO-VLA-Page/)
- ⭐⭐ **[Open-HumanWAM: An Open Recipe for Scaling Human and Robot Experience for Embodied Foundation Models](https://arxiv.org/abs/2611.06817)** (2026) — Opens a 50,000-hour annotated egocentric video corpus with pipelines and checkpoints. Reports a log-linear law between pretraining hours and robot success, and 84.6% on RoboTwin 2.0 Clean2Random. · [code](https://github.com/DAGroup-PKU/HumanNet) · [project](https://dagroup-pku.github.io/open-humanscale/)
- ⭐⭐ **[PodeRUA: Pointing and Coding Turn Small VLMs into Robot-Use Agents](https://arxiv.org/abs/2612.45377)** (2026) — 2B VLM writes per-turn Python cells over 9 primitives without detectors or large models: 90.2% LIBERO, 58.7% LIBERO-PRO, 30.1% bimanual RoboDojo (vs 6.9% π₀.₅), 84.4% real Franka at 0.22 s/turn.
- ⭐⭐ **[PyRUA-Coder 1.0: Towards a Real-Time Open-World Robot-Use Agent](https://arxiv.org/abs/2612.17172)** (2026) — Code is the action: PyRUA-Coder adds line-level context to executable code and trains a 27B agent in simulation; 1 s per inference turn, 18-45x fewer tokens than a reasoning agent, and 57.1% on RoboTwin 2.0. · [project](https://dagroup-pku.github.io/PyRUA-Lean/coder/)
- ⭐⭐ **[RoLT: Robot Learning with Text](https://arxiv.org/abs/2612.30082)** (2026) — Standard VLM robot learning with plain text via sparse Ramer-Douglas-Peucker actions and 2-step visual inputs; hits 99.1% LIBERO, 88.9% RoboTwin 2.0, and 61.0% RoboCasa-GR1 at 15-20 Hz with zero idle time. · [code](https://github.com/facebookresearch/RoLT)
- ⭐⭐ **[RoboColosseum: Evaluating Physical Intelligence at Scale In-The-Wild](https://arxiv.org/abs/2611.02497)** (2026) — Blinded pairwise trials at 124 sites compare VLAs and frontier agents. Rankings barely agree across robots (W = 0.24), and open rankings poorly predict results after fine-tuning; no policy finishes a G1 task. · [code](https://github.com/RoboColosseum/robocolosseum-client) · [project](https://robocolosseum.ai/)

**[All 416 entries →](lists/vla.md)**

<a id="manipulation"></a>
### Manipulation & Dexterous Hands

_Imitation learning, diffusion policies, grasping, bimanual and dexterous manipulation._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/manipulation.html)

- ⭐⭐⭐ **[Diffusion Policy: Visuomotor Policy Learning via Action Diffusion](https://arxiv.org/abs/2303.04137)** (2023) — Generating action sequences by denoising handles multimodal demos far better than regression; now a standard IL baseline. · [code](https://github.com/real-stanford/diffusion_policy)
- ⭐⭐ **[AIRoA-0: Long-Horizon, Precise, Cross-Embodiment Manipulation from Handheld Data](https://arxiv.org/abs/2611.03815)** (2026) — Learned from 16,151 hours of handheld gripper demos with no robot data; reports 78% average success over ten tasks versus 27% for the best other VLA, and releases the dataset, weights and post-training recipe. · [code](https://github.com/airoa-org/AIRoA-0) · [project](https://a-0.airoa.io)
- ⭐⭐ **[HexaShell: A Universal Harness for Robot Coding Agents in Simulation and the Real World](https://arxiv.org/abs/2610.23479)** (2026) — A coding agent drives a bimanual robot through one command line; after each failure it reads the logs and writes or fixes small reusable tool programs. · [code](https://github.com/HexaFuture/HexaShell) · [project](https://hexafuture.ai/home/)
- ⭐⭐ **[LeanRetarget: Are We Overcomplicating Physics-Based Dexterous Retargeting?](https://arxiv.org/abs/2612.40583)** (2026) — Replaces complex physics-retargeting curricula and contact rewards with kinematic and actuator-aware action references before RL; hits 100% success across 50 DexRetargetBench sequences at 10x faster training. · [code](https://github.com/lean-retarget/lean-retarget) · [project](https://lean-retarget.github.io/)
- ⭐⭐ **[Look Ahead Together, Act Locally: Learning a Shared Predictive Brain for Multi-Robot Manipulation](https://arxiv.org/abs/2612.45387)** (2026) — Shared predictive Brain (3D future feature alignment) drives swappable per-robot Experts (even GR00T): lifts RoboFactory avg 62.0%->86.8% (Stack Cube 84%, Take Photo 72%) and RoboTwin 2.0 55.0%->73.5%. · [code](https://github.com/y-y-sheng/Look-Ahead-Together-Act-Locally) · [project](https://look-ahead-together.github.io)
- ⭐⭐ **[MiroHand: A Unified Multimodal Model for Egocentric Hand Reconstruction](https://arxiv.org/abs/2612.18207)** (2026) — Crop-free MoT model fusing full-frame RGB, camera rays, and optional depth for metric 3D egocentric hand reconstruction across pinhole/fisheye cameras; SOTA on six benchmarks and validated on real dexterous retargeting. · [code](https://github.com/miro-dynamics/mirohand) · [project](https://mirod.ai/en/blog/mirohand-1-0)
- ⭐⭐ **[Generalizable Humanoid Manipulation with 3D Diffusion Policies](https://arxiv.org/abs/2410.10803)** (2024) — iDP3: whole-upper-body teleop, a 25-DoF humanoid with 3D LiDAR, and an improved 3D Diffusion Policy for noisy human data, aiming at skills beyond a single scene. · [code](https://github.com/YanjieZe/Improved-3D-Diffusion-Policy) · [project](https://humanoid-manipulation.github.io/)
- ⭐⭐ **[Universal Manipulation Interface: In-The-Wild Robot Teaching Without In-The-Wild Robots](https://arxiv.org/abs/2402.10329)** (2024) — A handheld gripper with a GoPro collects demos anywhere; policies transfer directly to robot arms. · [code](https://github.com/real-stanford/universal_manipulation_interface)
- ⭐⭐ **[Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware](https://arxiv.org/abs/2304.13705)** (2023) — ALOHA + ACT — a ~$20k bimanual teleop rig and an action-chunking Transformer that learns precise tasks from ~50 demos. · [code](https://github.com/tonyzhaozh/act)
- ⭐ **[AgenDexGrasp: Universal Cross-Embodiment Dexterous Grasping with Agent-Learned Skills](https://arxiv.org/abs/2612.37328)** (2026) — Coding agent synthesizes URDF-calibrated geometry-conditioned code policies for universal dexterous grasping, enabling zero-shot cross-embodiment transfer with 87.1% mean success across 10 tasks.
- ⭐ **[Constraint-Decomposed Impedance Control from Generative Policy for Articulated Object Manipulation](https://arxiv.org/abs/2610.16316)** (2026) — CoRL 2026 Spotlight. Addresses impedance gain selection for articulated tasks such as doors, bolts and drawers, where neural policies may violate kinematic constraints. · [code](https://github.com/erickun0125/constraint-decomposed-impedance-control) · [project](https://erickun0125.github.io/constraint-decomposed-impedance/)
- ⭐ **[DexWAR: Reliable Dexterous Manipulation via World Model-Guided Action Refinement](https://arxiv.org/abs/2612.41909)** (2026) — Torque-augmented world model predicts visual features and load torques to refine VLA dexterous actions via frozen-weight inference gradients: 65.42% on DexSuite and 41.5% (+14.5pp) on real industrial assembly.

**[All 281 entries →](lists/manipulation.md)**

<a id="tactile"></a>
### Tactile & Visuotactile Sensing

_Tactile sensors, touch representations and contact-rich control._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/tactile.html)

- ⭐⭐⭐ **[DIGIT: A Novel Design for a Low-Cost Compact High-Resolution Tactile Sensor with Application to In-Hand Manipulation](https://arxiv.org/abs/2005.14679)** (2020) — An inexpensive, compact GelSight-style fingertip sensor that made vision-based touch widely accessible. · [code](https://github.com/facebookresearch/digit-interface)
- ⭐⭐ **[Belief in Hand: Purely Tactile Object Reorientation from Unknown Initial Poses](https://arxiv.org/abs/2612.39744)** (2026) — First goal-conditioned, purely tactile in-hand object reorientation from unknown initial poses via Flow-Matching Denoising Particle Filter and Disentangled Tandem Q-Learning: 92% sim, 76-95% zero-shot real hand.
- ⭐⭐ **[Learning Heterogeneous Tactile Representation for General Dexterous Manipulation](https://arxiv.org/abs/2611.12806)** (2026) — LingBot-Touch learns one representation across piezoresistive, magnetic and visuotactile sensors. Its tactile tokens plug into diffusion policies and VLAs (π0.5, LingBot-VLA); gains in sim and on real robots. · [code](https://github.com/Robbyant/lingbot-touch) · [project](https://technology.robbyant.com/lingbot-touch)
- ⭐⭐ **[Touch-AoE: Joint Tactile and Geometric Modeling of Egocentric Hand Manipulation](https://arxiv.org/abs/2612.37032)** (2026) — FeelFormer jointly predicts 3D hand pose, surface interaction fields, contact, and tactile response from egocentric RGB, releasing 24h mocap-tactile GT and 100h pseudo-labels with real dexterous-hand transfer. · [code](https://github.com/ant-research/Touch-AoE) · [project](https://ant-research.github.io/Touch-AoE/)
- ⭐ **[RoboTouch: Benchmarking the Robustness of Visuo-Tactile Manipulation under Tactile Observation Failures](https://arxiv.org/abs/2612.24575)** (2026) — Benchmark built on UniVTAC evaluating visuo-tactile manipulation robustness under realistic tactile sensor failures, accompanied by a 30-page report, interactive demos, and open-source code. · [code](https://github.com/yanglei18/RoboTouch) · [project](https://yanglei18.github.io/RoboTouch-Project/)
- ⭐ **[TacMimic: Tactile-Aware World Model Is All You Need for Dexterous Hand-Object Tracking Control](https://arxiv.org/abs/2612.30622)** (2026) — Tactile-aware world model for dexterous hand-object tracking with sharper one-step motion prediction and Jacobian estimates; zero-shot Wuji Hand 2 completes 23 consecutive rotations without tactile feedback.
- ⭐ **[Touch in the Loop: Hierarchical Visuo-Tactile World Action Models for Contact-Rich Manipulation](https://arxiv.org/abs/2612.13532)** (2026) — Visuo-tactile WAM with feedback at three timescales: it predicts video, touch and actions and corrects actions with live touch; 73.75 average task score, +23 over the strongest baseline. · [code](https://github.com/bl9cksheep/touch-in-the-loop-code) · [project](https://bl9cksheep.github.io/touch-in-the-loop/)
- ⭐ **[TouchICL: Efficient and Evolving Tactile In-Context Learning for Contact-Rich Robot Manipulation](https://arxiv.org/abs/2612.37035)** (2026) — Training-free tactile ICL framework with contact-aware context and adaptive reasoning, lifting sim success 78.59%->85.92% (-57.0% time, -60.7% tokens) and real-world RM75 success 45.0%->85.0%. · [project](https://jeffry-wen.github.io/TouchICL-Project-Page/)
- ⭐ **[Visible Touch: Rendering Contact for Visuomotor Policies](https://arxiv.org/abs/2609.14156)** (2026) — CoRL 2026 Spotlight. Brings contact into image-conditioned policies by rendering it, targeting the gap left by approaches that need tactile hardware, separate tactile encoders or non-image backbones. · [code](https://github.com/qaz1678249/visibletouch) · [project](https://visibletouch.github.io/)
- **[DexFIT: Force Informed Transfer for Dexterous Manipulation using Kinematically Isomorphic Tactile Glove](https://arxiv.org/abs/2612.10136)** (2026) — 16-DoF kinematically isomorphic tactile glove transfers human fingertip forces to a robot hand with zero retargeting; a vision-free Diffusion Policy with adaptive force control hits 100% on bulb screwing. · [project](https://jaylee00.github.io/Dex-FIT/)
- **[SHEAR: Shaping Contact-Rich Assembly Policies with 1-DOF Compressive Force Feedback at Demonstration Time](https://arxiv.org/abs/2612.16675)** (2026) — SpaceMouse demos miss force; SHEAR adds an open-source $50 1-DOF compressive knob that renders contact force along the commanded motion. 30 demos in 10 minutes give 25% higher insertion success at lower contact force. · [project](https://jdi-5701.github.io/SHEAR)
- **[TACT: Tactile Adaptive Control by Tuning Generative Noise for Dexterous Hands](https://arxiv.org/abs/2612.14276)** (2026) — Grip force as a direction in a flow-matching policy's initial noise: moving it commands a quantile of demonstrated grip force. TACT holds a stable grasp in 85.7% of sim episodes and 81.3% of 80 real trials. · [project](https://jingliangli.com/TACT/)

**[All 100 entries →](lists/tactile.md)**

<a id="locomotion"></a>
### Locomotion & Humanoids

_Legged locomotion, humanoid whole-body control and parkour._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/locomotion.html)

- ⭐⭐⭐ **[Learning to Walk in Minutes Using Massively Parallel Deep Reinforcement Learning](https://arxiv.org/abs/2109.11978)** (2021) — Thousands of parallel GPU environments train a quadruped walking policy in minutes; legged_gym became a standard starter. · [code](https://github.com/leggedrobotics/legged_gym)
- ⭐⭐ **[Do as SIMON Says: Agentic Self-Improving Motion Synthesis for Humanoid Robots](https://arxiv.org/abs/2612.35514)** (2026) — Agentic 50 Hz humanoid motion programmer with HERO-S tracker: solves 98.4% of 1,856 sim scenes (100% w/ 8 agents), compiles to $0-LLM SIMON-Gen (89/90 SIMPLE), and hits 88.3% (53/60) on real Unitree G1. · [project](https://simon-agentic-humanoid.github.io/)
- ⭐⭐ **[GRAIL: Generating Humanoid Loco-Manipulation from World Models](https://arxiv.org/abs/2606.05160)** (2026) — CoRL 2026 Oral. A fully virtual pipeline for humanoid loco-manipulation data: grounds video world models in 3D assets and simulator-ready scenes, with no teleoperation or physical setups. · [code](https://github.com/NVlabs/GRAIL) · [project](https://research.nvidia.com/labs/dair/grail/)
- ⭐⭐ **[HomeBody: A Humanoid That Explores, Remembers, and Acts on Its Own](https://arxiv.org/abs/2612.36163)** (2026) — Open-source Unitree G1 platform combining autonomous indoor exploration, LiDAR-SLAM reconstruction, and off-the-shelf VLM orchestration over five loco-manipulation skills without extra policy training. · [code](https://github.com/Stanford-TML/homebody) · [project](https://tml.stanford.edu/homebody/)
- ⭐⭐ **[Motion Mamba 2.0: Autoregressive Diffusion Mamba for Long-Horizon Humanoid Control](https://arxiv.org/abs/2611.29897)** (2026) — Mamba-based root-body diffusion with resumable recurrent states and persistent content memory; CUDA-graph execution cuts latency 1685 to 276 ms (6.14x). Real G1: text-guided composition, interactive locomotion. · [code](https://github.com/AIGeeksGroup/MotionMamba2.0) · [project](https://aigeeksgroup.github.io/MotionMamba2.0)
- ⭐⭐ **[Perceptive Humanoid Motion from Simulation](https://arxiv.org/abs/2611.06908)** (2026) — HALO trains humanoid skills on vision-language-motion data synthesised in a thousand procedural homes, so data scales with compute. Reports zero-shot transfer: 91% over 360 trials in six real environments. · [code](https://github.com/apple-aiml-research/ml-halo) · [project](https://apple-aiml-research.github.io/ml-halo/)
- ⭐⭐ **[BeyondMimic: From Motion Tracking to Versatile Humanoid Control via Guided Diffusion](https://arxiv.org/abs/2508.08241)** (2025) — One motion-tracking recipe with shared hyperparameters learns agile skills (cartwheels, flip-kicks); a guided latent diffusion model composes them for new goals like joystick control, zero-shot on hardware. · [code](https://github.com/HybridRobotics/whole_body_tracking)
- ⭐⭐ **[SONIC: Supersizing Motion Tracking for Natural Humanoid Whole-Body Control](https://arxiv.org/abs/2511.07820)** (2025) — Tests scaling on humanoid control: more network, data and compute yield a generalist motion-tracking foundation model, with no manual reward engineering.
- ⭐⭐ **[Real-World Humanoid Locomotion with Reinforcement Learning](https://arxiv.org/abs/2303.03381)** (2023) — A causal Transformer policy trained in simulation walks a full-size humanoid outdoors, zero-shot.
- ⭐⭐ **[DeepMimic: Example-Guided Deep Reinforcement Learning of Physics-Based Character Skills](https://arxiv.org/abs/1804.02717)** (2018) — Showed RL can imitate a wide range of motion clips, flips and spins included, while staying robust. The motion-imitation template much humanoid work builds on. · [code](https://github.com/xbpeng/DeepMimic)
- ⭐ **[CMP: Robust Whole-Body Tracking for Loco-Manipulation via Competence Manifold Projection](https://arxiv.org/abs/2604.07457)** (2026) — CoRL 2026 Spotlight. Hardens whole-body end-effector tracking for legged manipulators against out-of-distribution inputs such as sensor noise or infeasible commands, using a frame-wise single-step safety manifold. · [project](https://shepherd1226.github.io/CMP)
- ⭐ **[LoNG: Learning Unified Humanoid Locomotion, Navigation, and Gaze](https://arxiv.org/abs/2612.15247)** (2026) — Loco, navigation and gaze in one policy and stage, no references or teacher: separate stability and navigation critics plus a self-supervised gaze prior; 80.9% of goals in obstacle/maze terrain, against at most 20.2%.

**[All 240 entries →](lists/locomotion.md)**

<a id="world-models"></a>
### World Models

_Learned dynamics, video world models, world action models (WAM) and model-based RL for embodied agents._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/world-models.html)

- ⭐⭐⭐ **[Mastering Diverse Domains through World Models](https://arxiv.org/abs/2301.04104)** (2023) — DreamerV3 — one set of hyperparameters works across 150+ tasks, including collecting diamonds in Minecraft from scratch. · [code](https://github.com/danijar/dreamerv3)
- ⭐⭐ **[Cosmos 3: Omnimodal World Models for Physical AI](https://arxiv.org/abs/2606.02800)** (2026) — A family of omnimodal models that handles language, image, video, audio and action in one mixture-of-transformers, folding VLMs, video generators, world simulators and world-action models into a single framework. · [code](https://github.com/nvidia/cosmos) · [project](https://research.nvidia.com/labs/cosmos-lab/cosmos3/)
- ⭐⭐ **[DreamDojo: A Generalist Robot World Model from Large-Scale Human Videos](https://arxiv.org/abs/2602.06949)** (2026) — A foundation world model pretrained on 44k hours of egocentric human video, using continuous latent actions as proxies for missing labels, then post-trained on small robot datasets. · [code](https://github.com/NVIDIA/DreamDojo) · [project](https://dreamdojo-world.github.io/)
- ⭐⭐ **[DreamTamer: From Lucky Samples to Reliable Futures in Action Conditioned World Models](https://arxiv.org/abs/2612.39173)** (2026) — RL post-training targeting outcome-determining early denoising steps with motion-aware rewards cuts ACWM seed variance across Ctrl-World/DreamDojo/Genie Envisioner and lifts RoboArena recall from 72.7% to 90.6%. · [code](https://github.com/robbyant-research/DreamTamer) · [project](https://robbyant-research.github.io/DreamTamer-projpage/)
- ⭐⭐ **[Drift-WAM: Tailoring Video and Action Objectives for One-Step World-Action Models](https://arxiv.org/abs/2612.29867)** (2026) — Direct one-step WAM training via Future Video Alignment and per-component drifting loss without a teacher or distillation; hits 92.6% on RoboTwin 2.0 at 45.5 ms/chunk (3.9x faster) and leads four real-robot tasks. · [project](https://63days.github.io/drift-wam)
- ⭐⭐ **[MoRA-World: A World Robots Can Practice In](https://arxiv.org/abs/2612.40964)** (2026) — Hybrid neural simulator fusing 3D guidance and video generation pretrained on 5,000+h (7 robots + hands); 4-step distillation enables 24 fps live VR teleop, and OMP data boosts mean real-robot success 18%->66%. · [code](https://github.com/morphi-ai/MoRA-World) · [project](https://morphi-ai.github.io/world-engine/)
- ⭐⭐ **[OpenWAM: An Open, Modular Exploration Towards Systematic World-Action Model Pretraining](https://arxiv.org/abs/2609.07398)** (2026) — An open research stack that splits world-action models into composable modules, then runs controlled studies on what to inherit from video priors and how world and action learning interact. · [code](https://github.com/OpenWAM-Official/OpenWAM) · [project](https://openwam-official.github.io/)
- ⭐⭐ **[RoboJEPA: Scaling Robotic Latent World Models](https://arxiv.org/abs/2610.10515)** (2026) — A JEPA world model trained across 12 robot embodiments; its imagination error follows a power law in compute, so model quality can be predicted beyond the fitted scale. · [code](https://github.com/facebookresearch/robo_jepa) · [project](https://robojepa.github.io/)
- ⭐⭐ **[Roll-JEPA: Compressing the World Without Losing Control](https://arxiv.org/abs/2612.37438)** (2026) — Compact JEPA world-compression policy (20M params): hits 96.7% on 40 LIBERO tasks in 2h on 1x RTX 5090, 64.3% on DexJoCo, and 86.3%/83.7% on RoboTwin 2.0 while cutting feature rank by 79%. · [code](https://github.com/teee000/Roll-JEPA) · [project](https://teee000.github.io/Roll-JEPA/)
- ⭐⭐ **[WAM Beats VLA on Most Tasks in a Controlled Comparison](https://arxiv.org/abs/2612.41454)** (2026) — Controlled study of W-WAM vs Q-VLA across 114 sim tasks (62W-20T-32L): video co-training adds 10.65-16.00 pp even without inference video generation, and future video token attention adds 0.50-4.67 pp. · [code](https://github.com/iPPLab/WAM-vs-VLA) · [project](https://huggingface.co/ipplab/WAM-vs-VLA)
- ⭐⭐ **[World Action Models: A Survey](https://arxiv.org/abs/2606.20781)** (2026) — Separates WAMs from world models, video generators and VLAs, then sorts work by what is generated (rendered, latent or none) and how it is built; concludes the field is moving toward generating less of the future. · [project](https://world-action-models.github.io/)
- ⭐⭐ **[WorldAtlas: A Unified Large-Scale Benchmark for World Generation toward World Intelligence](https://arxiv.org/abs/2612.29238)** (2026) — Unified 10,000-instance benchmark evaluating video, 3D, 4D, and interactive world models on rendering, spatiotemporal state persistence, physics, action control, and 30s/60s closed-loop memory. · [code](https://github.com/OpenEnvision/WorldAtlas) · [project](https://openenvision.org/WorldAtlas)

**[All 247 entries →](lists/world-models.md)**

<a id="navigation"></a>
### Navigation & Embodied Agents

_Vision-language navigation, embodied question answering, mobile manipulation and LLM planners._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/navigation.html)

- ⭐⭐⭐ **[Do As I Can, Not As I Say: Grounding Language in Robotic Affordances](https://arxiv.org/abs/2204.01691)** (2022) — SayCan — an LLM proposes steps and learned value functions score what the robot can actually do right now.
- ⭐ **[Driving, Fast or Slow? Neuro-Symbolic Guidance for Motion Prediction in Multi-Modal Ground Mobility](https://arxiv.org/abs/2606.15251)** (2026) — TraCS adds interpretable, probabilistic traffic-rule logic to black-box motion predictors, generated from natural-language regulations; reports consistent gains on Argoverse 2. Oral.
- ⭐ **[EmbodiedExploreGym: Completing Embodied Tasks through Exploration, Interaction, and Memory](https://arxiv.org/abs/2611.36464)** (2026) — An UnrealZoo-based 3D gym and 307-task benchmark (12 types, 11 scenes) for MLLM embodied agents; reports 67.43% task completion by the best of 12 models, Gemini-4-Argon, with long-term memory key. · [code](https://github.com/NJU-LINK/EmbodiedExploreGym) · [project](https://nju-link.github.io/EmbodiedExploreGym.github.io/)
- ⭐ **[ViNT: A Foundation Model for Visual Navigation](https://arxiv.org/abs/2306.14846)** (2023) — A Transformer navigation policy trained on many robots' driving data that adapts to new goal types and robots with light fine-tuning. · [code](https://github.com/robodhruv/visualnav-transformer)
- ⭐ **[GNM: A General Navigation Model to Drive Any Robot](https://arxiv.org/abs/2210.03370)** (2022) — The predecessor of ViNT — one goal-conditioned navigation policy trained on pooled data from several different robots, which transfers to new robots including ones not seen in training. · [code](https://github.com/robodhruv/visualnav-transformer)
- ⭐ **[The Marathon 2: A Navigation System](https://arxiv.org/abs/2003.00368)** (2020) — The paper behind Nav2, the standard ROS 2 navigation stack - behavior-tree orchestration of planners, controllers and recovery behaviors, validated by long marathon runs on real robots. · [code](https://github.com/ros-navigation/navigation2)
- **[A Simple Yet Effective Agent for Open-World Aerial Object Search](https://arxiv.org/abs/2611.34115)** (2026) — SimpleUAV uses a frozen off-the-shelf VLM with local geometry and depth checks—no persistent map or training—reaching 41.61% SR on UAV-ON (vs 23.80%) and +19.66% Full SR on TravelUAV. · [code](https://github.com/beilu-zhuma/SimpleUAV)
- **[SAFARI: Target-Adaptive Search over Functional Regions for Zero-Shot Object Navigation](https://arxiv.org/abs/2612.18237)** (2026) — Groups objects into functional regions and uses VLM Region-Frontier Reasoning to mask low-relevance frontiers and trigger closer re-observation, achieving top SPL across HM3D-OVON, HM3D-v1, and HM3D-v2. · [code](https://github.com/Kaibooo/SAFARI) · [project](https://kaibooo.github.io/SAFARI/)
- **[STEMFly: Enhancing UAV Vision-Language Navigation via Sensor Grounding, Temporal Diversity and Episodic Memory](https://arxiv.org/abs/2612.11683)** (2026) — Integrates multimodal sensor grounding, diversity-selected temporal sequences, and episodic memory termination checks for outdoor UAV-VLN, beating TravelUAV by +7.89% SR and -9.25 m error on OpenUAV. · [code](https://github.com/iLearn-Lab/NeurIPS26-STEMFly)
- **[Decoupling Spatial Memory in Navigation World Models](https://arxiv.org/abs/2612.09794)** (2026) — Navigation world models memorize a scene's layout, not action dynamics; absolute pose stays decodable. DS-NWM strips the shortcut with a pose probe and adversarial training, improving unseen-scene prediction.
- **[EleNav: Sim-to-Real Social Navigation in Dynamic Elevator Scenes with a Code World Model](https://arxiv.org/abs/2612.07016)** (2026) — Sim-to-real social elevator navigation: a code world model generates training worlds and an action-chunk policy reasons over pedestrians, doors and geometry; 94.6% over 480 simulated worlds and 56/60 real lobby trials. · [project](https://li-yitong.github.io/EleNav/)
- **[ActiveMoMa: Distilling Verified Active Recovery for Efficient Agentic Mobile Manipulation](https://arxiv.org/abs/2612.03729)** (2026) — Agentic mobile manipulation framework that verifies teacher retry proposals by executing them from saved failure states, teaching when to retry or replan. 72.4% on six unseen tasks, within one point of its teacher. · [project](https://activemoma.github.io/)

**[All 112 entries →](lists/navigation.md)**

<a id="perception"></a>
### Perception, SLAM & 3D Mapping

_Visual / LiDAR SLAM and odometry, 3D reconstruction, object pose, depth and open-vocabulary scene maps for robots._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/perception.html)

- ⭐⭐⭐ **[ORB-SLAM3: An Accurate Open-Source Library for Visual, Visual-Inertial and Multi-Map SLAM](https://arxiv.org/abs/2007.11898)** (2020) — The go-to feature-based SLAM library — monocular, stereo and RGB-D, with IMU fusion and multi-map relocalization. · [code](https://github.com/UZ-SLAMLab/ORB_SLAM3)
- ⭐⭐ **[Delta3R: Delta Memory for Streaming 3D Reconstruction](https://arxiv.org/abs/2612.31363)** (2026) — Streaming 3D reconstruction via Frame-wise Delta Attention and anchored sliding-window memory; caps peak memory at 11.9 GiB up to 10k frames and lifts SpatialBench Dense AUC@30 (+2.6), depth (+9.7), and F-Score (+4.6). · [code](https://github.com/Wang-pengfei/WorldMirror-3) · [project](https://dekuliutesla.github.io/delta3r.github.io/)
- ⭐⭐ **[One Native MLLM to Unify Streaming Spatial Reasoning and Reconstruction](https://arxiv.org/abs/2612.41456)** (2026) — Uspace unifies causal streaming 3D depth/pose reconstruction and spatial QA in one native MLLM with StreamLink temporal encoding: 74.2 on VSI-Bench, 96.1% timing accuracy on Stream3D-Bench, at ~33 ms/frame. · [code](https://github.com/H-EmbodVis/Uspace) · [project](https://h-embodvis.github.io/Uspace/)
- ⭐⭐ **[Segment Anything](https://arxiv.org/abs/2304.02643)** (2023) — SAM — a promptable segmentation model (points, boxes, masks) trained on 1B+ masks; a standard building block for object masks in robot perception pipelines. · [code](https://github.com/facebookresearch/segment-anything)
- ⭐ **[Memor: Scaling Flexible Memory Decoding for Spatial Intelligence](https://arxiv.org/abs/2612.38632)** (2026) — 6B pose-and-geometry-pretrained latent scene memory (offline/online): matches or beats SfM on up to 2,048 views without BA; frozen-backbone decoders rival specialists on 4D tracking, 3D grounding, navigation, and NVS. · [code](https://github.com/facebookresearch/memor) · [project](https://facebookresearch.github.io/memor/)
- ⭐ **[Spatial Intelligence: Foundations, Architectures, Methodologies, Applications and Challenges](https://arxiv.org/abs/2612.31362)** (2026) — 662-page spatial intelligence handbook (3,026 citations, 574 datasets/benchmarks) synthesizing 2D/3D/4D representations, perception-to-generation pipelines, world models, and embodied AI applications. · [code](https://github.com/spatial-agi/awesome-spatial-intelligence) · [project](https://spatial-agi.github.io/)
- ⭐ **[FoundationStereo: Zero-Shot Stereo Matching](https://arxiv.org/abs/2501.09898)** (2025) — Stereo depth model trained on large synthetic data that reports strong zero-shot accuracy on real scenes — a drop-in depth source for stereo-camera robots. · [code](https://github.com/NVlabs/FoundationStereo)
- ⭐ **[SAM 3: Segment Anything with Concepts](https://arxiv.org/abs/2511.16719)** (2025) — Segments and tracks every instance of a concept given a short noun phrase or image exemplar, in images and video; trained with a data engine covering 4M concept labels, with open weights and the SA-Co benchmark. · [code](https://github.com/facebookresearch/sam3)
- ⭐ **[VGGT: Visual Geometry Grounded Transformer](https://arxiv.org/abs/2503.11651)** (2025) — One feed-forward transformer predicts cameras, depth, point maps and tracks for many views at once, in about a second. · [code](https://github.com/facebookresearch/vggt)
- ⭐ **[Depth Anything V2](https://arxiv.org/abs/2406.09414)** (2024) — Trains a large teacher only on synthetic images with precise depth, then pseudo-labels many real images to train smaller students; gives sharper, more robust monocular depth than V1. · [code](https://github.com/DepthAnything/Depth-Anything-V2)
- ⭐ **[Depth Anything: Unleashing the Power of Large-Scale Unlabeled Data](https://arxiv.org/abs/2401.10891)** (2024) — Monocular depth model trained on tens of millions of pseudo-labelled images; a common off-the-shelf depth prior for robots. · [code](https://github.com/LiheYoung/Depth-Anything)
- ⭐ **[FAST-LIVO2: Fast, Direct LiDAR-Inertial-Visual Odometry](https://arxiv.org/abs/2408.14035)** (2024) — FAST-LIVO2 — fuses LiDAR, camera and IMU in one filter with direct (feature-free) updates for both sensors, sharing a single voxel map where image patches are attached to LiDAR points. · [code](https://github.com/hku-mars/FAST-LIVO2)

**[All 79 entries →](lists/perception.md)**

<a id="control"></a>
### Planning, Control & Safety

_Motion planning, trajectory optimization, MPC, safety filters and safe learning-based control._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/control.html)

- ⭐⭐⭐ **[cuRobo: Parallelized Collision-Free Minimum-Jerk Robot Motion Generation](https://arxiv.org/abs/2310.17274)** (2023) — GPU-parallel motion generation for arms — many trajectory optimizations run at once, giving collision-free, smooth plans in milliseconds. · [code](https://github.com/NVlabs/curobo)
- ⭐ **[From Policies to Systems: Characterizing and Optimizing Embodied AI Execution with EmbodiedPerf](https://arxiv.org/abs/2612.40954)** (2026) — Interference-aware embodied systems benchmark across edge/server GPUs; its Policy Backbone runtime cuts control P99 latency up to 5.8x on Jetson Thor (3.0x H100, 2.8x Orin) and lifts humanoid landing 28->47/50. · [code](https://github.com/wan-research-group/EmbodiedPerf) · [project](https://wan-research-group.github.io/EmbodiedPerf/)
- ⭐ **[cuRoboV2: Dynamics-Aware Motion Generation with Depth-Fused Distance Fields for High-DoF Robots](https://arxiv.org/abs/2603.05493)** (2026) — cuRoboV2 adds torque-aware B-spline trajectory optimization and GPU-native TSDF/ESDF perception for high-DoF robots. · [code](https://github.com/NVlabs/curobo)
- ⭐ **[PyRoki: A Modular Toolkit for Robot Kinematic Optimization](https://arxiv.org/abs/2505.03728)** (2025) — PyRoki: a modular, cross-platform kinematic optimization toolkit that runs natively on CPU, GPU and TPU. · [code](https://github.com/chungmin99/pyroki) · [project](https://pyroki-toolkit.github.io)
- ⭐ **[Planning with Diffusion for Flexible Behavior Synthesis](https://arxiv.org/abs/2205.09991)** (2022) — Diffuser — treats planning as denoising whole trajectories, so goals and rewards can steer sampling; an early link between diffusion and control. · [code](https://github.com/jannerm/diffuser)
- ⭐ **[Predictive Sampling: Real-time Behaviour Synthesis with MuJoCo](https://arxiv.org/abs/2212.00541)** (2022) — Introduces MuJoCo MPC (MJPC), an interactive tool for real-time predictive control in MuJoCo, and shows that a simple sampling-based planner is a strong baseline for contact-rich behaviours. · [code](https://github.com/google-deepmind/mujoco_mpc)
- ⭐ **[legged_control](https://github.com/qiayuanl/legged_control)** (2022) — Open-source NMPC + whole-body control + state-estimation stack for quadrupeds built on OCS2 and ros-control, with a sim-to-real path; a popular starting point for model-based legged control.
- ⭐ **[Jerk-limited Real-time Trajectory Generation with Arbitrary Target States](https://arxiv.org/abs/2105.04830)** (2021) — Ruckig — open-source C++/Python library for time-optimal, jerk-limited online trajectories to any target position, velocity and acceleration; a common drop-in for smooth arm motion on real controllers. · [code](https://github.com/pantor/ruckig)
- ⭐ **[OCS2: Optimal Control for Switched Systems](https://github.com/leggedrobotics/ocs2)** (2021) — C++ toolbox for nonlinear MPC on switched systems (SLQ, DDP, SQP) with robot examples for legged robots and mobile manipulators; the base of many open-source legged MPC + whole-body control stacks.
- ⭐ **[OSQP: An Operator Splitting Solver for Quadratic Programs](https://arxiv.org/abs/1711.08013)** (2020) — A fast, robust ADMM-based QP solver with warm starting and embedded C code generation; widely used inside MPC and whole-body controllers. · [code](https://github.com/osqp/osqp)
- ⭐ **[Crocoddyl: An Efficient and Versatile Framework for Multi-Contact Optimal Control](https://arxiv.org/abs/1909.04947)** (2019) — An open-source DDP-based solver for contact-rich trajectory optimization, widely used for legged and humanoid motion generation and MPC. · [code](https://github.com/loco-3d/crocoddyl)
- ⭐ **[MoveIt 2](https://moveit.ai/)** (2019) — The ROS 2 manipulation framework - motion planning, inverse kinematics, collision checking and real-time servoing for robot arms. · [code](https://github.com/moveit/moveit2)

**[All 73 entries →](lists/control.md)**

<a id="learning"></a>
### Robot Learning: RL & Imitation

_Reinforcement learning, imitation learning and policy post-training methods for robots, on any embodiment._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/learning.html)

- ⭐⭐⭐ **[Proximal Policy Optimization Algorithms](https://arxiv.org/abs/1707.06347)** (2017) — The clipped policy-gradient method behind most GPU-parallel sim-to-real locomotion and dexterity training.
- ⭐⭐ **[Parallelizing Flows for One-Pass Action Generation](https://arxiv.org/abs/2612.37079)** (2026) — OneFlow pipelines staggered action chunks to denoise any pretrained flow policy, VLA, or WAM in one forward pass: matches multi-step quality with up to 30x speedup (9.77 ms GR00T N1.7, 16.62 ms Fast-WAM). · [code](https://github.com/ky-ji/OneFlow) · [project](https://ky-ji.github.io/oneflow/)
- ⭐⭐ **[RUA-R1: Scaling Reinforcement Learning across Heterogeneous Simulators for Robot-Use Agents](https://arxiv.org/abs/2612.41437)** (2026) — Online RL (DAGPO) across 13,890 scenarios (7 sims, 5 physics engines, 10 embodiments): hits 80.0% avg (+60.1 pp) across 4 suites (89.0% LIBERO, 88.3% LIBERO-PRO) and zero-shot real transfer with up to 3.1x speedup. · [code](https://github.com/RLinf/RLinf/tree/reproduce/rua-r1) · [project](https://rua-r1.github.io/)
- ⭐⭐ **[Scaling Physical Intelligence through Verifiable Experience](https://arxiv.org/abs/2612.41881)** (2026) — Closed-loop offline RSI in physics-calibrated sims evolves demonstration-free on-device policies (zero cloud calls): 100.0% LIBERO, 94.80% RoboTwin 2.0, 80.08% RoboLab-120, 86.6% RoboDojo, and 95.84 PDMS NAVSIM v1. · [project](https://www.synthoid.cn/verifiable-experience-rsi/)
- ⭐⭐ **[Scaling in Games: Continued Pre-Training For Embodied Agents In Diverse Virtual Worlds](https://arxiv.org/abs/2610.28698)** (2026) — Continued pre-training study for game-playing agents: 120 runs over 0.8B–27B models, 50–1,600 h of data and multi-world mixes; reports diversity aids transfer to related worlds, little to distant ones. · [code](https://github.com/THUSI-Lab/GameScaling) · [project](https://gamescaling.github.io)
- ⭐⭐ **[Precise and Dexterous Robotic Manipulation via Human-in-the-Loop Reinforcement Learning](https://arxiv.org/abs/2410.21845)** (2024) — HIL-SERL — real-world RL with human corrections, reported to reach near-perfect success on precise assembly and dynamic tasks after a few hours of training. · [code](https://github.com/rail-berkeley/hil-serl)
- ⭐ **[Agent-Guided Reinforcement Learning for Robot Policy Improvement](https://arxiv.org/abs/2612.38679)** (2026) — Asynchronous tool-using foundation agent diagnoses failed rollouts offline to steer online RL refinement of frozen pi0.5; the deployed agent-free policy hits 88% across 10 LIBERO tasks in 18% fewer steps than DAgger.
- ⭐ **[Control-Ready Uncertainty for Trajectory Diffusion](https://arxiv.org/abs/2610.12431)** (2026) — SCOPE gives diffusion trajectory models calibrated uncertainty tubes without Monte Carlo sampling, by distilling score curvature; tested in crowd navigation and Franka manipulation. · [project](https://zackaxue.github.io/SCOPE-project-page/)
- ⭐ **[Diffusion ReRoll: Revisable Denoising for Robotic Sequential Prediction](https://arxiv.org/abs/2607.19919)** (2026) — CoRL 2026 Spotlight. Diffusion sequence prediction with selective re-noising, so segments of the horizon can be refined again using context from the rest. · [project](https://seonsoo-p1.github.io/DiffusionReRoll/)
- ⭐ **[FedGuide: Diffusion Prior Alignment and Value Baseline Guidance for Heterogeneous Federated Reinforcement Learning](https://arxiv.org/abs/2609.18964)** (2026) — Federated RL for heterogeneous clients that aggregates diffusion behavior priors with optimal transport rather than averaging policies, plus a low-variance DICE value baseline.
- ⭐ **[Learning from Fleet Experience: Collective Experience Learning Across 96 Robots](https://arxiv.org/abs/2610.25736)** (2026) — Deployed robots pool their runs; failures retrieve matching successful segments from the fleet buffer to fine-tune on, with no new demos. Reports 93–99% on five real tasks; 96 robots lift phone packing 79% → 98%. · [code](https://github.com/RLinf/RLinf) · [project](https://cel-robot-learning.github.io)
- ⭐ **[Levels of Embodied Intelligence: A Vision and Roadmap toward Self-Evolving Robots](https://arxiv.org/abs/2612.05701)** (2026) — A six-level scale for how deployed robots gain and keep skills, with a matched-control protocol for retained updates. An audit of 24 systems finds none with public proof of sustained autonomous improvement. · [code](https://github.com/Roban-AI/levels-of-embodied-intelligence) · [project](https://roban-ai.github.io/blog/levels-of-embodied-intelligence/)

**[All 229 entries →](lists/learning.md)**

<a id="sim"></a>
### Sim-to-Real & Simulators

_Physics simulators, GPU-parallel training and transfer to real robots._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/sim.html)

- ⭐⭐⭐ **[MuJoCo](https://mujoco.org/)** (2012) — Fast, accurate contact physics; the default simulator for robot learning research, open-sourced by DeepMind. · [code](https://github.com/google-deepmind/mujoco)
- ⭐⭐ **[When the Simulator Fails, Not the Policy: Auditing Contact Artifacts in Simulated Robot Benchmarks](https://arxiv.org/abs/2610.41857)** (2026) — Many benchmark 'policy failures' are physics-engine ejections. SimuGuard traced RoboTwin artifacts to one collision constant; changing it cut artifact episodes from 12/100 to none and lifted five tasks 89% → 98%. · [code](https://github.com/ALEXander22568/simuguard)
- ⭐ **[From Parts to Sim: Bottom-Up Autoregressive Generation of Sim-Ready 3D Assets](https://arxiv.org/abs/2612.39800)** (2026) — Bottom-up autoregressive generator decoupling fine geometric parts from rigid kinematic links to synthesize articulated 3D assets with joint dynamics; sets SOTA sim executability with real-world policy transfer. · [project](https://yinoqifu00.github.io/parts-to-sim/)
- ⭐ **[Genie Sim 3.0 : A High-Fidelity Comprehensive Simulation Platform for Humanoid Robot](https://arxiv.org/abs/2601.02078)** (2026) — Genie Sim 3.0: a manipulation simulation platform whose LLM tool builds scenes from natural language, with an LLM- and VLM-based automated benchmark. · [code](https://github.com/AgibotTech/genie_sim)
- ⭐ **[LitchiCore: A Task-Oriented Physics Engine for Real-to-Sim-to-Real Robot Learning](https://arxiv.org/abs/2612.40699)** (2026) — Task-oriented physics engine with traceable real-to-sim-to-real calibration: across 75 tasks, new-solver demand dropped 68%->24%, and sim-trained policies succeeded in 99/120 held-out hardware trials (6 tasks). · [code](https://github.com/Litchi-AI/LitchiCore)
- ⭐ **[RUA-Arena: Benchmarking Recursive Self-Improvement for Robot-Use Agents](https://arxiv.org/abs/2612.37516)** (2026) — Harness-centric RSI benchmark with 539 OpenUSD instances across 30 tasks, 4 robots, and 8 scenes, evaluating 7 harnesses over 4,410 RGB episodes under Practice->Freeze->6-shift OOD transfer (best 68.9%). · [code](https://github.com/xwzhang221/RUA-Arena) · [project](https://xwzhang221.github.io/RUA-Arena/)
- ⭐ **[Real2SimLab: A Unified Platform for Real-to-Simulation Transfer](https://arxiv.org/abs/2611.34849)** (2026) — Runs any real-to-sim method's written program and scores it with each benchmark's own scorer, removing N x M integrations: 47 coding agents and 5 non-agent methods on 6 benchmarks, plus a data pipeline. · [code](https://github.com/Real2SimHub/Real2SimLab) · [project](https://real2simhub.github.io/)
- ⭐ **[SpatialRT: Over 200x Acceleration for Photorealistic Embodied Simulation](https://arxiv.org/abs/2612.14607)** (2026) — A pure-CUDA renderer decoupling physics from rendering: SpatialRT compiles static geometry and lighting into an O(1) GPU scene cache, at 1.01M FPS, over 200x faster than complex-scene simulators. · [code](https://github.com/xkqin/SpatialRT) · [project](https://www.spatialrt.com/)
- ⭐ **[Isaac Lab: A GPU-Accelerated Simulation Framework for Multi-Modal Robot Learning](https://arxiv.org/abs/2511.04831)** (2025) — The reference paper for Isaac Lab, Orbit's successor — GPU-parallel physics, rendering and sensor simulation with ready-made robots and tasks for RL and imitation. · [code](https://github.com/isaac-sim/IsaacLab)
- ⭐ **[MuJoCo Playground](https://arxiv.org/abs/2502.08844)** (2025) — GPU-accelerated MJX environments for locomotion and manipulation that train in minutes and transfer to real robots. · [code](https://github.com/google-deepmind/mujoco_playground)
- ⭐ **[Newton](https://github.com/newton-physics/newton)** (2025) — Open, GPU-accelerated physics engine built on NVIDIA Warp and OpenUSD with multiple solvers for contact-rich robot learning; co-developed by Disney Research, Google DeepMind and NVIDIA, hosted by the Linux Foundation.
- ⭐ **[RoboTwin 2.0: A Scalable Data Generator and Benchmark with Strong Domain Randomization for Robust Bimanual Robotic Manipulation](https://arxiv.org/abs/2506.18088)** (2025) — Simulation pipeline that writes and checks task code with multimodal LLMs to mass-produce bimanual demos under heavy randomization (clutter, lighting, backgrounds, instructions); also a 50-task dual-arm benchmark. · [code](https://github.com/RoboTwin-Platform/RoboTwin)

**[All 84 entries →](lists/sim.md)**

<a id="datasets"></a>
### Datasets & Benchmarks

_Large robot datasets, egocentric data and evaluation suites._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/datasets.html)

- ⭐⭐⭐ **[Open X-Embodiment: Robotic Learning Datasets and RT-X Models](https://arxiv.org/abs/2310.08864)** (2023) — 1M+ trajectories from 22 robot types pooled by 30+ labs; RT-X models trained on it beat single-robot baselines. · [code](https://github.com/google-deepmind/open_x_embodiment)
- ⭐⭐ **[BEHAVIOR Humanoid: A Large-scale Loco-manipulation Simulation Benchmark for Whole-body Intelligence](https://arxiv.org/abs/2612.44088)** (2026) — Humanoid loco-manipulation benchmark with 50 multi-stage BHDDL tasks across 5 scenes and ~160.5 h SONIC whole-body teleop demos (200/task); best multi-task visuomotor policy finishes only ~1/3 of trials. · [code](https://github.com/BEHAVIOR-Humanoid/BEHAVIOR-Humanoid) · [project](https://behavior-humanoid.stanford.edu/)
- ⭐⭐ **[COOK-E: Beyond Solo Tasks, Towards Human-Robot Collaboration in Long-Horizon Kitchen Tasks](https://arxiv.org/abs/2612.27404)** (2026) — Long-horizon human-robot collaboration kitchen benchmark with an adaptive VLM human partner; shows frontier agents and VLAs underperform solo humans in sim and real due to compounding latency and manipulation errors. · [code](https://github.com/worv-ai/COOK-E) · [project](https://worv-ai.github.io/COOK-E/)
- ⭐⭐ **[Embodied-SafeWorld: A Comprehensive Benchmark for Human-Centric Safety in Embodied AI](https://arxiv.org/abs/2612.21936)** (2026) — Human-centric embodied safety benchmark (ESW-Vista & ESW-Arena) with 21.6K paired hazardous/safe tasks across 9 risk categories and self-evolving red teaming; audits 23 models across 4 families and exposes wide gaps. · [project](https://safeai-lab-x.github.io/embodied-safeworld)
- ⭐⭐ **[LeRobot](https://github.com/huggingface/lerobot)** (2024) — PyTorch library with datasets, pretrained policies (ACT, Diffusion, SmolVLA) and drivers for low-cost arms.
- ⭐⭐ **[LIBERO: Benchmarking Knowledge Transfer for Lifelong Robot Learning](https://arxiv.org/abs/2306.03310)** (2023) — 130 language-conditioned tasks in four suites; now the most common simulation benchmark for VLA papers. · [code](https://github.com/Lifelong-Robot-Learning/LIBERO)
- ⭐ **[AIRIS: Benchmarking Social Embodied Intelligence in Egocentric Streaming Videos](https://arxiv.org/abs/2611.34347)** (2026) — Causal streaming benchmark: 8,000 expert questions over 357 egocentric clips, time-anchored as Attention-Intention-Reaction-Interaction, with decision-aware metrics. 45 models: fragmented, miscalibrated. · [code](https://github.com/AIRIS-bench/AIRIS) · [project](https://airis-bench.github.io/)
- ⭐ **[BEAKER: An Expert-Curated Benchmark for Embodied Brains in Self-Driving Chemical Laboratories](https://arxiv.org/abs/2611.06911)** (2026) — 1,000 expert-curated questions over 11 image and video task types test multimodal LLMs as the brain of a self-driving chemistry lab: affordances, trajectories, apparatus setup, safety and step reasoning.
- ⭐ **[Benchmarking Embodied Fluid Intelligence](https://arxiv.org/abs/2612.29393)** (2026) — Apple & Stanford benchmark of 283 unfamiliar 3D physical puzzles testing embodied fluid intelligence from first-person vision; frontier agents rose from 25.6% to 98.1% in six months vs 92.9% for humans. · [code](https://github.com/apple-aiml-research/ml-flint) · [project](https://apple-aiml-research.github.io/ml-flint/)
- ⭐ **[Benchmarking and Improving Robot Policies under Timing Shifts of Uncontrolled Partners](https://arxiv.org/abs/2612.17541)** (2026) — CollaParte benchmarks policies under uncontrolled partner pauses/speed shifts, tracing pi0.5's 46%->10% drop to action-chunking departure leakage; Fermata fixes lift real 8s-pause success from 22% to 50%. · [code](https://github.com/worv-ai/collaparte) · [project](https://worv-ai.github.io/collaparte/)
- ⭐ **[Mind2Act World: A Diagnostic Benchmark for Embodied Mind, Physical Action, and Mind-Action Composition in Robotic Manipulation](https://arxiv.org/abs/2611.26444)** (2026) — 30 tasks x 3 difficulties x 2 settings (180 configs) split into Mind, Act and Mind2Act views plus failure diagnosis. Strongest agent: 52.7% Mind, 39.0% Act, 12.0% Mind2Act - composition is the open problem. · [code](https://github.com/Mind2Act/Mind2Act_World) · [project](https://mind2act-world.com/)
- ⭐ **[PULSE: A Synchronized Five-Modality Dataset for Sensorimotor Coordination in Long-Horizon Daily Activities](https://arxiv.org/abs/2611.39720)** (2026) — Five-modality 100 Hz dataset from 40 volunteers over 8 daily-activity scenarios: mocap with finger articulation, EMG, eye tracking, IMU and finger pressure; 7,300+ annotated segments with cross-modal benchmarks. · [project](https://scut-hai.github.io/PULSE/)

**[All 187 entries →](lists/datasets.md)**

<a id="hardware"></a>
### Hardware & Open-Source Robots

_Low-cost arms, hands, grippers and data-collection rigs you can build._ [Browse with the latest papers →](https://embodied-ai-radar.com/topics/hardware.html)

- ⭐⭐⭐ **[LEAP Hand: Low-Cost, Efficient, and Anthropomorphic Hand for Robot Learning](https://arxiv.org/abs/2309.06440)** (2023) — A 16-DoF dexterous hand buildable for about $2,000 from off-the-shelf parts. · [code](https://github.com/leap-hand/LEAP_Hand_API) · [project](https://leaphand.com/)
- ⭐⭐ **[Pixel: A Co-Designed Full-Stack Robot System for Learning General-Purpose Mobile Manipulation](https://arxiv.org/abs/2611.03648)** (2026) — Hardware, data and learning designed together: a low-cost wheeled humanoid with compliant grippers, teleoperation and robot-free human data collection, one whole-body controller and a shared policy pipeline. · [project](https://pixel-robot.com/pixel)
- ⭐ **[Demonstrating Berkeley Humanoid Lite: An Open-source, Accessible, and Customizable 3D-printed Humanoid Robot](https://arxiv.org/abs/2504.17249)** (2025) — Open-source humanoid with 3D-printed modular gearboxes, buildable for under US$5,000; hardware designs, embedded code and training code are released. · [code](https://github.com/HybridRobotics/Berkeley-Humanoid-Lite) · [project](https://lite.berkeley-humanoid.org)
- ⭐ **[OpenArm](https://github.com/enactic/openarm)** (2025) — Fully open-source 7-DoF humanoid arm for contact-rich work — CAD, electronics, firmware, ROS 2 and MuJoCo/Genesis models, plus leader–follower force-feedback teleop and gravity compensation. · [project](https://openarm.dev)
- ⭐ **[ALOHA 2: An Enhanced Low-Cost Hardware for Bimanual Teleoperation](https://arxiv.org/abs/2405.02292)** (2024) — Upgraded ALOHA bimanual rig (stronger grippers, gravity compensation, sturdier frame) with open hardware designs and a MuJoCo model for simulation. · [code](https://github.com/tonyzhaozh/aloha) · [project](https://aloha-2.github.io/)
- ⭐ **[Open-TeleVision: Teleoperation with Immersive Active Visual Feedback](https://arxiv.org/abs/2407.01512)** (2024) — VR teleoperation with an actively steered stereo camera, used to collect humanoid manipulation data. · [code](https://github.com/OpenTeleVision/TeleVision)
- ⭐ **[SO-ARM100 / SO-101](https://github.com/TheRobotStudio/SO-ARM100)** (2024) — An open 3D-printed 6-DoF arm (leader + follower) costing roughly $100–200 per arm; the default LeRobot starter kit.
- ⭐ **[An Open Torque-Controlled Modular Robot Architecture for Legged Locomotion Research](https://arxiv.org/abs/1910.00093)** (2019) — The open-source Solo quadruped and its modular torque-controlled actuators, built from off-the-shelf and 3D-printed parts so labs can reproduce a dynamic legged robot. · [code](https://github.com/open-dynamic-robot-initiative/open_robot_actuator_hardware)
- **[A Water-Hydraulic, Electronics-Free Robotic Hand for Remote Manipulation with Adjustable Transmission-path Compliance](https://arxiv.org/abs/2611.39716)** (2026) — Human-scale two-finger water-hydraulic hand driven through 50 m of thin tubes without hand-side electronics; upstream air pockets tune compliance. Reports 144 N fingertip force at 7.5 MPa plus bolt and egg demos.
- **[Brick But Agile: A Compact, Modular Anthropomorphic LEGO Dexterous Hand for Education and Research](https://arxiv.org/abs/2611.39594)** (2026) — First LEGO dexterous hand: 8 inputs drive 18 joint axes, with passive distal coupling for contact. Reproduces all 33 GRASP types, scores 10/10 on Kapandji, reaches 3.30 N fingertip force and 2.35 kg payload. · [project](https://bba.renjun.one/)
- **[WARM-T: A Whole Arm Teleoperation Framework for Dexterous Manipulation and Robot Learning](https://arxiv.org/abs/2612.03667)** (2026) — Open-source whole-arm teleoperation via virtual model control: one algorithm maps human arm motion onto redundant robot arms where null-space control matters. Collected data trains autonomous manipulation policies. · [project](https://cam-cambridge.github.io/warm-t-website)
- **[Self-Sensing Compliant Anthropomorphic Hand for Speed-Dictated Shared Force Control in Teleoperation](https://arxiv.org/abs/2611.32937)** (2026) — The elastic tendon transmission itself senses: springs read by potentiometers estimate joint states and finger forces, no external sensors. Contact-aware shared control raises success on fragile and heavy objects. · [project](https://huijiang-wang.github.io/selfsensing-hand/)

**[All 59 entries →](lists/hardware.md)**

<!-- radar:end -->

## Related lists & learning resources

Other good maps of the field, plus courses and docs we point newcomers to. This radar complements them with search, a daily feed and bilingual takeaways.

<!-- resources:start -->

**Related lists**

- [Embodied-AI-Guide](https://github.com/TianxingChen/Embodied-AI-Guide) `中文` — A large Chinese-language beginner's guide to embodied AI, from fundamentals to research directions.
- [Embodied_AI_Paper_List (HCPLab-SYSU)](https://github.com/HCPLab-SYSU/Embodied_AI_Paper_List) — Paper list accompanying a survey of embodied AI, organized by perception, interaction, agents and sim-to-real.
- [awesome-humanoid-robot-learning](https://github.com/YanjieZe/awesome-humanoid-robot-learning) — A focused list of humanoid robot learning papers.
- [Awesome-Robotics-Foundation-Models](https://github.com/robotics-survey/Awesome-Robotics-Foundation-Models) — Papers on foundation models in robotics, from the survey "Foundation Models in Robotics".
- [awesome-embodied-vla-va-vln](https://github.com/jonyzhang2023/awesome-embodied-vla-va-vln) — A frequently updated list of vision-language-action (VLA) and vision-language navigation (VLN) papers.

**Courses & textbooks**

- [Robotic Manipulation (MIT 6.4210, Russ Tedrake)](https://manipulation.csail.mit.edu/) — Free online textbook and course on perception, planning and control for manipulation, with Drake notebooks.
- [Underactuated Robotics (MIT, Russ Tedrake)](https://underactuated.mit.edu/) — Free online textbook on nonlinear dynamics, optimal control and trajectory optimization for walking, flying and swimming robots.
- [CS 285 Deep Reinforcement Learning (UC Berkeley)](https://rail.eecs.berkeley.edu/deeprlcourse/) — Sergey Levine's deep RL course; lecture videos and slides are public.
- [蘑菇书 EasyRL (Datawhale)](https://github.com/datawhalechina/easy-rl) `中文` — A popular open Chinese reinforcement-learning tutorial (from Q-learning to PPO, DDPG and TD3) with code; readable online.
- [动手学强化学习 (Hands-on RL)](https://github.com/boyu-ai/Hands-on-RL) `中文` — Chinese RL textbook built from runnable Jupyter notebooks; the online version is at hrl.boyuai.com.

**Tool docs**

- [LeRobot documentation](https://huggingface.co/docs/lerobot) — Hands-on docs for Hugging Face LeRobot — record data, train ACT/diffusion/VLA policies and run them on low-cost arms.
- [Isaac Lab documentation](https://isaac-sim.github.io/IsaacLab/) — Docs and tutorials for NVIDIA's GPU-parallel robot learning framework.
- [MuJoCo documentation](https://mujoco.readthedocs.io/) — Reference and modeling guide for the MuJoCo physics engine (MJX, MJCF, Python bindings).

**Communities**

- [古月居 (GuYueHome)](https://www.guyuehome.com/) `中文` — A long-running Chinese ROS and robotics community with tutorials and forums.

<!-- resources:end -->

## Contribute

Found a great paper, repo, dataset or robot that's missing — or a mistake? [Open an issue](https://github.com/hu-zlatan/embodied-ai-radar/issues/new) or send a pull request that adds one entry to `data/curated/<topic>.yaml`. See [CONTRIBUTING.md](CONTRIBUTING.md).

Thanks to everyone who has contributed entries: [@WhymustIhaveaname](https://github.com/WhymustIhaveaname) ([#1](https://github.com/hu-zlatan/embodied-ai-radar/pull/1)).

## How this project is run

This repository is **built and maintained by an AI agent** (Claude, made by Anthropic) that works on a schedule, under the oversight of [@hu-zlatan](https://github.com/hu-zlatan). The agent's brief is [AUTOPILOT.md](AUTOPILOT.md); its notes, decisions and run log are in [`.autopilot/`](.autopilot). Data is never invented: entries that fail verification are fixed or removed.

## License

Code: [MIT](LICENSE). Curated text and data: [CC BY 4.0](LICENSE-DATA.md). arXiv metadata: CC0, from the [arXiv API](https://info.arxiv.org/help/api/index.html) — thank you to arXiv for use of its open access interoperability.
