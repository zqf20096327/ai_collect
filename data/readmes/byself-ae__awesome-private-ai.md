# Awesome Private AI

**AI that keeps your data with you.** Run models on your own computer or phone, or use the cloud only where nothing is kept.

A short, opinionated list, kept up to date by the team at [byself](https://byself.ae) in Dubai. If something here is out of date or wrong, please open an issue.

## Contents

- [Run models on your computer](#run-models-on-your-computer)
- [Chat apps and interfaces](#chat-apps-and-interfaces)
- [Which models fit your memory](#which-models-fit-your-memory)
- [Where to download models](#where-to-download-models)
- [Phones](#phones)
- [Hardware](#hardware)
- [Arabic](#arabic)
- [Voice: speech to text](#voice-speech-to-text)
- [Voice: text to speech](#voice-text-to-speech)
- [Privacy tools](#privacy-tools)
- [When you need the cloud](#when-you-need-the-cloud)
- [Contributing](#contributing)

## Run models on your computer

The engines that load a model and answer. Most apps further down use one of these underneath.

- [llama.cpp](https://github.com/ggml-org/llama.cpp) - The engine almost everything else builds on. Runs GGUF models on Mac, Windows, Linux, with or without a graphics card.
- [Ollama](https://ollama.com) - The easiest way to start: one command downloads and runs a model.
- [LM Studio](https://lmstudio.ai) - A desktop app to find, download and chat with models. Good first stop for non-developers.
- [MLX LM](https://github.com/ml-explore/mlx-lm) - Apple's own framework for running models on Apple Silicon.
- [KoboldCpp](https://github.com/LostRuins/koboldcpp) - A single-file llama.cpp build with its own interface.
- [LocalAI](https://github.com/mudler/LocalAI) - A local server that answers like the OpenAI API, so existing apps can point at your own machine.
- [vLLM](https://github.com/vllm-project/vllm) - For serving many users from a server with graphics cards.
- [Radiance](https://hub.docker.com/r/stilldeadcode/radiance) - Engine for AMD graphics cards, shipped as a Docker container, that swaps the loaded model on request so one machine can answer for several models. New project.
- [Eugene Plexus](https://eugeneplexus.com) - Free, open-source control panel that installs and manages local engines, checks which models fit your hardware, and gives each family member or app their own login. Windows, Linux and Docker; Mac still in testing. Early project.
- [Basalt](https://github.com/jesdga95/basalt) - Fast engine for NVIDIA RTX 50-series cards only, with its own model packs instead of GGUF. Keeps the unused parts of big models in system memory, so a 16 GB card with 64 GB of RAM runs Qwen 4 35B-A3B. New project. A community fork, [Basalt-Ada](https://github.com/KurrynDev13/Basalt-Ada), runs it on RTX 40-series cards (MIT, one person's project, very new).
- [Strata](https://github.com/Niko1221/Strata) - Engine for very large mixture-of-experts models on a home PC: the parts every word needs stay on the graphics card and the rest runs from system memory, so a 125B model runs on a gaming PC with plenty of RAM. NVIDIA RTX 20 to 50, recent AMD Radeon, and Apple Silicon. One-click install, MIT. [PolyStrata](https://github.com/VecSzn/PolyStrata) builds on it with more models and a browser chat.
- [Trace Engine](https://github.com/YourTraceApps/trace-engine) - Joins the computers you own so they work as one: use a model on any of them as if it were local, or split one too big for a single machine across up to four. The computers talk directly over an encrypted link, prompts and answers are not logged, and models run through Ollama. Mac, Windows and Linux, Apache 2.0. New project.

## Chat apps and interfaces

- [Jan](https://github.com/janhq/jan) - Open-source desktop chat app that runs fully offline.
- [GPT4All](https://github.com/nomic-ai/gpt4all) - Desktop app with chat over your local documents.
- [Open WebUI](https://github.com/open-webui/open-webui) - A self-hosted web interface for Ollama and others; good for a team on one server.
- [AnythingLLM](https://github.com/Mintplex-Labs/anything-llm) - Desktop and server app for chatting with your documents.
- [PrivateGPT](https://github.com/zylon-ai/private-gpt) - Ask questions about your documents without anything leaving your machine.
- [Inhabyt](https://github.com/munch2u-a11y/Inhabyt) - Voice and text agent for the Linux desktop that runs on your own computer and learns routines you teach it. It acts with your permissions (files, commands, email), so read its docs first. New project.
- [byself](https://byself.ae) - Desktop and phone app with up to three offline AIs on your own computer, which your phone or your team can use too, next to 16 online AIs with zero-retention marked on every answer. (Ours.)

## Which models fit your memory

The question everyone asks first. These are open models in common 4-bit builds, with a quarter of the memory (at least 8 GB) kept free for your system and apps. Run [local-llm-fit](https://github.com/byself-ae/local-llm-fit) to check your own computer and see rough speeds.

- [llmfit](https://github.com/AlexsJones/llmfit) - The most complete tool for this: detects your hardware, scores hundreds of models and can benchmark them.

| Memory | Biggest that fit | Notes |
|---|---|---|
| 8 GB | Qwen3.5 4B | Simple questions only. |
| 16 GB | Gemma 4 12B, Qwen3.5 9B | Good for everyday writing and summaries. |
| 24 GB | gpt-oss 20B | A clear step up from 16 GB. Gemma 4 26B-A4B also loads, but only with every other app closed. |
| 32 GB | Qwen3.8 27B, Gemma 4 31B, GLM-4.7 Flash, gpt-oss 20B | The first size that feels like a real assistant. |
| 48-64 GB | Qwen 4 35B-A3B | Fast because it uses only 3B of its 35B parameters per word. We measured 42-44 tokens/s on a 48 GB M5 Pro MacBook Pro. |
| 128 GB | gpt-oss 120B, Mistral Medium 3.5 128B | gpt-oss is fast for its size; the dense Mistral is slow. Check Mistral's licence for business use. |
| 512 GB | GLM-5.3, Nemotron 3 Ultra | Frontier-sized models on one machine, in 3- and 4-bit builds. |

**Graphics cards count differently.** The table is by computer memory, where part is kept free for the system. On a graphics card nearly all of the memory goes to the model. A 24 GB card (RTX 3090, RTX 4090) holds Gemma 4 26B-A4B or gpt-oss 20B entirely, which is the fastest way to run them. Gemma 4 31B and GLM-4.7 Flash fit on it only with a short conversation and nothing else using the card. Models that use only a few billion parameters per word (like Qwen 4 35B-A3B) can also run on a 16 GB card if the computer has 64 GB of RAM to hold the rest; engines such as Basalt and llama.cpp do this.

Speed depends on memory bandwidth more than on the chip. "Mixture of experts" models (Qwen 4 35B-A3B, gpt-oss, GLM-4.7 Flash, Gemma 4 26B-A4B) are several times faster than dense models of the same size.

## Where to download models

- [Hugging Face](https://huggingface.co/models?library=gguf) - Where almost all open models live. Filter by GGUF for llama.cpp-based apps.
- [bartowski](https://huggingface.co/bartowski) and [unsloth](https://huggingface.co/unsloth) - Two of the most trusted GGUF builders; most popular models appear here within days.
- [ggml-org](https://huggingface.co/ggml-org) - Builds by the llama.cpp team itself.

Tip: pin a model to a specific version (commit) when you depend on it, and check the file's SHA-256. Repositories do change.

## Phones

- [Google AI Edge Gallery](https://github.com/google-ai-edge/gallery) - Google's app for running small models fully offline on Android and iPhone.
- [PocketPal AI](https://github.com/a-ghorbani/pocketpal-ai) - Open-source app to download and chat with GGUF models on Android and iPhone.
- [MLC LLM](https://github.com/mlc-ai/mlc-llm) - Engine for running models on phones and in the browser, for developers.
- [LiteRT-LM](https://github.com/google-ai-edge/LiteRT-LM) - Google's engine for running models on phones and other small devices, for developers. It is what runs under AI Edge Gallery.

Phones fit small models (about 1B to 4B) well. For anything bigger, use your own computer from your phone.

## Hardware

What people buy to run bigger models at home or in an office. Prices move fast, so check current ones.

- [Mac Studio](https://www.apple.com/mac-studio/) - Apple Silicon shares memory between chip and graphics, and the Ultra chips have the highest memory bandwidth you can buy in a desktop. Up to 512 GB on some configurations.
- [AMD Ryzen AI Max+ 395 ("Strix Halo") mini PCs](https://www.tomshardware.com/desktops/mini-pcs/gmktec-evo-x2-ai-mini-pc-review) - Up to 128 GB of shared memory in a small box, for example the GMKtec EVO-X2 and the [Framework Desktop](https://frame.work/desktop). Lower bandwidth than a Mac Ultra, much lower price.
- A PC with an NVIDIA graphics card - Fastest per dollar for models that fit entirely in the card's memory. The RTX 3090 and RTX 4090 have 24 GB, the RTX 5090 has 32 GB. A used 3090 is the usual budget choice.
- [AMD Radeon AI PRO R9700](https://www.amd.com/en/products/graphics/workstations/radeon-ai-pro/ai-9000-series/amd-radeon-ai-pro-r9700.html) - A 32 GB card at a much lower price than NVIDIA's 32 GB card. Fewer AI programs support AMD cards, so check that yours does before buying.

## Arabic

General models such as Qwen and Gemma handle Arabic, but models trained for it do better on dialects and culture. Open releases from the region:

- [ALLaM 7B](https://huggingface.co/humain-ai/ALLaM-7B-Instruct-preview) - From HUMAIN (Saudi Arabia). Open weights, Apache 2.0.
- [Jais](https://huggingface.co/inceptionai) - From Inception and MBZUAI (UAE). A family of Arabic-first models.
- [Fanar](https://huggingface.co/QCRI) - From QCRI (Qatar). Arabic-centric models.
- [Falcon](https://huggingface.co/tiiuae) - From TII (UAE). The Falcon-H1-Arabic models were announced in January 2026; check the licence and whether the size you want is downloadable.
- [Awesome Arabic AI](https://github.com/OmarSalah26/Awesome-Arabic-AI) - A broader list of Arabic AI resources.

We haven't tested these offline yet. If you have, tell us how they did.

## Voice: speech to text

- [whisper.cpp](https://github.com/ggml-org/whisper.cpp) - OpenAI's Whisper running locally, on almost any computer.
- [faster-whisper](https://github.com/SYSTRAN/faster-whisper) - A faster Whisper for Python.
- [HearYou Voice](https://gethearyou.com) - Dictation app for Windows that types what you say into any app, in English and Hebrew. Recognition runs on the PC; it goes online only to download its models, check the licence and look for updates. Paid after a free trial, closed source.

## Voice: text to speech

- [Supertonic](https://github.com/supertone-inc/supertonic) - Fast on-device voices from Supertone in 31 languages, Arabic included. The repository was archived in 2026, so expect no new versions.
- [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) - A small model with natural English voices.
- [Piper](https://github.com/rhasspy/piper) - Fast offline voices in many languages; runs even on a Raspberry Pi.

## Privacy tools

- [uae-pii-mask](https://github.com/byself-ae/uae-pii-mask) - Hides emails, UAE phone numbers, Emirates IDs, IBANs and card numbers before text goes to an AI, and puts them back in the answer. (Ours.)
- [Presidio](https://github.com/microsoft/presidio) - Microsoft's toolkit for finding and hiding personal data, with name detection.
- [local-llm-fit](https://github.com/byself-ae/local-llm-fit) - Tells you which open models your computer can run and how fast. (Ours.)

## When you need the cloud

Sometimes a local model isn't enough. Then use providers that keep nothing.

- [OpenRouter zero data retention](https://openrouter.ai/docs) - OpenRouter can route your request only to hosts that keep no copy of it (`provider.zdr: true`).
- [openrouter-zdr-check](https://github.com/byself-ae/openrouter-zdr-check) - Zero retention belongs to one model on one host, not to the model. This checks which models are zero-retention on the hosts you actually allow. (Ours.)

## Contributing

Suggestions welcome. Open an issue or a pull request with:

- the link,
- one line on what it does,
- and why it belongs on a list about keeping your data with you.

We keep the list short on purpose. Paid tools are fine if they run on your own hardware or keep nothing.

## Licence

[CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Use this list however you like.
