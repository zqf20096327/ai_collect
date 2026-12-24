# Awesome AI Tools

<p align="center"><img src="assets/banner.svg" width="100%" alt="Awesome AI Tools: 800+ tools, models and learning resources in 19 categories"></p>

> A curated, community-maintained directory of 800+ AI tools, models and learning resources in 19 categories.

This list has been maintained since 2023. It covers assistants, coding tools, agents, model APIs, local and open-source AI, image, video and audio generation, and the infrastructure and learning material around them.

Every entry is one line: a link to the official site and a plain description of what the tool does. Entries are sorted alphabetically inside each subsection, so position says nothing about quality. Nobody pays to be listed, and no link carries a referral or tracking code.

Well-known products that have shut down or been absorbed are recorded in the [AI Graveyard](AI_GRAVEYARD.md).

**Jump to:** [Start here](#start-here) · [Models by provider](#models-by-provider) · [Contents](#contents) · [Benchmarks](#benchmarks--leaderboards) · [Recently added](#recently-added) · [Add a tool](#contributing) · [AI Graveyard](AI_GRAVEYARD.md)

## Start here

New to the field? These are widely used starting points in each area. They are named in alphabetical order, not ranked, and each is described in its category.

- **Chat assistants:** ChatGPT, Claude, Google Gemini, Microsoft Copilot — see [AI Assistants & Chatbots](#ai-assistants--chatbots)
- **Search and research:** Elicit, NotebookLM, Perplexity — see [AI Search & Research](#ai-search--research)
- **Coding:** Claude Code, Codex, GitHub Copilot, Grok Build (formerly Cursor) — see [Coding & Development](#coding--development)
- **Agents and automation:** LangGraph, Model Context Protocol (MCP), n8n, OpenClaw — see [Agents & Automation](#agents--automation)
- **Model APIs:** Hugging Face, OpenRouter — see [Foundation Models & APIs](#foundation-models--apis)
- **Comparing models:** Arena (formerly LMArena), Artificial Analysis, SWE-bench — see [Foundation Models & APIs](#foundation-models--apis)
- **Running models yourself:** ComfyUI, LM Studio, Ollama, Open WebUI — see [Open-Source & Local AI](#open-source--local-ai)
- **Images:** Adobe Firefly, FLUX, GPT Image, Midjourney — see [Image Generation & Editing](#image-generation--editing)
- **Video:** Gemini Omni, Kling AI, Runway, Seedance — see [Video Generation & Editing](#video-generation--editing)
- **Audio and voice:** ElevenLabs, Suno, Whisper — see [Audio, Music & Voice](#audio-music--voice)
- **Learning:** 3Blue1Brown, DeepLearning.AI, fast.ai — see [Education & Learning](#education--learning)

## Models by provider

The current models from each major provider. Names change often, so follow each provider's link for the latest list, and use the [benchmarks and leaderboards](#benchmarks--leaderboards) to compare them. Prices and context sizes aren't listed because they change too fast.

**OpenAI** · [Model list](https://developers.openai.com/api/docs/models)

- Text and reasoning: GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-6 Luna
- Image and audio: GPT-Image-2.6 (Sunburst and Flare), GPT-Live-1.2, GPT-Realtime-2.1
- Open weights: gpt-oss-120b, gpt-oss-20b
- In this list: ChatGPT, OpenAI API Platform, Codex

**Anthropic** · [Model list](https://platform.claude.com/docs/en/about-claude/models/overview)

- Text and reasoning: Claude Fable 5.2, Claude Opus 5.6, Claude Sonnet 5.6, Claude Haiku 5.5
- Limited availability: Claude Mythos 5.2
- In this list: Claude, Claude Developer Platform, Claude Code

**Google** · [Model list](https://aistudio.google.com/docs/models)

- Text and reasoning: Gemini 4 Carbon, Gemini 4 Neon, Gemini 4 Hydrogen
- Image, video and audio: Nano Banana 3 (images), Gemini Omni 1.2 Flash (video), Lyria 4 (music)
- Open weights: Gemma 4
- In this list: Google Gemini, Google AI Studio, Google Antigravity

**Microsoft**

- In-house: MAI family, for example MAI-Thinking-1 and MAI-Code-1
- Partner models: OpenAI and Anthropic models inside Copilot
- Open weights: Phi-4 family
- In this list: Microsoft Copilot, Microsoft Foundry, GitHub Copilot

**Meta** · [Model list](https://dev.meta.ai)

- Text and reasoning: Muse Wonder, Muse Spark 1.3, Muse Ember
- Image and video: Muse Image 2, Muse Video 2
- Open weights: Muse Glimmer 1.5 and Muse Spark Open (reported as open-weight); Llama 4 from the earlier generation
- In this list: Meta AI, Meta Muse models and Meta Model API, Llama Models (Meta)

**SpaceXAI (formerly xAI)** · [Model list](https://docs.grok.com/docs/models)

- Text and reasoning: Grok 4.7, Grok 4.6, Grok 4.5
- Image, video and audio: Grok Imagine Image 2.0, Grok Imagine Video 1.5, Grok Voice 3.0
- In this list: Grok, Grok API, Grok Build (formerly Cursor)

**Mistral AI** · [Model list](https://docs.mistral.ai/models/overview)

- Text and reasoning: Mistral Large 4 (public preview), Mistral 5 Nano and Mistral 5 Flash (public preview), Mistral Small 4
- In this list: Vibe (formerly Le Chat), Mistral Studio and API

**Amazon** · [Model list](https://aws.amazon.com/nova/models/)

- Text and reasoning: Nova 2 Lite
- Speech and embeddings: Nova 2.5 Sonic, Nova Multimodal Embeddings
- In this list: Amazon Nova, Amazon Bedrock, Kiro

**DeepSeek** · [Model list](https://api-docs.deepseek.com/quick_start/pricing)

- Text and reasoning: DeepSeek V4 Pro, DeepSeek V4.1 Flash
- In this list: DeepSeek, DeepSeek Platform

**Alibaba (Qwen)** · [Announcement](https://www.alibabacloud.com/press-room/alibaba-unveils-qwen4-max)

- Text and reasoning: Qwen4-Max (API only)
- Open weights: Qwen3.8-Max (reported as open-weight); smaller Qwen4 models announced
- In this list: Qwen Chat, QwenCloud / Alibaba Cloud Model Studio, Qwen open-weight models

**Moonshot AI (Kimi)** · [Model list](https://platform.kimi.ai/docs/pricing/chat)

- Text and reasoning: Kimi K3, Kimi K3.1 Pro, Kimi K3.2 Flash
- Open weights: Kimi K3
- In this list: Kimi, Kimi API Platform

**Zhipu AI (Z.ai)** · [Model list](https://docs.z.ai/guides/overview/pricing)

- Text and reasoning: GLM-5.4, GLM-5.3, GLM-5.3-Flash, GLM-5.3-FlashX
- In this list: Z.ai

**MiniMax** · [Release notes](https://platform.minimax.io/docs/release-notes/models)

- Text and reasoning: MiniMax M4
- Image, video and audio: Hailuo 3.0 (video), H3 Image, Music-3.0, Speech-2.8
- Open weights: MiniMax M4
- In this list: MiniMax, Hailuo AI

**ByteDance** · [Model list](https://seed.bytedance.com/en/models)

- Text and reasoning: Seed 2.1 Pro, Seed 2.1 Turbo
- Image, video, audio and 3D: Seedream 5.5 (images), Seedance 2.5 (video), Seed Audio 1.5, Seed3D 3.0
- In this list: Doubao, ByteDance Seed models

**Baidu** · from press coverage

- Text and reasoning: ERNIE 5.5 Flash (preview), ERNIE 5.1
- In this list: ERNIE

**Tencent** · from press coverage

- Text and reasoning: Hy4, under the Tencent Hy name (formerly Hunyuan)
- Open weights: Hy4 preview was released as open source
- In this list: Tencent Hy (Hunyuan)

**Xiaomi**

- Text and reasoning: MiMo-V2.5 and V2.5-Pro
- Open weights: MiMo-V2.6 series (reported)
- In this list: Xiaomi MiMo

## Contents

<table>
<tr>
<td align="center" width="33%"><a href="#ai-assistants--chatbots"><img src="assets/icons/assistants.svg" width="48" height="48" alt=""></a><br><a href="#ai-assistants--chatbots"><b>AI Assistants &amp; Chatbots</b></a><br><sub>24 entries</sub></td>
<td align="center" width="33%"><a href="#ai-search--research"><img src="assets/icons/search-research.svg" width="48" height="48" alt=""></a><br><a href="#ai-search--research"><b>AI Search &amp; Research</b></a><br><sub>20 entries</sub></td>
<td align="center" width="33%"><a href="#foundation-models--apis"><img src="assets/icons/models-apis.svg" width="48" height="48" alt=""></a><br><a href="#foundation-models--apis"><b>Foundation Models &amp; APIs</b></a><br><sub>76 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#coding--development"><img src="assets/icons/coding.svg" width="48" height="48" alt=""></a><br><a href="#coding--development"><b>Coding &amp; Development</b></a><br><sub>55 entries</sub></td>
<td align="center" width="33%"><a href="#agents--automation"><img src="assets/icons/agents.svg" width="48" height="48" alt=""></a><br><a href="#agents--automation"><b>Agents &amp; Automation</b></a><br><sub>76 entries</sub></td>
<td align="center" width="33%"><a href="#open-source--local-ai"><img src="assets/icons/local-oss.svg" width="48" height="48" alt=""></a><br><a href="#open-source--local-ai"><b>Open-Source &amp; Local AI</b></a><br><sub>27 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#image-generation--editing"><img src="assets/icons/image.svg" width="48" height="48" alt=""></a><br><a href="#image-generation--editing"><b>Image Generation &amp; Editing</b></a><br><sub>85 entries</sub></td>
<td align="center" width="33%"><a href="#video-generation--editing"><img src="assets/icons/video.svg" width="48" height="48" alt=""></a><br><a href="#video-generation--editing"><b>Video Generation &amp; Editing</b></a><br><sub>55 entries</sub></td>
<td align="center" width="33%"><a href="#audio-music--voice"><img src="assets/icons/audio.svg" width="48" height="48" alt=""></a><br><a href="#audio-music--voice"><b>Audio, Music &amp; Voice</b></a><br><sub>58 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#writing--content"><img src="assets/icons/writing.svg" width="48" height="48" alt=""></a><br><a href="#writing--content"><b>Writing &amp; Content</b></a><br><sub>33 entries</sub></td>
<td align="center" width="33%"><a href="#productivity--collaboration"><img src="assets/icons/productivity.svg" width="48" height="48" alt=""></a><br><a href="#productivity--collaboration"><b>Productivity &amp; Collaboration</b></a><br><sub>27 entries</sub></td>
<td align="center" width="33%"><a href="#design--creative-tools"><img src="assets/icons/design.svg" width="48" height="48" alt=""></a><br><a href="#design--creative-tools"><b>Design &amp; Creative Tools</b></a><br><sub>11 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#data-analytics--business"><img src="assets/icons/data-business.svg" width="48" height="48" alt=""></a><br><a href="#data-analytics--business"><b>Data, Analytics &amp; Business</b></a><br><sub>22 entries</sub></td>
<td align="center" width="33%"><a href="#education--learning"><img src="assets/icons/education.svg" width="48" height="48" alt=""></a><br><a href="#education--learning"><b>Education &amp; Learning</b></a><br><sub>122 entries</sub></td>
<td align="center" width="33%"><a href="#llmops--infrastructure"><img src="assets/icons/infra.svg" width="48" height="48" alt=""></a><br><a href="#llmops--infrastructure"><b>LLMOps &amp; Infrastructure</b></a><br><sub>60 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#security-safety--detection"><img src="assets/icons/security.svg" width="48" height="48" alt=""></a><br><a href="#security-safety--detection"><b>Security, Safety &amp; Detection</b></a><br><sub>18 entries</sub></td>
<td align="center" width="33%"><a href="#hardware--robotics"><img src="assets/icons/hardware.svg" width="48" height="48" alt=""></a><br><a href="#hardware--robotics"><b>Hardware &amp; Robotics</b></a><br><sub>56 entries</sub></td>
<td align="center" width="33%"><a href="#specialized--industry-tools"><img src="assets/icons/specialized.svg" width="48" height="48" alt=""></a><br><a href="#specialized--industry-tools"><b>Specialized &amp; Industry Tools</b></a><br><sub>6 entries</sub></td>
</tr>
<tr>
<td align="center" width="33%"><a href="#directories-communities--resources"><img src="assets/icons/directories.svg" width="48" height="48" alt=""></a><br><a href="#directories-communities--resources"><b>Directories, Communities &amp; Resources</b></a><br><sub>12 entries</sub></td>
</tr>
</table>

**Also on this page:** [Recently added](#recently-added) · [AI Graveyard](#ai-graveyard) · [Contributing](#contributing) · [Editorial policy](#editorial-policy) · [Disclaimer](#disclaimer) · [Acknowledgments](#acknowledgments) · [License](#license)

**Tags:** `open source` means the source code is published under an open-source license; `self-hosted` means it is designed to run on your own machine or server. Tags are added only where this could be verified, so a missing tag does not mean a tool is closed.

## AI Assistants & Chatbots

<img src="assets/icons/assistants.svg" width="28" height="28" align="absmiddle" alt=""> *General-purpose assistants and chat apps.*

**In this section:** [General assistants](#general-assistants) · [Companions & characters](#companions--characters) · [Chatbot builders](#chatbot-builders)

### General assistants

- [Apple Intelligence](https://www.apple.com/apple-intelligence/) - Apple's built-in AI features and Siri assistant across iPhone, iPad, Mac, Apple Watch and Vision Pro.
- [Brave Leo](https://brave.com/leo/) - Assistant built into the Brave browser for summarizing pages and answering questions with a privacy focus.
- [ChatGPT](https://chatgpt.com) - General-purpose AI assistant from OpenAI for chat, writing, coding, research, image creation and agentic tasks.
- [Claude](https://claude.ai) - AI assistant from Anthropic for writing, analysis, coding and working with documents, on web, desktop and mobile.
- [DeepSeek](https://chat.deepseek.com) - Chat assistant from Chinese lab DeepSeek, built on its reasoning-capable language models.
- [Doubao](https://www.doubao.com) - ByteDance's consumer AI assistant app, widely used in China.
- [ERNIE](https://ernie.baidu.com) - Baidu's assistant and foundation model family, focused on Chinese-language and multimodal use.
- [Google Gemini](https://gemini.google.com) - Google's AI assistant for chat, research, image and video creation, integrated with Google apps and services.
- [Grok](https://grok.com) - SpaceXAI's assistant (formerly from xAI) with real-time access to X posts, available at grok.com and inside X.
- [Kimi](https://www.kimi.com) - Moonshot AI's assistant for long-document work, search, coding and agent tasks.
- [Krater](https://krater.ai) - Single app giving access to chat, image, audio and video models from multiple providers.
- [Meta AI](https://www.meta.ai) - Meta's assistant, available as an app and website and inside WhatsApp, Instagram, Messenger and Meta glasses.
- [Microsoft Copilot](https://copilot.com) - Microsoft's assistant for chat, search and image creation, with a version integrated into Microsoft 365 apps.
- [Poe](https://poe.com) - Quora's app for chatting with many AI models and community-built bots through one subscription.
- [Qwen Chat](https://chat.qwen.ai) - Alibaba's chat assistant for the Qwen model family, with coding, search and multimodal features.
- [Slashspace](https://www.slashspace.ai) - Desktop AI canvas for research with branching chats, side-by-side model comparison and locally stored workspaces.
- [Vibe (formerly Le Chat)](https://chat.mistral.ai) - Mistral AI's assistant and agent for chat, work automation and coding, on the web and as a CLI and editor extension; previously called Le Chat.

### Companions & characters

- [Character.AI](https://character.ai) - Platform for chatting with user-created AI characters and role-play personas.
- [DoaCam](https://doacam.com) - Browser-based AI companion with a 3D avatar that uses the camera and voice for real-time conversation and remembers past chats.
- [Replika](https://replika.com) - Companion chatbot app that keeps a persistent persona and memory of past conversations.

### Chatbot builders

- [AnveVoice](https://anvevoice.app) - Embeddable voice assistant for websites that can navigate pages, fill forms and click elements for visitors.
- [Dialogflow (Conversational Agents)](https://cloud.google.com/dialogflow) - Google Cloud service for building text and voice conversational agents with flows, intents and generative models.
- [Keiki](https://onkeiki.com) - Platform for deploying a customer-facing AI agent over iMessage and other messaging channels, with a shared inbox for human takeover.
- [Rasa](https://rasa.com) - Platform and open-source framework for building text and voice conversational assistants.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## AI Search & Research

<img src="assets/icons/search-research.svg" width="28" height="28" align="absmiddle" alt=""> *Answer engines and tools for finding, reading and citing sources.*

**In this section:** [Answer engines](#answer-engines) · [Papers & literature](#papers--literature) · [Summarizers & reading](#summarizers--reading)

### Answer engines

- [Kagi Assistant](https://kagi.com/assistant) - Assistant inside the Kagi search subscription that lets you choose among several models grounded in Kagi search.
- [Liner](https://getliner.com) - AI search engine for students and researchers with cited answers and a browser extension for highlighting pages.
- [Perplexity](https://www.perplexity.ai) - Answer engine that searches the web and responds with cited summaries and follow-up research.
- [Wolfram Alpha](https://www.wolframalpha.com) - Computational knowledge engine that answers factual and mathematical queries with computed results and worked steps.

### Papers & literature

- [arXiv](https://arxiv.org) - Open-access preprint server where most machine learning and AI research papers first appear.
- [CiteMe](https://citeme.app) - Citation generator that searches scholarly databases and formats references in many styles, with browser and word-processor add-ons.
- [Connected Papers](https://www.connectedpapers.com) - Builds a visual graph of papers related to a starting paper.
- [Consensus](https://consensus.app) - Search engine that answers research questions with summaries drawn from peer-reviewed papers.
- [Elicit](https://elicit.com) - Finds academic papers and extracts data into tables to support literature and systematic reviews.
- [GetPaperFast](https://www.getpaperfast.com) - Summarizes research papers and exports the summaries in multiple languages.
- [International Journal of Machine Learning and Cybernetics](https://www.springer.com/journal/13042) - Peer-reviewed Springer journal publishing research on machine learning, cybernetics and intelligent systems.
- [Journal of Artificial Intelligence Research](https://www.jair.org/index.php/jair) - Open-access, peer-reviewed journal publishing research across all areas of artificial intelligence.
- [ResearchRabbit](https://www.researchrabbit.ai) - Maps related papers and authors from a seed collection to help explore a research field.
- [SciSpace](https://scispace.com) - Research workspace for searching papers, chatting with PDFs and extracting data for literature reviews.
- [Scite](https://scite.ai) - Shows how papers have been cited, classifying citations as supporting, contrasting or mentioning.
- [Semantic Scholar](https://www.semanticscholar.org) - Academic search engine from the Allen Institute for AI with paper summaries and citation context.

### Summarizers & reading

- [Archivarix Tube Search](https://tube.archivarix.net) - Search engine over archived YouTube videos, including removed ones, with generated summaries, transcripts and an MCP server.
- [ChatPDF](https://www.chatpdf.com) - Lets you ask questions about an uploaded PDF and get answers with page references.
- [NotebookLM](https://notebooklm.google.com) - Google's research notebook that answers questions from your uploaded sources and creates audio and visual overviews.
- [SummaryTube](https://summarytube.com) - Web tool that summarizes YouTube videos into short text overviews.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Foundation Models & APIs

<img src="assets/icons/models-apis.svg" width="28" height="28" align="absmiddle" alt=""> *Model developers, their developer platforms, and services for calling many models through one API.*

**In this section:** [Model developers](#model-developers) · [Inference platforms & model hubs](#inference-platforms--model-hubs) · [Gateways & routers](#gateways--routers) · [Benchmarks & leaderboards](#benchmarks--leaderboards) · [Model comparison & pricing](#model-comparison--pricing) · [Specialized AI APIs](#specialized-ai-apis)

### Model developers

- [Amazon Nova](https://aws.amazon.com/nova/) - Amazon's own foundation models for reasoning, speech and multimodal embeddings, available through Amazon Bedrock.
- [Anthropic](https://www.anthropic.com) - AI safety company that develops the Claude family of models and the Claude apps and developer platform.
- [ByteDance Seed models](https://seed.bytedance.com/en/) - ByteDance's research group and model lineup spanning language, video, image, audio and 3D generation.
- [Claude Developer Platform](https://platform.claude.com) - Anthropic API and console for building applications and agents with Claude models.
- [Claude model family](https://platform.claude.com/docs/en/about-claude/models/overview) - Anthropic's large language models, offered in tiers that trade capability against speed and cost.
- [Cohere](https://cohere.com) - Enterprise AI company offering generation, embedding, reranking, document parsing and transcription models via API and private deployment.
- [DeepSeek Platform](https://platform.deepseek.com) - DeepSeek's API platform for its chat and reasoning models, with OpenAI-compatible endpoints.
- [Gemini Enterprise Agent Platform (formerly Vertex AI)](https://cloud.google.com/vertex-ai) - Google Cloud platform for building, deploying and governing AI agents and applications on Gemini and partner models.
- [Gemini model family](https://aistudio.google.com/docs/models) - Google's multimodal foundation models for text, code, images, audio and video, available through Google's apps and APIs.
- [Google AI](https://ai.google) - Google's hub for its AI models, products, research and responsible-AI principles.
- [Google AI Studio](https://aistudio.google.com) - Browser-based workspace and API key console for prototyping with Gemini and other Google models.
- [Google DeepMind](https://deepmind.google) - Google's AI research lab behind the Gemini models, AlphaFold and AlphaGo.
- [Grok API](https://docs.grok.com) - Developer API for Grok language, image, video and voice models.
- [Kimi API Platform](https://platform.kimi.ai) - Moonshot AI's developer platform for the Kimi model family.
- [Meta Muse models and Meta Model API](https://dev.meta.ai) - Meta's developer site and API for its Muse family of language, image, video and voice models.
- [MiniMax](https://www.minimax.io) - Chinese AI company offering text, speech, music and video models through its API platform.
- [Mistral AI](https://mistral.ai) - Paris-based AI company that develops open-weight and commercial language, audio and document models.
- [Mistral Studio and API](https://docs.mistral.ai) - Mistral's developer platform and API for building applications, agents and workflows on its models.
- [OpenAI](https://openai.com) - AI research company that develops the GPT model family, ChatGPT, Codex and a developer API.
- [OpenAI API Platform](https://platform.openai.com) - Developer platform for building applications with OpenAI text, image, audio and realtime models.
- [QwenCloud / Alibaba Cloud Model Studio](https://www.qwencloud.com) - Alibaba Cloud's API platform for Qwen and other models, with pay-as-you-go and subscription token plans.
- [SpaceXAI (formerly xAI)](https://x.ai) - AI company behind the Grok assistant and models, now part of SpaceX.
- [Tencent Hy (Hunyuan)](https://hunyuan.tencent.com) - Tencent's family of language, 3D, video and translation models, with open-weight releases.
- [Xiaomi MiMo](https://mimo.xiaomi.com) - Xiaomi's family of language, multimodal and speech models with an API platform and open-weight releases.
- [Z.ai](https://z.ai) - International assistant and developer platform for Zhipu's GLM language, vision and coding models.

### Inference platforms & model hubs

- [Amazon Bedrock](https://aws.amazon.com/bedrock/) - AWS managed service for running inference and building agents on foundation models from many providers.
- [Cerebras](https://www.cerebras.ai) - Maker of wafer-scale AI chips that also runs a cloud API for high-speed inference on open and partner models.
- [Clarifai](https://www.clarifai.com) - Platform for building, deploying and running vision, language and audio models through one API.
- [DeepInfra](https://deepinfra.com) - Serverless inference API for open-weight language, embedding, image and speech models.
- [fal](https://fal.ai) - Inference platform specialized in generative media, serving image, video and audio models through fast APIs.
- [Fireworks AI](https://fireworks.ai) - Inference cloud for serving and fine-tuning open-weight language, image and audio models at low latency.
- [Google Cloud AI](https://cloud.google.com/products/ai) - Google Cloud's AI portfolio, including Vertex AI and APIs for vision, speech, language and translation.
- [Groq (GroqCloud)](https://groq.com) - Inference cloud known for very fast token generation on open-weight models through an OpenAI-compatible API.
- [Hugging Face](https://huggingface.co) - Platform for hosting and discovering open models, datasets and demo apps, with libraries and inference services around them.
- [Microsoft Foundry](https://ai.azure.com) - Microsoft's platform for building AI applications and agents with models from OpenAI, Anthropic, Meta, Microsoft and others.
- [NVIDIA NIM (build.nvidia.com)](https://build.nvidia.com) - NVIDIA's catalog of hosted model APIs and downloadable inference microservices for language, vision, speech and science models. `self-hosted`
- [Replicate](https://replicate.com) - Platform for running and publishing open models through a simple API, with a large community model catalog.
- [Together AI](https://www.together.ai) - Cloud platform for running, fine-tuning and deploying open-weight models through serverless APIs and dedicated GPU clusters.

### Gateways & routers

- [Bifrost](https://github.com/maximhq/bifrost) - Open-source, OpenAI-compatible LLM gateway written in Go with multi-provider routing, failover, usage controls and MCP support. `open source` `self-hosted`
- [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers) - Hugging Face service that routes requests for Hub models to partner inference providers through one API and bill.
- [LiteLLM](https://github.com/BerriAI/litellm) - Open-source Python SDK and proxy server that exposes many model providers behind one OpenAI-compatible interface. `open source` `self-hosted`
- [Manifest](https://manifest.build) - Open-source LLM router that sends each agent request to the cheapest capable model, built for OpenClaw and OpenAI-compatible agents. `open source` `self-hosted`
- [OmniRoute](https://github.com/diegosouzapw/OmniRoute) - Self-hostable AI gateway with cascading fallback and load balancing across OpenAI, Anthropic, Google and local model providers.
- [OpenRouter](https://openrouter.ai) - Unified API and marketplace for calling hundreds of models from many providers with one key and automatic routing.
- [Portkey](https://portkey.ai) - AI gateway and control plane for routing, guardrails, caching and observability across model providers.
- [SkillBoss](https://skillboss.co) - OpenAI-compatible gateway that routes requests to models from multiple providers through one API.
- [Vercel AI Gateway](https://vercel.com/docs/ai-gateway) - Hosted gateway giving one endpoint for many model providers, with routing, fallbacks and usage observability.

### Benchmarks & leaderboards

Rankings change every few weeks, so these are links to live leaderboards rather than copied scores.

- [ARC Prize Leaderboard](https://arcprize.org/leaderboard) - Leaderboard for the ARC-AGI benchmarks, which test how well AI systems solve novel reasoning puzzles, shown with cost per task.
- [Arena (formerly LMArena)](https://arena.ai) - Public platform that ranks AI models through anonymous side-by-side comparisons voted on by users.
- [Artificial Analysis](https://artificialanalysis.ai) - Independent benchmarking site comparing AI models and API providers on quality, speed and price.
- [Epoch AI Benchmarks](https://epoch.ai/benchmarks) - Database of benchmark results for leading AI models, combining evaluations Epoch runs itself with external data.
- [HELM](https://crfm.stanford.edu/helm/) - Stanford's Holistic Evaluation of Language Models, a framework and set of leaderboards evaluating models across many scenarios and metrics.
- [LiveBench](https://livebench.ai) - Benchmark built to limit contamination from training data, with a public leaderboard of model results.
- [MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard) - Leaderboard comparing text-embedding models across retrieval, classification, clustering and other tasks.
- [OpenRouter Rankings](https://openrouter.ai/rankings) - Ranks language models by real-world usage, measured in tokens processed through OpenRouter; a popularity signal rather than a quality score.
- [Scale Labs Leaderboards](https://labs.scale.com/leaderboard) - Scale AI's leaderboards ranking models on frontier, agentic and safety benchmarks.
- [SWE-bench](https://www.swebench.com) - Benchmark and public leaderboards testing whether AI systems can resolve real issues from open-source GitHub repositories.
- [Terminal-Bench](https://www.tbench.ai) - Benchmark and leaderboard measuring how well AI agents complete tasks in a command-line environment.
- [Vals AI](https://www.vals.ai) - Independent evaluations and leaderboards ranking models on professional tasks in fields such as finance, law and software.

### Model comparison & pricing

- [AI Models Catalog](https://github.com/i-need-token/ai-models) - Structured YAML catalog of AI models and providers with pricing, context windows, modalities and capabilities.
- [HandyAI](https://handyai.tools) - Browser-based token counter and API cost calculator for Claude, GPT and Gemini models.
- [Price Per Token](https://pricepertoken.com) - Compares LLM API pricing across providers, with token counters, cost calculators and benchmark data.

### Specialized AI APIs

- [AssemblyAI](https://www.assemblyai.com) - Speech AI API for transcription, speaker labeling and audio understanding, aimed at developers building voice products.
- [AWS AI Services](https://aws.amazon.com/machine-learning/ai-services/) - Amazon's managed APIs for speech, text, vision, translation and document analysis, alongside Bedrock and SageMaker.
- [Exa](https://exa.ai) - Web search API designed for AI applications and agents, returning full page content and semantic matches.
- [Foundry Tools (formerly Azure AI services)](https://azure.microsoft.com/en-us/products/ai-foundry/tools) - Microsoft's prebuilt APIs for vision, speech, language, translation and document processing.
- [Iteration Layer](https://iterationlayer.com) - APIs for document data extraction, image transformation and generation of images, documents and spreadsheets.
- [Keenable](https://keenable.ai) - Web search index built for AI agents, offering search and page fetch through an API, CLI and MCP server.
- [Perplexity API Platform](https://docs.perplexity.ai) - Perplexity's developer APIs for web-grounded agents, search results and embeddings.
- [Repustate](https://www.repustate.com) - Multilingual sentiment analysis and text analytics API.
- [Sightengine](https://sightengine.com) - Content moderation API that detects nudity, violence, text and AI-generated media in images and video.
- [Tavily](https://www.tavily.com) - Search, extract and crawl API that supplies real-time web results to AI agents.
- [Tavus](https://www.tavus.io) - API for building real-time conversational video agents and personalized avatar videos.
- [TextRazor](https://www.textrazor.com) - Text analysis API for entity extraction, topic classification and relation detection.
- [Wit.ai](https://wit.ai) - Meta-owned API for extracting intents and entities from text and speech in chat and voice apps.
- [You.com](https://you.com) - Web search, research and answer APIs for AI agents and enterprises, from the company behind the You.com answer engine.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Coding & Development

<img src="assets/icons/coding.svg" width="28" height="28" align="absmiddle" alt=""> *Editors, coding agents, app builders and code-quality tools.*

**In this section:** [AI editors & IDE assistants](#ai-editors--ide-assistants) · [Coding agents & CLIs](#coding-agents--clis) · [App & website builders](#app--website-builders) · [Code review, testing & QA](#code-review-testing--qa) · [Developer utilities](#developer-utilities)

### AI editors & IDE assistants

- [Cate](https://github.com/0-AI-UG/cate) - Open-source desktop IDE that arranges editors, terminals, browsers and coding-agent panels on an infinite zoomable canvas. `open source`
- [Devin Desktop (formerly Windsurf)](https://devin.ai/desktop) - Agentic code editor from Cognition, previously called Windsurf, that pairs a local coding agent with the Devin cloud agent.
- [GitHub Copilot](https://github.com/features/copilot) - Coding assistant for editors, the terminal and GitHub itself, offering completions, chat and an agent that works on issues and pull requests.
- [GoCodeo](https://www.gocodeo.com) - VS Code extension with a coding agent that builds, tests and deploys full-stack apps.
- [Grok Build (formerly Cursor)](https://cursor.com) - AI code editor based on VS Code with codebase-aware chat, autocomplete and agents that edit across files; renamed from Cursor in late 2026 after SpaceX acquired its maker.
- [IntelliCode](https://visualstudio.microsoft.com/services/intellicode/) - Visual Studio feature that ranks IntelliSense completions using models trained on open-source code.
- [JetBrains AI (AI Assistant and Junie)](https://www.jetbrains.com/ai/) - AI features for JetBrains IDEs, combining an in-editor assistant with Junie, a coding agent that also runs as a CLI.
- [Kiro](https://kiro.dev) - Agentic IDE and CLI from AWS built around spec-driven development, with specs, hooks and steering files guiding its agents.
- [Tabnine](https://www.tabnine.com) - Enterprise coding assistant with code completion and agents that can run in private or air-gapped deployments.
- [Zed](https://zed.dev) - Open-source, GPU-accelerated code editor written in Rust with built-in AI agents, edit prediction and real-time collaboration. `open source`

### Coding agents & CLIs

- [Aider](https://aider.chat) - Open-source command-line pair programmer that edits files in a local Git repository and commits its changes. `open source`
- [Amp](https://ampcode.com) - Coding agent for the terminal and editors, originally built at Sourcegraph and now developed by an independent company.
- [Atomic Agent](https://github.com/AtomicBot-ai/atomic-agent) - Command-line and terminal-UI coding agent that runs open-weight models locally through llama.cpp, with MCP support and local memory. `open source` `self-hosted`
- [Bernstein](https://github.com/sipyourdrink-ltd/bernstein) - Orchestrator that schedules and coordinates multiple CLI coding agents with quality gates and cost tracking. `open source`
- [Claude Code](https://claude.com/product/claude-code) - Agentic coding tool from Anthropic that reads a codebase, edits files and runs commands from the terminal, IDE, desktop app or web.
- [Cline](https://cline.bot) - Open-source coding agent for VS Code, JetBrains, the terminal and desktop that plans and applies changes with user approval. `open source`
- [Codex](https://openai.com/codex/) - OpenAI coding agent that writes, runs and reviews code from a CLI, IDE extension, the ChatGPT apps or the cloud.
- [Devin](https://devin.ai) - Autonomous software engineering agent from Cognition that plans, writes, tests and submits code changes in a cloud workspace.
- [Dorothy](https://github.com/Charlie85270/Dorothy) - Desktop app for running several AI coding agents in parallel with automations and a Kanban board. `open source`
- [Factory (Droids)](https://factory.ai) - Enterprise platform of coding agents called Droids that handle tasks across the terminal, IDE and team workflows.
- [Google Antigravity](https://antigravity.google) - Google's agentic development platform, with a desktop app, CLI and SDK for running and supervising multiple coding agents.
- [goose](https://github.com/aaif-goose/goose) - Open-source, extensible local agent for coding and automation tasks, governed by the Linux Foundation's Agentic AI Foundation. `open source`
- [Kilo Code](https://kilo.ai) - Open-source coding agent for VS Code, JetBrains, the web and the terminal that works with models from many providers. `open source`
- [LoopTroop](https://github.com/looptroop-ai/LoopTroop) - Local open-source GUI that plans coding tickets with a multi-model council and runs them as isolated tasks with retry loops on OpenCode. `open source` `self-hosted`
- [OpenCode](https://opencode.ai) - Open-source coding agent for the terminal, desktop and IDE that connects to models from any provider. `open source`
- [poorcoder](https://github.com/vgrichina/poorcoder) - Bash scripts for using web-based AI assistants in a terminal coding workflow. `open source`
- [Warp](https://www.warp.dev) - Terminal reworked as an agentic development environment where developers run and supervise coding agents locally and in the cloud. `open source`

### App & website builders

- [AppDeploy](https://appdeploy.ai) - Deploys apps described to an MCP-capable assistant, hosting frontend and backend and returning a live URL.
- [Berrry](https://berrry.app) - Turns Twitter posts and Reddit content into small generated web apps.
- [Bolt.new](https://bolt.new) - In-browser builder from StackBlitz that generates, runs and deploys web applications from prompts using WebContainers.
- [Durable](https://durable.com) - Generates a small-business website from a short prompt, with built-in CRM, booking and search visibility tools.
- [Framer](https://www.framer.com) - Visual website builder with AI page generation, translation and text rewriting.
- [Kleap](https://kleap.co) - Website builder that generates a complete, editable site or app from a plain-language description.
- [Lovable](https://lovable.dev) - Chat-driven builder that generates and hosts full-stack web applications, with code synced to GitHub.
- [MyVibe](https://www.myvibe.so) - Hosting service for publishing projects built with AI coding tools such as Claude Code.
- [Replit](https://replit.com) - Browser-based development platform whose agent builds, runs and deploys full applications from natural-language instructions.
- [v0](https://v0.app) - Vercel's builder that turns prompts into working web applications and user interfaces deployable on Vercel.

### Code review, testing & QA

- [agent-qa](https://github.com/vostride/agent-qa) - QA harness that runs natural-language web and mobile tests with an agent that retains memory between runs.
- [CodeRabbit](https://www.coderabbit.ai) - Automated reviewer that comments on pull requests with line-level findings and suggested fixes.
- [Greptile](https://www.greptile.com) - Pull-request reviewer that indexes the whole codebase to find bugs and explain them in review comments.
- [OpenRabbit](https://github.com/aryanbrite/openrabbit) - Self-hosted AI reviewer for GitHub pull requests that runs inside GitHub Actions. `open source` `self-hosted`
- [OrcaCode Review](https://github.com/Continuum-AI-Corp/orca-code-review) - GitHub Action that posts AI review findings inline on pull requests and can fail the check on high-severity issues. `open source`
- [Qodo](https://www.qodo.ai) - Code-quality platform offering automated pull-request review and test generation for teams.
- [Snyk Code](https://snyk.io/product/snyk-code/) - Static analysis tool that finds security vulnerabilities in code and suggests fixes, built on the DeepCode engine.
- [squirrelscan](https://squirrelscan.com) - Website audit tool for coding agents that checks SEO, performance, security and accessibility and returns fixes via CLI or MCP.

### Developer utilities

- [AI Context Linter](https://github.com/MrDwarf7/ai-context-linter) - GitHub Action that lints AI coding context files such as CLAUDE.md, .cursorrules and AGENTS.md for security and structural problems. `open source`
- [AI SDK](https://ai-sdk.dev) - Open-source TypeScript toolkit for building AI applications and agents with a unified API across model providers. `open source`
- [ai-i18n](https://github.com/i18n-actions/ai-i18n) - GitHub Action that translates i18n files such as XLIFF and JSON with LLM providers, with glossary support and change detection. `open source`
- [Antigravity Link](https://github.com/cafeTechne/antigravity-link-extension) - Extension that mirrors Google Antigravity chat sessions to a phone and exposes a local HTTP API and MCP tools. `open source`
- [Codeflash](https://www.codeflash.ai) - Finds faster versions of Python code and verifies them with tests and benchmarks before proposing changes.
- [Havoptic](https://havoptic.com) - Release tracker that aggregates changelogs for AI coding tools such as Cursor, Codex CLI and Gemini CLI.
- [Markstream](https://github.com/Simon-He95/markstream-vue) - Streaming Markdown renderer for AI chat interfaces with Vue, React, Svelte and Angular bindings plus Mermaid, KaTeX and code highlighting. `open source`
- [onUI](https://github.com/onllm-dev/onUI) - Browser extension and MCP server for annotating web UI elements and sending the feedback to coding agents. `open source`
- [Poirot](https://github.com/LeonardoCardoso/Poirot) - Mac app for browsing local Claude Code sessions, exploring diffs and re-running commands offline. `open source`
- [SourceAI](https://sourceai.dev) - Generates code in a chosen programming language from a plain-language description.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Agents & Automation

<img src="assets/icons/agents.svg" width="28" height="28" align="absmiddle" alt=""> *Agent frameworks, ready-made agents and the tooling around them.*

**In this section:** [Agent frameworks](#agent-frameworks) · [Personal & general-purpose agents](#personal--general-purpose-agents) · [OpenClaw ecosystem](#openclaw-ecosystem) · [Agent skills, plugins & MCP](#agent-skills-plugins--mcp) · [Agent infrastructure & testing](#agent-infrastructure--testing) · [Workflow automation](#workflow-automation) · [Browser & web agents](#browser--web-agents)

### Agent frameworks

- [Agent Development Kit (ADK)](https://google.github.io/adk-docs/) - Google's open-source framework for building, evaluating and deploying agents in Python, Java, Go and TypeScript. `open source`
- [Agent Zero](https://github.com/agent0ai/agent-zero) - Open-source agent framework that runs in a Docker container with a Linux environment, memory, tools and multi-agent cooperation. `open source` `self-hosted`
- [AutoGen](https://github.com/microsoft/autogen) - Microsoft's earlier multi-agent conversation framework, now in maintenance mode with Microsoft Agent Framework as its successor. `open source`
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview) - Python and TypeScript SDK exposing the agent loop, tools and context management that power Claude Code.
- [CrewAI](https://www.crewai.com) - Python framework for orchestrating role-based teams of agents that collaborate on tasks. `open source`
- [LangChain](https://www.langchain.com) - Framework for building LLM applications and agents with a large set of model and tool integrations. `open source`
- [LangGraph](https://www.langchain.com/langgraph) - Library for building stateful, graph-based agent workflows with cycles, persistence and human-in-the-loop steps. `open source`
- [Mastra](https://mastra.ai) - TypeScript framework for building agents and workflows with typed tools, memory and evaluations. `open source`
- [Microsoft Agent Framework](https://github.com/microsoft/agent-framework) - Open-source SDK for building agents and multi-agent workflows in Python and .NET, succeeding AutoGen and Semantic Kernel. `open source`
- [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) - Open-source SDK for building agents with tools, handoffs, guardrails and tracing in Python and TypeScript. `open source`
- [OpenManus](https://github.com/FoundationAgents/OpenManus) - Open-source framework for building general-purpose agents with browser, shell, code-execution and web-search tools. `open source`
- [Pydantic AI](https://ai.pydantic.dev) - Type-safe Python agent framework from the Pydantic team with structured outputs and support for many model providers. `open source`
- [smolagents](https://github.com/huggingface/smolagents) - Small open-source Python library for agents that write and execute code to call tools. `open source`

### Personal & general-purpose agents

- [AgenticSeek](https://github.com/Fosowl/agenticSeek) - Local agent that browses the web, writes and runs code, and plans tasks using models on your own hardware. `open source` `self-hosted`
- [ai-manus](https://github.com/Simpleyyt/ai-manus) - Self-hostable general-purpose agent that runs terminal, browser, file and search tools inside Docker sandboxes. `open source` `self-hosted`
- [Claude Cowork](https://claude.com/product/cowork) - Anthropic's desktop agent that works across local files, connected apps and the browser to complete multi-step tasks.
- [Hermes Agent](https://github.com/NousResearch/hermes-agent) - Self-hosted agent from Nous Research with persistent memory, reusable learned skills and gateways for messaging platforms. `open source` `self-hosted`
- [Incredible](https://www.incredible.one) - Desktop agent for Mac and Windows that works across the browser, local files and connected apps, pausing for approval before sensitive actions.
- [Kortix](https://github.com/kortix-ai/suna) - Open-source platform for running AI agents with skills, memory and connectors, each session in an isolated Linux environment; self-hosted or managed. `open source` `self-hosted`
- [Manus](https://manus.im) - Cloud agent that carries out multi-step tasks in a sandbox with a browser, shell and file system.
- [OpenFang](https://github.com/RightNow-AI/openfang) - Agent operating system written in Rust that ships as a single binary and runs scheduled autonomous agents. `open source` `self-hosted`
- [Orkas](https://orkas.ai) - Desktop workspace where a coordinating agent plans work and dispatches specialist agents, storing data and API keys on the user's machine. `open source`
- [Perplexity Computer](https://www.perplexity.ai/hub/blog/introducing-perplexity-computer) - Cloud agent from Perplexity that splits a goal into subtasks and routes them to different AI models.
- [Rakazo](https://github.com/elie222/rakazo) - Self-hostable platform for persistent bots, each with its own memory, scheduled routines, connected apps and sandboxed computer. `open source` `self-hosted`
- [Sistava](https://sistava.com) - Platform for deploying multiple business agents reachable through chat, email, voice and API channels.
- [Skales](https://skales.app) - Local-first desktop AI agent that runs recurring tasks, browser and desktop automation and multi-agent teams with cloud or local models. `self-hosted`
- [SwarmClaw](https://github.com/swarmclawai/swarmclaw) - Self-hosted multi-agent runtime with MCP client and server, persistent memory, schedules and chat-platform connectors. `open source` `self-hosted`

### OpenClaw ecosystem

- [clawdbot-formal-models](https://github.com/vignesh07/clawdbot-formal-models) - TLA+ models of OpenClaw's security properties, written when the project was still called Clawdbot. `open source`
- [ClawHub](https://github.com/openclaw/clawhub) - Public registry for publishing, versioning and installing OpenClaw skills and plugins. `open source`
- [Kimi Claw](https://www.kimi.com/bot) - Hosted OpenClaw service from Moonshot AI that deploys a persistent personal agent inside Kimi.
- [Lobster](https://github.com/openclaw/lobster) - Workflow engine for OpenClaw with typed JSON pipelines, jobs and approval gates. `open source`
- [lucinate](https://github.com/lucinate-ai/lucinate) - Terminal chat client written in Go for talking to agents over OpenClaw gateways, Hermes profiles and OpenAI-compatible endpoints. `open source`
- [Moltworker](https://github.com/cloudflare/moltworker) - Cloudflare's proof of concept for running OpenClaw in a Workers sandbox container instead of on local hardware. `open source`
- [nix-openclaw](https://github.com/openclaw/nix-openclaw) - Nix packaging for installing and configuring OpenClaw declaratively. `open source`
- [NVIDIA NemoClaw](https://github.com/NVIDIA/NemoClaw) - NVIDIA's open-source reference stack for running OpenClaw assistants inside the OpenShell sandbox with Nemotron models. `open source` `self-hosted`
- [OpenClaw](https://openclaw.ai) - Open-source personal AI agent that runs on your own machine and connects chat apps to tools; formerly Clawdbot and Moltbot. `open source` `self-hosted`
- [OpenClaw security guide](https://docs.openclaw.ai/security) - Official OpenClaw documentation on hardening and securing an installation.
- [openclaw-ansible](https://github.com/openclaw/openclaw-ansible) - Ansible playbook for automated, hardened OpenClaw installations on a server. `open source`
- [ZeroClaw](https://github.com/zeroclaw-labs/zeroclaw) - Rust-based single-binary agent runtime positioned as a lightweight alternative to OpenClaw, with a migration path from it. `open source` `self-hosted`

### Agent skills, plugins & MCP

Skills, plugins and MCP servers run with your agent's permissions. Review the source of any third-party extension before installing it.

- [AGENTS.md](https://agents.md) - Open convention for a repository file that gives coding agents project-specific instructions. `open source`
- [API.market MCP Gateway](https://api.market/mcp) - Hosted MCP gateway that lets AI agents discover, subscribe to and call APIs from the API.market catalog.
- [BGPT MCP](https://github.com/connerlambden/bgpt-mcp) - MCP server that lets AI assistants search scientific papers and retrieve structured experimental data from full texts.
- [claude-plugins-official](https://github.com/anthropics/claude-plugins-official) - Anthropic-maintained directory of plugins for Claude Code, including commands, agents, skills and MCP servers.
- [Hexis](https://github.com/Bevel-Software/Hexis) - Git-backed platform for managing and sharing skills, tools and context across AI agents through a remote MCP server. `open source` `self-hosted`
- [II-Commons Skills](https://github.com/Intelligent-Internet/II-Commons-Skills) - Agent skill and CLI for retrieving recent arXiv, PubMed and US policy documents with explicit date cutoffs. `open source`
- [MCP Registry](https://registry.modelcontextprotocol.io) - Official community-run registry for discovering publicly available MCP servers. `open source`
- [Metorial](https://metorial.com) - Open-source integration platform that connects AI agents to third-party tools through hosted MCP servers with OAuth and monitoring. `open source`
- [Model Context Protocol (MCP)](https://modelcontextprotocol.io) - Open protocol that standardizes how AI applications connect to external tools, data sources and prompts. `open source`
- [Not Human Search](https://nothumansearch.ai) - Search engine that indexes MCP servers and agent-readable sites, queryable through MCP, a REST API or the browser.
- [NotFair](https://github.com/nowork-studio/NotFair) - Open-source Claude Code skills for SEO, generative-engine optimization, Google Ads and Meta Ads, connected to live data through MCP servers. `open source`
- [Product Manager Skills](https://github.com/Digidai/product-manager-skills) - Community skill pack with product-management workflows for AI agents. `open source`
- [prompt-to-asset](https://github.com/MohamedAbdallah-14/prompt-to-asset) - MCP server that routes image generation requests from coding agents to multiple image models.
- [Roundtable](https://github.com/askbudi/roundtable) - MCP server that lets one coding assistant delegate tasks to others such as Claude Code, Cursor and Codex. `open source`
- [Superpowers](https://github.com/obra/superpowers) - Skills library for coding agents that adds structured workflows for planning, test-driven development and debugging. `open source`
- [Vox Director](https://github.com/Alisa0808/vox-director) - Agent skill that turns a topic into a paper-collage explainer video with script, artwork, motion, voice-over and captions; needs an Atlas Cloud API key. `open source`

### Agent infrastructure & testing

- [AgentBox](https://github.com/madarco/agentbox) - Runs Claude Code, Codex and other coding agents in parallel inside isolated local or cloud sandboxes. `open source`
- [Buddy](https://buddy.works) - CI/CD platform with cloud sandboxes for coding agents and an MCP server for running pipelines, deployments and reading build logs.
- [Composio](https://composio.dev) - Integration layer that gives agents authenticated access to hundreds of third-party apps through managed tools and MCP.
- [E2B](https://e2b.dev) - Cloud sandboxes for safely running code generated by AI agents, with open-source SDKs and infrastructure. `open source`
- [Hlido](https://hlido.eu) - Review site that scores AI agents against their claims and exposes the results through an MCP server.
- [Inferable](https://github.com/inferablehq/inferable) - Managed runtime for running distributed AI agents with tool calls executed on your own infrastructure. `open source`
- [OrcaReplay](https://github.com/Continuum-AI-Corp/OrcaReplay) - Local proxy that records a coding-agent session and replays it offline or forks it onto another model from a checkpoint. `open source` `self-hosted`
- [Screenpipe](https://github.com/screenpipe/screenpipe) - Source-available desktop app that records and indexes screen and audio locally, then exposes selected context to AI assistants and agent workflows through MCP. `self-hosted`
- [skill-optimizer](https://github.com/fastxyz/skill-optimizer) - CLI that benchmarks SKILL.md guidance against several models and iteratively rewrites it to improve tool-call accuracy. `open source`
- [WritBase](https://github.com/Writbase/writbase) - Task management system built for AI agents to create, track and complete work items.

### Workflow automation

- [Dify](https://dify.ai) - Self-hostable platform for building LLM apps and agent workflows visually, with RAG pipelines, model management and observability. `self-hosted`
- [Evaligo](https://www.evaligo.com) - Visual no-code builder for multi-step AI workflows with prompt testing across models and deployment as APIs or embeddable apps.
- [Heym](https://github.com/heymrun/heym) - Source-available, self-hosted visual platform for multi-agent workflows with RAG, MCP tools, human approvals, evals and tracing. `self-hosted`
- [Langflow](https://www.langflow.org) - Open-source visual builder for agent and RAG workflows that can be exported as APIs or MCP servers. `open source` `self-hosted`
- [MindPal](https://mindpal.space) - No-code platform for building AI agents and multi-agent workflows for business tasks.
- [n8n](https://n8n.io) - Source-available workflow automation platform with a visual editor, code steps and AI agent nodes that can be self-hosted. `self-hosted`
- [Zapier](https://zapier.com) - Automation platform connecting thousands of apps, with AI steps, agents and chatbots available inside workflows.

### Browser & web agents

- [Browser Use](https://github.com/browser-use/browser-use) - Open-source Python library that lets LLM agents control a web browser to navigate pages and complete tasks. `open source`
- [Browserbase (Stagehand)](https://www.browserbase.com) - Hosted headless-browser infrastructure for agents, plus Stagehand, an open-source framework for scripted and agentic browser automation.
- [Comet](https://www.perplexity.ai/comet) - Perplexity's web browser with a built-in assistant that can summarize pages and carry out tasks across tabs.
- [Steel Browser](https://github.com/steel-dev/steel-browser) - Open-source browser API for AI agents, with session management, proxies, screenshots and PDF capture. `open source` `self-hosted`

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Open-Source & Local AI

<img src="assets/icons/local-oss.svg" width="28" height="28" align="absmiddle" alt=""> *Run models on your own hardware, plus notable open-weight model families.*

**In this section:** [Run models locally](#run-models-locally) · [Open-weight models](#open-weight-models) · [Interfaces & creative toolkits](#interfaces--creative-toolkits)

### Run models locally

- [GPT4All](https://gpt4all.io) - Desktop app from Nomic for chatting with open-weight models on consumer hardware, including over local documents. `open source` `self-hosted`
- [Jan](https://jan.ai) - Open-source desktop app for running LLMs offline, with a local API server and optional cloud model connections. `open source` `self-hosted`
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - Single-file local LLM runner based on llama.cpp with a built-in interface aimed at story writing and role-play. `open source` `self-hosted`
- [llama.cpp](https://github.com/ggml-org/llama.cpp) - C/C++ inference engine for running quantized LLMs efficiently on CPUs and GPUs, and the basis of many local AI apps. `open source` `self-hosted`
- [LM Studio](https://lmstudio.ai) - Desktop application for discovering, running and serving open-weight models locally with a chat interface and local API server. `self-hosted`
- [MLX](https://github.com/ml-explore/mlx) - Apple's open-source array framework for running and fine-tuning models efficiently on Apple silicon. `open source`
- [Off Grid AI Desktop](https://getoffgridai.co/desktop) - Open-source desktop app that runs LLM chat, image generation, Whisper dictation and personal-memory RAG fully on-device. `open source` `self-hosted`
- [Ollama](https://ollama.com) - Open-source tool for downloading and running open-weight models locally through a simple CLI and API. `open source` `self-hosted`
- [TextGen (formerly text-generation-webui)](https://github.com/oobabooga/textgen) - Open-source local interface for running and chatting with LLMs across several backends, with extensions and an API. `open source` `self-hosted`
- [Unsloth](https://unsloth.ai) - Open-source library and local studio for memory-efficient fine-tuning and quantization of open-weight models. `open source`
- [vLLM](https://github.com/vllm-project/vllm) - Open-source high-throughput inference and serving engine for LLMs with an OpenAI-compatible API. `open source` `self-hosted`

### Open-weight models

- [CAJAL / PaperClaw](https://github.com/Agnuxo1/CAJAL) - Open-weight 4B and 9B models tuned for drafting scientific papers locally, distributed in GGUF format for Ollama. `open source` `self-hosted`
- [Flan-T5](https://github.com/google-research/t5x) - Google's instruction-tuned T5 models, still used as compact baselines for text-to-text tasks. `open source`
- [Gemma](https://gemma.ai) - Family of open-weight models from Google designed to run on laptops, phones and single GPUs. `open source` `self-hosted`
- [gpt-oss](https://openai.com/index/introducing-gpt-oss/) - Open-weight reasoning models from OpenAI released under Apache 2.0 for local and self-hosted use. `open source` `self-hosted`
- [Llama Models (Meta)](https://github.com/meta-llama/llama-models) - Meta's official repository of Llama model cards, licenses and utilities for downloading and running the weights.
- [NVIDIA Nemotron](https://www.nvidia.com/en-us/ai-data-science/foundation-models/nemotron/) - NVIDIA's family of open models for agentic reasoning, retrieval, document parsing and speech. `self-hosted`
- [Phi](https://azure.microsoft.com/en-us/products/phi) - Microsoft's family of small open-weight language models for on-device and low-cost inference. `open source` `self-hosted`
- [Qwen open-weight models](https://github.com/QwenLM) - Open-weight language, coding, vision and speech models from Alibaba's Qwen team. `open source` `self-hosted`
- [Vicuna](https://lmsys.org/blog/2023-03-30-vicuna/) - LMSYS chat model fine-tuned from Llama on shared conversations, an early open alternative to hosted assistants.

### Interfaces & creative toolkits

- [AnythingLLM](https://anythingllm.com) - Open-source desktop and server app for chatting with documents using local or hosted models, with agents and workspaces. `open source` `self-hosted`
- [ComfyUI](https://www.comfy.org) - Open-source node-based interface for building image, video and audio generation workflows with diffusion models. `open source` `self-hosted`
- [Deforum Stable Diffusion](https://github.com/deforum-art/deforum-stable-diffusion) - Open-source notebooks and scripts for generating keyframed animations with Stable Diffusion. `open source` `self-hosted`
- [InvokeAI](https://github.com/invoke-ai/InvokeAI) - Open-source creative engine for image generation with a canvas-based interface, node workflows and model management. `open source` `self-hosted`
- [LibreChat](https://www.librechat.ai) - Open-source, self-hosted chat interface that unifies many model providers with agents, MCP tools and multi-user support. `open source` `self-hosted`
- [Open WebUI](https://openwebui.com) - Self-hosted web chat interface for Ollama and OpenAI-compatible APIs with RAG, tools and multi-user management. `self-hosted`
- [Stable Diffusion web UI (AUTOMATIC1111)](https://github.com/AUTOMATIC1111/stable-diffusion-webui) - Browser interface for running Stable Diffusion locally, with text-to-image, image-to-image, inpainting and an extension ecosystem. `open source` `self-hosted`

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Image Generation & Editing

<img src="assets/icons/image.svg" width="28" height="28" align="absmiddle" alt=""> *Text-to-image models, photo editors and prompting references.*

**In this section:** [Image generators](#image-generators) · [Photo editing & enhancement](#photo-editing--enhancement) · [Avatars, headshots & portraits](#avatars-headshots--portraits) · [Prompting resources](#prompting-resources) · [Specialized image tools](#specialized-image-tools)

### Image generators

- [Adobe Firefly](https://firefly.adobe.com) - Adobe's generative image, video and audio app, also built into Photoshop and other Creative Cloud tools.
- [Artbreeder](https://artbreeder.com) - Creates and remixes portraits, characters and landscapes by blending images and adjusting visual traits collaboratively.
- [Bing Image Creator](https://www.bing.com/images/create) - Microsoft's image generator in Bing and Copilot, offering a choice of Microsoft and OpenAI image models.
- [Civitai](https://civitai.com) - Community hub for sharing and downloading open image and video model checkpoints, LoRAs and example prompts, with on-site generation.
- [Deep Dream Generator](https://deepdreamgenerator.com) - Online generator and community for creating images with text-to-image models and the original DeepDream style effects.
- [DeepAI](https://deepai.org) - Provides browser-based image generation, editing and chat tools along with simple APIs for developers.
- [FLUX](https://bfl.ai) - Image generation and editing model family from Black Forest Labs, with hosted API models and open-weight variants.
- [GPT Image](https://developers.openai.com/api/docs/models) - OpenAI image generation and editing models available in ChatGPT and through the API.
- [Grok Imagine](https://docs.grok.com/docs/models) - SpaceXAI's image and video generation models, available in Grok and through the Grok API.
- [Hotpot.ai](https://hotpot.ai) - Collection of tools for art generation, photo restoration, background removal and marketing graphics.
- [Ideogram](https://ideogram.ai) - Image generator known for rendering legible text and typography inside generated images.
- [Illustro](https://illustro.app) - Generates and edits illustrations in flat, line-art, storybook and 3D styles, with SVG recoloring and animation tools.
- [Krea](https://www.krea.ai) - Creative suite for real-time image generation, upscaling and video using its own and third-party models.
- [Leonardo.Ai](https://leonardo.ai) - Image and video generation platform with model selection, style controls and an API, owned by Canva.
- [Magnific (formerly Freepik)](https://www.magnific.com) - Creative platform combining a stock library with image, video and upscaling tools from many AI models.
- [Midjourney](https://midjourney.com) - Generates stylized, detailed images from text prompts through a web app and Discord.
- [Nano Banana (Gemini image models)](https://gemini.google/overview/image-generation/) - Google's image generation and editing models, available in the Gemini app and Gemini API.
- [NeuralBlender](https://neuralblender.com) - Generates images from text prompts in the browser.
- [NightCafe](https://creator.nightcafe.studio) - Generates art with a choice of image models and hosts community challenges and galleries.
- [Pixray](https://github.com/pixray/pixray) - Open-source text-to-image system from the VQGAN+CLIP era that runs from the command line, Python or Docker. `open source` `self-hosted`
- [Playform](https://playform.io) - AI art studio from Artrendex that lets artists train and use generative models on their own images without coding.
- [Raphael AI](https://raphael.app) - Browser-based text-to-image generator with editing tools such as upscaling, background removal and style transfer.
- [Recraft](https://www.recraft.ai) - Design-oriented image generator that produces raster and editable vector (SVG) graphics with consistent styles.
- [Seedream](https://seed.bytedance.com/en/seedream5_5) - ByteDance's model line for generating and editing images from text prompts.
- [Stable Diffusion (Stability AI)](https://stability.ai) - Open-weight text-to-image model family from Stability AI that can run locally or through hosted services.
- [WOMBO Dream](https://www.wombo.art) - Mobile and web app that turns text prompts into artwork in selectable styles.

### Photo editing & enhancement

- [AI Gahaku](https://ai-art.tokyo/en) - Turns portrait photos into paintings in the styles of classical and modern masters.
- [AirBrush](https://airbrush.com) - Portrait retouching app for mobile and desktop with skin smoothing, reshaping and background tools.
- [BeFunky](https://www.befunky.com) - Online photo editor, collage maker and graphic design tool with automatic enhancement and background removal.
- [Bigjpg](https://bigjpg.com) - Online upscaler that enlarges images, particularly anime-style artwork and illustrations, using neural networks.
- [Claid.ai](https://claid.ai) - Product-photo enhancement, background generation and upscaling for e-commerce, available as an app and an API.
- [Clipdrop](https://clipdrop.co) - Set of image tools for background removal, relighting, upscaling, cleanup and generation, owned by Jasper.
- [Deep Angel](https://deepangel.media.mit.edu) - MIT Media Lab art and research project that detects and erases objects from photos to illustrate media manipulation.
- [Deep Art Effects](https://www.deeparteffects.com) - Applies artistic style-transfer filters to photos, available as mobile and desktop apps.
- [Deep Image](https://deep-image.ai) - Online and API service for upscaling, denoising and enhancing photos in bulk.
- [FaceApp](https://www.faceapp.com) - Mobile app for editing portraits with face filters, retouching and age or hairstyle changes.
- [Fotor AI Photo Editor](https://www.fotor.com) - Online photo editor and design tool with one-tap enhancement, background removal and image generation.
- [Igly](https://igly.ai) - Image editor for background removal and replacement, upscaling, restoration, inpainting and product photos.
- [ImageUpscaler](https://imageupscaler.com) - Online toolkit for upscaling, deblurring and retouching images.
- [Lensa](https://prisma-ai.com/lensa) - Mobile photo editor from Prisma Labs for portrait retouching, background replacement and generated avatars.
- [Let's Enhance](https://letsenhance.io) - Online image upscaler that increases resolution and fixes compression artifacts for print and product photos.
- [Meitu](https://www.meitu.com) - Photo and video editing app known for portrait beautification, filters and generative effects.
- [Neural Love](https://neural.love) - Online tools for image generation and for enhancing and restoring photos and video.
- [Palette.fm](https://palette.fm) - Colorizes black-and-white photographs, with color styles that can be steered by text prompts.
- [PhotoAI](https://photoai.app) - Web app offering assorted automated photo editing tasks.
- [PhotoDirector](https://www.cyberlink.com/products/photodirector-photo-editing-software-365/overview_en_US.html) - CyberLink photo editor with layer editing, object removal, sky replacement and generative style effects.
- [Photoleap by Lightricks](https://www.lightricks.com/photoleap) - Lightricks mobile photo editor with generative image tools, background replacement and effects.
- [PhotoRefiner](https://photorefiner.com) - Web tool for automatic photo quality enhancement.
- [PhotoRestore.ai](https://photorestore.ai) - Restores old or damaged photos by repairing scratches and fading and colorizing black-and-white images.
- [Photoroom](https://www.photoroom.com) - Photo editor for product images that removes backgrounds and generates new scenes for sellers and marketers.
- [Picsart](https://picsart.com) - Photo and video editor with collage, drawing and generative tools for social content.
- [Pixlr](https://pixlr.com) - Browser-based photo editor and design suite with generative fill, background removal and image generation.
- [Prisma](https://prisma-ai.com) - Turns photos into artworks using AI filters.
- [Remini](https://www.remini.ai) - Mobile and web app that restores and sharpens old, blurry or low-resolution photos and videos.
- [Remove.bg](https://www.remove.bg) - Removes image backgrounds automatically, with an API and plugins for design tools.
- [Snapseed](https://play.google.com/store/apps/details?id=com.niksoftware.snapseed) - Google's mobile photo editor with selective adjustments, healing and filter tools.
- [Topaz Labs](https://www.topazlabs.com) - Desktop and cloud software for upscaling, denoising and sharpening photos and video.
- [TouchRetouch](https://www.adva-soft.com/touchretouch/) - Mobile app for removing unwanted objects, lines and blemishes from photos.
- [VSCO](https://www.vsco.co) - Photography app and community with film-style presets and editing tools for photos and video.
- [Waifu2x](https://waifu2x.udp.jp) - Online demo of the waifu2x upscaler for enlarging and denoising anime-style art and photos.
- [YouCam Makeup](https://www.perfectcorp.com/consumer/apps/ymk) - Virtual makeup and selfie retouching app with real-time try-on of beauty looks.

### Avatars, headshots & portraits

- [Generated Photos](https://generated.photos) - Library and generator of synthetic human faces and full-body images for design, testing and research.
- [MyPicNow](https://www.mypicnow.com) - Generates professional-style headshots from a user's own photos.

### Prompting resources

- [AI Art ES](https://aiartes.com/reference) - Reference pages of AI art styles and example outputs for prompt writing.
- [AI Teapot](https://rexwang8.github.io/resource/ai/teapot) - Personal reference page of AI image-generation resources.
- [BLIP](https://github.com/salesforce/BLIP) - Salesforce image-captioning and visual question answering model, often used to turn images into prompt text. `open source`
- [CLIP Interrogator](https://github.com/pharmapsychotic/clip-interrogator) - Generates a text prompt describing an image by combining CLIP and BLIP, for reuse in image generators. `open source`
- [Clip Retrieval](https://github.com/rom1504/clip-retrieval) - Toolkit for building CLIP embedding indexes and searching large image-text datasets by text or image. `open source`
- [The DALL·E 2 Prompt Book](https://pitch.com/v/DALL-E-prompt-book-v1-tmd33y) - Illustrated guide by Guy Parsons to style, lighting and composition terms for image prompts.
- [Generrated](https://generrated.com) - Visual grid comparing how DALL-E 2 renders different prompt styles and modifiers.
- [Midjourney Sref](https://sref-midjourney.com) - Collection of Midjourney style-reference (sref) codes with previews.
- [MidJourney Styles and Keywords Reference](https://github.com/willwulfken/MidJourney-Styles-and-Keywords) - GitHub reference of Midjourney styles, keywords and parameters with comparison images.
- [Midjourney Tips on Reddit](https://www.reddit.com/r/midjourney/comments/x5f3f4) - Reddit post with additional Midjourney tips.
- [Midlibrary](https://midlibrary.io) - Catalog of Midjourney styles and style-reference codes with sample images and guides.
- [Noonshot for Midjourney](https://app.noonshot.com/midjourney) - Form-based builder for assembling Midjourney prompts from styles, lighting and parameters.
- [Pro Prompting Tips on Reddit](https://www.reddit.com/r/midjourney/comments/vc9qhx/pro_prompting_tips/) - Reddit thread collecting Midjourney prompting tips from the community.
- [WikiArt: Paintings by Style](https://www.wikiart.org/en/paintings-by-style) - Visual encyclopedia of art movements and styles, useful for naming styles in image prompts.

### Specialized image tools

- [Breeze.ai](https://breeze.ai) - Generates product photos and ad creatives for e-commerce brands and marketers.
- [Deep Nostalgia](https://www.myheritage.com/deep-nostalgia) - MyHeritage feature that animates faces in old family photos.
- [FontVibe](https://fontvibe.ai) - Text effect generator that renders styled lettering as high-resolution PNG images with optional transparent backgrounds.
- [GANPaint Studio](https://ganpaint.io) - MIT-IBM research demo for adding or removing objects such as trees and doors in photos by editing GAN neurons.
- [Pixel Snapper](https://www.spritefusion.com/pixel-snapper) - Snaps AI-generated pixel art to a clean pixel grid and a fixed color palette, in the browser or with a Rust CLI. `open source`
- [Punch Needle Generator](https://www.punchneedle.co.il/en) - Generates punch needle embroidery patterns with color-coded yarn maps from text prompts or uploaded images.
- [Scribble Diffusion](https://scribblediffusion.com) - Open-source demo from Replicate that turns a rough sketch and a text prompt into a finished image. `open source`
- [This Person Does Not Exist](https://thispersondoesnotexist.com) - Displays a new photorealistic face of a non-existent person on each page load, generated with StyleGAN.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Video Generation & Editing

<img src="assets/icons/video.svg" width="28" height="28" align="absmiddle" alt=""> *Generative video models, avatar presenters and AI-assisted editors.*

**In this section:** [Video generators](#video-generators) · [Avatars & presenters](#avatars--presenters) · [Editing & repurposing](#editing--repurposing) · [Video utilities](#video-utilities)

### Video generators

Most of these models can also be used through an API on hosts such as fal and Replicate, listed under [Inference platforms & model hubs](#inference-platforms--model-hubs). To compare them, see the video leaderboards under [Benchmarks & leaderboards](#benchmarks--leaderboards).

- [Animaker](https://www.animaker.com/ai-video-maker) - Browser-based animation and video maker with AI generation of scripts, voiceovers and animated scenes.
- [Artlist AI](https://artlist.io/ai) - Generates images, video, music and voiceovers in one workspace, with a studio for keeping characters and scenes consistent across shots.
- [Dreamina](https://dreamina.capcut.com) - ByteDance's creative app for generating video and images with its Seedance and Seedream models.
- [Fliki](https://fliki.ai) - Turns scripts, blog posts and slides into narrated videos using AI voices and stock or generated media.
- [Gemini Omni](https://gemini.google/overview/video-generation/) - Google's video generation and conversational video editing model, available in the Gemini app and Gemini API.
- [Google Flow (Veo)](https://labs.google/fx/tools/flow) - Google's filmmaking tool built on its Veo video models, with scene building, extension and editing controls.
- [Hailuo AI](https://hailuoai.video) - MiniMax's consumer video generator for text-to-video and image-to-video clips.
- [HeyVid](https://heyvid.ai) - Generates videos and images from prompts in one web app.
- [Higgsfield](https://higgsfield.ai) - Video creation platform that wraps many third-party video and image models with camera-motion and effects presets.
- [invideo AI](https://invideo.io) - Generates edited videos with script, footage, voiceover and subtitles from a text prompt, with a browser editor for changes.
- [Kling AI](https://klingai.com) - Kuaishou's text- and image-to-video generator with native audio and multi-shot generation.
- [LTX](https://ltx.io) - Lightricks' open-weight audio-video generation models and the LTX Studio web app built on them.
- [Luma Dream Machine](https://lumalabs.ai/dream-machine) - Luma AI's app for generating and modifying video and images with its Ray model family.
- [Magic Hour](https://magichour.ai) - Browser-based platform for text-to-video, image-to-video, lip sync, face swap and video editing.
- [MaxVideoAI](https://maxvideoai.com) - Hub for generating video through several third-party video models from one interface.
- [Pika](https://pika.art) - Video generation platform for creating and editing short clips and effects from text, images and existing video.
- [PixVerse](https://pixverse.ai) - Video generation app and model family for text- and image-to-video clips, with web, mobile and API access.
- [Runway](https://runwayml.com) - Generative video platform with text- and image-to-video models and editing tools for filmmakers and creators.
- [Seedance](https://seed.bytedance.com/en/models) - ByteDance's model line for generating video from text prompts and reference images.
- [ShortsKit.ai](https://shortskit.ai) - Generates short-form vertical videos for social platforms.
- [VideoGen](https://videogen.io) - Turns prompts, scripts and articles into edited videos with voiceover, subtitles and b-roll.
- [Vidu](https://www.vidu.com) - ShengShu's video generator for text-, image- and reference-to-video clips with native audio, with an API.
- [Wan](https://wan.video) - Alibaba's video generation model family; earlier versions were released as open weights.

### Avatars & presenters

- [D-ID](https://www.d-id.com) - Creates talking-avatar videos and interactive agents from a photo and a script or audio.
- [Elai](https://elai.io) - Generates training and explainer videos with AI avatars and voices from text; part of Panopto.
- [Hedra](https://www.hedra.com) - Generates expressive talking and singing character videos from an image and audio or text.
- [HeyGen](https://www.heygen.com) - Generates videos with AI avatars and voices, including translation and lip-sync of existing footage.
- [Synthesia](https://www.synthesia.io) - Creates presenter-led videos from scripts using AI avatars and voices in many languages, aimed at training and business communication.
- [Tagshop AI](https://tagshop.ai) - Generates UGC-style video ads and talking-avatar videos from a script or product link.
- [UGCFast](https://ugcfast.ai) - Generates user-generated-content-style video ads with AI actors in multiple languages.

### Editing & repurposing

- [CapCut](https://www.capcut.com) - Video editor for mobile, desktop and web with auto-captions, templates and built-in generative tools.
- [Captions](https://www.captions.ai) - Mobile and web video app for talking-head content with auto-captions, editing and generated presenters.
- [ClipSpeedAI](https://clipspeed.ai) - Finds highlight moments in long videos and exports them as short clips for streamers and creators.
- [DaVinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve/) - Professional video editing, color grading and audio suite with machine-learning masking, transcription and upscaling.
- [Descript](https://www.descript.com) - Edits video and podcasts by editing the transcript, with transcription, filler-word removal and voice tools.
- [FlexClip](https://www.flexclip.com) - Online video maker with templates plus AI text-to-video, script, subtitle and voiceover tools.
- [Flixier](https://flixier.com) - Browser-based video editor with automatic subtitles, translation and enhancement tools.
- [Kapwing](https://www.kapwing.com) - Browser-based collaborative video editor with AI subtitles, translation, clipping and generation features.
- [Lumen5](https://lumen5.com) - Converts blog posts and other text into branded marketing videos with automated scene and media selection.
- [OpenShorts](https://www.openshorts.app) - Clip generator that cuts long videos into vertical shorts with moment detection, face tracking, subtitles and dubbing. `open source` `self-hosted`
- [OpusClip](https://www.opus.pro) - Cuts long videos into captioned short clips for social platforms.
- [Orkas VideoStudio](https://github.com/Orkas-AI/Orkas-VideoStudio) - Local-first CLI and MCP toolkit that lets coding agents compose, edit and generate videos from plan.json timelines. `open source` `self-hosted`
- [Pictory](https://pictory.ai) - Turns scripts, articles and long recordings into short captioned videos using stock footage and AI voiceover.
- [Promo.com](https://promo.com) - Online maker for marketing and social video ads using templates, stock footage and AI-assisted creation.
- [RendrFX](https://www.rendrfx.com) - Template-based online video maker for small businesses.
- [Repurpose.io](https://repurpose.io) - Automatically reformats and republishes videos, livestreams and podcasts across social platforms.
- [Riverside](https://riverside.com) - Remote recording studio for podcasts and video with transcription, text-based editing and automatic clip creation.
- [VEED](https://www.veed.io) - Online video editor with automatic subtitles, translation, avatars and screen recording.
- [Videobolt](https://www.videobolt.net) - Template-based online maker for intros, music visualizers and promo videos.
- [Vimeo Create](https://vimeo.com/create) - Vimeo's template-based video maker for social and marketing clips.
- [Wave.video](https://wave.video) - Video marketing platform combining an online editor, live streaming, hosting and AI text-to-video tools.
- [Wisecut](https://www.wisecutvideo.com) - Automatically cuts silences, adds subtitles and balances background music in talking-head videos.

### Video utilities

- [AVCLabs Video Enhancer AI](https://www.avclabs.com/video-enhancer-ai) - Desktop software that upscales, denoises and restores low-resolution video footage.
- [Deep-Live-Cam](https://github.com/hacksider/Deep-Live-Cam) - Open-source tool for real-time face swapping on a webcam feed or video using a single reference image. `open source` `self-hosted`
- [TubePrompter](https://tubeprompter.com) - Converts existing online videos into text prompts for video and image generators.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Audio, Music & Voice

<img src="assets/icons/audio.svg" width="28" height="28" align="absmiddle" alt=""> *Music generation, speech synthesis, transcription and audio post-production.*

**In this section:** [Music generation](#music-generation) · [Voice & text-to-speech](#voice--text-to-speech) · [Transcription & dictation](#transcription--dictation) · [Audio editing & mastering](#audio-editing--mastering)

### Music generation

- [AceTagGen](https://acetaggen.com) - Prompt builder for Suno that assembles style tags for mood, genre, instruments and effects within the length limit.
- [AIVA](https://www.aiva.ai) - Composes instrumental music in many styles for soundtracks, games and videos, with editable output.
- [Amadeus Code](https://www.amadeuscode.com) - Songwriting assistant app that generates melody and chord ideas for composers.
- [Boomy](https://boomy.com) - Lets users create songs with generative models and release them to streaming platforms.
- [Boppy](https://boppy.me) - Generates full songs with lyrics from a text description in any genre.
- [Bronze](https://bronze.ai) - Audio format and toolset that lets artists release music as generative models that play differently on each listen.
- [Dadabots](https://dadabots.com) - Research duo that trains neural networks on raw audio and runs nonstop generative music livestreams.
- [Ecrett Music](https://ecrettmusic.com) - Generates royalty-free background music for videos by choosing scene, mood and genre.
- [Endel](https://endel.io) - Generates personalized soundscapes for focus, relaxation and sleep that adapt to time of day and activity.
- [Google Flow Music](https://flowmusic.app) - Google Labs music creation tool, formerly Riffusion and ProducerAI, that generates and edits songs through a chat-style interface.
- [Google Magenta](https://magenta.tensorflow.org) - Google research project releasing open-source music and audio models, tools and plugins, including Magenta RealTime. `open source`
- [HookGenius](https://hookgenius.app) - Generates lyrics, song structures and style prompts intended for use with Suno.
- [Loudly](https://loudly.com) - Music platform that generates customizable royalty-free tracks from text or parameters for creators and developers.
- [Lyria](https://deepmind.google/models/lyria/) - Google DeepMind's music generation models for creating tracks and clips from text prompts.
- [Mubert](https://mubert.com) - Generates royalty-free background music streams and tracks for creators, apps and brands.
- [NSynth Super](https://nsynthsuper.withgoogle.com) - Google's open-source hardware synthesizer experiment that blends instrument sounds using the NSynth neural network. `open source`
- [Soundful](https://www.soundful.com) - Generates royalty-free tracks from genre templates for creators and producers, with stem downloads.
- [Soundraw](https://soundraw.io) - Generates royalty-free music that creators can customize by mood, genre, length and instruments.
- [Stable Audio](https://stableaudio.com) - Stability AI's music and sound-effect generation models, with open-weight variants and a hosted app.
- [Suno](https://suno.com) - Generates complete songs with vocals, lyrics and instrumentation from text prompts.
- [Udio](https://www.udio.com) - Generates songs with vocals and instrumentation from text prompts and lets users extend and remix tracks.
- [WaveAI](https://www.wave-ai.net) - Maker of LyricStudio and MelodyStudio, songwriting assistants that suggest lyrics, melodies and chords.

### Voice & text-to-speech

- [Acapela Group](https://www.acapela-group.com) - Provides text-to-speech voices and personal voice banking for assistive, transport and embedded uses.
- [Balabolka](https://www.cross-plus-a.com/balabolka.htm) - Windows text-to-speech program that reads documents aloud and saves audio files using installed system voices.
- [Cartesia](https://cartesia.ai) - Low-latency text-to-speech and voice API for building real-time voice agents.
- [CereProc](https://www.cereproc.com) - Develops text-to-speech voices with regional accents and custom voice creation for products and accessibility.
- [ElevenLabs](https://elevenlabs.io) - Speech synthesis platform for text-to-speech, voice cloning, dubbing and conversational voice agents, with an API.
- [Hume AI](https://www.hume.ai) - Expressive speech models and a speech-to-speech voice interface for building emotionally responsive voice apps.
- [iSpeech](https://www.ispeech.org) - Text-to-speech and speech recognition APIs, SDKs and online tools for developers.
- [Lokutor](https://lokutor.com) - Voice AI platform combining speech-to-text, LLM and text-to-speech for building voice agents, with REST and WebSocket APIs.
- [LOVO AI](https://www.lovo.ai) - Voiceover generator with a large voice library, voice cloning and a built-in video editor called Genny.
- [Modulate](https://modulate.ai) - Voice intelligence company whose ToxMod product detects toxic behavior in game and platform voice chat for moderators.
- [Murf AI](https://murf.ai) - Text-to-speech studio with a library of voices for voiceovers, plus voice cloning, dubbing and an API.
- [NaturalReader](https://www.naturalreaders.com) - Text-to-speech reader for documents, web pages and ebooks, with apps and a browser extension.
- [ReadSpeaker](https://www.readspeaker.com) - Text-to-speech for websites, learning platforms and embedded devices, with custom voice development.
- [Resemble AI](https://www.resemble.ai) - Voice cloning and speech synthesis platform with real-time voice conversion and deepfake audio detection.
- [Speechify](https://www.speechify.com) - Reads documents, web pages and books aloud with natural-sounding voices across mobile, desktop and browser.
- [Voice Dream](https://www.voicedream.com) - Mobile and Mac reading app that speaks documents, ebooks and web articles aloud with adjustable voices.
- [WellSaid](https://wellsaidlabs.com) - Text-to-speech studio and API with licensed voice-actor voices for training, marketing and product audio.

### Transcription & dictation

- [AI Dictation](https://aidictation.com) - Voice-to-text app for macOS, Windows, iOS and Android with offline recognition on supported devices and optional cloud cleanup.
- [Cue](https://heycue.io) - Desktop voice app for macOS and Windows with push-to-talk dictation and meeting transcription, polishing text with a local model.
- [Deepgram](https://deepgram.com) - Speech-to-text, text-to-speech and voice-agent APIs for developers.
- [EKHOS AI](https://ekhos.ai) - Transcribes audio and video files and live recordings, with a built-in proofreading editor.
- [Nuance](https://www.nuance.com) - Microsoft-owned speech recognition company behind Dragon dictation and clinical documentation software.
- [OpenQuack](https://github.com/larryxiao/openquack) - On-device voice dictation app for macOS that transcribes speech and pastes the text at the cursor.
- [RambleFix](https://ramblefix.com) - Turns spoken voice notes into cleaned-up, structured written text and summaries.
- [Rev.ai](https://www.rev.ai) - Speech-to-text API for transcribing recorded and streaming audio, from the Rev transcription service.
- [Speak AI](https://speakai.co) - Transcribes audio and video, analyzes the transcripts and scores calls against custom rubrics.
- [Superwhisper](https://superwhisper.com) - Mac dictation app that transcribes speech with local or cloud models and custom modes.
- [Vocova](https://vocova.app) - Transcription service with speaker diarization, many supported languages and bilingual export.
- [VoiceIn](https://dictanote.co/voicein/) - Chrome extension for dictating text by voice into any web text field.
- [Whisper](https://github.com/openai/whisper) - Open-source speech recognition model for multilingual transcription and translation that runs locally. `open source` `self-hosted`
- [Wispr Flow](https://wisprflow.ai) - System-wide voice dictation app that cleans up speech into formatted text in any application.

### Audio editing & mastering

- [Adobe Podcast](https://podcast.adobe.com) - Browser tools for recording and cleaning up spoken audio, including Enhance Speech for removing background noise and echo.
- [AI Mastering](https://aimastering.com) - Automated online audio mastering service with an API and an open-source mastering algorithm.
- [LALAL.AI](https://www.lalal.ai) - Separates vocals, instruments and noise from audio and video files.
- [LANDR](https://www.landr.com) - Automated mastering service combined with distribution, plugins, samples and collaboration tools for musicians.
- [Moises](https://moises.ai) - Practice app for musicians that separates stems, detects chords and changes pitch or tempo.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Writing & Content

<img src="assets/icons/writing.svg" width="28" height="28" align="absmiddle" alt=""> *Writing assistants, marketing copy, translation and search visibility.*

**In this section:** [Writing assistants](#writing-assistants) · [Marketing & social content](#marketing--social-content) · [Translation & localization](#translation--localization) · [SEO & AI visibility](#seo--ai-visibility)

### Writing assistants

- [Free Tegami Tools JP](https://free-tegami-tools.jp) - Japanese-language AI writing tools for ceremonial and business correspondence such as speeches, greetings and letters.
- [Grammarly](https://www.grammarly.com) - Checks grammar, clarity and tone and offers rewriting suggestions across browsers, documents and email.
- [Jenni AI](https://jenni.ai) - Writing assistant for academic work with autocomplete, source-based citations and reference formatting.
- [LogicBalls](https://logicballs.com) - Collection of template-based AI writing tools for marketing, business and everyday content.
- [Phrasly](https://phrasly.ai) - Rewrites AI-generated text to read more naturally and includes an AI-content detector.
- [QuillBot](https://quillbot.com) - Paraphrasing, grammar checking and summarizing tools for students and writers.
- [Scribens](https://www.scribens.com) - Grammar and spelling checker for English and French with browser and office integrations.
- [TextCraft](https://github.com/suncloudsmoon/TextCraft) - Open-source Microsoft Word add-in that adds text generation, proofreading and rewriting inside the editor. `open source`
- [unslop](https://github.com/MohamedAbdallah-14/unslop) - Command-line tool that strips common AI writing patterns from text while leaving code blocks and URLs unchanged. `open source`

### Marketing & social content

- [Copy.ai](https://www.copy.ai) - Go-to-market workflow platform for sales and marketing content, now part of Fullcast.
- [Describely (by Copysmith)](https://describely.ai) - Generates and enriches e-commerce product descriptions, titles and metadata in bulk; successor to the Copysmith copywriting tool.
- [Jasper](https://www.jasper.ai) - Marketing-focused AI platform for generating and managing on-brand copy and campaign content.
- [Letterfork](https://letterfork.com) - Rewrites a newsletter into platform-specific social posts in the author's own writing voice.
- [SocialBu](https://socialbu.com) - Social media management platform for scheduling, publishing, monitoring and automating posts across major networks.
- [SocialStudio](https://www.socialstudio.ai) - Generates and schedules social media posts, images and flyers for businesses.
- [Typeface](https://typeface.ai) - Enterprise platform that generates and personalizes on-brand marketing text, images and video across campaigns and channels.

### Translation & localization

- [DeepL](https://www.deepl.com) - Machine translation service for text and documents, with a writing assistant and a developer API.
- [DeepTranslate](https://deeptranslate.ai) - Browser extension for bilingual web page translation, with tools for translating documents and video subtitles.
- [LocalePack](https://localepack.app) - Translates locale files for browser extensions, Next.js, i18next and vue-i18n while preserving placeholders and structure.
- [NitroTranslate](https://nitrotranslate.com) - Human translation service with an API that AI agents can order from and pay through the Machine Payments Protocol.
- [Reverso](https://www.reverso.net) - Translation tool that shows words and phrases in context, with a browser extension and language-learning features.

### SEO & AI visibility

- [AgentReady](https://agentready.site) - Scores a website's readiness for AI agents and crawlers, checking llms.txt, schema markup, bot access and related signals.
- [AI Visibility Monitor](https://github.com/WorkSmartAI-alt/ai-visibility-monitor) - Python toolkit that checks whether ChatGPT, Claude and Perplexity cite a given site, run locally with your own API keys. `open source` `self-hosted`
- [AuditZap](https://auditzap.io) - Audits a website for SEO, performance and site-health issues and generates code-level fix instructions.
- [GEOScore](https://geoscoreai.com) - Scans a website with technical checks for how well it can be read and cited by AI search engines.
- [Keyword Surfer](https://chromewebstore.google.com/detail/keyword-surfer/bafijghppfhdpldihckdcadbcobikaca) - Chrome extension from Surfer that shows search volume, related keywords and on-page data in Google results.
- [LLM Optimizer](https://llmopt.metavert.io) - Measures how ChatGPT, Claude, Gemini and Perplexity cite and recommend a brand, with scores and optimization suggestions.
- [Parse](https://parse.gl) - Tracks how a brand, its competitors and cited sources appear in ChatGPT and Google AI Overviews answers.
- [PromptEden](https://www.prompteden.com) - Monitors how AI assistants such as ChatGPT, Claude, Gemini and Perplexity describe a brand and which competitors they recommend.
- [RankingRider](https://www.rankingrider.com) - Bulk-optimizes Shopify product titles, descriptions and metadata for search using CSV import and export.
- [Serplux](https://serplux.com) - SEO platform with rank tracking, AI search visibility reports and task-specific AI agents for digital marketing.
- [Waldium](https://waldium.com) - Blog platform that generates and publishes posts structured to be cited by AI assistants, with citation tracking.
- [Writesonic](https://writesonic.com) - Content and SEO platform for drafting articles and tracking brand visibility in AI search results.

[Back to contents](#contents) · [Suggest an addition to this category](#contributing)

## Productivity & Collaboration

<img src="assets/icons/productivity.svg" width="28" height="28" align="absmiddle" alt=""> *Meetings, notes, documents, presentations and everyday work tools.*

**In this section:** [Meetings & notes](#meetings--notes) · [Presentations & documents](#presentations--documents) · [Tasks & knowledge](#tasks--knowledge) · [Email & communication](#email--communication) · [Browser extensions](#browser-extensions) · [Everyday utilities](#everyday-utilities)

### Meetings & notes

- [Convo](https://www.itsconvo.com) - Meeting assistant that listens live, suggests responses during calls and automates follow-up tasks.
- [Fathom](https://fathom.video) - Meeting assistant that records, transcribes, highlights and summarizes calls.
- [Fireflies.ai](https://fireflies.ai) - Meeting assistant that joins calls to record, transcribe and summarize them, with searchable transcripts.
- [Granola](https://www.granola.ai) - Notepad that captures meeting audio on your device, without a bot joining, and expands your notes.
- [Krisp](https://krisp.ai) - Removes background noise on calls and adds meeting transcription and notes without a bot.
- [Otter.ai](https://otter.ai) - Meeting assistant that records, transcribes and summarizes conversations in real time.
- [tl;dv](https://tldv.io) - Records and transcribes meetings in many languages and produces summaries for sales and product teams.

### Presentations & documents

- [AnySlide](https://anyslide.app) - Generates slide decks as editable HTML slides or fully rendered images, with support for Chinese, Japanese and Korean text.
- [Beautiful.ai](https://www.beautiful.ai) - Presentation software that applies design rules automatically and generates slide drafts from prompts.
- [Gamma](https://gamma.app) - Generates presentations, documents and simple websites from a prompt or outline.
- [Instafill.ai](https://instafill.ai) - Tool that fills out PDF forms automatically from information you provide or upload.
- [Microsoft 365 Copilot](https://www.microsoft.com/en-us/microsoft-365-copilot) - Copilot for work accounts, grounded in an organization's Microsoft 365 content and built into Word, Excel, Outlook and Teams.
- [Plus AI](https://plusai.com) - Add-on that generates and edits presentations inside Google Slides and PowerPoint.

### Tasks & knowledge

- [MindMap AI](https://mindmapai.app) - Turns text, documents and research into structured mind maps for planning and organizing ideas.
- [monday.com](https://monday.com) - Work management platform for planning and tracking projects, with built-in AI features for automation and summaries.
- [Notion AI](https://www.notion.com/product/ai) - Assistant built into Notion for writing, summarizing, searching and answering questions across a workspace.
- [Remio](https://remio.ai) - Local-first knowledge base that indexes files, notes, web pages, recordings and messages for semantic search and AI answers.
- [Scribe](https://scribe.com) - Records on-screen workflows and turns them into step-by-step guides, SOPs and training documents.
- [Taskade](https://www.taskade.com) - Collaborative workspace for tasks, notes and mind maps with built-in AI agents and workflow automations.
- [Todoist](https://todoist.com) - Task manager with an optional AI assistant for breaking down, rewording and capturing tasks.
- [UnSoloMind](https://unsolomind.com) - Assistant that answers questions from your own knowledge base.

### Email & communication

- [Ano.chat](https://ano.chat) - Team chat app that runs Claude Code sessions inside channels and threads with shared context.
- [Superhuman Mail](https://superhuman.com) - Keyboard-driven email client with drafting, summarizing and triage assistance.

### Browser extensions

- [MemoryPlugin](https://www.memoryplugin.com) - Shares long-term memory across ChatGPT, Claude, Gemini and other AI tools through a browser extension and MCP server.

### Everyday utilities

- [CustomPod](https://custompod.io) - Creates a personalized daily audio briefing