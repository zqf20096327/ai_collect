<h1 align="center">Xinference - Unified Model Inference Server for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-166534?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Xinference, local model serving, unified API, Windows inference, open models</i></p>

<p align="center"><img src="./assets/cover.png" alt="Xinference on Windows, reference page banner" width="100%"></p>

<h2 align="center">PowerShell Setup Button</h2>

<p align="center">
  <a href="https://oksanasolutions35.github.io/xinference/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A machine learning engineer at a small applied AI studio, running Xinference on a Windows 11 workstation for about eighteen months. Most days involve serving a mix of language, image, and speech models to internal tools and client demos.

## Opening question

> Q: What does a typical day with Xinference actually look like?

Most mornings start with `xinference-local` running in a terminal, then I launch the web UI to check what is loaded. I keep two or three LLMs resident and swap a vision model in for afternoon work. The unified endpoint means my client code does not change when the model behind it does.

## On the workflow

> Q: How do you start a new project in Xinference?

I open the web UI, go to the Launch Model panel, and pick the model by family rather than by filename. I set the replica count to one and pin the quantization before launching. That pinning step saves me from accidentally pulling the wrong variant when I revisit the project a week later.

> Q: What does the middle of a working session look like?

A lot of it is the Running Models tab and the request logs. I watch token throughput while adjusting parameters, and when a model stalls I restart just that replica instead of the whole server. The built-in chat panel is where I sanity-check prompts before touching any application code.

> Q: How do you finish and hand off the work?

I export the model configuration and keep a short note of the exact model UIDs I used. Handoffs go out over the OpenAI-compatible endpoint, so the receiving team points their client at our host and port. I run a final test call against each model before calling it done.

## Hot takes

| Topic | Hot take |
|---|---|
| Unified API | worth learning early |
| Quantization | smallest size is overrated in 2025 |
| Model pinning | best kept at defaults |
| Web UI | underrated for debugging |
| Multi-replica | worth it only past two clients |

## Closing question

> Q: What would you tell someone starting with Xinference today?

Pin your model UIDs explicitly from day one. It is a small setting in the launch dialog, but it keeps projects reproducible when model catalogs shift underneath you. Beyond that, learn the OpenAI-compatible endpoint first, because everything else builds on it.
​
## Notes

Xinference is an open source project maintained by its contributors. Windows is a supported platform, and model availability depends on the upstream catalogs at the time you launch. This page is an independent write-up and is not affiliated with the project maintainers.

<!-- m:fd0d8b71ac -->

