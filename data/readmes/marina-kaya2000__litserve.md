<h1 align="center">Litserve - ML Model Serving Engine on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><i>Litserve, model serving, FastAPI deployment, batching, GPU workers</i></p>

<p align="center"><img src="./assets/cover.png" alt="Litserve on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Open the Setup Guide</h2>

<p align="center">
  <a href="https://marina-kaya2000.github.io/litserve/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small computer vision shop who has shipped models with Litserve for about two years. Their work is mostly turning trained checkpoints into endpoints that other teams can call without asking questions.

## Opening question
​
> Q: What does a normal day with Litserve actually look like?

Most mornings start with a `LitAPI` subclass and a model I have not touched in weeks. I run it locally with `server.run()`, watch the request log, and adjust `max_batch_size` based on how the traffic actually looks. The FastAPI layer is doing its thing underneath, so I rarely think about it.
​
## On the workflow

> Q: How do you start a new project?

I write the smallest `LitAPI` I can: `setup`, `decode_request`, `predict`, `encode_response`, nothing else. Then I run it with `uvicorn` or plain `server.run()` and hit it with curl before writing any client code. Getting the endpoint contract settled first saves a lot of rework later.

> Q: What does the middle of a session look like?

Lots of log reading. I flip `stream=True` on and off to compare latency, set `max_batch_size` and `batch_timeout` together, and use `spec` with `accelerator="cuda"` to keep the GPU worker busy. Profiling `predict` is usually where the real time goes.

> Q: How do you finish and hand things over?

I pin the model and any custom `LitAPI` logic in one module, keep `api_path` and `healthcheck` tidy, and ship the whole thing as a single process behind a reverse proxy. The handover note is short because the endpoint behaves the same locally and on the box.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Batching | Worth learning early |
| Streaming | Overrated for most internal APIs |
| GPU workers | Best kept at defaults |
| `LitAPI` structure | Keep it boring |
| Healthcheck | Do not skip it |

## Closing question

> Q: What would you tell someone starting with Litserve today?

Set `max_batch_size` explicitly on day one, even if it is 1. The default can surprise you once real traffic arrives, and knowing your batch ceiling early makes every later latency decision easier to reason about.

## Notes

Litserve is an open source project maintained by its contributors. Windows, FastAPI, and CUDA are trademarks of their respective owners. This page is an independent write up and is not affiliated with or endorsed by the Litserve maintainers.

<!-- m:ec9470503f -->
