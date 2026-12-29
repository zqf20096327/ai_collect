# Awesome Strata [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of resources, guides, and tools for Strata, the local inference engine by Niko1221.

Strata is a free, MIT-licensed engine by Niko Veit (GitHub user Niko1221) for running large mixture-of-experts models such as Qwen3.8-Flash-Next, Qwen4-35B-A3B, Hy4-Flash, and Inkling 2 Mini on consumer hardware. It keeps the most-used experts on the graphics card, holds the rest in RAM where the CPU computes them in parallel, and runs on NVIDIA, AMD, Intel, and Apple Silicon. It ships as a desktop app and a terminal app with OpenAI- and Anthropic-compatible APIs for coding tools. The first release was on September 24, 2026.

> [!WARNING]
> Download Strata only from the official repository's Releases page. Copies of the repository that offer their own installers have appeared on GitHub. Strata also includes an MCP server and setup instructions that let an AI assistant install and run software on your computer, so read the official safety page before using them.

This list is community-maintained and not affiliated with Niko Veit or the Strata project.

## Contents

- [Official Resources](#official-resources)
  - [Documentation](#documentation)
  - [Model Packs](#model-packs)
- [Guides and Tutorials](#guides-and-tutorials)
- [Benchmarks and Reviews](#benchmarks-and-reviews)
- [Deep Dives](#deep-dives)
- [Videos](#videos)
- [News and Discussion](#news-and-discussion)
- [Tools](#tools)
  - [Desktop and Web Interfaces](#desktop-and-web-interfaces)
  - [Integrations](#integrations)
  - [Deployment](#deployment)
- [Forks and Distributions](#forks-and-distributions)
- [Hardware Ports](#hardware-ports)
- [Related Engines](#related-engines)

## Official Resources

- [Strata](https://github.com/Niko1221/Strata) - The official repository with the engine, desktop app, terminal app, and documentation.
- [Releases](https://github.com/Niko1221/Strata/releases) - Installers for Windows, Linux, and macOS.
- [strata-engine on Hugging Face](https://huggingface.co/strata-engine) - The official model packs.
- [Strata paper](https://github.com/Niko1221/Strata/blob/main/docs/paper/Strata-Paper.pdf) - The technical paper on the engine's design.

### Documentation

The documentation lives in the repository's `docs` folder, with README translations in seven languages.

- [How does Strata work?](https://github.com/Niko1221/Strata/blob/main/docs/HOW_IT_WORKS.md) - How the work is split between graphics card, RAM, CPU, and SSD, and how the draft model guesses tokens.
- [Install Strata](https://github.com/Niko1221/Strata/blob/main/docs/INSTALL.md) - Installing and updating the desktop app and the terminal app.
- [Which model?](https://github.com/Niko1221/Strata/blob/main/docs/MODELS.md) - Model versions, sizes, and what fits your graphics card and RAM.
- [Which model runs on which hardware](https://github.com/Niko1221/Strata/blob/main/docs/CAPABILITIES.md) - A generated compatibility table for the current release.
- [strata launch](https://github.com/Niko1221/Strata/blob/main/docs/TERMINAL_LAUNCH.md) - One command that picks a model, tunes it, serves it, and connects coding apps.
- [Engine settings](https://github.com/Niko1221/Strata/blob/main/docs/SETTINGS.md) - Every engine setting, generated from the settings register.
- [Is Strata safe and private?](https://github.com/Niko1221/Strata/blob/main/docs/SAFETY.md) - What Strata downloads, when it uses the internet, and what stays on your PC.
- [MCP server](https://github.com/Niko1221/Strata/blob/main/docs/MCP_SERVER.md) - Letting an AI assistant install, start, stop, and check Strata.
- [Troubleshooting](https://github.com/Niko1221/Strata/blob/main/docs/TROUBLESHOOTING.md) - Fixes for failed installs, failed starts, and wrong answers, by symptom.
- [Strata on a Mac](https://github.com/Niko1221/Strata/blob/main/docs/MAC.md) - The Metal engine for Apple Silicon.
- [AMD Radeon: the HIP backend](https://github.com/Niko1221/Strata/blob/main/docs/AMD_HIP.md) - Running on Radeon cards.
- [Strata on an Intel Arc](https://github.com/Niko1221/Strata/blob/main/docs/INTEL.md) - The SYCL engine for Intel Arc.
- [Two or more GPUs](https://github.com/Niko1221/Strata/blob/main/docs/MULTI_GPU.md) - Splitting one model's layers across several cards.
- [Strata in Docker](https://github.com/Niko1221/Strata/blob/main/docs/DOCKER.md) - Running a prebuilt engine in a container.
- [Community benchmark results](https://github.com/Niko1221/Strata/blob/main/docs/COMMUNITY_BENCHMARKS.md) - Measurements shared by users on their own hardware.
- [Mistral 5 NemoChonk](https://github.com/Niko1221/Strata/blob/main/docs/NEMOCHONK.md) - The native engine for NemoChonk-Nano-95B-A7B, with its build options, multi-GPU layouts, and supported quantizations.

### Model Packs

- [Qwen4-35B-A3B-Strata](https://huggingface.co/strata-engine/Qwen4-35B-A3B-Strata) - Official Compact, Balanced, and Ultra packs for 12, 24, and 32 GiB graphics cards.
- [Inkling-2-Mini-Strata](https://huggingface.co/strata-engine/Inkling-2-Mini-Strata) - Official SQ-10, SQ-15, and SQ-20 packs for Thinking Machines' Inkling 2 Mini.
- [Hy4-Flash-Strata](https://huggingface.co/strata-engine/Hy4-Flash-Strata) - Official packs for Tencent Hy4-Flash, sized by system RAM.
- [Inkling-2-Mini-DFlash2](https://huggingface.co/strata-engine/Inkling-2-Mini-DFlash2) - The official draft model for faster Inkling 2 Mini decoding.
- [Ling-3.2-Air-Strata](https://huggingface.co/strata-engine/Ling-3.2-Air-Strata) - The official pack for Ant Group's 124B Ling-3.2-Air, for Strata 0.2.25 or newer.
- [NemoChonk-Nano-95B-A7B-Preview-Strata](https://huggingface.co/strata-engine/NemoChonk-Nano-95B-A7B-Preview-Strata) - Official Compact and Ultra packs for Mistral's 95B NemoChonk Nano, with optional MTP drafter and vision files, for Strata 0.2.35 or newer.
- [Qwen3.8-Flash-Next-NVFP4-GPTQ-Strata](https://huggingface.co/Maximilian228/Qwen3.8-Flash-Next-NVFP4-GPTQ-Strata) - A community pack with NVFP4 routed experts for NVIDIA cards.
- [GLM-5.3-Flash-Strata-Q2Q3-Experts](https://huggingface.co/lte-ai/GLM-5.3-Flash-Strata-Q2Q3-Experts) - GLM-5.3-Flash weights for the lighttransport fork.
- [Hy4.1-Flash-Strata](https://huggingface.co/strata-engine/Hy4.1-Flash-Strata) - Official draft model and vision encoder for Tencent Hy4.1-Flash, used alongside the AngelSlim GGUF weights.

## Guides and Tutorials

- [Strata, Explained: Running 125B-Parameter Models on a Gaming PC](https://medium.com/@paulhoke/strata-explained-running-125b-parameter-models-on-a-gaming-pc-0a35dec96d8b) - A hands-on tutorial covering the API, thinking control, JSON output, coding agents, monitoring, and how to compare against llama.cpp yourself.
- [Strata on legacy GPUs](https://github.com/christopherrobertbrooks-tech/legacy-gpu-llm-notes/blob/main/docs/strata.md) - Notes for a V100 with 16 GB of RAM and a V100 plus RTX 4070 split, with the bugs found and their workarounds.
- [qwen4-35b-on-8gb-vram-80toks](https://github.com/wiseaser/qwen4-35b-on-8gb-vram-80toks) - A measured configuration for Qwen4-35B-A3B on an 8 GB RTX 3060.
- [qwen3.8-flash-next-local-deploy](https://github.com/yxhpy/qwen3.8-flash-next-local-deploy) - A single 16 GB card on Ubuntu, with the effect of each environment variable and of a RAM upgrade, in Chinese.
- [Strata deployment and tuning tutorial](https://eogee.com/article/184) - An RTX 2080 Ti 22 GB walkthrough that finds a 71% bandwidth gain from fixing dual-channel RAM, in Chinese.
- [Running Qwen3.8-Flash-Next on a 32 GB Mac mini](https://qiita.com/eiji-noguchi/items/174b7557ffcdb932ca40) - An M4 Mac mini setup connected to Hermes Agent, with real request latencies, in Japanese.
- [Deploying on 4x RTX 4090 under WSL2](https://qiita.com/engchina/items/118e0b3b96f848ca2b93) - A source build through to benchmarks, including parallel serving and MTP against DFlash2, in Japanese.
- [Running Strata in Docker on a 12 GB GPU](https://note.com/soul_alchemy/n/ndb294e988ab6) - An RTX 3080 Ti under Docker and WSL2, with expert-cache hit rates and the effect of async adaptation, in Japanese.
- [Strata optimization notes for Qwen3.8-Flash-Next](https://arca.live/b/alpaca/190132029) - Fixing poor Korean output through the draft vocabulary, plus PCIe tuning tips, in Korean.
- [Qwen4-35B-A3B on an RTX 4070 Laptop](https://github.com/Sisyphbaous-DT-Project/qwen4-35b-a3b-8gb-vram-512k-146toks) - An 8 GB laptop running 512K context with INT8 KV cache and patches, with full test data, in Chinese.
- [Strata on V100-SXM2](https://github.com/jiangrun0213/strata-v100-notes) - Building for Volta and running Flash-Next on two NVLinked V100s, plus Qwen4 with DFlash2 on one V100 and MTP against DFlash2 on four RTX 3080s, in Chinese.
- [strata-qwen4-35b-a3b-cookbook](https://github.com/an94-code/strata-qwen4-35b-a3b-cookbook) - Repeated Qwen4 measurements on an RTX 4080 Laptop plus an external 2080 Ti, including where the prompt cache stops helping.
- [strata-qwen4-8gb-vram](https://github.com/desku24/strata-qwen4-8gb-vram) - Qwen4 as a daily model on an 8 GB RTX 4060 Laptop, comparing two quantizations on speed, tool calls, and coding tasks, with raw data and a fix for stray characters in German answers.

## Benchmarks and Reviews

- [Strata vs llama.cpp on the same Qwen3.8-Flash-Next file](https://sotaaz.com/post/strata-qwen-flash-next-llamacpp-en) - A preregistered comparison with GSM8K, HumanEval, and COCO scores, significance tests, and a reproduction package.
- [Strata on an RTX 4070](https://carteakey.dev/blog/local-inference/strata-on-an-rtx-4070/) - Long-context speed against stock and tuned llama.cpp on a 12 GB card, with caveats.
- [LLM Benchmark v4](https://akitaonrails.com/en/2026/10/22/llm-benchmark-v4-consumer-open-source-rtx5090-strix-halo-strata/) - Coding-quality scores and speed on an RTX 5090, plus a VRAM-exhaustion incident and its fix.
- [Qwen 4 35B, the new champion](https://akitaonrails.com/en/2026/12/04/llm-open-source-benchmark-qwen-4-35b-the-new-champion/) - A counterpoint where llama.cpp beats Strata once the model fits entirely in VRAM, and why.
- [Qwen4-35B-A3B on one 2080 Ti 22GB](https://ai-muninn.com/en/blog/qwen4-35b-a3b-2080ti) - One-setting-at-a-time tuning of draft size, batching, and two instances, with prompts up to 256K.
- [Qwen4 on a 2014 Xeon](https://pub.towardsai.net/qwen4-on-a-2014-xeon-reaches-104-tokens-per-second-strata-against-llama-cpp-ddd9c08c1a5d) - Strata against llama.cpp on old server hardware, with long-prompt timings and power measurements.
- [Two home PCs, one 125B model](https://pub.towardsai.net/two-home-pcs-one-125b-model-splitting-stratas-layers-over-gigabit-ethernet-5fe7eadbb751) - Splitting layers across two machines over gigabit Ethernet.
- [Strata on a Radeon 7900 XTX](https://www.linuxcompatible.org/story/strata-v0138-runs-a-125billionmodel-llm-on-any-gaming-pc/) - A hands-on ROCm test under Debian.
- [Running the 4-bit Qwen3.8-Flash-Next at home](https://zenn.dev/yumeno/articles/strata-flash-next-iq4xs-80gb) - An RTX 5060 Ti on PCIe 3.0 with MTP acceptance rates and a reproduced context bug, in Japanese.
- [What makes Strata different](https://ai-local-lab.com/articles/strata-qwen38-flash-next-benchmark/) - Measurements on four machines, including two where the compatibility check fails, in Japanese.
- [Strata on Intel GPUs with XeStrata](https://qiita.com/h-nabata/items/2446e016df04e8349982) - Stock Strata against the XeStrata fork on an Arc Pro B70, in Japanese.
- [A GPT-4o-class model on a home PC](https://ascii.jp/elem/000/004/443/4443584/) - An RTX 4090 review with notes on shared office use, in Japanese.
- [Running Qwen4 on Strata: 8 pitfalls](https://www.sina.cn/weibo/detail/5372676713481093.html) - Same-machine decode against llama.cpp, with a corrected inflated result, in Chinese.
- [Making a lab assistant out of a local Qwen 3.8](https://habr.com/ru/articles/1105356/) - A 16 GB card at 512K context on real lab-agent tasks, with tool-call error counts, in Russian.
- [qwen4-35b-a3b-benchmarks](https://github.com/lifeidle/qwen4-35b-a3b-benchmarks) - A benchmark matrix of quantization, GPU, and engine.
- [Qwen4 in Strata vs llama.cpp](https://www.mykolaaleksandrov.dev/posts/2026/12/strata-vs-llamacpp-qwen4/) - Prefill, decode, and end-to-end times on one RTX 5090 at 44K and 176K tokens, finding where each engine wins.
- [A 1M-token local LLM on an RTX 4070](https://note.com/fika_semla/n/n7a5545d71e54) - Qwen4 speed up to a million tokens of context against llama.cpp, with quantization quality tests, in Japanese.
- [Qwen4 on six RTX 3060s](https://www.tooleweb.ca/blog/qwen4-on-six-rtx-3060s-llama.cpp-vs-strata/) - Strata against a tuned llama.cpp on the same Q8 file with a 108K-token prompt, plus the setup problems found.
- [Three Strata models on an RTX 5060 Ti](https://qiita.com/katakaku/items/dae7adf52b09fc4b5ddb) - Muse Glimmer 1.5, Qwen4, and Qwen3.8-Flash-Next compared on speed, Japanese, and coding tasks with significance tests, in Japanese.
- [Strata v0.2.30 and Qwen4 on two RTX 4060 Ti cards](https://qiita.com/nabe2030/items/3a184677aa45bb761c44) - Before-and-after measurements across four releases with 1 to 16 concurrent requests, time to first token, power, and 512K-context slots, in Japanese.

## Deep Dives

- [The rise of overfit inference engines](https://carteakey.dev/blog/local-inference/the-rise-of-overfit-inference-engines/) - Why single-model engines like Strata can beat general ones, and the trade-offs, including supply-chain risk.
- [TensorFold and Strata, checked against the memory bus](https://ai.satyajit.si/articles/tensorfold-strata-engines) - Bandwidth math and a source reading of the adaptive expert cache, with criticism of the benchmark setup.
- [MoE expert streaming with Transformers](https://huggingface.co/blog/moe-expert-streaming) - The Hugging Face blog's look at running large MoE models in little RAM, with Strata as the reference point.
- [strata-inference-textbook](https://github.com/Jackwwg83/strata-inference-textbook) - A web textbook on inference systems that uses Strata as its case study, in Chinese.
- [Strata vs llama.cpp: does it actually lose quality?](https://carteakey.dev/blog/local-inference/strata-vs-llama-cpp/) - Token-by-token agreement tests against llama.cpp, and which routing settings trade accuracy for speed.

## Videos

- [Running Qwen3.8-Flash-Next in 12GB of VRAM](https://www.youtube.com/watch?v=B90V3IURGpE) - Installs Strata and tests 12 GB and 36 GB setups to check the claims.
- [A 125B local model on a 16GB GPU: fast, but is it smart?](https://www.youtube.com/watch?v=B77LasklmZU) - Speed on an RTX 4060 Ti and three coding-agent tasks.
- [Running 125B models faster than llama.cpp](https://www.youtube.com/watch?v=m0VHx73SAG0) - Explains expert offloading and estimates the like-for-like gain.
- [Strata im Test](https://www.youtube.com/watch?v=b3pMPT2LFJk) - The same model file on seven rented GPUs against llama.cpp and Ollama, in German.
- [125B on a 6 GB laptop](https://www.bilibili.com/video/BV1cxJa65EkT/) - An RTX 3060 Laptop against llama.cpp, and what it took to start, in Chinese.
- [125B on a 6 GB card with 32 GB of RAM](https://www.bilibili.com/video/BV15Z4M6SEcy/) - The limits of an RTX 2060 setup with long prompts, in Chinese.

## News and Discussion

- [Run Qwen 3.8 Flash Next on consumer hardware](https://news.ycombinator.com/item?id=49953495) - The main Hacker News thread, with user benchmarks and debate about quality loss.
- [A wave of narrow AI inference engines](https://startupfortune.com/a-wave-of-narrow-ai-inference-engines-is-beating-vllm-and-llamacpp-at-their-own-game/) - Startup Fortune.
- [Strata adds Mac support](https://news.mynavi.jp/article/20261014-5126684/) - Mynavi News, in Japanese.
- [Strata 0.2.17 reverts a quality-cutting default](https://www.linuxcompatible.org/story/strata-0217-reverts-qualitycutting-default-after-user-backlash/) - LinuxCompatible.

## Tools

### Desktop and Web Interfaces

- [strata-manager](https://github.com/hongfaqiu/strata-manager) - A desktop app for Windows and Linux to set up the runtime and manage models, services, and the local API.
- [strata-supervisor](https://github.com/sognix/strata-supervisor) - A web UI on the official image to load and unload model configurations, with an Unraid template.
- [strata-deck](https://github.com/CamTechLinear/strata-deck) - A web control panel to switch models, tune launch settings, watch live stats, and install models from Hugging Face.
- [Strata-Launcher](https://github.com/XTTGO/Strata-Launcher) - A Windows launcher with model settings and batch benchmarks, in Chinese.
- [strata-wrap](https://github.com/lindestad/strata-wrap) - A terminal dashboard with model supervision and automatic VRAM management.
- [strata-tui](https://github.com/aacero/strata-tui) - A terminal dashboard for one server or a fleet.
- [lsmtop](https://github.com/chrismarentette/lsmtop) - A top-style terminal view for llama.cpp, llama-swap, and Strata servers.
- [strata-bar](https://github.com/hyspace/strata-bar) - A macOS menu-bar app that runs Strata as a service, switches models, and installs updates.
- [strata-macos-monitor](https://github.com/michael-korotaev/strata-macos-monitor) - A native macOS menu-bar monitor.
- [strata-kde](https://github.com/oal/strata-kde) - A KDE Plasma 6 panel widget that reads the server's metrics.
- [StrataSmartToggle](https://github.com/VKVstudio/StrataSmartToggle) - A Windows taskbar launcher and VRAM controller.

### Integrations

- [V-Agent](https://github.com/IsValorum/V-Agent) - A local-first Windows agent with file, command, web, and browser tools and per-action approvals, with Strata as one of its engines.
- [local-ai-harness](https://github.com/aic0d3r/local-ai-harness) - Installs the fastest engine for your GPU, Strata included, and tunes the pi coding agent for it.
- [omp-strata](https://github.com/alphastorm/omp-strata) - The Oh My Pi coding agent on a local Strata server, with pinned components.
- [Comfyui-Strata-T8](https://github.com/T8mars/Comfyui-Strata-T8) - ComfyUI nodes for text, structured prompts, and vision that free the GPU before image generation.
- [comfyui-strata-nodes](https://github.com/vodesoft/comfyui-strata-nodes) - A ComfyUI node that starts Strata, runs one prompt, and stops it.
- [lmstudio-strata-bridge](https://github.com/iAprilMay/lmstudio-strata-bridge) - Shows a model served by Strata as a loaded model in LM Studio.
- [strata-localai-backend](https://github.com/jangatzke/strata-localai-backend) - A LocalAI gRPC backend for Strata.
- [claude-api-switch](https://github.com/hwanyong/claude-api-switch) - A macOS menu-bar app that points Claude Code at Anthropic, LM Studio, or a Strata endpoint.
- [paseo-strata-monitor](https://github.com/delirious6423/paseo-strata-monitor) - A Paseo plugin to find, load, benchmark, and tune Strata models.
- [vram-lend](https://github.com/TacoTakumi/vram-lend) - Lets an engine lend part of its VRAM to another program and take it back.
- [qwen4-35B-lang-output](https://github.com/Burntgogi/qwen4-35B-lang-output) - An output-language policy for Qwen4 on Strata, enforced with a GPU token mask.

### Deployment

- [strata-slim](https://github.com/LegendaryFire/strata-slim) - Builds stock Strata releases without the desktop extras, for Docker or Compose on CUDA and ROCm.
- [terraform-aws-strata](https://github.com/b1tninja/terraform-aws-strata) - A Terraform module for running Strata on AWS EC2.
- [sok](https://github.com/Ninnix/sok) - Runs Strata on Kaggle's free dual T4 GPUs.
- [strata-p100-deployment](https://github.com/NYCU-WinLab/strata-p100-deployment) - A lab's production service on four Tesla P100 cards under ZFS, with systemd scripts, decision records, and A/B measurements.

## Forks and Distributions

- [PolyStrata](https://github.com/simplexai-labs/PolyStrata) - A multi-model distribution on Strata's engine, adding GLM 5.3 Flash, DeepSeek V4 Flash, Gemma 4, and others, documented in eight languages.
- [XeStrata](https://github.com/MistVVK/XeStrata) - A local AI platform for Intel Arc, AMD, and NVIDIA with chat, coding APIs, vision, image generation, translation, and LoRA training.
- [Lamina](https://github.com/eddoursul/Lamina) - A single-file engine derived from Strata, tuned for mixed RTX 30, 40, and 50 multi-GPU setups.
- [Hakua](https://github.com/zapabob/Strata) - A Windows-native CUDA edition that needs no WSL or container.
- [Strata-GLM](https://github.com/isichan-ai/Strata-GLM) - Runs GLM-5.3-Flash on one RTX 5090 with 128 GB of RAM.
- [Strata (lighttransport)](https://github.com/lighttransport/Strata) - Adds GLM-5.3-Flash with its own quantized experts and MiniMax M3.1 Flash.
- [Strata-DS](https://github.com/Jackwwg83/Strata-DS) - Runs DeepSeek V4.1 Flash on a 64 GB gaming laptop or a DGX Spark.
- [krait](https://github.com/bobathefetts/krait) - A Strata-derived engine for NVIDIA Nemotron 3.5 Super.
- [Strata (kuraneko1)](https://github.com/kuraneko1/Strata) - An Inkling 2 Mini edition with a long-context CUDA and AVX2 hybrid.
- [Strata-CacheKV-kinoyu](https://github.com/kinoyu-ai/Strata-CacheKV-kinoyu) - Moves long multi-agent conversations to SSD to cut prefill wait.
- [hydragen](https://github.com/thirteenthd/hydragen) - Hosts several long-context agent sessions on one 12 GB card with a VRAM, RAM, and SSD cache.
- [Strata-HotRod](https://github.com/sangharshadhyeta/Strata-HotRod) - Streams experts from the SSD to run Flash-Next on an RTX 3060 with 30 GB of RAM, with a learned prefetcher and measured quality checks.

## Hardware Ports

- [Strata-V100](https://github.com/jmnargi/Strata-V100) - Tesla V100 support, regularly merged with upstream.
- [Strata-rdna3](https://github.com/nicejunjie/Strata-rdna3) - RDNA3 and dual 7900 XTX support with its own kernels and Windows tensor parallelism.
- [Carnelian](https://github.com/android-imdad/Carnelian) - An RX 7900 XTX fork that matches upstream output by default and adds EXL3 experts.
- [Strata-gfx1030](https://github.com/jstamagal/Strata-gfx1030) - RDNA2 kernels for the RX 6000 series and PRO V620.
- [strata-gfx906](https://github.com/webzone/strata-gfx906) - AMD MI50 and MI60 support, tracking upstream releases.
- [strata-mi50](https://github.com/VlDubr/strata-mi50) - Four MI50 32 GB cards in tensor parallel.
- [Strata-DualGPU](https://github.com/Hardin22/Strata-DualGPU) - Two NVIDIA GPUs with only 32 GB of RAM, plus a fine-tuned draft layer.
- [strata-ampere](https://github.com/zongxinqian/strata-ampere) - Tensor and expert parallelism for two modded RTX 3080 20 GB cards.
- [4gbVramStrata](https://github.com/RandoTeam/4gbVramStrata) - Runs 35B to 40B MoE models on 4 GB laptop GPUs.
- [DACAN](https://github.com/tirex999/DACAN) - Runs Flash-Next and Swift 1.5 on any RTX 20 to 50 series card, documented in English and Russian.
- [Strata_Windows_IntelB60](https://github.com/Sciencetastic/Strata_Windows_IntelB60) - A native Windows SYCL build tested on two Arc Pro B60 cards.
- [strata-inference-orin](https://github.com/calvinvette/strata-inference-orin) - A Jetson AGX Orin port.
- [strata-qwen4](https://github.com/jordan01236/strata-qwen4) - A patch for Unsloth's Qwen4 files with the MTP draft head, tuned for RDNA3 and RDNA4 Radeon cards, with speed and KL measurements.
- [strata-ps5](https://github.com/armen181/strata-ps5) - Qwen4 with a 256K context on a PlayStation 5 running Linux, with an engine patch for its gfx1013 GPU.
- [NemoChonk Nano on 6x V100 (AC922)](https://github.com/Ivyceon/NemoChonk-Nano-95B-A7B-Preview-on-6-V100-IBM-AC922-POWER9-Strata-engine-patches) - Tensor Core and multi-GPU pipeline patches for the NemoChonk engine on Volta and POWER9, with benchmark notes.

## Related Engines

- [salmon-engine](https://github.com/hy-ong/salmon-engine) - An independent C engine for Qwen4-35B-A3B, formerly qwental, that runs Strata's official Ultra pack on a DGX Spark and GGUF files on Apple Silicon.
- [qwenling](https://github.com/mikan-919/qwenling) - A Rust and CUDA engine that runs Strata packs on Blackwell cards.
- [Scream-P100](https://github.com/Megla123/Scream-P100) - Its own engines for large MoE models on two Tesla P100 cards.
- [Legion](https://github.com/eelgaev/Legion) - A Rust engine for the IBM AC922 and DGX Spark that succeeds the Strata-AC922 port, with benchmarks against Strata on an RTX 4090.

## Contributing

Contributions are welcome. Read the [contribution guidelines](contributing.md) first.
