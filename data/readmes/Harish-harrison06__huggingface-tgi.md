<h1 align="center">Huggingface Tgi - Local LLM Serving Toolkit for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=161b22" alt="Version v1.0"></p>

<p align="center"><i>text generation inference, continuous batching, token streaming, tensor parallelism, Windows LLM server</i></p>

<p align="center"><img src="./assets/cover.png" alt="Huggingface Tgi on Windows, reference page banner" width="100%"></p>

<h2 align="center">📀 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://harish-harrison06.github.io/huggingface-tgi/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small applied AI consultancy who has run Huggingface Tgi for about two years, mostly standing up chat and summarization endpoints for clients who want models on their own hardware.

## Opening question

> Q: What does a normal day with Huggingface Tgi actually look like for you?

Most mornings start with `tgi serve` pointed at a model directory, then watching the request log to see how batching behaves under real traffic. I spend more time tuning `--max-batch-prefill-tokens` and `--max-concurrent-requests` than I ever expected, but that is where the latency wins live.

## On the workflow

> Q: How do you start a new deployment?

I copy a known-good launch command into a small `.bat` or PowerShell wrapper and change only the model path and port. Setting `--sharded true` and a tensor parallel size up front saves rework later, because discovering you need sharding after the fact means restarting everything and re-measuring throughput.

> Q: What does the middle of a session look like?

That is log-watching and load testing. I fire requests with a loop script and watch `--max-input-length` and `--max-total-tokens` against real prompts. If p95 latency creeps up, the first thing I check is whether prefill is starved, not whether the model is slow.

> Q: How do you finish and hand a deployment over?

I pin the exact launch arguments in a README for the client, confirm streaming works through the `/generate_stream` endpoint with curl, and note the token limits. The handover is the argument list plus a health check, not a fancy dashboard.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Tensor parallelism | worth learning early |
| Default batch settings | best kept at defaults |
| Prefix caching | overrated for small models |
| Quantization | test before trusting |
| Streaming endpoint | always demo this first |

## Closing question

> Q: What would you tell someone starting with Huggingface Tgi today?
​
Set `--max-total-tokens` explicitly from day one. The default is generous, and generous defaults are how you get silent truncation on long prompts and wonder why answers got worse. One number, set early, saves a lot of confusion later.

## Notes
​
Huggingface Tgi is a project of Hugging Face, Inc. This page is an independent write-up and is not affiliated with or endorsed by Hugging Face. Names and marks belong to their respective owners.

<!-- m:663be77434 -->
