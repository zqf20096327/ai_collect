<h1 align="center">Runpod Cli - GPU Cloud Command Line Tool for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat" alt="Version 2026"></p>

<p align="center"><i>Runpod Cli, GPU cloud CLI, pod management, template deployment, volume operations</i></p>

<p align="center"><img src="./assets/cover.png" alt="Runpod Cli on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Windows 10/11 Download</h2>
​
<p align="center">
  <a href="https://linhnet1992.github.io/runpod-cli/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A platform engineer at a small ML consultancy, using Runpod Cli on Windows 11 for about two years. Most days involve spinning up GPU pods for client training runs, managing network volumes between jobs, and tearing everything down before the billing clock gets ugly.

## Opening question

> Q: What does a normal day with Runpod Cli actually look like for you?

Most mornings start with `runpodctl pod list` to see what survived overnight, then `runpodctl pod create` for whatever training job got queued. The rest is `runpodctl pod stop` and the odd `runpodctl volume` call to move checkpoints around. It is a terminal loop, not a dashboard loop, and I prefer it that way.

## On the workflow

> Q: How do you usually start a project in Runpod Cli?

I keep a small set of template IDs in a scratch file and launch with `runpodctl create pod --templateId`. That beats clicking through the web console for the same image every time. If the template needs a tweak, I edit it once in the console, grab the new ID, and it is reusable.

> Q: What happens in the middle of a working session?
​
Mid-run is mostly `runpodctl get pod` for status and `runpodctl ssh` into the pod when something smells off. Volume work happens here too: I check what is mounted before a job restarts so checkpoints land somewhere that outlives the pod. The CLI is quieter than the console, which is the point.

> Q: How do you wrap up and deliver?

Before a client handoff I run `runpodctl get volume` to confirm the checkpoints are where I expect, pull anything local with `runpodctl volume` commands, then `runpodctl delete pod` so nothing idles on the GPU meter. A short shell history note with the template ID and volume name is my delivery documentation.

## Hot takes

| Topic | Hot take |
|---|---|
| Web console | great for exploring, bad for repeating |
| Template IDs | worth learning early |
| Shell aliases | underrated in 2024 |
| Interactive pods | fine, but stop them |
| Volume mounts | best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Runpod Cli today?

Adopt a naming convention for pods and volumes from day one, before you have twenty of them. Something like client-job-date in the name field. It sounds trivial, but it turns `runpodctl pod list` from a wall of IDs into a readable ledger, and cleanup stops being guesswork.
​
## Notes

Runpod Cli is a tool from Runpod. This page is an independent write-up and is not affiliated with or endorsed by Runpod. Product behavior and available commands may differ by version, so check the official documentation for your build.

<!-- m:d016573134 -->
