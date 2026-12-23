<h1 align="center">Letta Memgpt - Stateful Agent Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6366f1?style=flat" alt="Release v1.0"></p>
​
<p align="center"><i>Letta Memgpt, persistent memory agents, tiered memory management, self-editing memory blocks, local Windows deployment</i></p>

<p align="center"><img src="./assets/cover.png" alt="Letta Memgpt on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Download for Windows 10/11</h2>

<p align="center">
  <a href="https://brooks-fedor61.github.io/letta-memgpt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer who builds internal support bots for a logistics company. Two years running Letta Memgpt in production, mostly on Windows laptops for prototyping before pushing agents to shared servers. Agents handle ticket triage and remember customer history across sessions.

## Opening question

> Q: What does a normal day with Letta Memgpt actually look like for you?
​
Most mornings start in the agent config, checking what the memory blocks picked up overnight. I run the agent locally on Windows against a test ticket queue, watch how it edits its own core memory, then adjust the persona block if it is hoarding the wrong details. The self-editing memory is the feature I lean on every single day.

## On the workflow
​
> Q: How do you start a new agent project?

I copy a known-good agent file, strip the memory blocks back to just persona and human, and point it at a fresh SQLite or Postgres store. Setting the archival memory backend first matters, because migrating later is annoying. Then a short smoke run with five sample tickets before anything touches real data.

> Q: What do you watch in the middle of a working session?

The memory pressure and the tool call trace. When context usage climbs, I check whether the summarizer is actually moving facts into archival memory or just discarding them. If an agent starts repeating itself, the fix is usually tightening the core memory block limits rather than touching the prompt.

> Q: How do you finish and hand off an agent?

I export the agent configuration and the memory store together, then replay a fixed batch of tickets to confirm the recall is still right. The final check is reading the memory blocks by hand. If those are clean, whoever picks up the agent next has a decent starting point.

## Hot takes

| Topic | Hot take |
|---|---|
| Tiered memory | Worth learning early |
| Archival recall | Tune the embedding model first |
| Prompt tweaking | Overrated once memory works |
| Tool calling | Best kept at defaults |
| Long context | A crutch, not a plan |

## Closing question

> Q: What would you tell someone starting with Letta Memgpt today?

Set a hard character limit on your core memory blocks from day one. It forces the agent to be selective about what it keeps in context and pushes the rest into archival memory where it belongs. Loose blocks fill up fast and the recall quality quietly drops.

## Notes

Letta and MemGPT are names used by their respective owners. This page is an independent write-up and is not affiliated with or endorsed by the Letta project. Behavior described reflects the writer's own deployment experience on Windows.

<!-- m:61e75a1a16 -->
