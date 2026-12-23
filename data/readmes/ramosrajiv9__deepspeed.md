<h1 align="center">Deepspeed - Distributed Training Optimizer for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-e11d48?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Deepspeed - distributed training, Windows 10/11, large model optimization, ZeRO, GPU clusters</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Deepspeed on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Open Install Guide</h2>
​
<p align="center">
  <a href="https://ramosrajiv9.github.io/deepspeed/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A senior ML engineer who has run Deepspeed on Windows for about three years, mostly training multi-billion parameter language models across mixed GPU workstations and cloud nodes. They also consult for small labs setting up their first distributed jobs.

## Opening question

> Q: What does a normal day with Deepspeed actually look like for you?

Most mornings start with a config check: I re-read the ZeRO stage in my `ds_config.json`, then launch a short smoke run through the launcher before committing GPU hours. The `deepspeed` CLI wrapper with its auto-filled environment variables is the part I touch every single day. After that it is training, monitoring loss curves, and adjusting batch sizes.

## On the workflow

> Q: How do you start a new training project in Deepspeed?

I begin with the `deepspeed` launcher on a single node and a tiny model, just to confirm the config parses and the optimizer sharding behaves. I keep `zero_optimization` stage numbers conservative at first, then bump them. The launcher command, not the Python script, is where most of my setup time goes.

> Q: What does the middle of a working session look like?

Lots of watching. I run the launcher with the auto-attach flags and tail logs for throughput and memory per rank. If a rank stalls, the first thing I check is whether offload settings in the config are hitting disk too hard. When a run is healthy, I mostly leave it alone and check in periodically.

> Q: How do you finish or hand off a run?
​
I checkpoint through the engine's save, then copy the sharded weights back to a single model with the checkpoint consolidation tool before anyone else touches it. The consolidated output is what colleagues actually want: a plain model directory they can load without knowing anything about ZeRO. I keep the shard files too, in case we need to resume.

## Hot takes

| Topic | Hot take |
|---|---|
| ZeRO stage 3 | overrated for smaller models |
| Offload | worth it only when memory-bound |
| Config JSON | worth learning early |
| Checkpointing | frequent and boring, never skip |
| Auto-attach | best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Deepspeed today?

> Q: What would you tell someone starting with Deepspeed today?

Set `zero_optimization` stage to 2 from day one and leave it there until you can explain your memory profile. People jump to stage 3 or CPU offload immediately and then debug communication overhead they never needed to introduce. Start simple, measure, then shard harder.

## Notes

Deepspeed is developed and maintained by Microsoft. Windows is a trademark of Microsoft Corporation. This page is an independent, user-written interview and is not affiliated with or endorsed by Microsoft or the Deepspeed project. Behaviour may vary by version.

<!-- m:00acf8bf6c -->
