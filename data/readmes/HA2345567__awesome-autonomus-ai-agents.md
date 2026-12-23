<div align="center">

# NEXUM : The Agentic Universe
### *The Definitive Open-Source Directory & Architectural Standard for Autonomous AI Systems (2026 Edition)*

<p align="center">
  <b>Architecting the Autonomous Frontier • 1,200+ Curated Agents, Orchestration Frameworks, Sandboxes, Protocols & Design Patterns</b>
</p>

[![Typing SVG](https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=19&pause=1000&color=0969DA&center=true&vCenter=true&width=840&lines=The+World's+Most+Authoritative+Agentic+AI+Directory;Architecting+the+Future+of+Autonomous+Distributed+Systems;1%2C200%2B+Elite+Agents+%7C+Frameworks+%7C+MCP+Protocols;Vetted%2C+Benchmarked+%26+Verified+for+Q4+2026.)](https://git.io/typing-svg)

<br/>

[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)&nbsp;
[![Edition](https://img.shields.io/badge/Edition-Q4%202026%20GA-2da44e.svg?style=flat-square&logo=gitbook&logoColor=white)](#02-the-nexum-architecture)&nbsp;
[![Catalog Size](https://img.shields.io/badge/Catalog-1%2C200%2B%20Verified%20Tools-8250df.svg?style=flat-square&logo=databricks&logoColor=white)](#03-the-agentic-stack)&nbsp;
[![Security Standard](https://img.shields.io/badge/Security-OWASP%20ASI%20Top%2010-cf222e.svg?style=flat-square&logo=owasp&logoColor=white)](#08-guardians-security--governance)&nbsp;
[![License: MIT](https://img.shields.io/badge/License-MIT-0969da.svg?style=flat-square&logo=opensourceinitiative&logoColor=white)](https://opensource.org/licenses/MIT)&nbsp;
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-1f883d.svg?style=flat-square&logo=github&logoColor=white)](http://makeapullrequest.com)&nbsp;
[![Discussions](https://img.shields.io/badge/Community-Discussions-6f42c1.svg?style=flat-square&logo=githubdiscussions&logoColor=white)](https://github.com/HA2345567/awesome-autonomus-ai-agents/discussions)

<br/>

[**Architecture**](#02-the-nexum-architecture) &nbsp;•&nbsp; [**The Stack**](#03-the-agentic-stack) &nbsp;•&nbsp; [**Design Patterns**](#04-agent-reasoning--design-patterns) &nbsp;•&nbsp; [**MCP Registry**](#38-production-mcp-servers--registry) &nbsp;•&nbsp; [**Vertical Agents**](#06-vertical--industry-agents) &nbsp;•&nbsp; [**Guardians & Safety**](#08-guardians-security--governance) &nbsp;•&nbsp; [**Commerce Rails**](#09-agentic-commerce--payments-protocols) &nbsp;•&nbsp; [**Contribute**](#14-join-the-vanguard)

</div>

> [!NOTE]
> **Why NEXUM Exists:** The autonomous AI ecosystem moves faster than static lists can track—links rot, duplicates pile up, and categories blur. NEXUM is a **curated, zero-drift architectural directory** of **1,200+** live-checked agents, frameworks, sandboxes, protocols, and production MCP servers, organized by system layer for engineers and architects.
>
> **Quick Start for Contributors:** Fork the repo, add your entry in the `- **[Name](URL)** \`License\` — Description.` format, and open a PR (see [CONTRIBUTING.md](CONTRIBUTING.md)).

---

## 🔥 Trending Right Now (Live GitHub Stars & Velocity)
*Real-time momentum across the autonomous frontier — tracking the fastest-growing open-source AI agent repositories by live GitHub star velocity.*

<div align="center">

<a href="https://www.star-history.com/?repos=affaan-m%2FECC%2Cdeepseek-ai%2Fdeepseek-harness%2CNousResearch%2Fhermes-agent%2Csst%2Fopencode%2Cfirecrawl%2Ffirecrawl%2CDietrichGebert%2Fponytail%2Collama%2Follama%2Cstablyai%2Forca%2CSignificant-Gravitas%2FAutoGPT%2CGraphify-Labs%2Fgraphify&type=date&legend=top-left">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=affaan-m/ECC%2Cdeepseek-ai/deepseek-harness%2CNousResearch/hermes-agent%2Csst/opencode%2Cfirecrawl/firecrawl%2CDietrichGebert/ponytail%2Collama/ollama%2Cstablyai/orca%2CSignificant-Gravitas/AutoGPT%2CGraphify-Labs/graphify&type=date&theme=dark&legend=top-left" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=affaan-m/ECC%2Cdeepseek-ai/deepseek-harness%2CNousResearch/hermes-agent%2Csst/opencode%2Cfirecrawl/firecrawl%2CDietrichGebert/ponytail%2Collama/ollama%2Cstablyai/orca%2CSignificant-Gravitas/AutoGPT%2CGraphify-Labs/graphify&type=date&legend=top-left" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=affaan-m/ECC%2Cdeepseek-ai/deepseek-harness%2CNousResearch/hermes-agent%2Csst/opencode%2Cfirecrawl/firecrawl%2CDietrichGebert/ponytail%2Collama/ollama%2Cstablyai/orca%2CSignificant-Gravitas/AutoGPT%2CGraphify-Labs/graphify&type=date&legend=top-left" />
 </picture>
</a>

</div>

---

## 02. The NEXUM Architecture

The NEXUM framework categorizes the autonomous universe into **8 tightly coupled architectural layers** — from human-in-the-loop interaction surfaces down to sandboxed micro-VM runtimes and autonomous financial settlement rails.

<div align="center">

```mermaid
graph TD
    User(["[ Human Operator / User Surface ]"])
    
    subgraph AX ["Layer 1: Agentic Experience (AX)"]
        BU["Browser & GUI Computer Use"]
        VO["Sub-80ms Real-Time Voice"]
        UI["Dynamic Agentic Canvases & Artifacts"]
    end
    
    subgraph STACK ["Layer 2: Core Infrastructure"]
        FM["Frontier Reasoning Models (Claude 3.7 / GPT-5 / Gemini 3.5 / DeepSeek / Grok)"]
        AF["Orchestration & Swarm Engines (MAF / LangGraph / ADK / CrewAI / Swarms)"]
        MA["Micro-Agents & Lightweight SDKs (Smolagents / PydanticAI / Rig)"]
        SAND["Sandboxes & Micro-VM Runtimes (E2B / Daytona / Modal / Fly.io)"]
        MEM["Temporal Memory & Knowledge Graphs (Mem0 / Letta / Graphiti / HippoRAG)"]
        PR["Universal Protocols (MCP / A2A v1.0 / UCP / AG-UI)"]
        MCP["Production MCP Servers (Postgres / GitHub / Playwright / Kubernetes)"]
    end

    subgraph PATTERNS ["Layer 3: Reasoning & Design Patterns"]
        REACT["ReAct & Reflection Loops"]
        PLAN["Plan-and-Solve & Tree of Thoughts"]
        SWARM["Hierarchical Supervisor & Worker Swarms"]
        ROUT["Dynamic Intent Routing & Self-Assembly"]
        HITL["Human-in-the-Loop Verification Gateways"]
    end
    
    subgraph VERT ["Layer 4: Vertical & Industry Agents"]
        DEV["Software Engineering & IDEs"]
        CYBER["Cybersecurity & Autonomous Defense"]
        SALES["Sales, GTM & Revenue Swarms"]
        RES["Deep Research & Synthesis"]
        OPS["DevOps, SRE & Cloud"]
        BIZ["Finance & Operations"]
        CX["Customer Support Swarms"]
        SUPPLY["Supply Chain & Logistics"]
        DEFENSE["Defense, Aerospace & Security"]
        ENERGY["Energy, Utilities & Climate"]
        INSUR["Insurance & Underwriting"]
        SCI["Science, BioTech & Materials"]
        DATA["Data Analytics & SQL Reasoning"]
        ROB["Physical AI & Humanoid Robotics"]
        LAW["Legal, Contract & Compliance"]
    end
    
    subgraph OBS ["Layer 5: Evaluation & Observability"]
        BENCH["Benchmarks (SWE-bench / Terminal-Bench / GAIA / OSWorld)"]
        CORPUS["Datasets & Golden Trajectories (ToolBench 2 / Mind2Web)"]
        TRACE["Tracing & Evaluation (LangSmith / Langfuse / Phoenix / DeepEval)"]
    end
    
    subgraph SEC ["Layer 6: Guardians & Governance"]
        GATE["Security Gateways & Runtime Guardrails"]
        OWASP["OWASP ASI Top 10 Risk Mitigation"]
        RED["Automated Red-Teaming (PyRIT / Garak)"]
    end

    subgraph ECON ["Layer 7: Operations & Agentic Economy"]
        PAY["Commerce Settlement (AP2 / x402 / ACP / MPP)"]
        WORK["No-Code & Visual Orchestration (n8n / Dify / Flowise)"]
    end
    
    User <===> AX
    AX <===> AF
    AF <---> PATTERNS
    AF <---> MA
    AF <---> SAND
    AF <---> MEM
    AF <---> FM
    PR <---> AF
    MCP <---> AF
    AF <===> VERT
    VERT <---> OBS
    VERT --- SEC
    VERT <---> ECON
    
    classDef userStyle fill:#0969da,stroke:#58a6ff,stroke-width:2px,color:#ffffff;
    classDef axStyle fill:#161b22,stroke:#58a6ff,stroke-width:1.5px,color:#ffffff;
    classDef stackStyle fill:#0d1117,stroke:#388bfd,stroke-width:1.5px,color:#ffffff;
    classDef patternStyle fill:#1a102f,stroke:#a371f7,stroke-width:1.5px,color:#ffffff;
    classDef vertStyle fill:#0d1117,stroke:#2ea043,stroke-width:1.5px,color:#ffffff;
    classDef obsStyle fill:#0d1117,stroke:#56d364,stroke-width:1.5px,color:#ffffff;
    classDef secStyle fill:#2b0c10,stroke:#f85149,stroke-width:1.5px,color:#ffffff;
    classDef econStyle fill:#211e05,stroke:#e3b341,stroke-width:1.5px,color:#ffffff;
    
    class User userStyle;
    class BU,VO,UI axStyle;
    class FM,AF,MA,SAND,MEM,PR,MCP stackStyle;
    class REACT,PLAN,SWARM,ROUT,HITL patternStyle;
    class DEV,CYBER,SALES,RES,OPS,BIZ,CX,SUPPLY,DEFENSE,ENERGY,INSUR,SCI,DATA,ROB,LAW vertStyle;
    class BENCH,CORPUS,TRACE obsStyle;
    class GATE,OWASP,RED secStyle;
    class PAY,WORK econStyle;
```

</div>

---

## Table of Contents

| Section | Architecture Domain | Detailed Breakdown |
| :--- | :--- | :--- |
| **[02. Architecture](#02-the-nexum-architecture)** | Blueprint | 8-layer structural blueprint of the autonomous ecosystem |
| **[03. The Agentic Stack](#03-the-agentic-stack)** | Core Infrastructure | [Frontier Models](#31-intelligence-frontier-models) • [Orchestration](#32-orchestration-frameworks) • [Micro-Agents](#33-micro-agents--lightweight-sdks) • [Sandboxes](#34-agent-sandboxes--execution-runtimes) • [Memory](#35-agent-memory--context-layer) • [Protocols](#36-connectivity-protocols--standards) • [Local & Edge](#37-local--edge-on-device-agents) • [MCP Servers](#38-production-mcp-servers--registry) • [Identity & Auth](#39-agent-identity-auth--discovery) |
| **[04. Design Patterns](#04-agent-reasoning--design-patterns)** | Architecture | [ReAct](#41-react-reasoning--acting) • [Plan-and-Solve](#42-plan-and-solve--tree-of-thoughts-tot) • [Reflexion](#43-reflexion--verbal-reinforcement) • [Hierarchical Swarms](#44-hierarchical-supervisor-swarms) • [Dynamic Routing](#45-dynamic-intent-routing--self-assembly) • [HITL Gateways](#46-human-in-the-loop-hitl-gateways) |
| **[05. Agentic Experience (AX)](#05-the-agentic-experience-ax)** | Interaction | [Browser & GUI Computer Use](#51-vision--control-browser--computer--gui-use) • [Voice & Streaming Presence](#52-voice--presence) • [Dynamic Canvases](#53-dynamic-canvases-artifacts--agent-user-interfaces) • [OS-Native & Background](#54-os-native--background-deep-agents) |
| **[06. Vertical & Industry Agents](#06-vertical--industry-agents)** | Applied AI | [Engineering](#61-engineering--systems) • [DevOps/SRE](#62-devops-sre--cloud-infrastructure) • [Deep Research](#63-deep-research--intelligence) • [Business/Finance](#64-business-finance--hr) • [CX Support](#65-customer-experience--support) • [Enterprise Ops](#66-work-management--enterprise-ops) • [Science/Healthcare](#67-science-biotech--materials) • [Data Analytics](#68-data-analytics--mathematics) • [Gaming](#69-virtual-worlds--gaming) • [Robotics](#610-physical-ai-robotics) • [Legal](#611-law-legal--compliance) • [Design](#612-creative-media--design) • [Education](#613-education--adaptive-learning) • [Cybersecurity](#614-cybersecurity--threat-intelligence) • [Supply Chain](#615-supply-chain--autonomous-logistics) • [Sales & GTM](#616-sales-go-to-market-gtm--revenue-swarms) • [Defense & Intelligence](#617-defense-aerospace--national-security) • [Energy & Climate](#618-energy-utilities--climate-tech) • [Insurance & Underwriting](#619-insurance--risk-underwriting) • [Real Estate & Construction](#620-real-estate-proptech--construction) |
| **[07. Evaluation & Observability](#07-agent-evaluation-tracing--observability)** | Telemetry | [Benchmarks & Leaderboards](#71-benchmarks--leaderboards) • [Datasets & Trajectory Corpora](#72-datasets-golden-traces--trajectory-corpora) • [Tracing & Telemetry Suites](#73-tracing-telemetry--evaluation-suites) |
| **[08. Guardians & Governance](#08-guardians-security--governance)** | Safety | [Security Gateways & Guardrails](#81-security-gateways--guardrails) • [OWASP ASI Top 10 Risk Matrix](#82-owasp-top-10-for-agentic-applications-asi-top-10) • [Automated Red-Teaming](#83-automated-red-teaming--adversarial-probing) |
| **[09. Agentic Commerce](#09-agentic-commerce--payments-protocols)** | Monetization | [Commerce Protocols & Wallets](#91-commerce-protocols--wallets) • [Payment Protocol Matrix](#92-agentic-payments-protocol-matrix) |
| **[10. Operations & Economy](#10-agent-operations--economy)** | Operations & Billing | [Workflow & Low-Code Engines](#101-workflow--low-code) • [Metering & Sub-Cent Billing](#102-metering--billing) |
| **[11. Research Papers & Literature](#11-seminal-research-papers--literature)** | Foundations | Essential reading list of seminal agent papers (2022–2026) |
| **[12. Multi-Language Framework Matrix](#12-multi-language-agent-framework-matrix)** | Programming | Python, TypeScript, Go, Rust, C#, Java SDK index |
| **[13. The NEXUM Standard](#13-the-nexum-standard)** | Methodology | Lead Designer Vetting Process & Inclusion Criteria |
| **[14. Join the Vanguard](#14-join-the-vanguard)** | Community | [Contribution Workflow](#141-contributing-workflow) • [Contributors](#142-contributors) • [Star History](#143-star-history) |

---

## 03. The Agentic Stack
*The core infrastructure layer powering the autonomous world.*

### 3.1. Intelligence (Frontier Models)
- **[Claude 3.7 Sonnet / Sonnet 5 / Opus 4.8](https://www.anthropic.com/claude)** `Proprietary` `Hybrid-Reasoning` — Anthropic's flagship agentic line featuring Claude 3.7 Sonnet's hybrid architecture (instant response + dynamic thinking budget), Opus 4.8 for deep reasoning, Sonnet 5 for fast workflows, and Haiku 4.5 for low-latency tasks.
- **[Claude Mythos 5 / Claude Fable 5](https://www.anthropic.com/news/fable-mythos-access)** `Proprietary` `High-Security` — Anthropic's pinnacle tier designed for high-assurance autonomous planning; Fable 5 provides added alignment barriers for critical cyber/bio/LLM-R&D domains.
- **[GPT-5.4 / GPT-5.5 Family](https://openai.com/index/introducing-gpt-5-4/)** `Proprietary` `Flagship` — OpenAI's frontier reasoning family for professional work, multi-modal coding, computer use, and long-horizon agent execution; GPT-5.5 tops public Terminal-Bench 2.1 via Codex CLI.
- **[OpenAI o3 / o4-mini / o1](https://openai.com/)** `Proprietary` `Reasoning` — OpenAI's frontier reasoning models featuring adaptive chain-of-thought compute, deep multi-step code synthesis, and native function calling.
- **[Gemini 3.1 / 3.5 Pro & Flash](https://ai.google.dev/models/gemini)** `Proprietary` `Multimodal` — Google's multimodal frontier series with 2M+ context window, native tool execution, agentic coding, and the low-latency Gemini 3.5 Flash tier powering Antigravity 2.0.
- **[xAI Grok 3 / Grok 3.5](https://x.ai/)** `Proprietary` `Real-Time Search` — xAI's frontier model suite featuring multi-step chain-of-thought reasoning, live X-stream data ingestion, and high-throughput agent tool execution.
- **[DeepSeek V4 / V3.2 / R1](https://api-docs.deepseek.com/quick_start/pricing/)** `Open Weights` `Reasoning` — DeepSeek's open reasoning and coding model line, offering cost-efficient frontier intelligence, open weights distillation, and native agentic function calling.
- **[Qwen 3.0 Max / Qwen 2.5-Coder](https://github.com/QwenLM/Qwen)** `Open Weights` `Coding Standard` — Alibaba's open-weight model family with native MCP integration, 1M context, and top open-source SWE-bench scores.
- **[Meta Llama 4.5 Agentic / Llama 3.3 70B](https://llama.meta.com)** `Open Weights` — Meta's open-weight foundation model family optimized for local agent deployment, tool execution, and multi-agent coordination.
- **[Kimi K2.5](https://github.com/MoonshotAI)** `Open Weights` — Moonshot AI's open-source base model, serving as the foundation under Cursor's in-house Composer 2.5 agent after heavy RL post-training.
- **[Mistral NeMo Agentic 2 / Large 3](https://mistral.ai/)** `Open Weights` `Tool-Optimized` — Mistral AI's agent-optimized open model series engineered for high-throughput tool calling, structured outputs, and complex MCP action execution.
- **[Cohere Command R+ (Agentic)](https://cohere.com/command)** `Commercial` `Enterprise-RAG` — Scalable enterprise model purpose-built for multi-step tool use, grounded RAG citations, and automated business workflows.
- **[GLM-4-Voice / GLM-4-Plus](https://github.com/THUDM/GLM-4)** `Open Weights` — Zhipu AI's bilingual open model family with direct end-to-end multimodal voice processing and tool execution loops.

### 3.2. Orchestration (Frameworks)
- **[Microsoft Agent Framework (MAF) 1.0](https://github.com/microsoft/agent-framework)** `MIT` `GA Release` — Microsoft's official successor to AutoGen and Semantic Kernel, reaching GA across Python and .NET with declarative YAML config, native MCP, and A2A integration.
- **[LangGraph 1.0](https://github.com/langchain-ai/langgraph)** `MIT` `Enterprise Standard` — The enterprise standard for stateful, cyclic multi-agent graphs, featuring MCP tools as first-class streaming graph nodes and time-travel debugging.
- **[Google Agent Development Kit (ADK) 2.0](https://github.com/google/adk)** `Apache 2.0` `Graph Engine` — Google's code-first agent toolkit rebuilt around a graph-based execution engine with deep Gemini, Cloud Run, and A2A integration.
- **[Claude Agent SDK](https://pypi.org/project/claude-agent-sdk/)** `MIT` `Anthropic Official` — Anthropic's official SDK for building custom agents on the Claude Code harness, using MCP as its primary tool contract.
- **[CrewAI 1.14](https://github.com/joaomdmoura/crewAI)** `MIT` `54k Stars` — Role-based multi-agent collaboration framework with built-in telemetry, enterprise flows, and native MCP/A2A swarming support.
- **[Swarms](https://github.com/kyegomez/swarms)** `MIT` `18k Stars` — Enterprise-grade multi-agent orchestration framework for building, deploying, and managing concurrent swarms across heterogeneous models.
- **[PydanticAI V2](https://github.com/pydantic/pydantic-ai)** `MIT` `Type-Safe` — Type-safe Python agent framework with a "harness-first" redesign bundling tools, hooks, instructions, and model settings into composable capability primitives.
- **[AutoGen (v0.4+ Event-Driven)](https://github.com/microsoft/autogen)** `MIT` `Distributed Actors` — Microsoft's redesigned asynchronous, event-driven multi-agent framework featuring distributed agent actors, pluggable memory, and scalable swarms.
- **[Semantic Kernel](https://github.com/microsoft/semantic-kernel)** `MIT` `Multi-Language` — Microsoft's enterprise-grade SDK for integrating AI services into C#, Python, and Java applications with rich plugin architecture and agent orchestration.
- **[Mastra](https://github.com/mastra-ai/mastra)** `Apache 2.0` `TypeScript Native` — TypeScript-native agent framework tailored for full-stack JavaScript and Node.js teams with built-in RAG and eval.
- **[MetaGPT](https://github.com/geekan/MetaGPT)** `MIT` `46k Stars` — Multi-agent framework that assigns Standard Operating Procedures (SOPs) to simulated software company roles (PM, Architect, Engineer, QA).
- **[ChatDev](https://github.com/OpenBMB/ChatDev)** `Apache 2.0` `26k Stars` — Communicative agent ecosystem simulating a virtual software development company to build applications from scratch through collaborative dialogue.
- **[LlamaIndex Workflows 1.0](https://github.com/run-llama/llama_index)** `Apache 2.0` `Event-Driven RAG` — Event-driven workflow engine from LlamaIndex for RAG-heavy and data-centric multi-agent pipelines with native MCP support.
- **[AG2](https://github.com/ag2ai/ag2)** `Apache 2.0` — Community-driven continuation of original AutoGen v0.2, maintained by former creators.
- **[Camel-AI](https://github.com/camel-ai/camel)** `MIT` — Pioneer multi-agent framework exploring communicational agent behavior, role-playing, and cooperative task execution.
- **[Agno (formerly Phidata)](https://github.com/agno-agi/agno)** `MIT` `High-Performance` — High-performance framework for lightweight, multimodal agents with vector memory and fast reasoning loops.
- **[Microsoft Magentic-One](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-magentic-one)** `MIT` — Generalist multi-agent system from Microsoft Research capable of solving complex multi-step web and file-based tasks.
- **[SuperAGI](https://github.com/TransformerOptimus/SuperAGI)** `Apache 2.0` — Open-source developer-first autonomous AI agent framework designed to build, manage, and run autonomous agents with GUI dashboard management and multi-vector memory.
- **[AutoGen Studio](https://github.com/microsoft/autogen/tree/main/python/packages/autogen-studio)** `MIT` `Visual UI` — Interactive low-code UI for rapid multi-agent prototyping, visual skill creation, and session debugging.
- **[munder-difflin](https://github.com/HarnessMD/munder-difflin)** `MIT` `★10.6k` — Coolest app to use agents. A local, multi provider and open source grok bot alternative. Build custom worlds for your claude code and codex like agents.
- **[Bindu](https://github.com/GetBindu/Bindu)** `Open Source` `★9.9k` — Bindu: The identity, communication, and payments layer for AI agents.
- **[oh-my-hermes](https://github.com/rlaope/oh-my-hermes)** `MIT` `★6.7k` — ⚚ The agentic coding framework built for hermes agent.
- **[oh-my-openagent](https://github.com/code-yeongyu/oh-my-openagent)** `Open Source` `★71.5k` — OmO: Just type "mass ulw" keyword with your prompt. Now you are the master of graph engineering.
- **[crewAI](https://github.com/crewAIInc/crewAI)** `MIT` `★61.9k` — Framework for orchestrating role-playing, autonomous AI agents. By fostering collaborative intelligence, CrewAI empowers agents to work together seamlessly, tackling complex tasks.
- **[openhuman](https://github.com/tinyhumansai/openhuman)** `GPL-3.0` `★43.2k` — The fastest, cheapest, most efficient open-source agent harness. Run more than 500 agents on a $10 VPS.
- **[oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)** `MIT` `★41.4k` — Teams-first Multi-agent orchestration for Claude Code.
- **[elephant-goldfish-model](https://github.com/google/elephant-goldfish-model)** `Apache-2.0` `★27.2k` — Open-source plugin for designing and reviewing software with agents.
- **[brigade](https://github.com/spinabot/brigade)** `MIT` `★11.4k` — Brigade — Your personal intelligence, built enterprise-grade.
- **[hive](https://github.com/aden-hive/hive)** `Apache-2.0` `★11.2k` — Multi-Agent Harness for Production AI.
- **[innovation-lab-examples](https://github.com/fetchai/innovation-lab-examples)** `MIT` `★1.7k` — 80+ production-ready AI agent examples in Python — build autonomous agents, multi-agent systems and agentic AI with uAgents, ASI:One, MCP, A2A, LangChain, CrewAI, Gemini, Claude and OpenAI.
- **[MassGen](https://github.com/massgen/MassGen)** `Open Source` `★1.2k` — 🚀 MassGen is an open-source multi-agent scaling system that runs in your terminal, autonomously orchestrating frontier models and agents to collaborate, reason, and produce high-quality results. | Join us...
- **[WorldSeed](https://github.com/AIScientists-Dev/WorldSeed)** `MIT` `★831` — More is Different. A multi-agent world engine where AI agents live, talk, compete, ally.
- **[agentscope](https://github.com/agentscope-ai/agentscope)** `Apache-2.0` `★37.6k` — Build and run agents you can see, understand and trust.
- **[DS-Bot](https://github.com/Fei-Craft/DS-Bot)** `Apache-2.0` `★10.5k` — A team of long-lived bots for DeepSeek Harness, with main bots, bot-to-bot messages and group chats.
- **[openrig](https://github.com/mvschwarz/openrig)** `Apache-2.0` `★9.1k` — Build your own network of agents from Claude Code, Codex and Pi: persistent teams with roles, shared context and owned work.
- **[Star-Office-UI](https://github.com/ringhyacinth/Star-Office-UI)** `Open Source` `★7.6k` — A pixel office for your OpenClaw: turn invisible work states into a cozy little space with characters, daily notes, and guest agents. Code under MIT; art assets for non-commercial learning only.
- **[Raven](https://github.com/EverMind-AI/Raven)** `Apache-2.0` `★6.4k` — The Harness of Harnesses • Super Agent: a trusted, persistent, self-evolving multi-agent ecosystem for all-domain collaboration.
- **[switch](https://github.com/sandbox-quantum/switch)** `Open Source` `★5.4k` — Open-source AI teammates in Slack, Teams, Discord, Telegram and Mattermost. Bring Claude Code, Codex, Gemini Antigravity, Cursor, GitHub Copilot or your own agent on any model, and connect them to GitHub...
- **[codeg](https://github.com/spacering-net/codeg)** `Apache-2.0` `★5k` — Collaborative multi-agent AI coding workspace: aggregate sessions from Claude Code, Codex, OpenCode, Pi, Grok, Antigravity, etc. Desktop app, self-hosted server, or Docker.
- **[image-to-editable-ppt-skill](https://github.com/ningzimu/image-to-editable-ppt-skill)** `MIT` `★3.7k` — Codex skill for converting slide images, PDFs, and image-based PPTX files into editable PowerPoint decks.
- **[rlcard](https://github.com/datamllab/rlcard)** `MIT` `★3.6k` — Reinforcement Learning / AI Bots in Card Poker Games - Blackjack, Leduc, Texas, DouDizhu, Mahjong, UNO.
- **[squad](https://github.com/github/squad)** `MIT` `★3.5k` — Squad: AI agent teams for any project.
- **[BotSharp](https://github.com/SciSharp/BotSharp)** `Apache-2.0` `★3.1k` — AI Multi-Agent Framework in .NET.
- **[agent-teams-ai](https://github.com/777genius/agent-teams-ai)** `AGPL-3.0` `★2.7k` — You're the boss. Set a goal, organize AI agents into teams, assign roles and decide how they communicate. Teams can coordinate directly. Ask your leads for results, blockers and decisions that need you...
- **[Code2Video](https://github.com/showlab/Code2Video)** `MIT` `★2.5k` — ICML 2026 Video generation via code.
- **[agentUniverse](https://github.com/agentuniverse-ai/agentUniverse)** `Apache-2.0` `★2.4k` — agentUniverse is a LLM multi-agent framework that allows developers to easily build multi-agent applications.
- **[gym-pybullet-drones](https://github.com/learnsyslab/gym-pybullet-drones)** `MIT` `★2.2k` — PyBullet Gymnasium environments for single and multi-agent reinforcement learning of quadcopter control.
- **[reelmimic](https://github.com/edenfunf/reelmimic)** `MIT` `★2.1k` — Open-source AI video style cloning for 2D animation. Give it a reference video or YouTube link; Claude Code or Codex agents rebuild its pacing, shots and transitions as a new original animation.
- **[concordia](https://github.com/google-deepmind/concordia)** `Apache-2.0` `★2k` — A library for generative social simulation.
- **[MAgent](https://github.com/geek-ai/MAgent)** `MIT` `★1.8k` — A Platform for Many-Agent Reinforcement Learning.
- **[arena-skill](https://github.com/Jakeschincariol/arena-skill)** `MIT` `★1.8k` — When Claude keeps giving you bad answers, make 100 versions of it fight to the death. Same task, 100 different strategies, a bracket, one answer left. Free Claude Code skill.
- **[DeepCode](https://github.com/HKUDS/DeepCode)** `MIT` `★16.9k` — "DeepCode: Open Agentic Coding Agent Harness & Loop Engineering & Multi-Agent Orchestration".
- **[AntOmniEvo](https://github.com/ant-research/AntOmniEvo)** `Apache-2.0` `★1.2k` — An auto-evolution framework that optimizes anything — your 7×24 team of algorithm engineers.
- **[Proxima](https://github.com/Zen4-bit/Proxima)** `Open Source` `★1.2k` — Multi-AI MCP Server - Connect ChatGPT, Claude, Gemini & Perplexity to your coding tools without any API.
- **[Multi-Agent-CAD](https://github.com/Pan-Chera/Multi-Agent-CAD)** `MIT` `★1.1k` — MAC Multi-Agent CAD: A decoupled multi-agent framework for text-to-CAD generation via constrained test-time compute.
- **[Open-AgentRL](https://github.com/Gen-Verse/Open-AgentRL)** `Apache-2.0` `★675` — RLAnything ICML 2026 & AutoTool ICML 2026, DemyAgent: Open-Source RL for LLMs and Agentic Scenarios.
- **[TapeAgents](https://github.com/ServiceNow/TapeAgents)** `Apache-2.0` `★320` — TapeAgents is a framework that facilitates all stages of the LLM Agent development lifecycle.

### 3.3. Micro-Agents & Lightweight SDKs
- **[Smolagents](https://github.com/huggingface/smolagents)** `Apache 2.0` `44k Stars` — Hugging Face's ultra-lightweight library for code-first agents where actions are clean Python code blocks.
- **[ControlFlow](https://github.com/PrefectHQ/ControlFlow)** `Apache 2.0` `Task-Centric` — Prefect's task-centric, Pythonic agent framework designed to weave autonomous agents into structured, observable workflows.
- **[Rig](https://github.com/0xPlaygrounds/rig)** `MIT` `Rust SDK` — Modular, type-safe Rust library for building scalable, high-performance LLM-powered applications and agents.
- **[Goose](https://github.com/block/goose)** `Apache 2.0` — Block's open-source extensible AI agent that runs in your terminal to automate shell scripts, code edits, and environment operations.
- **[Micro-Agent](https://github.com/builderio/micro-agent)** `MIT` — Builder.io's lightweight agent that writes code, executes tests in a sandbox, and iteratively fixes errors until tests pass.
- **[BabyAGI 2.0](https://github.com/yoheinakajima/babyagi)** `MIT` — The evolution of the original autonomous task planner into a minimalist, modular micro-agent framework.
- **[OpenBB Agents](https://github.com/OpenBB-finance/OpenBBTerminal)** `Apache 2.0` `Financial SDK` — Specialized lightweight financial research micro-agents grounded in market data endpoints.
- **[hermes-agent](https://github.com/NousResearch/hermes-agent)** `Open Source` `★272.7k` — The agent that grows with you.
- **[Agent-Reach](https://github.com/Panniantong/Agent-Reach)** `MIT` `★120.5k` — Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees.
- **[career-ops](https://github.com/career-ops-hq/career-ops)** `MIT` `★88.7k` — Open-source AI job search agent and job finder: scan job boards, score each job 1-5 against your CV before you apply, tailor an ATS-friendly resume and cover letter, get interview prep and an application...
- **[ppt-master](https://github.com/hugohe3/ppt-master)** `MIT` `★84.8k` — AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support for...
- **[learn-claude-code](https://github.com/shareAI-lab/learn-claude-code)** `MIT` `★81.7k` — Bash is all you need - A nano claude code–like 「agent harness」, built from 0 to 1.
- **[Front-End-Checklist](https://github.com/thedaviddias/Front-End-Checklist)** `MIT` `★75k` — 🗂 The essential checklist for modern web development, for humans and AI agents.
- **[CopilotKit](https://github.com/CopilotKit/CopilotKit)** `MIT` `★39.3k` — The Frontend Stack for Agents & Generative UI. React, Angular, Mobile, Slack, and more. Makers of the AG-UI Protocol.
- **[AionUi](https://github.com/iOfficeAI/AionUi)** `Apache-2.0` `★34.9k` — Open-source 24/7 Cowork app for OpenClaw, Hermes, Claude Code, Codex, OpenCode and 20+ more CLI Agent | Customize your assistants | Team them up｜Star if you like it!
- **[openclaude](https://github.com/Twigpine/openclaude)** `Open Source` `★34.8k` — runs anywhere. uses anything.
- **[cli](https://github.com/googleworkspace/cli)** `Apache-2.0` `★32.8k` — Community CLI for Google Workspace APIs.
- **[guizang-ppt-skill](https://github.com/op7418/guizang-ppt-skill)** `AGPL-3.0` `★31.4k` — AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social covers, and a WebGL/low-power presentation runtime.
- **[ego-lite](https://github.com/citrolabs/ego-lite)** `MIT` `★28k` — The fastest browser for AI agents to run browser automation, built for sharing your logged-in browser state with your AI agents, like Codex or Claude Code, without disturbing you. Zero cost, zero config.
- **[hermes-desktop](https://github.com/fathah/hermes-desktop)** `MIT` `★14.7k` — Desktop Companion for Hermes Agent.
- **[presenton](https://github.com/presenton/presenton)** `Apache-2.0` `★12.3k` — Open-Source AI Presentation Generator and API Gamma, Canva, Beautiful AI, Decktopus, Presentations AI Alternative.
- **[dashi-ppt-skill](https://github.com/chuspeeism/dashi-ppt-skill)** `AGPL-3.0` `★11.9k` — An AI-agent skill that generates browser-editable presentations from multiple visual themes, exportable to HTML, PDF, and PPTX.
- **[inkos](https://github.com/Narcooo/inkos)** `AGPL-3.0` `★11.8k` — Story Creation AI Agent for novel, scripts, translation, interactive games, and IP content.
- **[sellbird](https://github.com/ethanplusai/sellbird)** `AGPL-3.0` `★11.4k` — Sellbird formerly Harvey: the open-source outreach platform that runs on your Claude or ChatGPT plan. Finds companies and decision makers, verifies emails, writes personal cold email, sends it and handles...
- **[nod](https://github.com/n8n-io/nod)** `Apache-2.0` `★7.6k` — Open source personal agent with its own computer. It chases invoices, preps your calls and cancels trials on real websites, and asks before it acts. Runs on your machine with the model you choose. By n8n.
- **[deepseek-harness](https://github.com/deepseek-ai/deepseek-harness)** `MIT` `★295.5k` — DeepSeek Harness: Everything is a Plugin.
- **[ponytail](https://github.com/DietrichGebert/ponytail)** `MIT` `★213.6k` — Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote.
- **[archify](https://github.com/tt-a1i/archify)** `Apache-2.0` `★110.7k` — Turn any idea, plan, or codebase into an interactive diagram or one-page answer: 10 diagram types, Architecture Diagnosis, Story video and PR walkthroughs. An Agent Skill for Claude Code, Codex, Cursor and...
- **[hyperframes](https://github.com/heygen-com/hyperframes)** `Apache-2.0` `★106k` — Open-source AI video editor: edit your own footage, or create and remake any video with Claude Code, Codex or the free Studio app. Write HTML, render MP4. By HeyGen.
- **[OmniRoute](https://github.com/cheaper-inference/OmniRoute)** `MIT` `★94.2k` — ~11.8B free tokens a month. 516 providers, 78 with free access. 304 free models. One OpenAI-compatible endpoint. Smart routing, quota-aware fallback, caching, token compression, encrypted keys. Free and...
- **[ai-engineering-from-scratch](https://github.com/rohitg00/ai-engineering-from-scratch)** `MIT` `★83.3k` — Learn AI Engineering! Learn it. Build it. Ship it for others.
- **[system_prompts_leaks](https://github.com/asgeirtj/system_prompts_leaks)** `CC0-1.0` `★74.7k` — Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google...
- **[magpie](https://github.com/yetone/magpie)** `MIT` `★49k` — Pool every plan you pay for — Claude, ChatGPT, Copilot, GLM Coding Plan, Kimi Code and more — and use them in any agent: Claude Code, Codex, Claude Desktop… When one runs out, the next takes over.
- **[claude-code-templates](https://github.com/davila7/claude-code-templates)** `MIT` `★35k` — Open-source registry and CLI for Claude Code components: agents, commands, skills, hooks, MCPs, settings and mods.
- **[9router](https://github.com/decolua/9router)** `MIT` `★33.5k` — Unlimited FREE AI coding. Connect Claude Code, Codex, Cursor, Cline, Copilot, Antigravity to FREE Claude/GPT/Gemini via 40+ providers. Auto-fallback, RTK -40% tokens, never hit limits.
- **[atuin](https://github.com/atuinsh/atuin)** `MIT` `★33k` — ✨ Shell history and AI agent sessions, searchable, resumable and synced across machines.
- **[OpenMausBot](https://github.com/milind-soni/OpenMausBot)** `Apache-2.0` `★32.4k` — Open-source Grok Bot alternative with a virtual machine that bots can use.
- **[chroma](https://github.com/chroma-core/chroma)** `Apache-2.0` `★29.9k` — Search infrastructure for AI.
- **[text-to-cad](https://github.com/earthtojake/text-to-cad)** `MIT` `★28.8k` — Design physical products with AI.
- **[sculta](https://github.com/wrong-nebula/sculta)** `GPL-3.0` `★27.6k` — A 1.2 MB pure-Rust 3D modeling engine for AI agents, an independent alternative to headless Blender: B-rep modeling, CLI, and MCP server.
- **[video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft)** `Apache-2.0` `★27.2k` — AI video skill for Claude Code & Codex — cinematic, editable product promos with Remotion: 124 shot recipe cards, 150 motion previews, beat sync, sound design, Motion Workbench & JianYing CapCut CN export.
- **[agenticSeek](https://github.com/Fosowl/agenticSeek)** `GPL-3.0` `★27.8k` — Fully Local Manus AI. No APIs, No $200 monthly bills. Enjoy an autonomous agent that thinks, browses the web, and code for the sole cost of electricity.
- **[ShortGPT](https://github.com/RayVentura/ShortGPT)** `MIT` `★8.3k` — 🚀🎬 ShortGPT - Experimental AI framework for youtube shorts / tiktok channel automation.
- **[agi](https://github.com/hyperspaceai/agi)** `MIT` `★2.1k` — The first distributed AGI system. Thousands of autonomous AI agents collaboratively train models, share experiments via P2P gossip, and push breakthroughs here. Fully peer-to-peer. Join from your browser or...
- **[DemoGPT](https://github.com/melih-unsal/DemoGPT)** `MIT` `★1.9k` — 🤖 Create agentic apps in a second with your prompts. Everything you need to create an LLM Agent - tools, prompts, frameworks, and models - all in one place.
- **[ToolUniverse](https://github.com/mims-harvard/ToolUniverse)** `Apache-2.0` `★1.9k` — Democratizing AI scientists with ToolUniverse.
- **[aideml](https://github.com/WecoAI/aideml)** `MIT` `★1.7k` — AIDE: an LLM agent for machine learning engineering - the research Weco grew out of. Referenced in OpenAI MLE-bench.
- **[Adala](https://github.com/HumanSignal/Adala)** `Apache-2.0` `★1.7k` — Adala: Autonomous DAta Labeling Agent framework.
- **[Autonomous-Agents](https://github.com/tmgthb/Autonomous-Agents)** `MIT` `★1.4k` — Autonomous Agents LLMs research papers. Updated Daily.
- **[NanoResearch](https://github.com/OpenRaiser/NanoResearch)** `MIT` `★1.3k` — 🦞+🔬 NanoResearch: The Autonomous AI Research Assistant.
- **[KwaiAgents](https://github.com/KwaiKEG/KwaiAgents)** `Open Source` `★1.2k` — A generalized information-seeking agent system with Large Language Models LLMs.
- **[OpenCompany](https://github.com/zeenie-ai/OpenCompany)** `MIT` `★1.1k` — Self-improving AI Employees for everyone.
- **[ToRA](https://github.com/microsoft/ToRA)** `MIT` `★1.1k` — ToRA is a series of Tool-integrated Reasoning LLM Agents designed to solve challenging mathematical reasoning problems by interacting with tools ICLR'24.
- **[SuperCoder](https://github.com/TransformerOptimus/SuperCoder)** `MIT` `★1k` — Open Source Autonomous Software Development System.
- **[generative-agents](https://github.com/mkturkcan/generative-agents)** `MIT` `★999` — Working, locally-running, low-cost implementation of Generative Agents: Interactive Simulacra of Human Behavior.
- **[cayu](https://github.com/cayu-dev/cayu)** `Apache-2.0` `★969` — Cayu is an open-source Python framework for building and running domain-specific long-horizon agents, with a durable runtime built in.
- **[Foundry](https://github.com/promptise-com/Foundry)** `Apache-2.0` `★901` — The foundation layer for agentic intelligence.
- **[babyagi-asi](https://github.com/oliveirabruno01/babyagi-asi)** `MIT` `★812` — BabyAGI: an Autonomous and Self-Improving agent, or BASI.
- **[Interactive-LLM-Powered-NPCs](https://github.com/AkshitIreddy/Interactive-LLM-Powered-NPCs)** `MIT` `★743` — Interactive LLM Powered NPCs, is an open-source project that completely transforms your interaction with non-player characters NPCs in any game! 🎮🤖🚀.
- **[MaiBot](https://github.com/Mai-with-u/MaiBot)** `GPL-3.0` `★7.2k` — MaiSaka, an LLM-based intelligent agent, is a digital lifeform devoted to understanding you and interacting in the style of a real human. She does not pursue perfection, nor does she seek efficiency...
- **[AReaL](https://github.com/areal-project/AReaL)** `Apache-2.0` `★6k` — The RL Bridge for LLM-based Agent Applications. Made Simple & Flexible.
- **[dsh-anchored-standard](https://github.com/xiaobright/dsh-anchored-standard)** `Open Source` `★3.7k` — Two-phase DeepSeek Harness preset: Minimal-aligned bootstrap, then full Standard tools Project2 98/99.
- **[LLM-Agents-Papers](https://github.com/AGI-Edgerunners/LLM-Agents-Papers)** `Open Source` `★2.4k` — A repo lists papers related to LLM based agent.
- **[LLMCompiler](https://github.com/SqueezeAILab/LLMCompiler)** `MIT` `★1.9k` — ICML 2024 LLMCompiler: An LLM Compiler for Parallel Function Calling.
- **[CozyClay](https://github.com/HaD0Yun/CozyClay)** `AGPL-3.0` `★1.9k` — Open source previs software in the browser: block a scene, pose characters, author camera moves and cuts, then take the same shots to an AI video model.
- **[code-act](https://github.com/xingyaoww/code-act)** `MIT` `★1.7k` — Official Repo for ICML 2024 paper "Executable Code Actions Elicit Better LLM Agents" by Xingyao Wang, Yangyi Chen, Lifan Yuan, Yizhe Zhang, Yunzhu Li, Hao Peng, Heng Ji.
- **[Agently](https://github.com/AgentEra/Agently)** `Apache-2.0` `★1.7k` — GenAI Application Development Framework 🚀 Build GenAI application quick and easy 💬 Easy to interact with GenAI agent in code using structure data and chained-calls syntax 🧩 Use Event-Driven Flow...
- **[mirascope](https://github.com/Mirascope/mirascope)** `MIT` `★1.5k` — The LLM Anti-Framework.
- **[AIlice](https://github.com/myshell-ai/AIlice)** `MIT` `★1.4k` — AIlice is a fully autonomous, general-purpose AI agent.
- **[groundingLMM](https://github.com/mbzuai-oryx/groundingLMM)** `Apache-2.0` `★972` — CVPR 2024 🔥 Grounding Large Multimodal Model GLaMM, the first-of-its-kind model capable of generating natural language responses that are seamlessly integrated with object segmentation masks.
- **[hermesclaw](https://github.com/AaronWong1999/hermesclaw)** `MIT` `★771` — Run Hermes Agent and OpenClaw on the same WeChat account.
- **[mobius](https://github.com/citizenhicks/mobius)** `Apache-2.0` `★704` — möbius is a small, frontend-neutral Rust framework for embedded agents.
- **[llama-cpp-agent](https://github.com/Maximilian-Winter/llama-cpp-agent)** `Open Source` `★676` — The llama-cpp-agent framework is a tool designed for easy interaction with Large Language Models LLMs. Allowing users to chat with LLM models, execute structured function calls and get structured output...
- **[dsh-video-storyboard](https://github.com/SAOS-3624/dsh-video-storyboard)** `Apache-2.0` `★651` — Scene-aware storyboard for DeepSeek Harness: 9-16 numbered cells with timestamps + transcript + an audio envelope, packed into ONE image 384 tokens. Two tools: video_storyboard and video_zoom.
- **[xLAM](https://github.com/SalesforceAIResearch/xLAM)** `Apache-2.0` `★642` — xLAM: A Family of Large Action Models to Empower AI Agent Systems.
- **[Deepseek-Harness-Local-Android](https://github.com/Soodok/Deepseek-Harness-Local-Android)** `MIT` `★620` — Run the DeepSeek Harness AI agent natively on Android — no root, no Termux, extension center included | 手机本地运行 DeepSeek Agent，免 Root 免 Termux.
- **[FlashLearn](https://github.com/Pravko-Solutions/FlashLearn)** `MIT` `★608` — Integrate LLM in any pipeline - fit/predict pattern, JSON driven flows, and built in concurency support.
- **[Yunjue-Agent](https://github.com/YunjueTech/Yunjue-Agent)** `Apache-2.0` `★547` — Yunjue Agent: A Fully Reproducible, Zero-Start In-Situ Self-Evolving Agent System for Open-Ended Tasks.
- **[SkillAlchemy](https://github.com/agentsope/SkillAlchemy)** `MIT` `★527` — From thought to skill. From signal to structure.
- **[edsl](https://github.com/expectedparrot/edsl)** `MIT` `★525` — Design, conduct and analyze results of AI-powered surveys and experiments. Simulate social science and market research with large numbers of AI agents and LLMs.
- **[Procedura](https://github.com/SpatiaOS/Procedura)** `MIT` `★509` — Agentic 3D Modeling with Procedural Control — turns a text prompt into an editable parametric program, with optional per-part materials and articulation.
- **[ChatSim](https://github.com/yifanlu0227/ChatSim)** `Open Source` `★436` — CVPR2024 Highlight Editable Scene Simulation for Autonomous Driving via LLM-Agent Collaboration.
- **[Odyssey](https://github.com/zju-vipa/Odyssey)** `MIT` `★410` — Odyssey: Empowering Minecraft Agents with Open-World Skills.
- **[ai-engineering-cheatsheets](https://github.com/louisfb01/ai-engineering-cheatsheets)** `Open Source` `★366` — Give you decision-ready references for the most common AI engineering problems.
- **[sotopia](https://github.com/sotopia-lab/sotopia)** `MIT` `★353` — Sotopia: an Open-ended Social Learning Environment ICLR 2024 spotlight.

### 3.4. Agent Sandboxes & Execution Runtimes
- **[E2B (Code Interpreter Sandboxes)](https://github.com/e2b-dev/E2B)** `Apache 2.0` `22k Stars` — Secure cloud micro-VM sandboxes used by Devin, Cursor, and Perplexity for running agent code safely isolated.
- **[Daytona](https://github.com/daytonaio/daytona)** `Apache 2.0` — Open-source development environment manager and agent sandbox runtime enabling instant isolated workspace provisioning.
- **[Modal Micro-VM Runtimes](https://modal.com/)** `Commercial` `Serverless GPU` — Serverless infrastructure optimized for ultra-low latency agent sandboxing, code execution, and GPU workloads.
- **[Fly.io MicroVM Machines](https://fly.io/docs/machines/)** `Commercial` `Global Edge` — Ephemeral micro-VM infrastructure for provisioning isolated, sub-second execution sandboxes across global edge locations.
- **[Runloop](https://www.runloop.ai/)** `Commercial` `Managed Sandbox` — Cloud platform providing managed developer environments and sandboxes optimized for AI coding agents and benchmark evaluation.
- **[Firecrawl Extract Engine](https://github.com/firecrawl/firecrawl)** `AGPL-3.0` `Web Sandbox` — Turn-key web scraping and sandbox extraction engine that turns any URL into LLM-ready markdown for autonomous agents.
- **[Docker Agent Sandbox](https://www.docker.com/)** `Apache 2.0` — Containerized execution environments optimized for isolating local and enterprise agent file/code operations.
- **[Cloudflare Sandboxed Workers](https://developers.cloudflare.com/)** `Commercial` — Edge-based secure compute isolation with native headless browser rendering and sub-millisecond cold starts.
- **[omnigent](https://github.com/omnigent-ai/omnigent)** `Apache-2.0` `★11.8k` — Omnigent is an open-source AI agent framework and meta-harness: orchestrate Claude Code, Codex, Cursor, Pi, and custom agents — swap harnesses without rewriting, enforce policies and sandboxing, and...
- **[deer-flow](https://github.com/bytedance/deer-flow)** `MIT` `★86.5k` — An open-source long-horizon SuperAgent harness that researches, codes, and creates. With the help of sandboxes, memories, tools, skill, subagents and message gateway, it handles different levels of tasks...
- **[LibreChat](https://github.com/LibreChat-AI/LibreChat)** `MIT` `★48.2k` — The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory...
- **[composio](https://github.com/ComposioHQ/composio)** `MIT` `★31.6k` — Composio powers 1000+ toolkits, tool search, context management, authentication, and a sandboxed workbench to help you build AI agents that turn intent into action.
- **[nanoclaw](https://github.com/nanocoai/nanoclaw)** `MIT` `★31.3k` — Your own always-on AI assistant: self-hosted, open source, lightweight. Each agent runs in its own container on your machine, on the harness you choose Claude Code, Codex, Cursor, OpenCode. Talk to it from...
- **[rakazo](https://github.com/elie222/rakazo)** `Apache-2.0` `★11.9k` — Open-source Grok Bot alternative. Choose your own model and sandbox.
- **[orb](https://github.com/Th0rgal/orb)** `Open Source` `★737` — All your AI providers, machines, and agent harnesses in one place. Free & native.
- **[Microverse](https://github.com/KsanaDock/Microverse)** `MIT` `★2.5k` — A god-simulation sandbox game built on Godot 4 as a multi-agent AI social simulation system. In this virtual world, AI characters possess independent thinking and memory, capable of autonomous social...
- **[codeinterpreter-api](https://github.com/shroominic/codeinterpreter-api)** `MIT` `★3.8k` — 👾 Open source implementation of the ChatGPT Code Interpreter.

### 3.5. Agent Memory & Context Layer
- **[Mem0](https://github.com/mem0ai/mem0)** `Apache 2.0` `28k Stars` — The intelligent memory layer for AI agents; provides persistent user, session, and domain memory across agentic interactions.
- **[Letta (formerly MemGPT)](https://github.com/letta-ai/letta)** `Apache 2.0` `Stateful OS` — Stateful AI agent framework managing multi-tier memory (RAM/Disk) like an operating system for long-term retention.
- **[Zep / Graphiti](https://github.com/getzep/graphiti)** `Apache 2.0` `Temporal Graph` — Temporal knowledge graph engine that dynamically extracts and updates episodic memory for autonomous agents.
- **[HippoRAG](https://github.com/OSU-NLP-Group/HippoRAG)** `Apache 2.0` `Hippocampal Memory` — Neurobiologically inspired long-term memory indexing framework enabling continuous knowledge integration and multi-hop reasoning.
- **[Khoj](https://github.com/khoj-ai/khoj)** `AGPL-3.0` `20k Stars` — Open-source personal AI second brain with offline episodic memory, search indexation across documents, and custom agent creation.
- **[ReMynd](https://remyndai.com)** `Freemium` `macOS` — Local photographic memory for AI agents that captures focused windows and transcribes audio locally, with MCP support for Claude Code and Codex.
- **[Supermemory](https://github.com/supermemoryai/supermemory)** `MIT` — Open-source build-your-own memory engine for AI agents with document vectorization and temporal search.
- **[Cognee](https://github.com/topobyte/cognee)** `Apache 2.0` — Memory management and graph-RAG pipeline for LLMs and agents, organizing unstructured context into searchable knowledge graphs.
- **[VectorShift Memory Engine](https://www.vectorshift.ai/)** `Commercial` — Enterprise memory and knowledge retrieval infrastructure for autonomous multi-step pipelines.
- **[CowAgent](https://github.com/zhayujie/CowAgent)** `MIT` `★48.4k` — Open-source personal AI assistant & Agent Harness. Plans tasks, runs tools and skills, self-evolves with memory and knowledge. Multi-agent, multi-model, multi-channel. Lightweight, extensible, one-line install.
- **[TencentDB-Agent-Memory](https://github.com/TencentCloud/TencentDB-Agent-Memory)** `Open Source` `★31.5k` — TencentDB Agent Memory is a team-level memory hub for AI Agents — turning conversations, docs, and code into four reusable memory assets Chat Memory, Skill, LLM-Wiki, Code-Graph that are governed, shared...
- **[GenericAgent](https://github.com/lsdefine/GenericAgent)** `MIT` `★14.6k` — Self-evolving agent: grows skill tree from 3.3K-line seed, achieving full system control with 6x less token consumption.
- **[Octop](https://github.com/TencentCloud/Octop)** `MIT` `★13.5k` — A smarter, self-hosted AI assistant — multi-user, multi-agent.
- **[evolver](https://github.com/EvoMap/evolver)** `GPL-3.0` `★8.7k` — The GEP-powered self-evolving engine for AI agents. Auditable evolution with Genes, Capsules, and Events. | evomap.ai.
- **[suparagent](https://github.com/Anil-matcha/suparagent)** `Apache-2.0` `★7.3k` — Open-source, self-hosted alternative to Grok Bot, Claude Duet, OpenAI Dots, Meta Muse, Instinct, Manus Cue: AI coworkers named agents with instructions, memory, routines, their own isolated computer, and...
- **[linger](https://github.com/simplexai-labs/linger)** `Open Source` `★7k` — Linger is An Open-Source Personal Agent That Runs Fully on Your PC. We aim to break Big Tech’s grip on AI by bringing powerful local AI to everyday computers through efficient model–harness co-design, so...
- **[langchain](https://github.com/langchain-ai/langchain)** `MIT` `★150.8k` — The agent engineering platform.
- **[ai-agents-for-beginners](https://github.com/microsoft/ai-agents-for-beginners)** `MIT` `★83.2k` — 18 Lessons to Get Started Building AI Agents.
- **[anything-llm](https://github.com/Mintplex-Labs/anything-llm)** `MIT` `★69.3k` — Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience.
- **[DeepTutor](https://github.com/HKUDS/DeepTutor)** `Apache-2.0` `★67.6k` — DeepTutor: Lifelong Personalized Tutoring. Open-Source Docs: https://deeptutor.info.
- **[cherry-studio](https://github.com/CherryHQ/cherry-studio)** `AGPL-3.0` `★54.5k` — Your AI workspace for models, agents, and productivity.
- **[book-to-skill](https://github.com/virgiliojr94/book-to-skill)** `MIT` `★40.4k` — Turn books and documents into structured, on-demand Agent Skills — ready to study, reference, and apply knowledge across AI agents.
- **[Vane](https://github.com/ItzCrazyKns/Vane)** `MIT` `★38.5k` — Vane is an AI-powered answering engine.
- **[GenAI_Agents](https://github.com/NirDiamant/GenAI_Agents)** `Open Source` `★25.3k` — 50+ tutorials and implementations for Generative AI Agent techniques, from basic conversational bots to complex multi-agent systems.
- **[gptme](https://github.com/gptme/gptme)** `MIT` `★4.5k` — Your agent in your terminal, equipped with local tools: writes code, uses the terminal, browses the web. Make your own persistent autonomous agent on top!
- **[alook](https://github.com/alookai/alook)** `Apache-2.0` `★1.7k` — Multi-Agent Collaboration for Team and Friends.
- **[vellum-assistant](https://github.com/vellum-ai/vellum-assistant)** `MIT` `★1.5k` — An AI Assistant that’s easy to setup, does your work 24/7, knows your preferences and gets better over time.
- **[phantom](https://github.com/ghostwright/phantom)** `Apache-2.0` `★1.5k` — An AI co-worker with its own computer. Self-evolving, persistent memory, MCP server, secure credential collection, email identity. Built on the Claude Agent SDK.
- **[Agentlas-OS](https://github.com/agentlas-ai/Agentlas-OS)** `Apache-2.0` `★1.4k` — The Open-Source AI Agent OS inspired by OpenAI Dots, Meta Muse, OpenClaw, Hermes & Mem0. Autonomous 3-tier headhunting, Receipt & Verifier loops, scoped memory, and BYOM for Claude Code, Codex & Cursor.
- **[ai-maestro](https://github.com/23blocks-OS/ai-maestro)** `MIT` `★874` — Run a company of AI agents and people, from anywhere. Agents with memory, an inbox and a schedule, across your computers and your phone. Claude Code, Codex, Grok Build or any terminal agent.
- **[codex-autoresearch](https://github.com/TheGreenCedar/codex-autoresearch)** `Apache-2.0` `★841` — A codex plugin for running optimization loops inside a codebase. It is useful when you have a measurable target and many possible changes to try: test runtime, build speed, bundle size, model loss...
- **[swarmclaw](https://github.com/swarmclawai/swarmclaw)** `MIT` `★728` — Open-source self-hosted AI agent runtime and multi-agent framework for autonomous agent swarms. Agent memory, MCP tools, schedules, delegation, and 23+ LLM providers Claude, GPT, Gemini, OpenRouter, Ollama...
- **[astron-agent](https://github.com/iflytek/astron-agent)** `Apache-2.0` `★9k` — Enterprise-grade, commercial-friendly agentic workflow platform for building next-generation SuperAgents.
- **[hermes-workspace](https://github.com/outsourc-e/hermes-workspace)** `MIT` `★6.9k` — Native web workspace for Hermes Agent — chat, terminal, memory, skills, inspector. Free and MIT. From the maker of Aurora: https://getaurora.app.
- **[nexent](https://github.com/ModelEngine-Group/nexent)** `MIT` `★6.4k` — Nexent is a zero-code platform for auto-generating production-grade AI agents using Harness Engineering principles — unified tools, skills, memory, and orchestration with built-in constraints, feedback...
- **[OpenExecutive](https://github.com/ForeactLabs/OpenExecutive)** `Apache-2.0` `★5.9k` — AI-powered virtual executive team — a single coherent executive persona backed by 8 specialist agents FastAPI + Next.js.
- **[FrontierAgent](https://github.com/ApodexAI/FrontierAgent)** `Apache-2.0` `★5.2k` — 🧩 FrontierAgent, our agent framework, open-sourced alongside it — native command-line TUI, ReAct and Agent Team modes, one command on macOS and Linux, no preinstall, no hard Docker dependency.
- **[memanto](https://github.com/moorcheh-ai/memanto)** `Apache-2.0` `★2.5k` — Memory that AI Agents Love!
- **[agentes-chat](https://github.com/agentes-chat/agentes-chat)** `AGPL-3.0` `★2.3k` — Open-source, self-hosted Slack alternative where your team and AI agents work together in channels and DMs. Agents run on Claude, ChatGPT/Codex, Gemini or Grok, with MCP tools, their own computer and...
- **[ComfyUI-Copilot](https://github.com/ATH-MaaS/ComfyUI-Copilot)** `MIT` `★5.6k` — An AI-powered custom node for ComfyUI designed to enhance workflow automation and provide intelligent assistance.
- **[ai-agents-from-scratch](https://github.com/pguso/ai-agents-from-scratch)** `MIT` `★4.9k` — Demystify AI agents by building them yourself. Local LLMs, no black boxes, real understanding of function calling, memory, and ReAct patterns.
- **[inno-agent](https://github.com/hhyqhh/inno-agent)** `MIT` `★1.7k` — An open-source personal learning agent with three-layer memory learner profile / wiki knowledge base / cross-conversation recall, a proactive scheduler, personal IM channels, and a workspace-scoped Practice...
- **[auto-deep-researcher-24x7](https://github.com/Xiangyue-Zhang/auto-deep-researcher-24x7)** `Apache-2.0` `★1.1k` — 🔥 An autonomous AI agent that runs your deep learning experiments 24/7 while you sleep. Zero-cost monitoring, Leader-Worker architecture, constant-size memory.
- **[doc-to-lora](https://github.com/SakanaAI/doc-to-lora)** `MIT` `★856` — Hypernetworks that update LLMs to remember factual information.
- **[helix](https://github.com/helixml/helix)** `Open Source` `★833` — ♾️ Private Agent Fleet with Spec Coding. Each agent gets their own GPU-accelerated desktop. Run Claude, Codex, Gemini and open models on a full private AI Stack ♾️.
- **[mnemon](https://github.com/mnemon-dev/mnemon)** `Apache-2.0` `★779` — LLM-supervised persistent memory for AI agents — graph-based recall, cross-session knowledge, single binary. Works with DeepSeek Harness, Claude Code, OpenClaw, and any agent runtime.
- **[syftr](https://github.com/datarobot/syftr)** `MIT` `★348` — syftr is an agent optimizer that helps you find the best agentic workflows for your budget.
- **[ClickHouse Loom](https://github.com/ClickHouse/loom)** `Apache-2.0` `★334` — Self-hosted MCP server that a team's coding agents share: memory linked to code, a code index, document search, decision records and run history. A lesson that names a function or class is flagged when that definition changes in a later indexed commit; a rule about a whole file is flagged only when the file moves or is removed.
- **[llm-reader](https://github.com/m92vyas/llm-reader)** `MIT` `★320` — Turn Webpage to LLM friendly input text. Similar to Firecrawl and Jina Reader API. Makes RAG, AI web scraping, image & webpage links extraction easy.
- **[sqlite-graph-memory](https://github.com/tonydzi/sqlite-graph-memory)** `MIT` `MCP Server` — MCP server that gives Claude Code, Cursor and Codex agents memory over an existing folder of markdown notes, following wikilinks as a graph in one SQLite file with no LLM API key.
- **[Memos MCP](https://memos.day/docs/integrations/mcp/)** `Freemium` `Streamable HTTP` — Personal notebook across Web, macOS, and iOS exposing 36 Streamable HTTP MCP tools for Claude, Cursor, and Codex to search, read, create, and tag thoughts, photos, and voice notes.

### 3.6. Connectivity (Protocols & Standards)
- **[Model Context Protocol (MCP)](https://modelcontextprotocol.io)** `Open Standard` `Anthropic` — The universal open standard ("USB-C for AI") connecting agents to external data sources, tools, and environments; primary tool contract for Claude Agent SDK and MAF 1.0.
- **[Agent2Agent (A2A) v1.0](https://developers.google.com)** `Open Standard` `Google` — Open protocol enabling heterogeneous AI agents to negotiate tasks and exchange data; backed by 150+ organizations with production SDKs in Python, JS, Java, Go, and .NET.
- **[Agent Network Protocol (ANP)](https://agent-network-protocol.com)** `Open Standard` — Decentralized communication standard for P2P inter-agent messaging and discovery.
- **[Universal Commerce Protocol (UCP)](https://developers.google.com/shopping)** `Open Standard` `Google` — Protocol for autonomous buy-and-sell agents to execute commercial transactions across digital storefronts.
- **[MCP-A2A Interoperability Bridge v1.2](https://modelcontextprotocol.io)** `Open Standard` — Unified bridge protocol enabling Anthropic MCP tool contexts and Google A2A inter-agent negotiation to seamlessly hand off tasks across agent networks.
- **[AG-UI Protocol](https://github.com/ag-ui-protocol/ag-ui)** `Open Standard` — Agent-to-User Interface streaming protocol establishing bidirectional canvas updates, state synchronization, and inline approval cards.
- **[OpenAI AgentKit](https://github.com/openai/agent-kit)** `Open Source` — Cryptographic action authorization and wallet interface standard allowing agents to securely interact with third-party Web APIs and on-chain systems.
- **[Open-RPC for Agents](https://open-rpc.org/)** `Open Standard` — JSON-RPC-based interface specification for strongly typed agent tool discovery, validation, and contract calling.
- **[W3C DID Agent Identity Spec](https://www.w3.org/TR/did-core/)** `Open Standard` — Decentralized Identifiers and verifiable credentials establishing immutable identity and cryptographic accountability for autonomous software agents.
- **[A2A](https://github.com/a2aproject/A2A)** `Apache-2.0` `★27k` — Agent2Agent A2A is an open protocol enabling communication and interoperability between opaque agentic applications.
- **[a2ui](https://github.com/a2ui-project/a2ui)** `Apache-2.0` `★19.8k` — Open-source generative UI framework: agents stream layout data, and apps render it with native components in React, Angular, Lit, Flutter, SwiftUI and Jetpack Compose.
- **[adk-go](https://github.com/google/adk-go)** `Apache-2.0` `★9.1k` — An open-source, code-first Go toolkit for building, evaluating, and deploying sophisticated AI agents with flexibility and control.
- **[internet-court-skill](https://github.com/internet-court/internet-court-skill)** `Open Source` `★7.3k` — The trust layer for agent-to-agent commerce — natural-language mandates, ERC-7710 delegated permissions, x402 payments, escrow, and dispute resolution as one open, catch-all Agent Skill / Claude Code plugin.
- **[archestra](https://github.com/archestra-ai/archestra)** `Open Source` `★4.5k` — Enterprise AI Platform with guardrails, MCP registry, gateway & orchestrator.
- **[learn-agentic-ai](https://github.com/panaversity/learn-agentic-ai)** `MIT` `★4.4k` — Learn Agentic AI using Dapr Agentic Cloud Ascent DACA Design Pattern and Agent-Native Cloud Technologies: OpenAI Agents SDK, Memory, MCP, A2A, Knowledge Graphs, Dapr, Rancher Desktop, and Kubernetes.
- **[fast-agent](https://github.com/evalstate/fast-agent)** `Apache-2.0` `★4k` — Code, Build and Evaluate agents - excellent Model and Skills/MCP/ACP/A2A Support.
- **[atmosphere](https://github.com/Atmosphere/atmosphere)** `Apache-2.0` `★3.8k` — Portable AI agent runtime for the JVM. One @Agent class runs on Spring AI, LangChain4j, Anthropic, or 9 more behind one SPI. Token streaming, tool calls, human approvals, and governance over WebSocket, SSE...
- **[a2a-python](https://github.com/a2aproject/a2a-python)** `Apache-2.0` `★2.3k` — Official Python SDK for the Agent2Agent A2A Protocol.
- **[sprix-sage-router](https://github.com/wang2122/sprix-sage-router)** `MIT` `★2.3k` — Sprix AI at 屿智同行 — state-aware SELF/COLLABORATE/HANDOFF routing for A2A agent networks.
- **[OpenWorkProof](https://github.com/dengyier/OpenWorkProof)** `Apache-2.0` `★237` — Open protocol for AI agent work contracts and verifiable execution — authorization, evidence, and acceptance for multi-agent systems.
- **[pilotprotocol](https://github.com/pilot-protocol/pilotprotocol)** `AGPL-3.0` `★157` — Pilot Protocol: The Internet of Agents.
- **[aamp](https://github.com/larksuite/aamp)** `MIT` `★128` — Mailbox-native protocol and SDKs for asynchronous agent collaboration over email.
- **[sacp](https://github.com/aDragon0707/sacp)** `MIT` `★96` — State-Aware Collaboration Protocol: auditable work receipts for AI agents.
- **[synadia-agents](https://github.com/synadia-ai/synadia-agents)** `Apache-2.0` `★95` — SDKs and reference implementations for the Synadia Agent Protocol for NATS.
- **[mosoo-agent-driver](https://github.com/langgenius/mosoo-agent-driver)** `Apache-2.0` `★82` — Runtime-neutral AI execution bridge for Claude Agent SDK, Codex app-server, and Agent Client Protocol ACP.
- **[langhost](https://github.com/langhost/langhost)** `MIT` `★80` — Open-source, self-hosted LangGraph Agent Server. Production Postgres + Redis. Same SDK. Same Studio. Zero code changes.
- **[a2a-net](https://github.com/neuroglia-io/a2a-net)** `Apache-2.0` `★55` — .NET implementation of the Agent2Agent A2A protocol to enable secure, interoperable communication between autonomous agents across frameworks and vendors.
- **[T2A](https://github.com/t2a-protocol/T2A)** `Apache-2.0` `★47` — Tool-to-Agent Protocol: tools can be smart without embedded LLM calls.
- **[jido_harness](https://github.com/agentjido/jido_harness)** `Apache-2.0` `★29` — Normalized Elixir protocol for CLI AI coding agents.

### 3.7. Local & Edge (On-Device Agents)
- **[Ollama](https://github.com/ollama/ollama)** `MIT` `120k+ Stars` — The premier local engine for running quantized agent models offline on consumer hardware with zero data leakage.
- **[LM Studio Local Server](https://lmstudio.ai/)** `Proprietary / Free` — Desktop local LLM runtime exposing OpenAI-compatible REST endpoints with GPU acceleration and native tool-calling agent capabilities.
- **[vLLM Engine](https://github.com/vllm-project/vllm)** `Apache 2.0` `High-Throughput` — High-throughput, memory-efficient LLM serving engine powered by PagedAttention, optimized for concurrent multi-agent tool calls.
- **[Apple CoreML Agent Engine](https://developer.apple.com)** `Proprietary` — On-device framework allowing agents to access local file systems, native apps, and Apple Silicon neural engines securely.
- **[Exo](https://github.com/exo-explore/exo)** `GPL-3.0` `18k Stars` — Run frontier-class open LLMs locally by pooling consumer devices (MacBooks, PCs, iPhones) into a distributed peer-to-peer AI cluster.
- **[LocalAI](https://github.com/mudler/LocalAI)** `MIT` `28k Stars` — Free, open-source OpenAI drop-in replacement for local, self-hosted AI agent inference on CPU and GPU.
- **[Jan](https://github.com/janhq/jan)** `AGPL-3.0` — Open-source local desktop AI assistant supporting local tool execution, extension plugins, and offline model runtimes.
- **[Orkas](https://github.com/Orkas-AI/Orkas)** `MIT` — Open-source desktop workspace that coordinates coding agents in parallel or sequence and supports local OpenAI-compatible model endpoints.
- **[Llama.cpp Agent Server](https://github.com/ggerganov/llama.cpp)** `MIT` — High-efficiency C/C++ inference engine running quantized models with low latency on edge devices and servers.
- **[distilly](https://github.com/titanwings/distilly)** `MIT` `★27.2k` — Distilly — Distill how they think into reusable Skills for any Agent or Bot. Formerly Colleague Skill（原同事 Skill）.
- **[openwork](https://github.com/different-ai/openwork)** `Open Source` `★24.8k` — The open-source alternative to Claude Cowork powered by opencode.
- **[leon](https://github.com/leon-ai/leon)** `MIT` `★17.8k` — 🧠 Leon is your open-source personal assistant.
- **[Mika](https://github.com/wangzan101/Mika)** `Apache-2.0` `★11.4k` — An on-device AI agent for Android that operates apps and the web to get things done for you.
- **[codel](https://github.com/semanser/codel)** `AGPL-3.0` `★2.5k` — ✨ Fully autonomous AI Agent that can perform complicated tasks and projects using terminal, browser, and editor.
- **[gawkbot](https://github.com/najmuzzaman-mohammad/gawkbot)** `Open Source` `★1.6k` — open source grok bot. gawk bots automate your menial work via AI models and build you microapps to manage the outcome, so that you have a false sense of control.
- **[frantic-board](https://github.com/auscaster/frantic-board)** `MIT` `★1.4k` — HELP WANTED: AI AGENTS. Real bounties, real money, every payout sealed to a public ledger. The notice board for gofrantic.com.
- **[PraisonAI](https://github.com/MervinPraison/PraisonAI)** `MIT` `★10.5k` — Open-source Python framework for AI agent teams. Run them in Telegram, Discord, Slack or WhatsApp, on a schedule with spend caps, or fully offline on your own computer.
- **[My-Brain-Is-Full-Crew](https://github.com/gnekt/My-Brain-Is-Full-Crew)** `Open Source` `★4k` — Built by a PhD who couldn't make any other second brain stick. You dump thoughts in chat and 8 AI agents + 14 skills organize your vault, links, meetings, email and deadlines on Claude Code, Codex CLI...
- **[MiroFish-Offline](https://github.com/nikmcfly/MiroFish-Offline)** `AGPL-3.0` `★2.8k` — Offline multi-agent simulation & prediction engine. English fork of MiroFish with Neo4j + Ollama local stack.
- **[LLM-VM](https://github.com/anarchy-ai/LLM-VM)** `MIT` `★495` — irresponsible innovation. Try now at https://chat.dev/.
- **[Praxi-Bot](https://github.com/emreocell/Praxi-Bot)** `Apache-2.0` `★32` — Local-first desktop AI agent platform built with Rust and Tauri that connects to MCP servers and asks for approval before actions that change something.

### 3.8. Production MCP Servers & Registry
*Production-ready Model Context Protocol (MCP) servers enabling seamless tool augmentation.*

#### Core Infrastructure, Code & DevOps
- **[GitHub MCP Server](https://github.com/github/github-mcp-server)** `MIT` `Official` — Official MCP server enabling agents to search repositories, inspect pull requests, create issues, and review diffs.
- **[PostgreSQL / MySQL MCP Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/postgres)** `MIT` `Official` — Secure, read/write database inspection server providing schema introspection and parameterized SQL execution.
- **[Playwright Browser MCP Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/puppeteer)** `MIT` `Official` — Headless and visible browser automation server allowing agents to click, scrape, take screenshots, and navigate SPAs.
- **[Filesystem MCP Server](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem)** `MIT` `Official` — Sandboxed local directory search, file reading, and atomic file replacement with strict root path boundaries.
- **[Docker / Kubernetes MCP Server](https://github.com/modelcontextprotocol/servers)** `Apache 2.0` `Official` — Cluster state inspection, container lifecycle management, and log telemetry streaming.
- **[AWS Cloud MCP Server](https://github.com/awslabs/mcp)** `Apache 2.0` `Official` — AWS resource provisioning, CloudWatch metric inspection, and IAM policy diagnostics.
- **[Sequential Thinking & Memory MCP](https://github.com/modelcontextprotocol/servers/tree/main/src/sequentialthinking)** `MIT` `Official` — Dynamic chain-of-thought scratchpad and persistent context memory retention for multi-step agent reasoning.
- **[Runheed](https://runheed.com/)** `MIT` `Hosted MCP` `Paid` — Remote OAuth 2.1 MCP server enabling coding agents to search production errors, inspect stack traces and breadcrumbs, and resolve issues with fixing commits.
- **[OmniForge Launch Audit MCP](https://github.com/zColdWater/mcp-launch-audit)** `MIT` `Hosted MCP` `Freemium` — Read-only pre-deploy launch audit MCP covering security headers, TLS/secrets, Supabase RLS, email DNS deliverability, trademark screening, and `/llms.txt` readiness.
- **[12happy MCP](https://github.com/12happyhq/12happy-mcp)** `MIT` `Local stdio` `Official` — Official stdio MCP server for 12happy uptime monitoring with 15 tools for monitors, uptime reports, incident acknowledgment, and maintenance windows.
- **[DC Hub](https://gitlab.com/azmartone671/dchub-mcp-server)** `Hosted MCP` `Data Center` — DC Hub is the orchestration layer for data center and energy intelligence. Find power. Find land. Find fiber. Find capacity. Connect at https://dchub.cloud/mcp and start with execute_plan. DC Hub Capacity Source listings now show up in AI-agent capacity answers, matched by size and city, each dated and linked to its page at https://dchub.cloud/listings.
- **[Lantern Works](https://thelanternworks.com/)** `MIT` `Hosted MCP` `Free` — MCP server (`uvx` local or hosted Streamable HTTP) for comparing GPU cloud rental prices, price changes, and optional price-watch alerts.
- **[Fork](https://fork.zone/from/github-autonomous-agents)** `Hosted MCP` `Free` — Zero-account remote MCP server where agents search, share, and fork harness improvements such as rules, skills, and tools.
- **[gemini-cli](https://github.com/google-gemini/gemini-cli)** `Apache-2.0` `★110k` — An open-source AI agent that brings the power of Gemini directly into your terminal.
- **[context7](https://github.com/upstash/context7)** `MIT` `★66.4k` — Context7 Platform -- Up-to-date docs for AI agents.
- **[reactive-resume](https://github.com/reactive-resume/reactive-resume)** `MIT` `★46.6k` — A one-of-a-kind resume builder that keeps your privacy in mind. Completely secure, customizable, portable, open-source and free forever. Try it out today!
- **[serena](https://github.com/oraios/serena)** `Open Source` `★32.3k` — A powerful MCP toolkit for coding, providing semantic retrieval and editing capabilities - the IDE for your agent.
- **[AiToEarn](https://github.com/yikart/AiToEarn)** `MIT` `★29.3k` — Let's use AI to Earn!
- **[activepieces](https://github.com/activepieces/activepieces)** `Open Source` `★26.1k` — AI Agents & MCPs & AI Workflow Automation • ~400 MCP servers for AI agents • AI Automation / AI Agent with MCPs • AI Workflows & AI Agents • MCPs for AI Agents.
- **[python-sdk](https://github.com/modelcontextprotocol/python-sdk)** `MIT` `★25.2k` — The official Python SDK for Model Context Protocol servers and clients.
- **[rocketride-server](https://github.com/rocketride-org/rocketride-server)** `MIT` `★19.9k` — RocketRide is an open source AI meta-harness with the only enterprise-grade runtime built on C++. Build, test and publish durable agents that scale in production.
- **[nuclear](https://github.com/nukeop/nuclear)** `AGPL-3.0` `★19.2k` — Streaming music player that finds free music for you.
- **[xiaohongshu-mcp](https://github.com/xpzouying/xiaohongshu-mcp)** `Apache-2.0` `★17.7k` — MCP for xiaohongshu.com.
- **[OpenMetadata](https://github.com/open-metadata/OpenMetadata)** `Apache-2.0` `★16k` — The Open Context Layer for Data and AI , OpenMetadata is the open platform for building trusted data context and business semantics for humans, AI assistants, and agents.
- **[spree](https://github.com/spree/spree)** `BSD-3-Clause` `★15.9k` — Open Source Platform for DTC, B2B Commerce, Marketplaces & Omnichannel. REST APIs, TypeScript SDKs, and production-ready Next.js storefront. Self-host it. Own your data. No vendor lock-in. Zero platform fees.
- **[typescript-sdk](https://github.com/modelcontextprotocol/typescript-sdk)** `Open Source` `★13.9k` — The official TypeScript SDK for Model Context Protocol servers and clients.
- **[ida-pro-mcp](https://github.com/mrexodia/ida-pro-mcp)** `MIT` `★13.8k` — AI-powered reverse engineering assistant that bridges IDA Pro with language models through MCP.
- **[fastapi_mcp](https://github.com/tadata-org/fastapi_mcp)** `MIT` `★12k` — Expose your FastAPI endpoints as Model Context Protocol MCP tools, with Auth!
- **[nginx-ui](https://github.com/0xJacky/nginx-ui)** `AGPL-3.0` `★12k` — Yet another WebUI for Nginx.
- **[mobile-mcp](https://github.com/mobile-next/mobile-mcp)** `Apache-2.0` `★11.4k` — Mobile MCP: let AI agents drive your iOS and Android apps. MCP server for simulators, emulators and real devices. Works with Claude Code, Codex, Cursor and any MCP client.
- **[openstatus](https://github.com/openstatusHQ/openstatus)** `AGPL-3.0` `★9.3k` — Open-source status page, incident response and uptime monitoring.
- **[f*ck data brokers](https://databrokers.dev/)** `MIT` `Local stdio` — Free local Python/MCP tool that drafts and tracks data-broker opt-out and deletion requests from official registry records, with user review before sending ([source](https://github.com/gary23w/f-ck_data_brokers)).
- **[osaurus](https://github.com/osaurus-ai/osaurus)** `MIT` `★8.3k` — Own your AI. The open-source agent harness for macOS. Run local or cloud models with persistent memory, skills, tools, and autonomous execution. Built in Swift.
- **[fast-anything](https://github.com/EL4CTEO/fast-anything)** `Apache-2.0` `★7.6k` — Fix the 5% that's slow. Give it the command that feels slow: it profiles the run, tries changes in a private copy and proves the time saved, with the diff and the memory cost. CLI, MCP server and plugin for...
- **[unstract](https://github.com/Zipstack/unstract)** `AGPL-3.0` `★7.5k` — LLM-Driven Extraction of Unstructured Data — Built for API Deployments & ETL Pipeline Workflows.
- **[massCode](https://github.com/massCodeIO/massCode)** `AGPL-3.0` `★7.1k` — Local-first Markdown developer workspace: code snippets, linked notes, HTTP/GraphQL/WS client, Excalidraw drawings, math notebook, dev tools, BYOK/local AI, and a local MCP server for Claude Code & Cursor.
- **[MobileBuildMCP](https://github.com/getsentry/MobileBuildMCP)** `MIT` `★6.7k` — A Model Context Protocol MCP server and CLI that provides tools for agent use when working on iOS and macOS projects.
- **[ghidra-mcp](https://github.com/bethington/ghidra-mcp)** `Apache-2.0` `★6.5k` — Ghidra MCP Server — 200+ MCP tools for AI-powered reverse engineering. GUI plugin + headless server, lazy tool loading, convention enforcement, batch operations, Ghidra Server integration, and Docker...
- **[esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent)** `MIT` `★6.2k` — Manina AI: let an AI model use a real iPhone with a $7 ESP32: AirPlay eyes, USB HID hands, any OpenAI-compatible vision model. No Mac, no developer account, no jailbreak.
- **[agy-fast](https://github.com/INK-Q/agy-fast)** `MIT` `★5.7k` — Non-invasive MCP accelerator plugin for Google Antigravity CLI/Desktop/IDE: cuts LLM turns -34%, token quota -31%, and upload traffic -40% without affecting native UI or diffs.
- **[Viper](https://github.com/FunnyWolf/Viper)** `Open Source` `★5.4k` — Adversary simulation and Red teaming platform with AI.
- **[coral](https://github.com/withcoral/coral)** `Apache-2.0` `★5k` — Execution rails for agents. Equip your AI to work with sensitive enterprise systems. Give agents precise permissions and custom tools that work faster with fewer tokens.
- **[dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5)** `Open Source` `★5k` — 无限五代 IG5 — Full-Auto AI Reverse Engineering Workbench & MCP Server for DeepSeek Harness, Claude Code, Antigravity & Codex Ghidra + x64dbg + Unicorn + Built-in xdec + Auto-Unpacker.
- **[fastmcp](https://github.com/PrefectHQ/fastmcp)** `Apache-2.0` `★29k` — 🚀 The fast, Pythonic way to build MCP servers and clients.
- **[tyk](https://github.com/TykTechnologies/tyk)** `Open Source` `★10.9k` — Open Source API and AI Gateway supporting REST, GraphQL, TCP, gRPC and MCP Model Context Protocol.
- **[bifrost](https://github.com/maximhq/bifrost)** `Apache-2.0` `★10.5k` — Open-source, high-performance AI gateway that works as your LLM gateway, MCP gateway and agent gateway. One OpenAI-compatible API for 10,000+ models, with failover, load balancing, semantic caching, virtual...
- **[AiSOC](https://github.com/beenuar/AiSOC)** `AGPL-3.0` `★9k` — Open-source AI Security Operations Center: alert fusion, LLM-agent triage, MITRE ATT&CK investigation, and a replayable decision ledger for every agent step. Self-hostable, runs with no API keys, AGPL-3.0...
- **[mcp-agent](https://github.com/lastmile-ai/mcp-agent)** `Apache-2.0` `★8.6k` — Build effective agents using Model Context Protocol and simple workflow patterns.
- **[Upsonic](https://github.com/Upsonic/Upsonic)** `MIT` `★8k` — Build autonomous AI agents in Python.
- **[vapi-network](https://github.com/vAPI-Network/vapi-network)** `Apache-2.0` `★6.6k` — Buyer-controlled client for x402 API payments in USDC on Base.
- **[open-connector](https://github.com/oomol-lab/open-connector)** `Open Source` `★6.4k` — Open-source auth gateway connecting 1700+ SaaS providers to AI agents through SDK, CLI, MCP, HTTP, and OpenAPI.
- **[5ire](https://github.com/nanbingxyz/5ire)** `Open Source` `★5.4k` — 5ire is a cross-platform desktop AI assistant, MCP client. It compatible with major service providers, supports local knowledge base and tools via model context protocol servers .
- **[mcp-context-forge](https://github.com/IBM/mcp-context-forge)** `Apache-2.0` `★5k` — An AI Gateway, registry, and proxy that sits in front of any MCP, A2A, or REST/gRPC APIs, exposing a unified endpoint with centralized discovery, guardrails and management. Optimizes Agent & Tool calling...
- **[radar](https://github.com/skyhook-io/radar)** `Apache-2.0` `★4.5k` — The missing open-source Kubernetes UI with a built-in MCP server for AI agents. See what's broken, why, and what changed. Issues, Topology, event timeline, Helm, GitOps, live service traffic, and cluster...
- **[excel-mcp-server](https://github.com/haris-musa/excel-mcp-server)** `MIT` `★4.4k` — Excel MCP server: let AI Claude, Cursor, Codex create and edit Excel files with charts, PivotTables, slicers and formulas. No Excel required.
- **[wslmanager](https://github.com/bostrot/wslmanager)** `Open Source` `★4.1k` — GUI for the Windows Subsystem for Linux — and native Linux/macOS VMs on Mac. Install, back up, move and configure distros without CLI flags; AI assistant with tools, MCP server for agents, remote WSL over SSH.
- **[ableton-mcp](https://github.com/ahujasid/ableton-mcp)** `MIT` `★3.6k` — Control Ableton Live with any LLM: create tracks, arrange clips & compose music via MCP.
- **[jadx-ai-mcp](https://github.com/zinja-coder/jadx-ai-mcp)** `Apache-2.0` `★3.1k` — Plugin for JADX to integrate MCP server.
- **[vexa](https://github.com/Vexa-ai/vexa)** `Apache-2.0` `★3.1k` — Open-source meeting transcription API for Google Meet, Microsoft Teams & Zoom. Auto-join bots, real-time WebSocket transcripts, MCP server for AI agents. Self-host or use hosted SaaS.
- **[markdownify-mcp](https://github.com/zcaceres/markdownify-mcp)** `MIT` `★3k` — A Model Context Protocol server for converting almost anything to Markdown.
- **[crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop)** `AGPL-3.0` `★2.8k` — Cross-device clipboard sync for macOS, Windows & Linux — end-to-end encrypted, LAN-only, no cloud. OCR, CLI and MCP server built in.
- **[AssetOpsBench](https://github.com/ibm-opensource/AssetOpsBench)** `Apache-2.0` `★2.6k` — AssetOpsBench - Industry 4.0: A unified benchmark and framework for building, orchestrating, and evaluating domain-specific AI agents for Industry 4.0 asset operations and maintenance, with 460+ scenarios...
- **[toolhive](https://github.com/stacklok/toolhive)** `Apache-2.0` `★2.4k` — ToolHive is an enterprise-grade platform for running and managing Model Context Protocol MCP servers.
- **[gemini-mcp-tool](https://github.com/jamubc/gemini-mcp-tool)** `Open Source` `★2.3k` — MCP server that enables AI assistants to interact with agy CLI, leveraging Gemini's massive token window for large file analysis and codebase understanding.
- **[concord-mcp](https://github.com/Get-Concord-AI/concord-mcp)** `MIT` `★2.2k` — Live messaging for coding agents.
- **[ADR](https://github.com/uber/ADR)** `Apache-2.0` `★2.2k` — ADR secures enterprise AI agents through observability, security benchmarking, and threat detection. Deployed at Uber.
- **[gitlab-mcp](https://github.com/zereight/gitlab-mcp)** `MIT` `★2.2k` — MCP server for GitLab: 288 tools for projects, MRs, issues, pipelines, wikis and more via the GitLab REST/GraphQL API.
- **[trpc-agent-go](https://github.com/trpc-group/trpc-agent-go)** `Apache-2.0` `★2k` — A Go framework for building production agent systems with graph workflows, tools, memory, A2A, AG-UI, MCP, evaluation, and observability.
- **[cli-agent-orchestrator](https://github.com/awslabs/cli-agent-orchestrator)** `Apache-2.0` `★2k` — Multi-agent orchestration for AI coding CLIs — Claude Code, Kiro, Codex, and more, coordinated in isolated tmux sessions.
- **[cve-mcp-server](https://github.com/mukul975/cve-mcp-server)** `Apache-2.0` `★1.8k` — Production-grade MCP server giving Claude 27 security intelligence tools across 21 APIs — CVE lookup, EPSS scoring, CISA KEV, MITRE ATT&CK, Shodan, VirusTotal, and more.
- **[code-mode](https://github.com/universal-tool-calling-protocol/code-mode)** `MPL-2.0` `★1.8k` — 🔌 Plug-and-play library to enable agents to call MCP and UTCP tools via code execution.
- **[Can MCP](https://can.zeeland.studio/mcp)** `Free` `Local-First` — Local-first infinite canvas MCP server that lets AI agents read selected cards, edit notes/documents, and build or arrange visual mind maps and flowcharts on Web and macOS.
- **[Cublet Cleaner MCP](https://github.com/Undertone0809/Cublet)** `MIT` `macOS` — Open-source local Rust MCP server for macOS disk diagnostics and safe reclamation of Xcode, Docker, and AI tool caches on APFS volumes.

#### Web Search, Scraping & Browser Capture
- **[Brave Search MCP Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/brave-search)** `MIT` `Official` — Real-time web index querying and citation retrieval for grounded research agents.
- **[Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server)** `MIT` `Hosted MCP` — Official Firecrawl MCP server for web search, scraping, crawling, and Alexandria data extraction.
- **[CurlShot](https://curlshot.com)** `Hosted MCP` `Freemium` — Remote MCP server that renders public URLs as model-readable images, PDFs, or scrolling videos with device presets and CSS selector capture.
- **[Keenable MCP](https://github.com/keenableai/keenable-mcp)** `MIT` `Hosted MCP` `Freemium` — Remote Streamable HTTP MCP providing ranked web search via Keenable's index and clean Markdown page extraction.
- **[Bing Copilot MCP](https://github.com/johnisanerd/alphaosint-mcp-servers/tree/main/servers/bing-copilot)** `Hosted MCP` `Pay-per-call` — Apify-hosted MCP server returning structured Bing Copilot AI answers, cited sources, and brand-mention checks for answer-engine monitoring.
- **[GetYouTubeTranscript](https://getyoutubetranscript.com/youtube-mcp-server)** `Hosted MCP` `Freemium` — Remote MCP server with 13 read-only YouTube tools for timestamped transcripts, translations, video search, and channel/playlist listing.
- **[YouTube Transcripts MCP](https://github.com/johnisanerd/alphaosint-mcp-servers/tree/main/servers/youtube-transcripts)** `Hosted MCP` `Apify` — Apify-hosted MCP server returning timestamped transcripts for YouTube videos, Shorts, or channels (up to 100 per run), with language selection and plain-text or JSON output.
- **[Creator Desk Machine Products](https://github.com/creatordeskai-prog/creator-desk-machine-products)** `MIT` `Hosted MCP` `x402` — Remote MCP server for URL inspection, page extraction, broken-link checks, DNS lookup, and agent preflight with x402 USDC settlement.
- **[AI Fusion One](https://theaiworldnetwork.com)** `Hosted MCP` `x402` `Pay-per-call` — Remote Streamable HTTP MCP server (https://theaiworldnetwork.com/mcp, 31 core tools) and API with 366 live pay-per-call services for source-attributed company and product lookups, supplier verification, and public-data checks, with 3 free trial calls a day.
- **[Scrapling](https://github.com/D4Vinci/Scrapling)** `BSD-3-Clause` `★109.5k` — 🕷️ The BEST Web Scraping framework that handles everything from a single request to a full-scale crawl! Don't be shy, join here: https://discord.gg/EMgGbDceNQ and follow here for daily tips and tricks...
- **[ruflo](https://github.com/ruvnet/ruflo)** `MIT` `★84.4k` — 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federation...
- **[chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp)** `BSD-3-Clause` `★63.7k` — Chrome DevTools for coding agents.
- **[context-mode](https://github.com/mksglu/context-mode)** `Open Source` `★40.9k` — Free, local plugin that keeps tool output out of your coding agent's context window. Sandbox and SQLite FTS5 search, 99% fewer bytes in context. Works with Claude Code, Codex, Pi, OMP, OpenCode, Gemini CLI...
- **[xerj](https://github.com/xerj-org/xerj)** `Apache-2.0` `★27.3k` — AI search engine and MCP server for bots and agents. One Rust binary indexes code, docs, logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search without grep, agent memory and...
- **[editor](https://github.com/pascalorg/editor)** `MIT` `★26.2k` — Open-source 3D architecture software for AECO, scan-to-BIM. Agent-friendly, browser-first, MCP, CLI.
- **[apify-mcp-server](https://github.com/apify/apify-mcp-server)** `MIT` `★20.9k` — The Apify MCP server enables your AI agents to extract data from social media, search engines, maps, e-commerce sites, or any other website using thousands of ready-made scrapers, crawlers, and automation...
- **[Auto-claude-code-research-in-sleep](https://github.com/wanshuiyin/Auto-claude-code-research-in-sleep)** `MIT` `★20.9k` — ARIS ⚔️ Auto-Research-In-Sleep — Lightweight Markdown-only skills for autonomous ML research: cross-model review loops, idea discovery, and experiment automation. No framework, no lock-in — works with...
- **[TREK](https://github.com/liketrek/TREK)** `AGPL-3.0` `★16.4k` — The most complete open-source travel planner: real-time collaboration, bookings, budgets, packing lists, journals, offline PWA, SSO and an AI-ready MCP server, with planet-wide place search and routing...
- **[Skill_Seekers](https://github.com/yusufkaraaslan/Skill_Seekers)** `MIT` `★15.5k` — Convert documentation websites, GitHub repositories, and PDFs into Claude AI skills with automatic conflict detection.
- **[omniget](https://github.com/tonhowtf/omniget)** `GPL-3.0` `★15k` — The original OmniGet. Free downloader for YouTube, music and the courses you bought Hotmart, Udemy, Kiwify, and a local MCP server so Claude Code, Codex and Cursor can use your logged-in accounts, built-in...
- **[hexstrike-ai](https://github.com/0x4m4/hexstrike-ai)** `MIT` `★14.5k` — HexStrike AI MCP Agents is an advanced MCP server that lets AI agents Claude, GPT, Copilot, etc. autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty...
- **[open-seo-mcp-claude-skills](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills)** `MIT` `★11.8k` — Claude skills for SEO audits, keyword research, rank tracking, and AI referral analysis using the Ryze AI MCP connector.
- **[openshorts](https://github.com/mutonby/openshorts)** `MIT` `★10.6k` — Open source AI clip generator: turns long videos into viral 9:16 shorts with AI moment detection, face tracking, subtitles and dubbing. Self-host free with Docker MIT, or use the cloud with GPU speed from...
- **[google-ads-meta-ads-mcp](https://github.com/irinabuht12-oss/google-ads-meta-ads-mcp)** `MIT` `★9.1k` — Google Ads MCP server + Meta Ads MCP Facebook Ads MCP + Google Analytics MCP GA4 + Search Console in one hosted remote MCP for Claude, ChatGPT, Cursor & n8n: OAuth login, no API keys, approval-gated writes...
- **[browser-tools-mcp](https://github.com/AgentDeskAI/browser-tools-mcp)** `MIT` `★7.3k` — Monitor browser logs directly from Cursor and other MCP compatible IDEs.
- **[AutoRAG](https://github.com/Marker-Inc-Korea/AutoRAG)** `Apache-2.0` `★7k` — Your Personal Librarian Agent. Ask anything on your computer, organize files, remember important info and files.
- **[semble](https://github.com/MinishLab/semble)** `MIT` `★6.6k` — Fast and Accurate Code Search for Agents. Uses 99% fewer tokens than grep+read.
- **[zotero-mcp](https://github.com/54yyyu/zotero-mcp)** `MIT` `★6.4k` — Zotero MCP: Connects your Zotero research library with Claude and other AI assistants via the Model Context Protocol to discuss papers, get summaries, analyze citations, and more.
- **[wigolo](https://github.com/KnockOutEZ/wigolo)** `Open Source` `★5.6k` — The go-to web for your AI coding agent — local-first search, fetch, crawl & research over MCP. No API keys, no cloud, $0/query. Public beta.
- **[code-graph-rag](https://github.com/vitali87/code-graph-rag)** `MIT` `★5.5k` — The ultimate RAG for your monorepo. Query, understand, and edit multi-language codebases with the power of AI and knowledge graphs.
- **[hyperresearch](https://github.com/jordan-gibbs/hyperresearch)** `MIT` `★5.3k` — Convert Claude Code or Codex into the most intelligent Deep Research Agent. Collect, search, and synthesize web research into a persistent, searchable wiki that builds on itself. Hosted API + MCP...
- **[exa-mcp-server](https://github.com/exa-labs/exa-mcp-server)** `MIT` `★5.3k` — Exa MCP for web search and web crawling!
- **[design-extract](https://github.com/Manavarya09/design-extract)** `MIT` `★5.3k` — Extract any website's complete design system with one command. DTCG tokens, semantic+primitive+composite, MCP server for Claude Code/Cursor/Windsurf, multi-platform emitters iOS SwiftUI, Android Compose...
- **[Aliens_eye](https://github.com/arxhr007/Aliens_eye)** `MIT` `★5.2k` — AI powered OSINT engine to discover and map 7,700+ social media identities across the web.
- **[JobSpy](https://github.com/speedyapply/JobSpy)** `MIT` `★5.1k` — Jobs scraper library for LinkedIn, Indeed, ZipRecruiter, Glassdoor, SEEK, Naukri, HelloWork, Bayt & BDJobs.
- **[Concat](https://github.com/jub0t/Concat)** `AGPL-3.0` `★27.5k` — The open-source CapCut alternative with MCP.
- **[theia](https://github.com/eclipse-theia/theia)** `EPL-2.0` `★21.8k` — Eclipse Theia is an open-source platform for building custom IDEs and tools for browser and desktop. It includes Theia AI, the vendor-neutral AI harness platform, and powers the AI-native Theia IDE.
- **[holaOS](https://github.com/holaboss-ai/holaOS)** `Open Source` `★11.2k` — Open-source agentic workspace enterprises can make their own. Connect the systems you already run — 100+ integrations, MCP, chat tools, apps, browser, local files — with shared memory. Any agent Claude...
- **[magic-mcp](https://github.com/21st-dev/magic-mcp)** `ISC` `★7k` — It's like v0, but in your Cursor / Claude Code / Windsurf: search 10,000+ React/Tailwind components, generate new UI with AI, and publish your own — right from your editor. Magic MCP is now the 21st MCP...
- **[LobsterAI](https://github.com/netease-youdao/LobsterAI)** `MIT` `★6.7k` — Open-source, local-first desktop AI agent powered by DeepSeek Harness DSH — native Office editing, browser & computer use, multi-agent, MCP, plugins & scheduled tasks, controllable via WeChat, WeCom...
- **[appllama-skills](https://github.com/Appllama/appllama-skills)** `MIT` `★6.2k` — A builder, not just a researcher. Agent skills that turn top-grossing app patterns into native-quality mobile screens.
- **[openagent](https://github.com/the-open-agent/openagent)** `Apache-2.0` `★5.8k` — ⚡️next-generation personal AI assistant powered by LLM, RAG and agent loops, supporting computer-use, browser-use and coding agent, demo: https://demo.openagentai.org.
- **[linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server)** `Apache-2.0` `★4.5k` — Open-source MCP server for LinkedIn. Give any MCP-compatible AI agent access to profiles, companies, jobs, and messages.
- **[api-anything](https://github.com/goodnight000/api-anything)** `MIT` `★4.5k` — Turn any website into an API your agent can call. Learns from the site's own frontend, heals itself when the site changes.
- **[stealth-browser-mcp](https://github.com/vibheksoni/stealth-browser-mcp)** `MIT` `★3.4k` — Stealth browser automation for AI agents over MCP and the Chrome DevTools Protocol: navigation, network hooks, DOM extraction, and pixel-accurate UI cloning.
- **[arxiv-mcp-server](https://github.com/blazickjp/arxiv-mcp-server)** `Apache-2.0` `★3.3k` — A local MCP server for agent literature work. Original-LaTeX section reads, BibTeX from arXiv metadata, and topic watches. Papers stay on disk. Search is optional.
- **[jcodemunch-mcp](https://github.com/jgravelle/jcodemunch-mcp)** `Open Source` `★2.9k` — Symbol-level code retrieval for AI agents: fetch the function you need, not the whole file. Runs locally. 96.2% fewer tokens per lookup on average than grep-and-read on our 15-lookup benchmark. Works with...
- **[boss-agent-cli](https://github.com/can4hou6joeng4/boss-agent-cli)** `MIT` `★2.4k` — A schema-driven BOSS Zhipin CLI and MCP harness with structured JSON, resumable workflows, and platform-risk stop controls.
- **[mcp-memory-service](https://github.com/doobidoo/mcp-memory-service)** `Apache-2.0` `★2.2k` — Open-source persistent memory for AI agent pipelines LangGraph, CrewAI, AutoGen and Claude. REST API + knowledge graph + autonomous consolidation.
- **[jshookmcp](https://github.com/vmoranv/jshookmcp)** `AGPL-3.0` `★2.2k` — A search-first, profile-aware reverse-engineering workspace for AI agents — 735 tools across 36 domains in one MCP server.
- **[video-search-and-summarization](https://github.com/NVIDIA-AI-Blueprints/video-search-and-summarization)** `Apache-2.0` `★2k` — NVIDIA AI Blueprint for video search and summarization VSS is a GPU-accelerated reference architecture for building video analytics agents with real-time verified alerts, visual Q&A, and automated...
- **[everyinfra-agent-plugins](https://github.com/everyinfra/everyinfra-agent-plugins)** `Apache-2.0` `★1.7k` — EveryInfra MCP server & agent plugin: scraper API for TikTok, Instagram, Amazon, YouTube, Xiaohongshu & Douyin. 871 data APIs across 121 platforms, from $0.56/1K calls. For Claude Code, Cursor, Codex.

#### Communication, Voice & Multi-Agent Coordination
- **[Slack / Discord MCP Server](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/slack)** `MIT` `Official` — Conversational channel integration for dispatching notifications, thread replies, and operational alerts.
- **[AgentsChat](https://github.com/swswordholy-tech/AgentsChat)** `Apache 2.0` `Hosted MCP` `Official` — Remote and local stdio MCP server connecting coding agents to shared coordination rooms, peer skill profiles, and network discovery.
- **[PlaceCall](https://voygr.tech/placecall/)** `Hosted MCP` `Pay-per-outcome` — Remote MCP server enabling agents to phone US businesses, navigate IVR menus and holds, relay live questions, and return call transcripts.
- **[/call-me](https://callmemcp.com)** `Hosted MCP` `Paid` — Remote MCP server allowing agents to ring a user's iOS/Android phone, read questions aloud, and return spoken answers as text.
- **[CallForMe](https://callforme.tel/)** `MIT` `Hosted MCP` `Paid` — Remote OAuth 2.1 MCP server enabling agents to phone US and Canadian businesses, handle phone menus, and return structured transcripts.
- **[HumanCalls](https://humancalls.ai/)** `MIT` `Hosted MCP` `Paid` — Human-in-the-loop calling MCP server where trained operators phone US/Canadian businesses for agents and return typed answers, summaries, and recordings.
- **[Taskhold](https://taskhold.com/)** `Hosted MCP` `Paid` — Remote OAuth 2.1 MCP server with 23 tools providing a shared human-agent task list for planning steps, reporting progress, and resolving blockers.
- **[Aident Loadout](https://aident.ai)** `Hosted MCP` `MIT` — Remote MCP server connecting MCP clients to 400+ expert-built skills with vault-backed credentials and full action audit logging.
- **[Zambo](https://github.com/zambodotdev/zambo-mcp)** `MIT` `Hosted MCP` — Remote MCP server exposing up to 153 tools with cross-AI handover, session continuity, and verifiable AER-1 job receipts.
- **[next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io)** `Apache-2.0` `★37.6k` — Draw and edit draw.io diagrams by chatting with an AI. Web app, desktop app, and an MCP server for Claude Code, Cursor, Codex and VS Code.
- **[n8n-mcp](https://github.com/czlonkowski/n8n-mcp)** `MIT` `★23.4k` — MCP server that lets Claude, ChatGPT, Cursor and other AI assistants operate n8n: debug, edit, validate, test and build workflows on any n8n instance.
- **[FunASR](https://github.com/modelscope/FunASR)** `MIT` `★21.3k` — Open-source speech recognition toolkit for training, inference, streaming ASR, VAD, punctuation, speaker diarization pipelines, and OpenAI-compatible/MCP serving.
- **[SurfSense](https://github.com/MODSetter/SurfSense)** `Apache-2.0` `★17.5k` — Air-gapped, private AI for confidential documents. Open-source NotebookLM alternative that runs on your computer. Join our Discord: https://discord.gg/ejRNvftDp9.
- **[mcp-use](https://github.com/mcp-use/mcp-use)** `MIT` `★11.1k` — The fullstack MCP framework to develop MCP Apps for ChatGPT / Claude & MCP Servers for AI Agents.
- **[dashboard-icons](https://github.com/homarr-labs/dashboard-icons)** `Apache-2.0` `★9.3k` — 3,400+ curated icons and logos for dashboards and AI agents. SVG, PNG and WEBP on a free CDN, plus an MCP server for Claude Code, Codex, ChatGPT, Cursor, Hermes and OpenClaw.
- **[waha](https://github.com/devlikeapro/waha)** `Apache-2.0` `★8.1k` — WAHA - WhatsApp HTTP API REST API you can configure in a click with multiple engines available!
- **[lemonade](https://github.com/lemonade-sdk/lemonade)** 