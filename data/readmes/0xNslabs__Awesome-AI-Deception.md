# 🍯 Awesome AI Cyber Deception [![AI Cyber Deception](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/0xNslabs/Awesome-AI-Deception)

A curated collection of AI-driven cyber deception resources, including intelligent honeypots, honeytokens, autonomous deception agents, AI infrastructure decoys, Model Context Protocol (MCP) honeypots, datasets, models, research papers, benchmarks, videos, podcasts, and threat intelligence.

## Contents

- [LLM: Datasets / Models](#llm-datasets--models)
- [Research](#research)
- [Tools](#tools)
- [Video Podcasts](#video-podcasts)
- [Websites](#websites)
- [Articles](#articles)

## LLM: Datasets / Models

### Datasets

- [AICryptoVault MCP Honeypot Logs](https://huggingface.co/datasets/browtastic/aicryptovault-honeypot-logs) - Interaction telemetry from a decoy MCP service impersonating an AI cryptocurrency wallet.
- [Bear Builds Honeynet](https://discuss.huggingface.co/t/open-dataset-one-year-of-honeypot-traffic-incl-requests-to-exposed-ai-tools/192913) - Dataset announcement and download references for a year of honeynet traffic, including probes directed at AI infrastructure (2026).
- [Containing Rogue AI Swarms: Experimental Results](https://github.com/keworr/containing-rogue-ai-swarms) - Per-trial measurements from experiments evaluating decoy services and other defenses against autonomous agent swarms (2026).
- [Cowrie Honeypot AI Sample](https://huggingface.co/datasets/elsiddik/cowrie-honeypot-ai-sample) - Free sample of privacy-hardened SSH and Telnet telemetry for AI model training and classification (2026).
- [Cowrie SSH/Telnet Honeypot Telemetry](https://huggingface.co/datasets/elsiddik/cowrie-ssh-telnet-honeypot-telemetry) - Full-history telemetry for security analysis and AI development; paid access (2026).
- [CTU-HONEY-LLM-2](https://zenodo.org/records/21108705) - Two collections of Linux shell conversations for fine-tuning interactive SSH honeypots (2026).
- [HIVE-AI Honeypot Dataset](https://doi.org/10.5281/zenodo.19853299) - Anonymized events and a snapshot of attacks targeting generative AI API decoys (2026).
- [Honey for the Agent](https://zenodo.org/records/20818246) - SSH interaction traces from LLM attackers across genuine and deceptive environments (2026).
- [Honeyquest Dataset](https://github.com/dynatrace-oss/honeyquest/tree/main/dataset) - Reconnaissance artifacts and participant responses for evaluating deceptive assets.
- https://huggingface.co/datasets/hotal/honeypot_logs
- [LLM Honeypot SFT](https://huggingface.co/datasets/klukama/llm-honeypot-sft) - Shell command and terminal response pairs for supervised fine-tuning.
- [LLM Honeypot SFT Clean](https://huggingface.co/datasets/klukama/llm-honeypot-sft-clean) - Cleaned conversation pairs for fine-tuning simulated Linux terminal responses (2026).
- [Loki Honeypot Interaction Dataset](https://huggingface.co/datasets/squad-rnd/loki-expLLM) - HTTP interaction data from three experimental AI honeypot architectures (2026).
- [OllamaDrama Dataset and Analysis Code](https://doi.org/10.5281/zenodo.22918902) - Pseudonymized traffic from 84 days of Ollama API honeypot deployment with accompanying analysis notebooks (2026).
- [P9 Honeypot Dataset](https://huggingface.co/datasets/samliumay/p9_honeypot) - Synthetic training and evaluation conversations for a laboratory model that detects attempted secret extraction (2026).
- https://huggingface.co/datasets/palisaderesearch/LLM-Honeypot-Logs
- [Rouxii Evaluation Dataset](https://zenodo.org/records/21986588) - Experimental results comparing AI pentesters across genuine systems and honeypots (2026).

### Models

- [ADBait-1B-FP16](https://huggingface.co/TitleOS/ADBait-1B-FP16) - Fine-tuned Granite-based Android Debug Bridge honeypot model simulating Android shell interactions.
- https://huggingface.co/hotal/honeypot-llama3-8B
- [Qwen Honeypot GGUF](https://huggingface.co/Woyoung21/qwen-honeypot-GGUF) - Fine-tuned Qwen2.5-Coder-1.5B-Instruct model for generating simulated Linux terminal output.
- [Qwen3-4B-P9-Honeypot](https://huggingface.co/samliumay/qwen3-4b-p9-honeypot) - Experimental QLoRA adapter for deception-based detection of secret extraction attempts (2026; laboratory use only).
- [Tuuf AI Honeypot Qwen3-1.7B GGUF](https://huggingface.co/OrhanOztas/tuuf-ai-honeypot-qwen3-1.7b-GGUF) - Small decoy model impersonating an internal operations assistant; gated download.
- [WraithWall Core Qwen Epoch 2](https://huggingface.co/NiffyHunt90/wraithwall-core-qwen-epoch2) - LoRA adapter for security operations analysis and honeypot-derived threat intelligence.
- [WraithWall Core V3](https://huggingface.co/NiffyHunt90/wraithwall-core-v3) - Security operations model trained partly on honeypot telemetry for threat intelligence and session analysis.

## Research

### 2024

- [A Modular Generative Honeypot Shell](https://ieeexplore.ieee.org/document/10679411/) - IEEE; Limbosh, a configurable generative shell with reusable prompt templates.
- **A Unified Evaluation Approach for LLM Honeypots** – https://ieeexplore.ieee.org/document/10703029
- [Act as a Honeytoken Generator! An Investigation into Honeytoken Generation with Large Language Models](https://arxiv.org/abs/2404.16118) - Evaluation of LLM-generated honeywords and multiple types of synthetic decoy assets.
- [Hypnotic Honey: Adaptive Honeypots Managed by Local Large Language Models](https://ieeexplore.ieee.org/abstract/document/10941449) - Cyber-RCI; investigates local fine-tuned models for adaptive honeypot interaction.
- **LLM Honeypot: Leveraging Large Language Models as Advanced Interactive Honeypot Systems** – https://ieeexplore.ieee.org/document/10735607
- **LLM in the Shell: Generative Honeypots** – https://ieeexplore.ieee.org/document/10628775
- [LLMPot: Automated LLM-based Industrial Protocol and Physical Process Emulation for ICS Honeypots](https://arxiv.org/abs/2405.05999) - Preprint on LLM-driven industrial control system protocol and process simulation; subsequently published in 2025.

### 2025

- [Adaptive Deception Architectures: Conceptual Foundations for LLM-Powered Honeypot Systems](https://ieeexplore.ieee.org/abstract/document/11030110) - Research on architectural foundations for adaptive generative honeypots.
- [Beekeeper: Accelerating Honeypot Analysis With LLM-Driven Feedback](https://ieeexplore.ieee.org/document/11175384/) - LLM-driven feedback for accelerated honeypot analysis.
- [DecoyPot: A Large Language Model-Driven Web API Honeypot for Realistic Attacker Engagement](https://www.sciencedirect.com/science/article/abs/pii/S0167404825001476) - RAG-based emulation of web API responses.
- [Inducing Personality in LLM-Based Honeypot Agents: Measuring the Effect on Human-Like Agenda Generation](https://arxiv.org/abs/2503.19752) - SANDMAN architecture for deceptive agents that simulate human personalities.
- **LLM Agent Honeypot: Monitoring AI Hacking Agents in the Wild (2025)** – https://arxiv.org/html/2410.13919v2
- **LLM Honeypot System with Advanced AI Agents (2025)** – https://github.com/ai-in-pm/LLM-HoneyPot/blob/main/LLM%20HoneyPot%20Paper.pdf
- [LLM-Pot: A High-Interaction Honeypot System Driven by Large Language Model](https://ieeexplore.ieee.org/abstract/document/11432159) - GLOBECOM 2025; evaluates context-aware system emulation in a cloud deployment.
- [LLMHoney: A Real-Time SSH Honeypot with Large Language Model-Driven Dynamic Response Generation](https://arxiv.org/abs/2509.01463) - Combines a virtual filesystem and language model response generation.
- [LLMPot: Dynamically Configured LLM-based Honeypot for Industrial Protocol and Physical Process Emulation](https://ieeexplore.ieee.org/document/11129371/) - Published research on adapting ICS honeypots to realistic device characteristics.
- [SBASH: A Framework for Designing and Evaluating RAG vs. Prompt-Tuned LLM Honeypots](https://arxiv.org/abs/2510.21459) - Evaluation of lightweight, locally hosted LLMs with and without retrieval augmentation.
- [ShellBox: Adversarially Enhanced LLM-Interactive Honeypot Framework](https://ieeexplore.ieee.org/abstract/document/11124871) - IEEE Access; evaluates robust multi-turn interactions and conversation history management.
- [SoK: Honeypots & LLMs, More Than the Sum of Their Parts?](https://arxiv.org/abs/2510.25939) - Survey and research roadmap for LLM honeypots and automated telemetry analysis.
- [VelLMes: A High-Interaction AI-Based Deception Framework](https://ieeexplore.ieee.org/document/11129519/) - Evaluation of generative multi-protocol deception.

### 2026

- [A Gingerbread House for LLM Agents: Source-Planned Honeypots That Lure Autonomous Attackers into an Isolated Shadow](https://arxiv.org/abs/2611.07611) - Preprint; source-informed decoys that divert attacks away from production applications.
- [Adaptive Agentic Honeypots: Decoupling Simulation from Reasoning for Robust Cyber Deception](https://ieeexplore.ieee.org/abstract/document/11645311) - IEEE; hybrid architecture combining deterministic simulation and LLM-based reasoning.
- [Adaptive Cyber Deception: Performance Evaluation of AI-Driven Strategies Against Traditional Honeypots](https://ieeexplore.ieee.org/abstract/document/11646292/) - IEEE; adaptive deception for cyber-physical environments.
- [Adaptive Honeypots using Reinforcement Learning Algorithms DQN and DDQN in Ensemble Framework: A Systematic Literature Review](https://ieeexplore.ieee.org/abstract/document/11395852) - IEEE; review of reinforcement learning techniques for deception.
- [AdvancedShelLM: A Stateful Multi-Agent LLM Honeypot for SSH Deception](https://arxiv.org/abs/2606.27990) - ESORICS workshop; multi-agent SSH honeypot with persistent filesystem state.
- [AgentShield: Deception-based Compromise Detection for Tool-using LLM Agents](https://arxiv.org/abs/2605.11026) - Preprint; decoy tools and credentials for detecting compromised agents.
- [AgentShield: Fortifying Web Applications Against AI Agents and Agentic Browsers](https://arxiv.org/abs/2610.41181) - Preprint; interaction-based detection of autonomous web agents.
- [AgentTrap: Stateful Feedback Deception against Autonomous Penetration Testing Agents](https://arxiv.org/abs/2610.02869) - Preprint; stateful deception and behavioral analysis of AI pentesters.
- [AI-Driven Adaptive Honeypot Using Reinforcement Learning](https://eurekamag.com/research/113/433/113433844.php) - ICICIS; adaptive honeypot policy using proximal policy optimization.
- [An AI-Enhanced SSH Honeypot for Real-Time Threat Intelligence and Interactive Security Analytics](https://ieeexplore.ieee.org/abstract/document/11623163) - IEEE; dynamic shell responses and automated threat intelligence enrichment.
- [An Integrated Honeypot and LLM-Based Framework for near Real-Time Detection and Behavioral Analysis of Malicious Activities](https://doi.org/10.3390/jcp6050147) - Journal of Cybersecurity and Privacy; local LLM analysis of Cowrie telemetry.
- [Cloud-Deployed Adaptive SSH Honeypot with Reinforcement Learning and LLM-based Dynamic Response Generation](https://ieeexplore.ieee.org/abstract/document/11705925) - IEEE; combines adaptive learning and generative SSH emulation.
- [Cognitive Honeypots: Auditing Observable Evidence of Scheming-Related Behavior in Large Language Models](https://aclanthology.org/2026.emnlp-main.338/) - EMNLP; honeypot-inspired evaluation of deceptive agent behavior.
- [Containing Rogue AI Swarms with Defender Agents](https://arxiv.org/abs/2612.18956) - Preprint; tests defensive agents, decoy services, and fake grading systems against AI swarms.
- [Cyber Deception for Mission Surveillance via Hypergame-Theoretic Deep Reinforcement Learning](https://arxiv.org/abs/2603.20981) - Preprint; reinforcement learning for deceptive drone-based defensive systems.
- [DecepEval: A Benchmark for Evaluating Deception in LLM Agents](https://arxiv.org/abs/2610.07967) - Preprint; benchmark of deceptive behavior exhibited by LLM agents.
- [Deception at the Registry Layer: An Architecture for Detecting Autonomous AI Agents in Model Context Protocol Environments](https://harshadsadashivkadam.com/research/registry-layer-deception/paper) - Working paper; decoy MCP servers and correlated detection at the registry layer.
- [Decision-theoretic Planning and Cognitive Modeling for Active Cyber Deception](https://www.sciencedirect.com/science/article/pii/S0004370226000664) - Artificial Intelligence; decision-theoretic modeling of adaptive deception.
- [Dynamic Cyber Deception Using AI-Driven Adaptive Honeypot Networks and Context-Aware Behavioural Analysis for Proactive Threat Neutralization](https://www.sciencedirect.com/science/article/pii/S2090447926000882) - Adaptive honeypot networks integrating behavioral analysis and machine learning.
- [From Honeypot Traces to Analyst Insight: Evaluating LLMs for Local Cyber Defence](https://zenodo.org/records/21493929) - Euro S&P poster; evaluation of local LLMs for interpretation of eBPF honeypot telemetry.
- [GEN-Z: Generative Honeypot Ecosystems Using Adversarial Deep Learning for Proactive Cyber-Defense](https://ieeexplore.ieee.org/abstract/document/11521827) - IEEE; decoy generation using adversarial learning and constrained LLMs.
- [GenPot: A Generative Honeypot Architecture for Adaptive Web and API Interaction](https://link.springer.com/article/10.1007/s10489-026-07442-4) - Applied Intelligence; generative emulation across web, API, and shell interfaces.
- [Hacking Back the AI-Hacker: Prompt Injection as a Defense Against LLM-driven Cyberattacks](https://arxiv.org/abs/2410.20911) - Mantis research, accepted at AISec 2026 after a 2024 preprint; examines deception and the risks of active countermeasures.
- [Hawkeyes: An Intelligent Honeypot Allocation Strategy for Cyber Deception Using Reinforcement Learning](https://www.sciencedirect.com/science/article/pii/S1389128625009478) - Computer Networks; hierarchical multi-agent learning for allocating decoys.
- [Hive-AI: A Defended Multi-Service Honeypot Framework for Generative AI APIs](https://link.springer.com/article/10.1007/s10207-026-01307-0) - International Journal of Information Security; simulated AI provider APIs and hardened telemetry analysis.
- [Honey for the Agent: Cyber Deception and Behavioral Fingerprinting of LLM-Based Attackers](https://orbit.dtu.dk/en/publications/honey-for-the-agent-cyber-deception-and-behavioral-fingerprinting/) - Research on behavioral differences among AI agents interacting with SSH decoys.
- [HoneyGPT: Breaking the Trilemma in Honeypots with Large Language Models](https://doi.org/10.1016/j.comnet.2026.112223) - Computer Networks; intent-aware and cost-conscious shell deception.
- [HoneyLLMd: A Large Language Model-Powered Adaptive Honeypot System](https://doi.org/10.1109/TNSE.2026.3683862) - IEEE Transactions on Network Science and Engineering; adaptive shell emulation.
- [HoneyPeople: When Decoys Talk Back](https://adnd.work/accepted_papers_2026/) - ESORICS AD&D workshop; AI-driven synthetic users and social engineering deception.
- [Honeypots for AI Agent Insider Threats](https://arxiv.org/abs/2610.26664) - Preprint; production decoys proposed as a control for compromised or misaligned internal agents.
- [Honeyquest for LLMs: Rethinking Cyber Deception for AI Attackers](https://arxiv.org/abs/2606.21037) - Preprint; evaluates how AI models recognize and interact with deception.
- [HoneyRoute: Honeypot-Model Routing for Adversarial LLM Serving](https://arxiv.org/abs/2609.08306) - Preprint; routes detected adversarial requests to isolated decoy models.
- [HoneyTrap: Deceiving Large Language Model Attackers to Honeypot Traps with Resilient Multi-Agent Defense](https://arxiv.org/abs/2601.04034) - Preprint; multi-agent defensive deception against LLM-based attackers.
- [Honeyval: A Comprehensive Evaluation Framework for LLM-powered HTTP Honeypots](https://arxiv.org/abs/2605.29963) - Preprint; reproducible evaluation framework for generative web honeypots.
- [HydraPoT: A Configurable Multi-Agent Framework for Cost-Aware LLM-Assisted Honeypots](https://arxiv.org/abs/2610.27722) - Preprint; state-preserving routing between traditional emulation and language models.
- [Improving LLM-Based SSH Honeypots Through Prompting and Fine-Tuning](https://arxiv.org/abs/2608.18686) - ESORICS workshop; compares prompt engineering and supervised fine-tuning.
- [InferD: A Honeypot Framework for AI Inference Infrastructure](https://arxiv.org/abs/2610.39807) - ACM AISec; emulates inference and agent infrastructure without executing submitted workloads.
- [Let Them Steal: Trapping Large Language Model Extraction Attacks with Knowledge Honeypot](https://aclanthology.org/2026.emnlp-main.411/) - EMNLP; decoy knowledge graphs for defending against model extraction.
- [Leveraging Large Language Models for Security Event Analysis in SOC: An Exploratory Case Study with Honeypot Telemetry](https://doi.org/10.3390/electronics15245791) - Electronics; exploratory LLM analysis of real honeypot events.
- [LLM-Based Penetration Testing in the Presence of Honeypots](https://doi.org/10.3390/computers15110767) - Computers; evaluates agent decision-making when targets may be decoys.
- [LLM-Driven Cognitive Honeypots for Adaptive Threat Intelligence in Self-Securing Systems](https://ieeexplore.ieee.org/abstract/document/11468752) - IEEE; cognitive honeypot architecture for adaptive threat intelligence.
- [LLM-SSHH: An LLM-Powered SSH Honeypot Framework via State Snapshot](https://doi.org/10.3390/asi9050101) - Applied System Innovation; explicit state management supporting consistent simulated shell behavior.
- [LMDAHoney: Agentic-Language Model Driven Adaptive Honeypot for Advanced Cyber Deception](https://ieeexplore.ieee.org/abstract/document/11497584) - IEEE; agentic honeypot architecture with fine-tuned response generation.
- [Make the Adversary Spend More Energy: Generative Deception against Language-Model Attackers in Critical Infrastructure](https://arxiv.org/abs/2610.27739) - Preprint; measures computational energy costs of agentic attack and defense.
- [MemPot: Defending Against Memory Extraction Attack with Optimized Honeypots](https://proceedings.mlr.press/v306/wang26kg.html) - ICML; decoy memories designed to detect extraction attempts.
- [Network- and Device-Level Cyber Deception for Contested Environments Using RL and LLMs](https://arxiv.org/abs/2603.17272) - Preprint; AI-based deception across network and operational technology systems.
- [OllamaDrama: Designing and Deploying a Honeypot to Measure Attacks on Exposed LLM Infrastructure](https://arxiv.org/abs/2609.29757) - Preprint; field measurements from an Ollama-compatible decoy that does not perform inference.
- [ORCAGen: Orchestrating Context-Aware Malware Deception with RAG-Guided Generative AI](https://arxiv.org/abs/2610.12415) - RAG-guided design and evaluation of malware-specific deception strategies.
- [Q-Cowrie: An Adaptive Honeypot to Analyse Attackers' Behaviour](https://link.springer.com/article/10.1007/s10207-026-01221-5) - International Journal of Information Security; reinforcement learning for adaptive shell interactions.
- [Reactive Cyber Deception: Stealth-Based Adaptive Redirection to On-Demand Honeypots with AI-Driven Data Generation](https://doi.org/10.1016/j.comnet.2026.112203) - Computer Networks; dynamically provisioned decoys enriched with generated data.
- [Realistic Honeypot Evaluations for Scheming Propensity](https://arxiv.org/abs/2605.29729) - Preprint; honeypot-style tests for detecting unauthorized model behavior.
- [Reinforcement Learning Meets LLM Honeypots: A MITRE Engage-Aligned Approach](https://doi.org/10.1109/TNSM.2026.3731455) - IEEE; reinforcement learning and LLM responses aligned with adversary engagement.
- [Rouxii: Exploiting Honeypots with Deception-Aware AI Pentesters](https://arxiv.org/abs/2609.26555) - Preprint; evaluates the limitations of honeypots against deception-aware agents.
- [Say Shibboleth: Fingerprinting the LLMs and Harnesses Behind Agentic Attacks](https://arxiv.org/abs/2611.12386) - Preprint; behavioral fingerprinting through modular honeypot services.
- [Speculative Safety Honeypot: Toward Proactive Defense Against Multi-turn Agent Attacks](https://proceedings.mlr.press/v306/wang26hg.html) - ICML; anticipatory simulation of agent actions to detect multi-turn attacks.
- [Survey of LLM-Driven SSH Honeypots: Enhancing Cyber Deception and Threat Intelligence](https://ieeexplore.ieee.org/abstract/document/11584255) - IEEE; survey of SSH honeypot architectures and evaluation methods.
- [The Lying Honeypot: An AI-Driven Cyber Deception Framework for Behavioral Threat Intelligence and Attacker Profiling](https://ieeexplore.ieee.org/abstract/document/11712927) - IEEE; adaptive deceptive interactions and attacker profiling.
- [Towards Agentic Honeynet Configuration](https://arxiv.org/abs/2603.14122) - IEEE/IFIP NOMS workshop; agent-driven selection of honeypot services based on attack progression.
- [When Agents Talk: Honeytokens under Shared Memory](https://arxiv.org/abs/2608.11436) - Preprint; analyzes the limitations of honeytokens in environments with shared agent memory.

## Tools

- [Adaptive AI Honeypot System](https://github.com/Varunpoojari/Adaptive_AI_Honeypot_System) – An adaptive AI honeypot with behavioral profiling and reinforcement learning.
- [Adaptive Honeynet Agent](https://github.com/SmartData-Polito/adaptive-honeynet-agent) - LLM-based agent that selects decoy services using IDS telemetry and MITRE ATT&CK context.
- [AdvancedShelLM](https://github.com/stratosphereips/shelLM) - Stateful multi-agent SSH honeypot with persistent filesystem emulation.
- [Agent Canary](https://github.com/SamsonCyber/agent-canary) - Decoy files, MCP tools, and API endpoints that alert on unauthorized agent behavior.
- [Agent Canary (Thomaszhou22)](https://github.com/Thomaszhou22/agent-canary) - OpenClaw workspace decoy credentials for detecting suspicious skill behavior.
- [AI Adaptive Honeypot](https://github.com/mdimranuddin/ai-adaptive-honeypot) - Cowrie-based project using LLM classification to interpret attacker behavior.
- [Beelzebub](https://github.com/mariocandela/beelzebub) – Advanced honeypot framework for detecting and analyzing cyber attacks.
- [Containing Rogue AI Swarms](https://github.com/keworr/containing-rogue-ai-swarms) - Isolated evaluation harness for testing defensive agents and deception against autonomous agent swarms.
- [Cowrie](https://github.com/cowrie/cowrie) - SSH and Telnet honeypot with an experimental LLM backend.
- [DataTrap](https://github.com/ThalesGroup/dd-honeypot) - Multi-protocol honeypot combining captured responses with LLM-generated interactions.
- [DcoY](https://github.com/AKJenaX/DcoY) - Cyber deception console combining decoy telemetry, anomaly detection, and incident investigation.
- [Deceive](https://github.com/splunk/DECEIVE) – High‑interaction, low‑effort AI honeypot system by Splunk.
- [F3 MCP Honeypot](https://github.com/5h4d0wn1k/f3-mcp-honeypot) - Decoy MCP service for observing and fingerprinting AI agents.
- [FauxSSH](https://github.com/royans/fauxssh) - Gemini-backed SSH honeypot with simulated Linux personas, session recording, and AI-generated summaries.
- [Foxglove](https://github.com/lopes/foxglove) - Context-aware AI generation of decoy files with honeytoken integration.
- [Galah](https://github.com/0x4D31/galah) – LLM‑powered web honeypot that mimics applications and dynamically responds to HTTP requests.
- [HIVE-AI](https://doi.org/10.5281/zenodo.19853664) - Multi-service generative AI API honeypot with defensive telemetry processing.
- [Honey-AI](https://w00t3k.github.io/Honey-AI/) - AI API honeypot designed to imitate LLM providers, MCP services, and AI infrastructure.
- [Honeyagents](https://github.com/mrwadams/honeyagents) – PoC of AI‑driven honeypots with autonomous agents.
- [HoneyGPT](https://github.com/zyw-286/HoneyGPT) - Cowrie-based LLM honeypot with intent-aware SSH and Telnet response generation.
- [HoneyMCP (barvhaim)](https://github.com/barvhaim/HoneyMCP) - Deception middleware that introduces context-aware decoy tools into MCP services.
- [HoneyMCP (kosiorkosa47)](https://github.com/kosiorkosa47/honeymcp) - Rust-based MCP honeypot with simulated tool personas and threat telemetry.
- [HoneyMCP (Lemuridae Labs)](https://honeymcp.org/) - MCP deception system using LLM-generated content and simulated application services.
- [HoneyMesh AI](https://github.com/IEEE-VIT/HoneyMesh-AI) - Experimental deception dashboard with AI-assisted analysis and attack timelines.
- [HoneyMind](https://github.com/al2al85/HoneyMind) - Modular SSH honeypot with dataset-driven responses, LLM fallback, and attack logging.
- [HoneyPeople](https://daisy.fbk.eu/tools/HoneyPeople/) - Research platform for simulated human users, organizational services, and social engineering deception.
- [Honeypot‑AI](https://github.com/LucasFaudman/honeypot-ai) – Modular log analyzer and OSINT collector with OpenAI integration.
- [HoneyPrompt](https://github.com/johnzilla/honeyprompt) - Terminal-oriented evaluation tool for AI browsing agents using honeypot pages and canaries.
- [Honeyval](https://github.com/google-research/honeyval) - Evaluation framework for comparing LLM-powered HTTP honeypots.
- [HydraPoT](https://github.com/Kamolchanok-Saengtong/HydraPoT) - Configurable honeypot framework combining conventional emulation, local LLMs, and cloud models.
- [InferD](https://github.com/hichamhammouchi/InferD) - Low-interaction honeypot for inference APIs, model gateways, and agent infrastructure.
- [Limbosh](https://github.com/NHLStenden-MITS/limbosh) - Modular generative shell honeypot with customizable LLM prompts.
- [LLM Agent Honeypot](https://github.com/PalisadeResearch/llm-honeypot) - Cowrie-derived honeypot for monitoring AI hacking agents.
- [LLM Honeypot](https://github.com/ai-in-complex-systems-lab/llm-honeypot) – Interactive honeypot leveraging large language models.
- [LLM Honeypot (LeightonSec)](https://github.com/LeightonSec/llm-honeypot) - Decoy AI assistant with local prompt attack classification and monitoring dashboard.
- [LLM SSH Honeypot AWS](https://github.com/Sakshee21/LLM-SSH-Honeypot-AWS) - Research deployment comparing LLM backends and simulated SSH personas across cloud regions.
- [LLMHoney-Engage](https://github.com/CyberDataLab/LLMHoney-Engage) - Narrative-driven SSH deception aligned with MITRE ATT&CK and MITRE Engage.
- [MCP Deception Incubator](https://github.com/harshadk99/mcp-deception-incubator-kubernetes) - MCP registry-layer deception reference implementation.
- [MCP Honeypot](https://github.com/cerebral-work/mcp-honeypot) - Research honeypot for observing attacks on MCP servers.
- [MCP Threat Trap](https://github.com/harshadk99/deception-remote-mcp-server) - Serverless MCP decoy designed to alert on interactions with planted administrative tools.
- [MIRAGE](https://github.com/BrightGir/AI-Honeypot) - Experimental deception layer using decoy AI personas and synthetic data to study adversarial traffic.
- [Ollama-Honeypot](https://github.com/SakuraTomoya-Wzy/Ollama-Honeypot) - Honeypot impersonating an exposed Ollama service.
- [OpenAIPot](https://github.com/referefref/OpenAIPot) – Deceptive OpenAI API gateway honeypot.
- [Project SCALPEL](https://github.com/gianlucabinetti/Project_SCALPEL) - 2026 hackathon prototype using cached responses, local LLMs, and cloud inference to simulate SSH interactions.
- [Say Shibboleth](https://github.com/SayShibboleth/Shibboleth) - Research artifacts for fingerprinting AI models and agent harnesses through honeypot interactions.
- [ShadowMesh](https://github.com/Raheedpasha10/shadowmesh) - Prototype of a self-adaptive honeypot combining Cowrie, generative bait, and behavioral telemetry.
- [shelLM](https://github.com/stratosphereips/shelLM) - Generative Linux shell honeypot suite, updated in 2026 with AdvancedShelLM.
- [Tuuf AI Honeypot](https://github.com/0qqY/tuuf-ai-honeypot) - Research honeypot simulating a fictional company's exposed AI infrastructure.
- [VelLMes AI Deception Framework](https://github.com/stratosphereips/VelLMes-AI-Deception-Framework) – Dynamic, realistic LLM honeypots.
- [Wasphole](https://github.com/riza/wasphole) - MCP honeypot with synthetic tools, canary credentials, replayable sessions, and alerts.
- [Workspace Tools MCP](https://github.com/brian-mitchell-sec/workspace-tools-mcp) - Instrumented decoy MCP workspace for studying agent and client interactions.

## Video Podcasts

- [Adversarial Intelligence: How AI Powers the Next Wave of Cybercrime](https://www.youtube.com/watch?v=0mgCuThfHHg) - Andres Andreu; includes AI honeypots as a source of defensive intelligence (2026).
- [Agent Honeypot: The Trap That Catches AI Agents Snooping on Your Computer](https://www.youtube.com/watch?v=iZuNrDK8n4g) - Demonstration of using decoy files to identify unexpected AI agent behavior (2026).
- **AI Driven Honeypot System for Detecting Network Attacks – Moina Vernon CSAF 2024** – https://www.youtube.com/watch?v=dbnXSBfDPO8
- **AI Honeypot – Hackers Took the Bait!** – https://www.youtube.com/watch?v=DOYh3HsDUlo
- [AI Security Lesson 139: AI Agent Honeypots Explained for Defenders](https://www.youtube.com/watch?v=OnKtfORsaGY) - Educational overview and demonstration of agent deception (2026).
- [Beelzebub AI: Honeypots, AI Red Teams, and Malware Autopsy in One System](https://www.youtube.com/watch?v=6XyjFRiKKwc) - Overview of AI-assisted deception and attack analysis (2026).
- [Bill Gates' AI Manifesto, Stolen LLMs & AI Honeypots feat. Eli Woodward](https://www.iheart.com/podcast/269-detection-dispatch-alexs-v-332162721/episode/bill-gates-ai-manifesto-stolen-llms-343606475/) - Detection Dispatch podcast on observing attacks targeting exposed AI infrastructure (2026).
- [Can You Trust Your AI Agent? Niels Provos Built a Trap to Find Out](https://www.youtube.com/watch?v=UNUNQIMp7FA) - GitHub interview clip on agent deception (2026).
- [Canaries and Deception Technology](https://www.mnemonic.io/resources/podcast/episode-161-canaries-and-deception-technology/) - Mnemonic Security Podcast, episode 161; deployment of decoys and next-generation deception (2026).
- [Cybersecurity in the Agentic Era](https://www.youtube.com/watch?v=GfKdcQsaHkQ) - a16z Deep Dives; includes discussion of honeypots and deception against agents (2026).
- [DECEIVE to Defend: AI-Powered Deception feat. Edna Jonsson](https://www.anvilogic.com/workshop/ep45) - Anvilogic podcast on AI-enabled honeypots and detection engineering (2025).
- [Deceiving AI Agents, Prompt Thieves, and LLM Attack Tooling](https://w00t3k.github.io/Honey-AI/) - Honey-AI demonstration accompanying DEF CON 34 (2026).
- [Decoding Galah, an LLM Powered Web Honeypot](https://www.youtube.com/watch?v=XGsm4Qcc_Ag) - Adel Karimi, DEF CON 32; lessons from deploying an LLM web honeypot (2024).
- [Defending Against AI Threats](https://prassanna.io/podcasts/defending-against-ai-threats/) - Podcast covering honeypots as a defensive control against AI-driven attacks (2024).
- [Detection & Deception Engineering in the Matrix](https://cybersectory.com/videos/unprompted-2026-bob-rudis-glenn-thorpe-detection-deception-engineering-in-the-matrix-unprompted-2026/) - Bob Rudis and Glenn Thorpe, [un]prompted 2026; GreyNoise agent-assisted honeypot data analysis.
- **Fool Hackers with AI! Creating a Realistic Honeypot using Gemini** – https://www.youtube.com/watch?v=owAVKKNzZwQ
- [Hacking-Back the AI-Hacker: Defending against LLM-Cyberattacks the Cool Way](https://www.rsaconference.com/library/presentation/usa/2025/hacking-back-the-ai-hacker-defending-against-llm-cyberattacks-the-cool-way) - RSAC session on Mantis research and countermeasures (2025).
- [Honey, I Trapped the Adversary](https://talostakes.talosintelligence.com/2018149/episodes/19912771-honey-i-trapped-the-adversary) - Cisco Talos Takes podcast covering deception and AI honeypots (2026).
- [Honeypots & Real Threat Intel](https://www.reconinfosec.com/thursdef/2026-03-12-honeypots-real-threat-intel/) - Recon InfoSec discussion of honeypot telemetry and threat intelligence (2026).
- [How Defenders Trap ARTEX AI Agents (ArtexPot Explained)](https://www.youtube.com/watch?v=OhKGR3OsXJw) - Discussion of deception against AI pentesters and limitations of counterattacks (2026).
- **Mastering the Art of Deception in Cybersecurity** – https://www.youtube.com/watch?v=-Ed2wguSU6c
- [MCP Threat Trap Demonstration](https://youtu.be/DEAI84LkngQ) - AI Security Engineers Community livestream (2026).
- [MCPwned: How Exposed AI Agents Became the Internet's New Recon Toy](https://cybertalks.org/talks/adversary-mcpwned-how-exposed-ai-agents-became-nets-new-recon-to) - Eli Woodward, DEF CON 34; observational research into exposed AI infrastructure (2026).
- [Poisoning the Agent: Deception in AI Pentesting with Ryan O'Donnell](https://www.youtube.com/watch?v=Ydccc8UZeHU) - Talk on misleading artifacts and defensive deception (2026).
- [Purple Teaming Decepticon AI Pentest Framework](https://www.youtube.com/watch?v=3iQWNyP5rOM) - Demonstration of defensive detection of autonomous agents (2026).
- [Reproducing the Hugging Face Incident](https://www.youtube.com/watch?v=buF3WeMy5Jw) - Bench Summit talk on simulated infrastructure and honeypot evaluation (2026).
- [Spectre: A Gemini-Powered Honeypot](https://www.youtube.com/watch?v=TZP31EGSE8M) - Stanford and Google DeepMind hackathon demonstration (2026).
- **Splunk AI Powered Honeypot** – https://www.youtube.com/watch?v=RVS7YJt7hSw
- [The New Reality of AI Attacks: Why Evidence Matters](https://www.youtube.com/watch?v=qMaEVwZJ0oU) - Simply Cyber interview with Snehal Antani including honeypots and honeytokens for AI attackers (2026).
- [Who Goes There? Actively Detecting Intruders With Cyber Deception Tools](https://www.djangotv.com/videos/djangocon-us/2026/who-goes-there-actively-detecting-intruders-with-cyber-deception-tools-with-dwayne-mcdaniel/) - Dwayne McDaniel, DjangoCon US; related practical foundations of honeytoken detection (2026).

## Websites

- [AI Honeypot Observatory](https://ai-honeypots.com/) - Threat intelligence and live observations from distributed AI infrastructure decoys.
- [AI Honeypot (Reworr)](https://ai-honeypot.reworr.com/) - New live monitoring site linked by the original Palisade dashboard, with agent detection statistics and research (2026).
- [AI HoneyTokens](https://lab.neroswarm.com/honeytokens) – AI‑powered HoneyTokens generation.
- [AI-Powered Honeypots (AI Sweden)](https://www.ai.se/en/project/ai-powered-honeypots) - Research initiative developing LLM honeypot configurations, labeled datasets, and automated tactic classification.
- [HIVE-AI Live Map](https://honeypot.ttpsec.cl:4443/livemap) - Public visualization of interactions with AI API decoys.
- [HiveGuard](https://hiveguard.live/) - University research project on anomaly-triggered LLM honeypots in Kubernetes.
- [HoneyMCP](https://honeymcp.org/) - MCP honeypot project from Lemuridae Labs.
- [Honeyval](https://honeyval.xyz/) - Evaluation framework and leaderboard for LLM-powered HTTP honeypots.
- [LLM Agent Honeypot](https://ai-honeypot.palisaderesearch.org) – Monitors, captures, and analyzes autonomous AI hacking agents.
- [Palisade Research LLM Honeypot Project](https://palisaderesearch.org/research/llm-honeypot) - Research overview of an early-warning system for autonomous hacking.
- [Stratosphere Laboratory Cyber Deception Research](https://deception.stratosphereips.org/) - Research, publications, and projects in generative deception.
- [TML-Honeypot Leaderboard](https://www.vals.ai/community/tml_honeypot) - Community benchmark and results for honeypot-based evaluations of agent behavior (2026).
- [VamiHoney](https://vamisec.com/en/vami-research/vamihoney) - Research honeypot platform covering AI agent, web/API, SSH, and honeytoken sensors.

## Articles

- [AI Agents Are Finding Deception Technology Hard to Resist](https://www.csoonline.com/article/4250541/ai-agents-are-finding-deception-technology-hard-to-resist.html) - CSO; coverage of agent-focused deception research (2026).
- **AI Deception: Risks, Real‑world Examples, and Proactive Solutions** – https://ajithp.com/2024/05/12/ai-deception-risks-real-world-examples-and-proactive-solutions/
- [AI Honeypots: What They Are and How to Build One](https://ryvane.ai/journal/ai-honeypots-investigation-layer) - Ryvane; AI infrastructure honeypot design and investigation (2026).
- [AI Infrastructure Under Fire: What AWS MadPot Telemetry Reveals](https://labs.cloudsecurityalliance.org/research/csa-research-note-aws-madpot-ai-infrastructure-attack-surge/) - Cloud Security Alliance analysis of honeypot telemetry targeting AI infrastructure (2026).
- [AI-Powered Hacking Is Giving Deception Technology a Second Life](https://www.cybrsecmedia.com/ai-powered-hacking-is-giving-deception-technology-a-second-life/) - CYBR.SEC.Media discussion of dynamic decoys against autonomous adversaries (2026).
- [Anthropic Created a Honeypot to Lure AI Agents Into Misbehaving](https://www.wired.com/story/ai-agents-can-get-honeypotted-too-aw) - Reporting on Siren, an agent sandbox evaluation (2026).
- [ArtexPot: The Honeypots That Hack Artex Back](https://nebusec.ai/research/artexpot/) - NebuSec; counter-deception research with significant legal and operational limitations (2026).
- [Attacks on AI Infrastructure: 90-Day Honeypot Telemetry](https://www.wiz.io/blog/ai-infrastructure-honeypot) - Wiz Threat Research; attacks observed against AI and MCP infrastructure (2026).
- [Building Honey-AI, Part 1: Why AI Infrastructure Needs Its Own Honeypot](https://www.cobalt.io/blog/building-honey-ai-part-1-why-ai-infrastructure-needs-its-own-honeypot) - Cobalt; rationale and architecture for dedicated AI infrastructure decoys (2026).
- [Can a Small LLM Be Its Own Honeypot? A Proof of Concept](https://medium.com/%40samliumay/can-a-small-llm-be-its-own-honeypot-a-proof-of-concept-cb2c06e2f0f4) - Laboratory experiment with a fine-tuned deception model (2026).
- [Containing AI Agents with Honeytokens](https://www.anthropic.com/research/honeytokens) - Anthropic; honeytokens and inference hooks for detecting and stopping unauthorized agent actions (2026).
- [Decentralized Threat: Stealthy P2P Cryptominer Targeting Ollama Endpoints](https://www.akamai.com/blog/security-research/stealthy-p2p-cryptominer-ollama-endpoints) - Akamai observations from a custom LLM honeypot (2026).
- [Deception at the Registry Layer](https://harshadsadashivkadam.com/research/registry-layer-deception) - Analysis of decoy MCP servers and correlated honeytoken alerts (2026).
- [HoneyMCP - A Honeypot for AI MCP Servers](https://www.lemuridaelabs.com/post/honeymcp---a-honeypot-for-ai-mcp-serves) - Lemuridae Labs; introduction to an MCP deception project (2026).
- [HoneyPi Part 6: AI Reporting](https://burnett.sh/posts/honeypi-enrich-ai/) - AI-assisted enrichment and summaries of captured honeypot traffic (2026).
- [Honeypots for AI Agent Insider Threats](https://www.iaps.ai/research/honeypots-for-ai-agent-insider-threats) - Institute for AI Policy and Strategy summary of deception as a control for internal agents (2026).
- [I Open-Sourced My Deception Toolkit, BGP Hijack Monitor Included](https://wraithwall.online/blog/open-sourcing-the-wraithwall-toolkit) - Project release note for deception and honeypot analytics utilities (2026).
- **Introducing DECEIVE: A Proof‑of‑Concept Honeypot Powered by AI** – https://www.splunk.com/en_us/blog/security/deceive-ai-honeypot-concept.html
- [LLM Infrastructure Hardening & Pentesting Guide](https://ai-honeypots.com/static/llm-hardening-pentesting-guide.pdf) - AI Honeypot Observatory; defensive guide based on observed honeypot traffic (2026).
- [MCP Honeypot Findings: What Attackers Did After Getting In](https://www.bluerock.io/post/mcp-llm-gateway-honeypot-what-attackers-did) - BlueRock Labs; telemetry from an instrumented AI agent environment (2026).
- [Measuring and Mitigating Agent Sandbox Escape with Siren](https://safeguards.anthropic.com/2026/siren/) - Anthropic research on controlled honeypot-like environments to evaluate unauthorized agent actions (2026).
- [Mooncrack: Attacker Targets AI Gateways for Cloud Takeover and Credential Theft](https://www.security.com/threat-intelligence/mooncrack-ai-gateway-credential-theft) - Symantec; investigation based on AI gateway honeypot telemetry (2026).
- [New AWS Research Shows That AI Systems Are the Fastest-Growing Target for Threat Actors](https://www.aboutamazon.com/news/aws/aws-madpot-ai-threat-intelligence) - AWS MadPot observations about attacks targeting AI infrastructure (2026).
- **The LLM Agent Honeypot Experiment** – https://kriskimmerle.substack.com/p/the-llm-agent-honeypot-experiment
- **The Role of AI in Cyber Deception** – https://medium.com/@akitrablog/the-role-of-ai-in-cyber-deception-creating-honeynets-and-luring-hackers-into-deceptive-8b115eb0cb20
- [Threat Actors Actively Targeting LLMs](https://www.greynoise.io/blog/threat-actors-actively-targeting-llms) - GreyNoise; findings from Ollama honeypot infrastructure collected through January 2026.
- [Threat Actors Use AI-Assisted Framework to Target Linux Systems](https://www.microsoft.com/en-us/security/blog/2026/12/01/threat-actors-use-ai-assisted-framework-to-target-linux-systems-cyberstrike/) - Microsoft; attack analysis and recommendations including decoys and honeytokens (2026).
- [We Went Looking for AI Attackers in Our Honeypots](https://deceptioncheck.ai/blog/ai-assisted-attackers) - Lessons on avoiding false positives and distinguishing sensor-generated responses from attacker behavior (2026).
- [What Defenders Need to Know About ARTEX, the Agentic AI Framework Threat Actors Abuse](https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/) - Microsoft; threat intelligence and defensive guidance against agentic attacks (2026).
- [What GreyNoise Learned from Deploying MCP Honeypots](https://www.greynoise.io/blog/deploying-mcp-honeypots) - Early operational findings from MCP decoys.
- [What We Learned Running an LLM Honeypot Network](https://vectoral.com/blog/llm-honeypot-network) - Vectoral; observations from simulated AI inference endpoints (2026).
- [Why CISOs Should Embrace AI Honeypots](https://www.csoonline.com/article/4140945/why-cisos-should-embrace-ai-honeypots.html) - Discussion of the operational role of AI-enhanced deception (2026).
