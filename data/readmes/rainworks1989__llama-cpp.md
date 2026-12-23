<h1 align="center">Llama Cpp - Local LLM Inference Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Llama Cpp - local LLM inference, GGUF quantized models, CPU and GPU, llama-server API</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llama Cpp on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Windows Setup Button</h2>

<p align="center">
  <a href="https://rainworks1989.github.io/llama-cpp/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer at a small logistics firm, running Llama Cpp on a Windows workstation for about two years. The work is unglamorous: internal document search, batch summarization, and a modest chat endpoint for the dispatch team.

## Opening question

> Q: What does a normal day with Llama Cpp look like for you?
​
Most days it is `llama-server` running in a terminal window, serving a quantized Qwen model to a small internal tool. I point a script at the local endpoint, fire off summaries, and never touch a cloud bill. If a model misbehaves, I swap the GGUF file and restart. That is the whole routine.

## On the workflow

> Q: How do you start a new project with it?

I grab a prebuilt Windows release, drop a GGUF into a folder, and run `llama-cli` with a short prompt to check the model actually loads and generates at a sane speed. Five minutes of sanity testing saves hours of debugging later. I settle on a quant level before writing any application code.

> Q: What happens in the middle of a working session?

When a request feels slow, I watch the server log to see whether prompt processing or generation is the bottleneck. If it is context, I lower `-c`. If it is memory, I drop to a smaller quant. I keep a handful of Q4_K_M files around and switch between them depending on the task at hand.
​
> Q: How do you finish and hand off the result?

I pin the exact GGUF file and server flags in a small batch script, because the next person will not remember which quant or context size I used. Then I test the endpoint with a few `curl` calls and write the JSON response shape down. The handoff is the script, not a wiki page.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Quantization | Q4_K_M is the sensible default, stop overthinking it |
| GPU offload | worth learning early, even on a modest card |
| Context size | overrated in 2024, most tasks need far less |
| Prebuilt binaries | always better than compiling on Windows |
| llama-server | best kept at defaults until proven otherwise |

## Closing question

> Q: What would you tell someone starting with Llama Cpp today?

Set `--ctx-size` explicitly from day one, even if you just leave it at 4096. The default surprises people, and an oversized context silently eats RAM and slows generation. A deliberate number on the command line means a reproducible run every time.

## Notes

Llama Cpp is an open source project by its respective authors and contributors. Model files carry their own licenses, so check the GGUF source before redistribution. Windows builds and behavior may change between releases.

<!-- m:efd3765678 -->
