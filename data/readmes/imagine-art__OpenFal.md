<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/brand/logo-on-dark.svg">
    <img src="docs/brand/logo-on-light.svg" alt="OpenFal" width="255">
  </picture>
</p>

<h1 align="center">OpenFal: The Free, Open-Source Alternative to fal.ai</h1>

<div align="center">

[![100% Free Forever](https://img.shields.io/badge/Markup-%240_Forever-ADFF00?style=flat-square&labelColor=403700)](#openfal-vs-falai-why-pay-cloud-markup)
[![Open Source Apache-2.0](https://img.shields.io/badge/Open_Source-Apache_2.0-99EDFF?style=flat-square&labelColor=403700)](LICENSE)
[![Your Own GPUs or Any API](https://img.shields.io/badge/Run-Your_GPUs_%7C_Any_API_Key-FFC4D8?style=flat-square&labelColor=403700)](#run-on-your-own-gpus-for-free-or-route-to-any-cloud-api)
[![Building in the Open](https://img.shields.io/badge/Status-Building_v1_in_Public-FFFFFF?style=flat-square&labelColor=403700)](#get-notified-when-v1-drops)
[![Discord](https://img.shields.io/badge/Discord-Join_Community-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/ETFn9MzWvG)

</div>

<p align="center">
  <strong>The entire fal.ai generative media cloud stack, open-sourced and completely free.</strong><br>
  Run AI image, video, speech, music, and 3D models through one unified API, fast real-time endpoints, durable queues, and chained workflows. Host it on your own GPUs at $0 markup or plug in any cloud API key.
</p>

<p align="center">
  <a href="#the-whole-falai-platform-open-sourced"><strong>Full Platform Vision</strong></a> ·
  <a href="#how-openfal-works">How It Works</a> ·
  <a href="#openfal-vs-falai-why-pay-cloud-markup">Free vs. Paid</a> ·
  <a href="#get-notified-when-v1-drops">Follow Launch</a> ·
  <a href="#faq">FAQ</a>
</p>

<p align="center">
  <img src="docs/brand/hero-banner.webp" alt="OpenFal: The entire AI media cloud, open-sourced. 100% free, $0 markup, your own GPUs or any API, image, video, audio, and 3D." width="100%">
</p>

> [!NOTE]
> **Building v1 in public:** OpenFal is actively being designed and built in the open by [ImagineArt](https://oss.imagine.art). There is no server or SDK package to install yet. Click **Watch → Custom → Releases** at the top right for launch alerts, or [suggest the models and GPUs you want supported first](https://github.com/imagine-art/OpenFal/issues/new).

---

## The Whole fal.ai Platform, Open-Sourced

Teams and creative apps use fal.ai as their generative media engine for 1,500+ image, video, audio, and 3D models, sub-second real-time endpoints, durable async video queues, custom GPU containers, LoRA training, and chained workflows. **OpenFal is open-sourcing that entire generative media stack so you own the infrastructure for free:**

- **One Unified API for Image, Video, Audio & 3D:** Call open models (FLUX, Wan, Whisper, Kokoro, Trellis) and hosted models (Kling, Seedance, Veo, MiniMax) through one clean interface.
- **Built for Long Video Renders & Safe Retries:** Submit a job, disconnect, and pick up your finished video by job ID or webhook. If a connection drops and retries, OpenFal checks the original job first so you are never billed twice.
- **Fast Real-Time Inference:** Designed for low-latency live generation that powers interactive creative tools, canvases, and apps.
- **Self-Hosted GPU Workers:** Run your own NVIDIA or Apple Silicon GPUs (ComfyUI, Diffusers, custom Python containers, LoRAs) with zero cloud markup.
- **Multi-Model Workflows & Provider Routing:** Chain image generation into upscaling, video, and audio in one flow, and mix local GPUs with any hosted API key seamlessly.
- **CLI & AI Agent (MCP) Ready:** Trigger media pipelines from your app, terminal, or AI coding agents like Claude, Cursor, and Codex.

---

## How OpenFal Works

<p align="center">
  <img src="docs/brand/how-it-works.webp" alt="OpenFal: One platform, every model, zero markup. Image, Video, Audio and 3D into OpenFal Unified Queue and Workflows, dispatched to Your Own GPUs ($0 forever) or Any Cloud API." width="100%">
</p>

1. **Send one request** for any image, video, voice, music, or 3D generation.
2. **OpenFal queues and tracks it safely**, returning a job ID immediately and handling retries without duplicate billing.
3. **Run it where you want:** privately on your own GPUs for free, or through any hosted provider using your own API key.

---

## OpenFal vs. fal.ai: Why Pay Cloud Markup?

| Feature | fal.ai (Closed Cloud) | **OpenFal (Free & Open Source)** |
| :--- | :--- | :--- |
| **Platform markup** | Pay-per-output cloud pricing & ~$4.50+/hr serverless H100 billing | **$0 platform markup forever** (Apache-2.0) |
| **Run on your own GPUs** | Proprietary hosted fleet only | **Self-host on your own local or rented GPUs at raw hardware cost** |
| **Bring any provider API** | Locked to fal.ai catalog & billing | **Route to ImagineArt, Replicate, OpenAI, or any custom endpoint** |
| **Privacy & data control** | Prompts & media pass through third-party cloud | **Keep private assets, custom LoRAs, and weights on your own servers** |
| **Full ownership** | Closed source infrastructure | **100% open source. Fork, audit, and deploy anywhere** |

---

## Run on Your Own GPUs for Free, or Route to Any Cloud API

| Mode | How It Works | Cost |
| :--- | :--- | :--- |
| **On Your Own GPUs** | Self-host open image, video, speech, music, and 3D models privately on your own hardware or GPU cluster. | **100% Free** |
| **With Any API Key** | Burst to top commercial models (ImagineArt, Kling, Seedance, Replicate, OpenAI) using your own keys with zero extra fees. | **Pay only raw provider cost** |

---

## Get Notified When v1 Drops

- Click **Watch → Custom → Releases** at the top of this repo so GitHub alerts you when v1 releases.
- [Open an issue with the model, GPU setup, or provider you want supported first](https://github.com/imagine-art/OpenFal/issues/new).
- Join the builder community in the [ImagineArt Discord](https://discord.gg/ETFn9MzWvG).

---

## FAQ

**Is OpenFal completely free to self-host?**
Yes. OpenFal is 100% open source under Apache-2.0. You can run it on your own GPUs or servers forever with zero licensing fees or per-generation markup.

**Can OpenFal replace fal.ai for image, video, and audio apps?**
Yes. OpenFal is designed to provide the full generative media stack: one unified API, durable queues with retry safety, real-time generation, custom model hosting, and multi-model workflows.

**Can I mix local GPUs and hosted cloud APIs together?**
Yes. You can run open models like FLUX or Whisper free on your own GPU while routing commercial video models through your own provider API keys in the exact same gateway.

---

<p align="center">
  Part of the <strong><a href="https://oss.imagine.art">ImagineArt Open-Source Ecosystem</a></strong>:
  <a href="https://github.com/imagine-art/OpenHeyGen">OpenHeyGen</a> ·
  <a href="https://github.com/imagine-art/OpenHiggsfield">OpenHiggsfield</a> ·
  <a href="https://github.com/imagine-art/OpenKrea">OpenKrea</a> ·
  <a href="https://github.com/imagine-art/OpenFal"><strong>OpenFal</strong></a> ·
  <a href="https://github.com/imagine-art/CreativeWorkshop-for-Agents">CreativeWorkshop</a>
</p>

<p align="center">
  <sub>Licensed under <a href="LICENSE">Apache-2.0</a>. Independent open-source project by ImagineArt, not affiliated with fal.ai. Brand kit in <a href="docs/brand/README.md">docs/brand/</a>.</sub>
</p>
