<div align="center">

# 🖼️ Awesome Image Generation

**Open-source image generation, editing and training tools.**

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re) ![tools](https://img.shields.io/badge/tools-30-blue) ![license](https://img.shields.io/badge/data-CC0--1.0-lightgrey) ![updated](https://img.shields.io/badge/updated-2026--12--28-green) [![awesome-hub-gh](https://img.shields.io/badge/family-awesome--hub--gh-purple)](https://github.com/romanticamaj/awesome-hub-gh)

[繁體中文](README.zh-TW.md)

</div>

A **task-indexed, machine-readable** map of open-source tools. Every entry is verified against its source, carries license and agent-readiness facts, and is refreshed weekly from the GitHub API. Data: [`data/tools.json`](data/tools.json).

> Part of **[awesome-hub-gh](https://github.com/romanticamaj/awesome-hub-gh)** — the family of awesome lists curated by Gary Hsieh ([@romanticamaj](https://github.com/romanticamaj)), one shared schema and review process: 🎬 [Video & Animation](https://github.com/romanticamaj/awesome-video-toolkit) · 🌀 [UI Motion & Design Skills](https://github.com/romanticamaj/awesome-ui-motion-skills) · 🎵 [Music Generation](https://github.com/romanticamaj/awesome-music-gen-toolkit) · 🎙️ [Voice / TTS / Audio control](https://github.com/romanticamaj/awesome-voice-toolkit) · 🤖 [AI Agents & Agent Infra](https://github.com/romanticamaj/awesome-agent-toolkit) · 🎛️ [Audio Dev & DAW](https://github.com/romanticamaj/awesome-audio-dev-toolkit)

## Contents

- [I want to…](#want)
- [Tools by task](#by-task)
  - [Image](#task-image)
  - [Generation workflow / node graph](#task-gen-workflow)
  - [Upscale / restore](#task-fx-upscale)
  - [Background removal](#task-fx-matting)
- [By pipeline stage](#by-stage)
- [Watch & deprecated](#watch)
- [Legend](#legend)
- [For AI agents](#agents)
- [Contributing](#contributing)

<a id="want"></a>
## I want to…

- **Image** — [Generation UIs / apps](#task-image-ui) (6) · [Image generation models & libraries](#task-image-gen) (12) · [Control / conditioning (pose](#task-image-control) (2) · [Instruction / inpaint editing](#task-image-edit) (8) · [LoRA / fine-tuning](#task-image-train) (2)
- **Generation workflow / node graph** — [Generation workflow / node graph](#task-gen-workflow) (3)
- **Upscale / restore** — [Upscale / restore](#task-fx-upscale) (2)
- **Background removal** — [Background removal](#task-fx-matting) (2)

<a id="by-task"></a>
## Tools by task

<a id="task-image"></a>
### Image

<a id="task-image-ui"></a>
#### Generation UIs / apps

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Stable Diffusion WebUI (A1111)](https://github.com/AUTOMATIC1111/stable-diffusion-webui) 🏠 | app | 165.5k | 🟡 | 📚 | The classic Gradio web UI for Stable Diffusion with a large extension ecosystem |
| [Fooocus](https://github.com/lllyasviel/Fooocus) 🏠 👀 | app | 54.2k | 🟡 | — | Prompt-focused offline image generator (SDXL), minimal setup |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) 🏠 | app | 29.5k | 🟢 | — | Professional creative engine for Stable Diffusion / FLUX with canvas and node workflows |
| [satori](https://github.com/vercel/satori) | library | 14.3k | 🟡 | 🤖 | Enlightened library to convert HTML and CSS to SVG |
| [Stable Diffusion WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) 🏠 👀 | app | 13.2k | 🟡 | — | A1111-based UI optimized for speed and memory, with newer model support |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) 🏠 | app | 4.9k | 🟢 | — | Modular AI image/video generation web UI with a ComfyUI backend |

<a id="task-image-gen"></a>
#### Image generation models & libraries

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | app | 153.5k | 🟡 | 📚 | Modular node-graph GUI, API and backend for diffusion models (image & video) |
| [🤗 Diffusers](https://github.com/huggingface/diffusers) 🏠 | library | 35.2k | 🟢 | 📚🧩 | State-of-the-art diffusion pipelines for image, video and audio in PyTorch |
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) 🏠 👀 | model | 27.4k | 🟢 | 📚 | Stability AI's reference code for SDXL, SD-Turbo and Stable Video Diffusion |
| [FLUX.1 (reference inference)](https://github.com/black-forest-labs/flux) 🏠 👀 | model | 26.1k | 🟢 | ⌨️📚 | Official minimal inference repo for Black Forest Labs' FLUX.1 models |
| [awesome-nano-banana-pro-prompts](https://github.com/YouMind-OpenLab/awesome-nano-banana-pro-prompts) | style pack | 14.2k | ⚪ | — | 🍌 World's largest Nano Banana Pro prompt library — 10,000+ curated prompts with preview images, 16 languages. Google Gemini AI image generation. Free & open source. |
| [ian-xiaohei-illustrations](https://github.com/helloianneo/ian-xiaohei-illustrations) | skill | 13.7k | 🟢 | 📚 | 中文小黑怪诞正文配图生成 Skill | 16:9 白底手绘 | 少量红橙蓝批注 | Codex Skill |
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) 🏠 | model | 8.6k | 🟢 | 📚 | Qwen image foundation model — strong text rendering and image editing |
| [SenseNova-U1](https://github.com/OpenSenseNova/SenseNova-U1) | model | 7.2k | 🟢 | 📚 | Unified 8B multimodal image understanding and generation model (SenseNova-U1.6-8B-MoT) with self-correction for text rendering and native ComfyUI support. |
| [GPT-Image2-Skill](https://github.com/wuyoscar/GPT-Image2-Skill) | skill | 6.4k | 🟢 | 🤖 | GPT Image 2/2.5/2.6 prompt gallery, image prompt library, agentic skill, and CLI for OpenAI image generation/editing |
| [MOSS-Image](https://github.com/OpenMOSS/MOSS-Image) | model | 3.4k | 🟢 | 🤖📚 | Official repository for MOSS-Image, a 5B-parameter base DiT model with high-quality text rendering, layout generation, and efficient fine-tuning. |
| [illo-skill](https://github.com/tmchow/illo-skill) | skill | 456 | 🟢 | 🤖 | illo skill — an AI agent skill that turns ideas and articles into original print-style editorial illustrations, starring a recurring mascot. 30+ characters packs, with ability to create your own. |
| [FLUX 3 Image Klein](https://github.com/black-forest-labs/flux-3-image-klein) | model | 236 | 🟢 | 📚 | Reference inference code for FLUX 3 Image Klein, the open distilled 5.6B version of FLUX 3 for text-to-image, single-image editing, and multi-image composition. |

<a id="task-image-control"></a>
#### Control / conditioning (pose

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [🤗 Diffusers](https://github.com/huggingface/diffusers) 🏠 | library | 35.2k | 🟢 | 📚🧩 | State-of-the-art diffusion pipelines for image, video and audio in PyTorch |
| [ControlNet](https://github.com/lllyasviel/ControlNet) 🏠 👀 | model | 34.2k | 🟢 | 📚 | Adds spatial conditioning (pose, depth, edges) to diffusion models |

<a id="task-image-edit"></a>
#### Instruction / inpaint editing

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [photocraft](https://github.com/storytold/photocraft) | app | 86.4k | 🟢 | — | PhotoCraft: An open-source photo editor written from scratch in pure Rust |
| [🤗 Diffusers](https://github.com/huggingface/diffusers) 🏠 | library | 35.2k | 🟢 | 📚🧩 | State-of-the-art diffusion pipelines for image, video and audio in PyTorch |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) 🏠 | app | 29.5k | 🟢 | — | Professional creative engine for Stable Diffusion / FLUX with canvas and node workflows |
| [HivisionIDPhotos](https://github.com/Zeyi-Lin/HivisionIDPhotos) | app | 22.0k | 🟢 | — | ⚡️HivisionIDPhotos: a lightweight and efficient AI ID photos tools. 一个轻量级的AI证件照制作算法。 |
| [Qwen-Image](https://github.com/QwenLM/Qwen-Image) 🏠 | model | 8.6k | 🟢 | 📚 | Qwen image foundation model — strong text rendering and image editing |
| [Unlimited-SVG](https://github.com/baidu/Unlimited-SVG) | model | 6.2k | 🟢 | ⌨️📚 | Open-source image-to-SVG multimodal model by Baidu that redraws any raster image into structured, editable SVG code. |
| [FLUX 3 Image Klein](https://github.com/black-forest-labs/flux-3-image-klein) | model | 236 | 🟢 | 📚 | Reference inference code for FLUX 3 Image Klein, the open distilled 5.6B version of FLUX 3 for text-to-image, single-image editing, and multi-image composition. |
| [openphotoagent](https://github.com/romanticamaj/openphotoagent) 🏠 | app | 1 | 🟢 | — | Open-source photo AI on your own GPU: caption, tag, classify, organize & search. MCP-ready. |

<a id="task-image-train"></a>
#### LoRA / fine-tuning

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [AI Toolkit (ostris)](https://github.com/ostris/ai-toolkit) 🏠 | CLI | 13.0k | 🟢 | ⌨️ | All-in-one training suite for diffusion models (FLUX, SDXL, video LoRA) |
| [kohya sd-scripts](https://github.com/kohya-ss/sd-scripts) 🏠 | CLI | 7.3k | 🟢 | ⌨️ | Training scripts for Stable Diffusion / FLUX LoRA and fine-tuning |

<a id="task-gen-workflow"></a>
### Generation workflow / node graph

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | app | 153.5k | 🟡 | 📚 | Modular node-graph GUI, API and backend for diffusion models (image & video) |
| [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) 🏠 | app | 4.9k | 🟢 | — | Modular AI image/video generation web UI with a ComfyUI backend |
| [Craft Flow](https://github.com/ZSeven-W/craft-flow) | app | 483 | 🟢 | 🤖🔌 | AI-native creative studio for Google Antigravity: generate images and videos with your Google Flow credits, then edit layers, SVG text and timelines locally |

<a id="task-fx-upscale"></a>
### Upscale / restore

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) 👀 | model | 38.4k | 🟢 | ⌨️📚 | Practical image/video restoration and upscaling |
| [video2x](https://github.com/k4yt3x/video2x) | app | 23.3k | 🟡 | — | A machine learning-based video super resolution and frame interpolation framework. Est. Hack the Valley II, 2018. |

<a id="task-fx-matting"></a>
### Background removal

| Tool | Kind | ⭐ | License | Agent | What it does |
|---|---|--:|:-:|:-:|---|
| [rembg](https://github.com/danielgatis/rembg) | CLI | 26.4k | 🟢 | ⌨️📚 | Removes image backgrounds (CLI, Python library, HTTP server) |
| [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) 🏠 | model | 4.6k | 🟢 | 📚 | High-resolution dichotomous segmentation — state-of-the-art background removal |

<a id="by-stage"></a>
## By pipeline stage

| Stage | Tools |
|---|---|
| Generate | [Stable Diffusion WebUI (A1111)](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · [ComfyUI](https://github.com/Comfy-Org/ComfyUI) · [Fooocus](https://github.com/lllyasviel/Fooocus) · [🤗 Diffusers](https://github.com/huggingface/diffusers) · [InvokeAI](https://github.com/invoke-ai/InvokeAI) · [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) · [FLUX.1 (reference inference)](https://github.com/black-forest-labs/flux) · [Stable Diffusion WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) · [Qwen-Image](https://github.com/QwenLM/Qwen-Image) · [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) |
| Control / condition | [ControlNet](https://github.com/lllyasviel/ControlNet) |
| Edit | [Stable Diffusion WebUI (A1111)](https://github.com/AUTOMATIC1111/stable-diffusion-webui) · [🤗 Diffusers](https://github.com/huggingface/diffusers) · [InvokeAI](https://github.com/invoke-ai/InvokeAI) · [Qwen-Image](https://github.com/QwenLM/Qwen-Image) |
| Train / fine-tune | [AI Toolkit (ostris)](https://github.com/ostris/ai-toolkit) · [kohya sd-scripts](https://github.com/kohya-ss/sd-scripts) |
| Upscale / clean | [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) · [rembg](https://github.com/danielgatis/rembg) · [BiRefNet](https://github.com/ZhengPeng7/BiRefNet) |

<a id="watch"></a>
## Watch & deprecated

| Tool | Status | Why |
|---|---|---|
| [ControlNet](https://github.com/lllyasviel/ControlNet) | 👀 watch | no push for 1037 days |
| [FLUX.1 (reference inference)](https://github.com/black-forest-labs/flux) | 👀 watch | no push for 515 days |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | 👀 watch | no push for 392 days |
| [IP-Adapter](https://github.com/tencent-ailab/IP-Adapter) | ⛔ deprecated | no push for 913 days |
| [Real-ESRGAN](https://github.com/xinntao/Real-ESRGAN) | 👀 watch | no push for 874 days |
| [Stability generative-models (SDXL / SVD)](https://github.com/Stability-AI/generative-models) | 👀 watch | no push for 377 days |
| [Stable Diffusion WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | 👀 watch | no push for 515 days |

<a id="legend"></a>
## Legend

- **Agent:** 🤖 ships agent skill(s) · 🔌 MCP server · ⌨️ CLI · 📚 library / API · 🧩 plugin manifest (Claude / Codex / Cursor)
- **License:** 🟢 permissive / public domain · 🟡 copyleft (GPL/AGPL/MPL) · 🟠 custom: source-available, model licence or mixed — read terms · ⚪ not stated · ¹ commercial use conditional
- **Status:** 👀 watch · 💤 no push in 12+ months · 🗄️ archived · ⛔ deprecated (kept for reference)
- **Curator verdict:** 🏛 official (by the tool's authors) · 🎯 differentiated · ⚖️ borderline
- 🏠 made by the list maintainer (Gary Hsieh) · ⭐ GitHub stars, refreshed weekly · 🤗 Hugging Face-hosted

<a id="agents"></a>
## For AI agents

The whole list is one JSON file — point your agent at it instead of scraping this page.

```bash
curl -sL https://raw.githubusercontent.com/romanticamaj/awesome-image-gen-toolkit/main/data/tools.json | jq '.tools[] | select(.tasks[] == "image.ui") | {name, url, install, agent_score}'
```

Schema: [`schema/v3/tools.schema.json`](https://github.com/romanticamaj/awesome-hub-gh/blob/main/schema/v3/tools.schema.json) · Every entry has `tasks`, `interfaces`, `license.class`, `agent` and `usage` fields.

<a id="contributing"></a>
## Contributing

New tool? Open a [**New tool** issue](https://github.com/romanticamaj/awesome-hub-gh/issues/new?template=new-tool.yml) in the hub repo (pick list `image`). A bot queues it and a human approves every addition and removal in the weekly review — see [GOVERNANCE.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/GOVERNANCE.md) and [CONTRIBUTING.md](https://github.com/romanticamaj/awesome-hub-gh/blob/main/CONTRIBUTING.md).

## License

List data and text: [CC0-1.0](LICENSE). Each listed project has its own license — check before use.

<sub>Generated by `scripts/generate.py` from `data/` on 2026-12-28. Do not edit by hand.</sub>
