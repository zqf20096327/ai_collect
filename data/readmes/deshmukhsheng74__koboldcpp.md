<h1 align="center">Koboldcpp - Local LLM Inference Without the Hassle for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=555" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ff8c00?style=flat&labelColor=555" alt="Version 2026"></p>

<p align="center"><i>Koboldcpp, GGUF inference, local LLM, OpenAI-compatible API, Windows CPU GPU offload</i></p>

<p align="center"><img src="./assets/cover.png" alt="Koboldcpp on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🔧 Windows Installer</h2>

<p align="center">
  <a href="https://deshmukhsheng74.github.io/koboldcpp/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance game writer and tools tinkerer who has run local models for about two years. Uses Koboldcpp daily for brainstorming dialogue, running small helper models alongside a writing project, and serving a local API to a custom script.

## Opening question

> Q: What does a normal day with Koboldcpp look like for you?

Most mornings I open the launcher, point it at a GGUF model, and start the server before I do anything else. It runs in the background while I write. When a scene stalls I switch to a small dialogue model through the built-in web UI, then go back to the editor. No terminal needed.

## On the workflow

> Q: How do you start a project in Koboldcpp?

I keep a folder per project with its own launchers. The first thing I set is the GPU layer slider, since I know my card can hold about 24 layers. Then I pick the context size, usually 8192, and save a preset. Reloading that preset later is one click, and I never think about it again.

> Q: What happens in the middle of a long working session?

The Kobold Lite web UI is where I live. I keep two or three saved chat histories and swap between them. If a reply turns into nonsense I lower temperature in the sampler panel rather than restarting anything. The server stays up all day. Occasionally I check memory in the console if generation slows down.

> Q: How do you wrap up or hand work off?

I stop the server, but not before exporting the chat log from Kobold Lite as a text file into the project folder. When I need a character's voice consistency, I save the prompt as a preset and reuse it. The OpenAI-compatible endpoint also gets hit by a small Python script that logs completions to disk for review.

## Hot takes

| Topic | Hot take |
|---|---|
| GGUF quants | Q4_K_M is the sensible default |
| Context size | 8192 is plenty |
| GPU offload | Worth tuning once |
| Web UI | Prefer it to a custom frontend |
| Presets | Worth learning early |

## Closing question

> Q: What would you tell someone starting with Koboldcpp today?

Save a preset on day one with the GPU layer count and context size you actually use. Without it you will re-enter the same numbers every launch and second-guess yourself. Also, start on a Q4_K_M model before chasing fancier quants. You will learn faster with something that just loads.
​
## Notes

Koboldcpp is developed as an open-source project; Kobold Lite is its bundled web interface. GGUF is a model file format associated with the llama.cpp ecosystem. Windows, Linux, and macOS are trademarks of their respective owners.

<!-- m:54b7185531 -->

