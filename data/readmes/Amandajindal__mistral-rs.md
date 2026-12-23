<h1 align="center">Mistral Rs - Local LLM Serving for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat&labelColor=555" alt="Version 2026.1"></p>

<p align="center"><i>Mistral Rs, local inference, quantized models, Rust runtime, Windows LLM serving</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mistral Rs on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Windows 10/11 Download</h2>

<p align="center">
  <a href="https://amandajindal.github.io/mistral-rs/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A backend engineer at a small logistics software shop, using Mistral Rs for about eight months to serve quantized Mistral models locally on a Windows workstation, mostly for internal document search and a coding assistant the team routes through a local endpoint.

## Opening question

> Q: What does a normal day with Mistral Rs look like for you?

Most mornings I start the server with a single `mistralrs-server` call pointing at a GGUF file, then leave it running in a terminal while I work. The OpenAI-compatible endpoint means my editor and a small internal tool both just hit `localhost` and get responses, no cloud round trips.

## On the workflow

> Q: How do you start a new project in Mistral Rs?

I keep a folder per model with the quantized weights and a tiny TOML config. Then I launch `mistralrs-server` with the `--port` and `--model-id` flags, check the health endpoint once, and that is it. Starting is the least interesting part, which is how I like it.

> Q: What does the middle of a session look like?

Lots of prompt iteration. I use the `chat` subcommand in `mistralrs-cli` for quick sanity checks against a model before wiring it into anything. When I want to compare quant levels side by side, I run two servers on different ports and point the same request at both. GPU memory is the thing I watch.

> Q: How do you wrap up and hand things off?

I stop the server, dump the run config and the model hash into the project README, and note the quant format. For a teammate, I zip the config and weights path, not the weights themselves. The `--list-models` output goes in the handoff note so nobody guesses which checkpoint was actually running.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Quantization | Q4_K_M is the sweet spot, stop overthinking it |
| GPU offload | Worth learning early, off-by-one layer counts cost hours |
| Context length | Raise it slowly, most slowdowns are your own fault |
| Streaming | Always on for interactive work, no exceptions |
| Logging | Verbose logs first week, then turn them off |

## Closing question

> Q: What would you tell someone starting with Mistral Rs today?

Set a fixed `--max-seqlength` on day one and leave it alone until you actually hit the ceiling. Without it, a stray long prompt quietly eats VRAM and you spend an evening blaming the weights. Pick a quant level early and stick with it for a week before comparing.

## Notes

Mistral Rs is an open source project, and Mistral is a trademark of its respective owner. Model weights carry their own licenses. Behavior and flags can change between releases, so check the repository for the version you are running.

<!-- m:024c71681d -->
