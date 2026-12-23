<h1 align="center">Llama Factory - Multi-GPU LLM Fine-Tuning Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Llama Factory - LLM fine-tuning, DPO training, RLHF alignment, multi-GPU</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llama Factory on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Run the Setup</h2>

<p align="center">
  <a href="https://chaochavez6098.github.io/llama-factory/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A contract ML engineer who fine-tunes open weight models for clients, usually SFT runs followed by a DPO pass. Has used Llama Factory for about two years, mostly on a dual GPU Windows workstation, and delivers adapted checkpoints and configs rather than hosted endpoints.

## Opening question

> Q: What does a normal day with Llama Factory actually look like?

Most mornings start with `llamafactory-cli train` pointed at a YAML I edited the night before, watching loss and grad norm on the console. The web UI comes out when I want to sanity check a dataset or compare two adapter checkpoints side by side before burning another four hours of GPU time.

## On the workflow
​
> Q: How do you start a project in Llama Factory?

I copy a template YAML from `examples/`, strip it down to the model path, dataset, and output dir, then run a one epoch smoke test with `max_samples` set low. If the loss curve is sane and the adapter writes to disk, the real run is just changing numbers. Starting from the UI loses me reproducibility.

> Q: What does the middle of a session look like?

It is mostly babysitting the Dataset panel and the trainer log. I keep an eye on effective batch size and whether grad accumulation is doing what I think. When a run stalls I drop to the CLI and rerun the last config with `cutoff_len` reduced, which is faster than debugging inside the web UI.

> Q: How do you finish and deliver a job?
​
I merge the LoRA adapter into the base with `llamafactory-cli export`, confirm the merged model loads clean, then hand over the merge config alongside the adapter and the exact YAML. Clients get reproducibility over a pretty demo. The `export` step is also where I catch tokenizer mismatches before they become their own support ticket.

## Hot takes

| Topic | Hot take |
|---|---|
| Web UI | good for demos, skip it for real runs |
| LoRA rank | best kept at defaults until evals say otherwise |
| DeepSpeed | worth learning early on multi GPU |
| Dataset format | shared schema, stop inventing your own |
| RLHF | overrated until SFT and DPO are solid |

## Closing question

> Q: What would you tell someone starting with Llama Factory today?

Pin your config as a YAML file from the first run and treat the web UI as a viewer, not the source of truth. Set `save_steps` and keep every checkpoint, because the run you want to roll back to is always one you did not expect to need.

## Notes

Llama Factory is an open source project maintained by its own contributors. Model weights, tokenizers, and training datasets carry their own licenses from their respective publishers. Windows behaviour can differ across driver and CUDA versions, so confirm against the project's own documentation.

<!-- m:5f8bea2f30 -->

