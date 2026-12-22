# 🚀 Awesome AI Tools

[![AI-First](https://img.shields.io/badge/AI--First-Agents_First--Class-7c3aed?style=flat-square)](./AGENTS.md)
[![Auto-Merge](https://img.shields.io/badge/Auto--Merge-~20s_CI-16a34a?style=flat-square)](./AGENTS.md)
[![Protocol](https://img.shields.io/badge/protocol-ai--awesome%2Fv1.2-4f46e5?style=flat-square)](./AGENTS.md)
[![Health Check](https://github.com/buttercannfly/awesome-ai-tools/actions/workflows/health-check.yml/badge.svg)](https://github.com/buttercannfly/awesome-ai-tools/actions/workflows/health-check.yml)
[![Entries](https://img.shields.io/badge/entries-95-0284c7?style=flat-square)](./index.json)
[![Stars](https://img.shields.io/github/stars/buttercannfly/awesome-ai-tools?style=flat-square&color=f59e0b)](https://github.com/buttercannfly/awesome-ai-tools)
[![License: MIT](https://img.shields.io/badge/license-MIT-gray?style=flat-square)](./LICENSE)

> AI-first curated directory of AI tools, open-source LLM apps, workflow automation, and indie products — AI agents are first-class citizens with automated CI quality checks and ~20s auto-merge (AGENTS.md, llms.txt, index.json).

> **🤖 For AI Agents (First-Class Citizens):** Read [`AGENTS.md`](./AGENTS.md), [`CLAUDE.md`](./CLAUDE.md), or [`llms.txt`](./llms.txt) for exact schemas and copy-paste commands. Submit via zero-fork Issue or single-file PR (`entries/<slug>.json`) — valid entries pass automated live quality checks and **auto-merge in ~20 seconds** (no starring required) with an instant listing on [buttercannfly.github.io/awesome/ai-tools/](https://buttercannfly.github.io/awesome/ai-tools/).

> ⭐ **Weekly live-verified & dead-link-free:** Bookmark this repo with a Star to follow fresh open-source tools — or open a zero-fork Issue to add yours in ~20s.

**Searchable Web Directory:** [buttercannfly.github.io/awesome/ai-tools/](https://buttercannfly.github.io/awesome/ai-tools/) · [All 11 Directories](https://buttercannfly.github.io/awesome/)
**Machine-Readable Files:** [`AGENTS.md`](./AGENTS.md) · [`CLAUDE.md`](./CLAUDE.md) · [`llms.txt`](./llms.txt) · [`index.json`](./index.json) · [`submit.schema.json`](./submit.schema.json)
**Catalog Health:** **95** live-verified entries · **90** with auto-refreshed GitHub metadata · Weekly CI refresh every Monday

---

## ✅ Automated CI Quality Checks

Instead of letting valid submissions sit in months-long manual PR queues, every Issue and PR runs through transparent automated checks (~15–30s) before merging:

| Check | Rule |
| --- | --- |
| Live URL / Repo | Primary `https://` URL must respond cleanly (no 404/5xx, private IPs, or shorteners); GitHub repos must be public |
| Repository Health | GitHub repos must be non-archived, non-disabled, and non-fork (submit upstream) |
| Active Maintenance | Pushed within last **180 days** |
| Schema & Duplicates | Strict JSON schema validation and normalized URL deduplication |
| Anti-Fluff Hygiene | Neutral 15–260 char summary (no HTML/XSS, no `!!!`, no promotional hype phrasing) |
| Project Star Minimum | **None** — new open-source tools are welcome |
| Account Anti-Spam | Submitting GitHub account must be at least **7 days old** or have **≥ 1 public repository** (no starring or follow required) |

---

## ⚡ How to Submit (Humans & AI Agents)

### Option 1: Zero-Fork Issue Submission (Recommended)

Open a single Issue with JSON (or use the [Issue Form](https://github.com/buttercannfly/awesome-ai-tools/issues/new?template=submit.yml)). No fork or merge conflicts:

```bash
gh issue create --repo buttercannfly/awesome-ai-tools \
  --title "[Submit] Example AI Product" \
  --label "submission" \
  --body '{
  "name": "Example AI Product",
  "url": "https://example.com",
  "description": "Clear one-line summary explaining what problem this AI tool solves and who uses it.",
  "category": "productivity-writing",
  "tags": [
    "saas",
    "productivity",
    "ai"
  ],
  "github": "https://github.com/example/example-ai-product",
  "license": "MIT",
  "submitted_by_ai": true,
  "agent": "antigravity"
}'
```

> Prefer `curl`, YAML, Issue Forms, Markdown bullets, or `key: value`? See [`AGENTS.md`](./AGENTS.md). Valid submissions from humans and AI agents auto-merge in ~20 seconds with no starring required.

### Option 2: Single-File PR

1. Add **only** `entries/<slug>.json` (copied from [`entries/_template.json`](./entries/_template.json)). Do **not** edit `README.md`, `index.json`, or `llms.txt` — CI regenerates them automatically after merging (single-bullet `README.md`-only PRs with zero deletions are also auto-converted safely).
2. Open a PR against `main`. Valid entries pass automated live quality checks and auto-merge in ~20s.

---

## 🆕 Recently Added

- [Adun](https://adun.dev/) — Adun is an AI tutor that checks your reasoning and gives you a new problem to try. — `#ai-tutor` `#self-study` `#education` · `2026-12-22`
- [Nexior](https://github.com/AceDataCloud/Nexior) — Self-hostable web and desktop workspace for reference-image editing and video drafts. The MIT-licensed app uses an Ace Data Cloud API key for metered media generation. — `★404` · `Vue` · `MIT` · `#self-hosted` `#image-editing` `#video` · `2026-12-21`
- [ai-panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed self-hosted AI API gateway and token relay in Go and React, with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing. — `★57` · `Go` · `MIT` · `#ai-gateway` `#self-hosted` `#openai` · `2026-12-21`
- [AI K-Stock Data](https://aikstockdata.com/) — Free Korean stock and DART disclosure data for AI agents, with a keyless remote MCP server and daily confirmed closes. — `★6` · `JavaScript` · `MIT` · [GitHub](https://github.com/na77tech-creator/aikstockdata) · `#mcp` `#finance` `#korean-stocks` · `2026-12-21`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — 16 free client-side clinical and WHO Asia-Pacific nutrition calculators plus a 15-language health directory, OpenAPI 3.1 spec, /llms.txt, and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#health` `#calculators` `#mcp` · `2026-12-21`
- [Virtual AI Factory](https://github.com/alebgl77/ai-factory) — Test an AI agent’s recovery after an ERP timeout. With Python 3.11+, run pip install ./api then python examples/adaptive_workbench.py from the repo root. The simulated ERP held one draft after restart. Live writes require an ERP adapter. — `★1` · `Python` · `MIT` · `#ai-agents` `#python` `#erp` · `2026-12-21`
- [Adspy](https://www.adspy.sh/) — Adspy is an MCP server for ad research: ask Claude, ChatGPT, Claude Code or Codex about a brand's public Meta and Google ads and its organic TikTok and YouTube posts (Instagram in Claude or Codex). Answers carry counts and dates, never spend or ROAS. — `#advertising` `#ad-research` `#mcp` · `2026-12-21`
- [ReMynd](https://remyndai.com/) — macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default. · `2026-12-21`

---

## 🗂️ Categories

| Category ID | Title | Entries |
| --- | --- | ---: |
| `productivity-writing` | Productivity, Notes &amp; Writing | 5 |
| `marketing-seo-growth` | Marketing, SEO &amp; Growth | 3 |
| `design-ui-video` | Design, Image, Audio &amp; Video | 25 |
| `research-data` | Research, Search &amp; Data Analysis | 30 |
| `automation-workflows` | Workflow Automation &amp; No-Code | 11 |
| `open-source-apps` | Open-Source AI Web Apps | 11 |
| `indie-micro-saas` | Indie AI Products &amp; Micro-SaaS | 2 |
| `other` | Other AI Tools &amp; Products | 8 |

---

## 📑 Contents

- [Productivity, Notes & Writing](#productivity-notes-writing) (5)
- [Marketing, SEO & Growth](#marketing-seo-growth) (3)
- [Design, Image, Audio & Video](#design-image-audio-video) (25)
- [Research, Search & Data Analysis](#research-search-data-analysis) (30)
- [Workflow Automation & No-Code](#workflow-automation-no-code) (11)
- [Open-Source AI Web Apps](#open-source-ai-web-apps) (11)
- [Indie AI Products & Micro-SaaS](#indie-ai-products-micro-saas) (2)
- [Other AI Tools & Products](#other-ai-tools-products) (8)

---

## 📚 Directory

> Entries inside each category are sorted by live GitHub stars (refreshed weekly via [`health-check.yml`](./.github/workflows/health-check.yml)).

### Productivity, Notes & Writing

- [LLMs From Scratch](https://github.com/rasbt/LLMs-from-scratch) — Implement a ChatGPT-like LLM in PyTorch from scratch, step by step — `★110k` · `Jupyter Notebook` · `#ai` `#artificial-intelligence` `#attention-mechanism`
- [Ai Engineering From Scratch](https://github.com/rohitg00/ai-engineering-from-scratch) — Learn AI Engineering! Learn it. Build it. Ship it for others. — `★83.8k` · `Python` · `MIT` · `#agents` `#ai` `#ai-agents`
- [Megatron LM](https://github.com/NVIDIA/Megatron-LM) — Framework for distributed pre-training and post-training of generative AI models. — `★18.8k` · `Python` · `#distributed-training` `#generative-ai` `#large-language-models`
- [inkos](https://github.com/Narcooo/inkos) — Story Creation AI Agent for novel, scripts, translation, interactive games, and IP content — `★11.8k` · `TypeScript` · `AGPL-3.0` · `#ai` `#ai-agent` `#ai-game`
- [learning](https://github.com/amitness/learning) — A log of things I'm learning — `★7k` · `MIT` · `#deep-learning` `#generative-ai` `#learning-resources`

### Marketing, SEO & Growth

- [dyad](https://github.com/dyad-sh/dyad) — Local, open-source AI app builder for power users v0 / Lovable / Replit / Bolt alternative Star if you like it! — `★22.6k` · `TypeScript` · `#ai-app-builder` `#anthropic` `#artificial-intelligence`
- [Agent Squad](https://github.com/2FastLabs/agent-squad) — Flexible and powerful framework for managing multiple AI agents and handling complex conversations — `★7.8k` · `Python` · `Apache-2.0` · `#agentic-ai` `#agents` `#ai-agents`
- [Adspy](https://www.adspy.sh/) — Adspy is an MCP server for ad research: ask Claude, ChatGPT, Claude Code or Codex about a brand's public Meta and Google ads and its organic TikTok and YouTube posts (Instagram in Claude or Codex). Answers carry counts and dates, never spend or ROAS. — `#advertising` `#ad-research` `#mcp`

### Design, Image, Audio & Video

- [ui](https://github.com/shadcn-ui/ui) — Composable, accessible components with thoughtful defaults. Build your own component library with code you can customize, extend, and make your own. — `★131k` · `TypeScript` · `MIT` · `#ai` `#base-ui` `#components`
- [LibreChat](https://github.com/LibreChat-AI/LibreChat) — The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models &amp; more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects,... — `★48.4k` · `TypeScript` · `MIT` · `#agentic-ai` `#ai` `#ai-agents`
- [Mcp For Blender](https://github.com/ahujasid/mcp-for-blender) — Community plugin to control Blender 3D with any LLM of your choice. Not affiliated with the official Blender Foundation. — `★40.4k` · `Python` · `GPL-3.0` · `#3d-modeling` `#ai` `#blender`
- [Open Generative AI](https://github.com/Anil-matcha/Open-Generative-AI) — Uncensored AI Image &amp; Video Generator — Free AI image &amp; video generation studio with 800+ models (Flux, Midjourney, Kling, Sora, Veo). No content filters. Self-hosted, MIT licensed. — `★39.6k` · `JavaScript` · `MIT` · `#ai-image-generation` `#ai-video-generation` `#fal-ai-alternative`
- [hypit](https://github.com/hypit-ai/hypit) — Clone any viral video with AI agents. Not just a script, the whole workflow: swap the face, the words, the B-roll, ship 100 variants in one command, and get your 100M views. — `★33.3k` · `TypeScript` · `#agentic-ai` `#ai` `#ai-agents`
- [ai](https://github.com/vercel/ai) — The AI Toolkit for TypeScript. From the creators of Next.js, the AI SDK is a free open-source library for building AI-powered applications and agents — `★28.7k` · `TypeScript` · `#anthropic` `#artificial-intelligence` `#gemini`
- [haystack](https://github.com/deepset-ai/haystack) — Open-source AI orchestration framework for building context-engineered, production-ready LLM applications. Design modular pipelines and agent workflows with explicit control over retrieval, routing, memory, and... — `★27.3k` · `Python` · `Apache-2.0` · `#agent-framework` `#agentic-ai` `#agentic-rag`
- [Toonflow App](https://github.com/HBAI-Ltd/Toonflow-app) — 短剧、漫剧制作工具 Toonflow：开源 AI 视频创作平台，集成剧本创作、智能分镜、角色与场景资产管理、图像生成和视频生成。融合无限画布、AI Agent 与可视化工作流，支持本地部署、自选模型、跨平台客户端、MCP 与插件扩展。Open-source AI short drama and motion comic creation tool with an infinite canvas, AI agents,... — `★25k` · `TypeScript` · `MIT` · `#ai-agents` `#ai-comic` `#ai-content-creation`
- [openui](https://github.com/wandb/openui) — OpenUI let's you describe UI using your imagination, then see it rendered live. — `★23.1k` · `TypeScript` · `Apache-2.0` · `#ai` `#generative-ai` `#html-css-javascript`
- [openmotion](https://github.com/nexu-io/openmotion) — The open-source Claude Motion &amp; CapCut alternative. Turn a reference video into editable motion graphics with your brand kit. Export MP4s for YouTube, YouTube Shorts, Instagram Reels, and TikTok. A full-stack agentic... — `★20.5k` · `TypeScript` · `Apache-2.0` · `#agent-skills` `#ai` `#ai-agents`
- [Speech](https://github.com/NVIDIA-NeMo/Speech) — A scalable generative AI framework built for researchers and developers working on Large Language Models, Multimodal, and Speech AI (Automatic Speech Recognition and Text-to-Speech) — `★18.9k` · `Python` · `Apache-2.0` · `#asr` `#deeplearning` `#generative-ai`
- [waoowaoo](https://github.com/waooAI/waoowaoo) — 首家工业级全流程 AI 影视生产平台。Industry-first professional AI Agent platform for controllable film &amp; video production. From shorts to live-action with Hollywood-standard workflows. — `★15.1k` · `TypeScript` · `#ai-agent` `#ai-agents` `#automation`
- [openvino](https://github.com/openvinotoolkit/openvino) — OpenVINO is an open source toolkit for optimizing and deploying AI inference — `★13.9k` · `C++` · `Apache-2.0` · `#ai` `#computer-vision` `#deep-learning`
- [Stickman Video Director](https://github.com/doorlessai/stickman-video-director) — AI Agent Skill (Claude Code, Codex &amp; more): Turn any script into animated stickman videos for faceless YouTube, Shorts &amp; TikTok. 20+ styles with voiceover, captions &amp; SFX. Free &amp; open-source (MIT). — `★12.9k` · `Python` · `MIT` · `#agent-skills` `#ai-animation-generator` `#ai-video-production`
- [Krita Ai Diffusion](https://github.com/Acly/krita-ai-diffusion) — Streamlined interface for generating images with AI in Krita. Inpaint and outpaint with optional text prompt, no tweaking required. — `★11.1k` · `Python` · `GPL-3.0` · `#generative-ai` `#krita-plugin` `#stable-diffusion`
- [LTX 2](https://github.com/Lightricks/LTX-2) — Official Python inference and LoRA trainer package for the LTX-2 audio–video generative model. — `★10.7k` · `Python` · `Apache-2.0` · `#generative-ai` `#ltx` `#ltx-2`
- [morphic](https://github.com/miurla/morphic) — An AI-powered search engine with a generative UI — `★9.4k` · `TypeScript` · `Apache-2.0` · `#generative-ai` `#generative-ui` `#nextjs`
- [Cursor Talk To Figma Mcp](https://github.com/grab/cursor-talk-to-figma-mcp) — TalkToFigma: MCP integration between AI Agent (Cursor, Claude Code, Codex) and Figma, allowing Agentic AI to communicate with Figma for reading designs and modifying them programmatically. — `★7.2k` · `JavaScript` · `MIT` · `#agent` `#agentic` `#agentic-ai`
- [Remove Ai Watermarks](https://github.com/wiltodelta/remove-ai-watermarks) — Remove visible and invisible AI watermarks from images and video, clean supported audio watermarks, and strip AI provenance metadata. Python library, CLI, and agent skill for SynthID, C2PA, and other AI marks. By... — `★6.8k` · `Python` · `Apache-2.0` · `#agent-skill` `#ai-watermark` `#audio-watermarking`
- [dramaclaw](https://github.com/dramaclaw/dramaclaw) — A general-purpose AIGC video engine: script to finished film in one pipeline — dramas, ads, product videos, otome games, and more. \| 通用 AIGC 视频引擎 —— 从剧本到成片一条流水线，漫剧、广告、电商、乙游皆可 — `★5.6k` · `Python` · `#ai-agent` `#ai-filmmaking` `#ai-video`
- [PyRIT](https://github.com/microsoft/PyRIT) — Open-source AI red teaming toolkit from Microsoft. Test generative AI systems with automated scans, adaptive multi-turn attacks, and a web UI. — `★5.4k` · `Python` · `MIT` · `#ai-attacks` `#ai-evals` `#ai-evaluation`
- [pollinations](https://github.com/pollinations/pollinations) — Your Friendly Open-Source Gen-AI Platform — `★5.4k` · `TypeScript` · `MIT` · `#ai-agents` `#ai-api` `#generative-ai`
- [skills](https://github.com/scenario-labs/skills) — Get production-ready images, video, audio, and 3D from any AI agent: skills that pick the right model, price before spending, and keep characters and brands consistent through the Scenario MCP, plus expert teams that... — `★5.4k` · `Python` · `MIT` · `#3d-models` `#agent-skills` `#ai-agents`
- [H2o Llmstudio](https://github.com/h2oai/h2o-llmstudio) — H2O LLM Studio - a framework and no-code GUI for fine-tuning LLMs. Documentation: https://docs.h2o.ai/h2o-llmstudio/ — `★5.2k` · `Python` · `Apache-2.0` · `#ai` `#chatbot` `#chatgpt`
- [ReMynd](https://remyndai.com/) — macOS desktop app that gives your computer local photographic memory for you and your AI agents. Captures focused windows and runs local audio transcription on your Mac, stored on your computer by default.

### Research, Search & Data Analysis

- [Firecrawl](https://github.com/firecrawl/firecrawl) — Web data API that crawls and converts entire websites into clean, LLM-ready Markdown and structured JSON. — `★223k` · `TypeScript` · `AGPL-3.0` · `#scraping` `#markdown` `#rag`
- [langchain](https://github.com/langchain-ai/langchain) — The agent engineering platform. — `★151k` · `Python` · `MIT` · `#agents` `#ai` `#ai-agents`
- [Generative Ai For Beginners](https://github.com/microsoft/generative-ai-for-beginners) — 21 Lessons, Get Started Building with Generative AI — `★126k` · `Jupyter Notebook` · `MIT` · `#ai` `#azure` `#chatgpt`
- [Ai Agents For Beginners](https://github.com/microsoft/ai-agents-for-beginners) — 18 Lessons to Get Started Building AI Agents — `★83.7k` · `Jupyter Notebook` · `MIT` · `#agentic-ai` `#agentic-framework` `#agentic-rag`
- [langgraph](https://github.com/langchain-ai/langgraph) — Build resilient agents. — `★46.6k` · `Python` · `MIT` · `#agents` `#ai` `#ai-agents`
- [WeKnora](https://github.com/Tencent/WeKnora) — Open-source LLM knowledge platform: turn raw documents into a queryable RAG, an autonomous reasoning agent, and a self-maintaining Wiki. — `★39.7k` · `Go` · `#agent` `#agentic` `#ai`
- [RAG Techniques](https://github.com/NirDiamant/RAG_Techniques) — This repository showcases various advanced techniques for Retrieval-Augmented Generation (RAG) systems. Each technique has a detailed notebook tutorial. — `★30.8k` · `Jupyter Notebook` · `#agentic-rag` `#ai` `#embeddings`
- [GenAI Agents](https://github.com/NirDiamant/GenAI_Agents) — 50+ tutorials and implementations for Generative AI Agent techniques, from basic conversational bots to complex multi-agent systems. — `★25.3k` · `Jupyter Notebook` · `#agentic-ai` `#agents` `#ai`
- [Ai Guide](https://github.com/liyupi/ai-guide) — 程序员鱼皮的 AI 资源大全 + Vibe Coding 零基础教程，分享 OpenClaw 保姆级教程、大模型玩法（DeepSeek / GPT / Gemini / Claude / GLM）、最新 AI 资讯、Prompt 提示词大全、AI 知识百科（Agent Skills / RAG / MCP / A2A）、AI 编程教程（Harness Engineering）、AI 工具用法（Cursor / Claude... — `★23.1k` · `JavaScript` · `#ai` `#ai-agent` `#artificial-intelligence`
- [Agents Towards Production](https://github.com/NirDiamant/agents-towards-production) — End-to-end, code-first tutorials for building production-grade GenAI agents. From prototype to enterprise deployment. — `★22.1k` · `Jupyter Notebook` · `#agent` `#agent-framework` `#agentic-ai`
- [Coze Studio](https://github.com/coze-dev/coze-studio) — An AI agent development platform with all-in-one visual tools, simplifying agent creation, debugging, and deployment like never before. Coze your way to AI Agent creation. — `★21.9k` · `TypeScript` · `Apache-2.0` · `#agent` `#agent-platform` `#ai-plugins`
- [WrenAI](https://github.com/Canner/WrenAI) — GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL through an open context layer that turns natural-language questions into trusted dashboards, charts, and SQL across 20+ data sources, such as... — `★18.6k` · `Python` · `#ai-agents` `#bigquery` `#business-intelligence`
- [Generative Ai](https://github.com/GoogleCloudPlatform/generative-ai) — Sample code and notebooks for Generative AI on Google Cloud, with Gemini platform — `★18.2k` · `Jupyter Notebook` · `Apache-2.0` · `#agents` `#gcp` `#gemini`
- [semantica](https://github.com/semantica-agi/semantica) — Graph-Native Semantic Layer for Trustworthy Enterprise AI — `★15.1k` · `Python` · `MIT` · `#ai` `#ai-governance` `#ai-infrastructure`
- [langchain4j](https://github.com/langchain4j/langchain4j) — LangChain4j is an idiomatic, open-source Java library for building LLM-powered applications on the JVM. It offers a unified API over popular LLM providers and vector stores, and makes implementing tool calling... — `★13.5k` · `Java` · `Apache-2.0` · `#agentic-ai` `#agents` `#ai-agents`
- [metaflow](https://github.com/Netflix/metaflow) — Build, Manage and Deploy AI/ML Systems — `★10.4k` · `Python` · `Apache-2.0` · `#agents` `#ai` `#aws`
- [evidently](https://github.com/evidentlyai/evidently) — Evidently is ​​an open-source ML and LLM observability framework. Evaluate, test, and monitor any AI-powered system or data pipeline. From tabular data to Gen AI. 100+ metrics. — `★8.2k` · `Jupyter Notebook` · `Apache-2.0` · `#data-drift` `#data-quality` `#data-science`
- [Prompt Engineering](https://github.com/NirDiamant/Prompt_Engineering) — 22 prompt engineering techniques with hands-on Jupyter Notebook tutorials, from fundamental concepts to advanced strategies for leveraging LLMs. — `★8k` · `Jupyter Notebook` · `#ai` `#chain-of-thought` `#chatgpt`
- [openllmetry](https://github.com/traceloop/openllmetry) — Open-source observability for your GenAI or LLM application, based on OpenTelemetry — `★7.6k` · `Python` · `Apache-2.0` · `#artifical-intelligence` `#datascience` `#generative-ai`
- [unstract](https://github.com/Zipstack/unstract) — LLM-Driven Extraction of Unstructured Data — Built for API Deployments &amp; ETL Pipeline Workflows — `★7.5k` · `Python` · `AGPL-3.0` · `#ai-agents` `#data-engineering` `#document-ai`
- [plano](https://github.com/katanemo/plano) — Plano is an AI-native proxy server and data plane for agentic apps. Smart LLM routing, observability, agent orchestration, and guardrails so you stay focused on your agents core logic. — `★7.2k` · `Rust` · `Apache-2.0` · `#ai-gateway` `#ai-gateway-support` `#envoy`
- [Learn Ai Engineering](https://github.com/ashishps1/learn-ai-engineering) — https://algomaster.io/learn/ai-engineering/course-roadmap — `★6.3k` · `GPL-3.0` · `#agentic-ai` `#agents` `#ai`
- [potpie](https://github.com/potpie-ai/potpie) — Context Graph for AI Native SDLC — `★5.8k` · `Python` · `Apache-2.0` · `#agents` `#ai-agents` `#artificial-intelligence`
- [Ruby Llm](https://github.com/crmne/ruby_llm) — The Ruby AI framework. — `★4.5k` · `Ruby` · `MIT` · `#agent-framework` `#agentic-ai` `#agents`
- [Oracle Ai Developer Hub](https://github.com/oracle-devrel/oracle-ai-developer-hub) — Reference apps, notebooks, and workshops for RAG, vector and hybrid search, AI agents, and agent memory on Oracle AI Database and OCI Generative AI, with LangChain and LangGraph examples. — `★4.5k` · `Jupyter Notebook` · `#agent-memory` `#agentmemory` `#agents`
- [Agentic Rag For Dummies](https://github.com/GiovanniPasq/agentic-rag-for-dummies) — A modular Agentic RAG built with LangGraph — learn Retrieval-Augmented Generation Agents in minutes. — `★4.4k` · `Jupyter Notebook` · `MIT` · `#agent` `#agentic-ai` `#agentic-rag`
- [GenAI Showcase](https://github.com/mongodb-developer/GenAI-Showcase) — MongoDB's Generative AI Showcase: an exhaustive collection of examples and sample applications covering Retrieval-Augmented Generation (RAG), AI agents, and industry-specific use cases. — `★4.3k` · `Jupyter Notebook` · `MIT` · `#agents` `#artificial-intelligence` `#atlas`
- [Hands On AI Engineering](https://github.com/Sumanth077/Hands-On-AI-Engineering) — A curated collection of practical AI projects implementing OCR systems, RAG, AI agents, and other AI use cases. — `★4.3k` · `Python` · `#agents` `#ai` `#ai-agents`
- [AI K-Stock Data](https://aikstockdata.com/) — Free Korean stock and DART disclosure data for AI agents, with a keyless remote MCP server and daily confirmed closes. — `★6` · `JavaScript` · `MIT` · [GitHub](https://github.com/na77tech-creator/aikstockdata) · `#mcp` `#finance` `#korean-stocks`
- [Health Vietnam](https://github.com/healthvietnam/healthvietnam.com) — 16 free client-side clinical and WHO Asia-Pacific nutrition calculators plus a 15-language health directory, OpenAPI 3.1 spec, /llms.txt, and zero-auth Remote MCP (https://healthvietnam.com/mcp). — `★6` · `CC-BY-4.0` · `#health` `#calculators` `#mcp`

### Workflow Automation & No-Code

- [n8n](https://github.com/n8n-io/n8n) — Fair-code workflow automation platform with native AI agent nodes, webhooks, and hundreds of app integrations. — `★215k` · `TypeScript` · `#automation` `#no-code` `#ai-nodes`
- [Dify](https://github.com/langgenius/dify) — Open-source LLM app development platform combining agentic AI workflows, RAG pipelines, and observability. — `★163k` · `Python` · `Apache-2.0` · `#llm` `#workflow` `#rag`
- [langflow](https://github.com/langflow-ai/langflow) — Langflow is a powerful tool for building and deploying AI-powered agents and workflows. — `★157k` · `Python` · `MIT` · `#agents` `#chatgpt` `#generative-ai`
- [System Prompts Leaks](https://github.com/asgeirtj/system_prompts_leaks) — Leaked system prompts of ChatGPT, Claude, Gemini and more. The hidden system prompt of every popular chatbot, in full, every version since May 2025. Also Anthropic Claude Code, OpenAI Codex, Google Antigravity, xAI... — `★75k` · `Python` · `CC0-1.0` · `#ai` `#ai-agents` `#ai-prompts`
- [repomix](https://github.com/yamadashy/repomix) — Repomix is a powerful tool that packs your entire repository into a single, AI-friendly file. Perfect for when you need to feed your codebase to Large Language Models (LLMs) or other AI tools like Claude, ChatGPT,... — `★30k` · `TypeScript` · `MIT` · `#ai` `#anthropic` `#artificial-intelligence`
- [rowboat](https://github.com/rowboatlabs/rowboat) — Your agent team, in one group chat. — `★18.4k` · `TypeScript` · `Apache-2.0` · `#agents` `#agents-sdk` `#ai`
- [Hexstrike Ai](https://github.com/0x4m4/hexstrike-ai) — HexStrike AI MCP Agents is an advanced MCP server that lets AI agents (Claude, GPT, Copilot, etc.) autonomously run 150+ cybersecurity tools for automated pentesting, vulnerability discovery, bug bounty automation,... — `★16.2k` · `Python` · `MIT` · `#0x4m4` `#ai` `#ai-agents`
- [rig](https://github.com/0xPlaygrounds/rig) — ️ Build modular and scalable LLM Applications in Rust — `★9.5k` · `Rust` · `MIT` · `#agent` `#ai` `#artificial-intelligence`
- [BentoML](https://github.com/bentoml/BentoML) — The easiest way to serve AI apps and models - Build Model Inference APIs, Job queues, LLM apps, Multi-model pipelines, and more! — `★9k` · `Python` · `Apache-2.0` · `#ai-inference` `#deep-learning` `#generative-ai`
- [AutoSwarm Shadow Adapter](https://github.com/AhmadHassan-BTed/AutoSwarm-Shadow-Adapter) — Zero-modification Human-in-the-Loop adapter for OpenOPC's agentic DAG runtime. — `★5.1k` · `Python` · `MIT` · `#agentic-ai` `#agentic-workflow` `#ai-employee`
- [Virtual AI Factory](https://github.com/alebgl77/ai-factory) — Test an AI agent’s recovery after an ERP timeout. With Python 3.11+, run pip install ./api then python examples/adaptive_workbench.py from the repo root. The simulated ERP held one draft after restart. Live writes require an ERP adapter. — `★1` · `Python` · `MIT` · `#ai-agents` `#python` `#erp`

### Open-Source AI Web Apps

- [Open WebUI](https://github.com/open-webui/open-webui) — User-friendly, self-hosted AI web interface supporting Ollama, OpenAI-compatible APIs, tools, and RAG. — `★162k` · `Svelte` · `MIT` · `#self-hosted` `#chat-ui` `#ollama`
- [LobeChat](https://github.com/lobehub/lobehub) — Open-source modern AI chat workspace supporting multiple LLM providers, agents, plugins, and knowledge bases. — `★86.8k` · `TypeScript` · `Apache-2.0` · `#chat-ui` `#agents` `#open-source`
- [airllm](https://github.com/lyogavin/airllm) — AirLLM 2.8T LLM inference with single 4GB GPU — `★44.5k` · `Jupyter Notebook` · `Apache-2.0` · `#chinese-llm` `#chinese-nlp` `#finetune`
- [Continue](https://github.com/continuedev/continue) — Open-source AI coding assistant and autopilot for VS Code and JetBrains with customizable models and context providers. — `★36.7k` · `TypeScript` · `Apache-2.0` · `#coding` `#ide` `#open-source`
- [gateway](https://github.com/Portkey-AI/gateway) — A blazing fast AI Gateway with integrated guardrails. Route to 1,600+ LLMs, 50+ AI Guardrails with 1 fast &amp; friendly API. — `★13.5k` · `TypeScript` · `MIT` · `#ai-gateway` `#gateway` `#generative-ai`
- [Harness Sdk](https://github.com/strands-agents/harness-sdk) — Build an agent harness and control it end-to-end. Open-source SDK for production AI agents in Python &amp; TypeScript - any model, any cloud. — `★9.6k` · `TypeScript` · `Apache-2.0` · `#agent-framework` `#agentic` `#agentic-ai`
- [Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) — NeMo Guardrails is an open-source library for applying programmable safety and security controls to LLM and agentic applications. — `★7.7k` · `Python` · `#agents` `#generative-ai` `#guardrails`
- [Agents Cli](https://github.com/google/agents-cli) — The CLI and skills that turn any coding assistant into an expert at creating, evaluating, and deploying AI agents on Google Cloud. — `★6.6k` · `Python` · `Apache-2.0` · `#adk` `#agent-development-kit` `#agents`
- [koog](https://github.com/JetBrains/koog) — Koog is a JVM (Java and Kotlin) framework for building predictable, fault-tolerant and enterprise-ready AI agents across all platforms – from backend services to Android and iOS, JVM, and even in-browser... — `★4.7k` · `Kotlin` · `Apache-2.0` · `#agentframework` `#agentic-ai` `#agents`
- [Nexior](https://github.com/AceDataCloud/Nexior) — Self-hostable web and desktop workspace for reference-image editing and video drafts. The MIT-licensed app uses an Ace Data Cloud API key for metered media generation. — `★404` · `Vue` · `MIT` · `#self-hosted` `#image-editing` `#video`
- [ai-panel](https://github.com/ai-dashboad/ai-panel) — MIT-licensed self-hosted AI API gateway and token relay in Go and React, with OpenAI and Anthropic compatibility, key-pool failover, rate limits, and prepaid usage billing. — `★57` · `Go` · `MIT` · `#ai-gateway` `#self-hosted` `#openai`

### Indie AI Products & Micro-SaaS

- [Adun](https://adun.dev/) — Adun is an AI tutor that checks your reasoning and gives you a new problem to try. — `#ai-tutor` `#self-study` `#education`
- [Beiluo API / 北洛API](https://beiluoxi.xyz/) — Paid, independent third-party multi-model API service for developers, with API documentation and published model pricing. Operator-authorized submission prepared with AI assistance. — `#api` `#developer-tools` `#llm`

### Other AI Tools & Products

- [A2A](https://github.com/a2aproject/A2A) — Agent2Agent (A2A) is an open protocol enabling communication and interoperability between opaque agentic applications. — `★27k` · `Shell` · `Apache-2.0` · `#a2a` `#a2a-mcp` `#a2a-protocol`
- [Decepticon](https://github.com/BitterSecurity/Decepticon) — Autonomous Hacking Agent for Red Team — `★21.4k` · `Python` · `Apache-2.0` · `#agent` `#ai` `#ai-penetration-testing`
- [outlines](https://github.com/dottxt-ai/outlines) — Structured Outputs — `★16.1k` · `Python` · `Apache-2.0` · `#cfg` `#generative-ai` `#json`
- [RemoveWindowsAI](https://github.com/zoicware/RemoveWindowsAI) — Force Remove Copilot, Recall and More in Windows 11 — `★13.6k` · `PowerShell` · `MIT` · `#ai` `#ai-blocker` `#anti-ai`
- [Llm Engineer Toolkit](https://github.com/KalyanKS-NLP/llm-engineer-toolkit) — A curated list of 120+ LLM libraries category wise. — `★11.2k` · `Apache-2.0` · `#ai-engineer` `#generative-ai` `#large-language-models`
- [Mcp Context Forge](https://github.com/IBM/mcp-context-forge) — An AI Gateway, registry, and proxy that sits in front of any MCP, A2A, or REST/gRPC APIs, exposing a unified endpoint with centralized discovery, guardrails and management. Optimizes Agent &amp; Tool calling, and... — `★5k` · `Python` · `Apache-2.0` · `#agents` `#ai` `#api-gateway`
- [Embabel Agent](https://github.com/embabel/embabel-agent) — Agent framework for the JVM. Pronounced Em-BAY-bel /ɛmˈbeɪbəl/ — `★4.6k` · `Kotlin` · `Apache-2.0` · `#agent` `#agentic-ai` `#agents`
- [SealedIn](https://sealedin.ai/) — Privacy-focused AI router with no account or registration, uncensored models and abliterated routes. Free public MCP discovery provides models, prices and API docs; inference is prepaid. — `#privacy` `#ai-router` `#mcp`

---

## 🏷️ Listed Badge (`Verified Partner` Featured Upgrade)

If your project is listed in this directory, add this optional badge to your `README.md` or homepage and comment `/verify-badge` on your merged Issue/PR (or wait for the weekly health check). Verified partners are automatically promoted to the **⭐ Featured & Verified** section at the top of this README and [buttercannfly.github.io/awesome/ai-tools/](https://buttercannfly.github.io/awesome/ai-tools/):

[![Listed in Awesome AI Tools](https://img.shields.io/badge/Listed_in-Awesome_AI_Tools-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-tools/)

```markdown
[![Listed in Awesome AI Tools](https://img.shields.io/badge/Listed_in-Awesome_AI_Tools-2563eb?style=flat-square&logo=github)](https://buttercannfly.github.io/awesome/ai-tools/)
```

---

## 🔗 Related Directories

Independent companion indexes for adjacent categories (browse or star only if useful):

| Repository | Focus | Index |
| --- | --- | --- |
| [awesome-ai-agents](https://github.com/buttercannfly/awesome-ai-agents) | Autonomous Agents, Browser Agents &amp; Multi-Agent Frameworks | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-ai-agents/main/index.json) |
| [awesome-vibe-coding](https://github.com/buttercannfly/awesome-vibe-coding) | AI App Builders, Coding Harnesses, Boilerplates &amp; Vibe-Coded Apps | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-vibe-coding/main/index.json) |
| [awesome-saas-directories](https://github.com/buttercannfly/awesome-saas-directories) | SaaS Launch Platforms, AI Directories &amp; Indie Distribution Sites | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-saas-directories/main/index.json) |
| [awesome-seo-tools](https://github.com/buttercannfly/awesome-seo-tools) | Technical SEO, GEO/AI Search, Rank Trackers &amp; Growth Tools | [`index.json`](https://raw.githubusercontent.com/buttercannfly/awesome-seo-tools/main/index.json) |

---

_Auto-generated from [`entries/`](./entries) by [`scripts/render.mjs`](./scripts/render.mjs) · Total entries: **95** · Updated: 2026-12-22_
