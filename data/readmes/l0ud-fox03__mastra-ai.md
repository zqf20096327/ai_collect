<h1 align="center">Mastra AI - TypeScript Agent Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-7e57c2?style=flat&labelColor=161b22" alt="Version 2026"></p>

<p align="center"><i>Mastra AI - TypeScript agents, workflow orchestration, RAG pipelines, agent evaluation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mastra AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://l0ud-fox03.github.io/mastra-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small logistics software shop who has used Mastra AI for about a year. Most of the work is internal tooling: support-triage agents, document lookup over shipping contracts, and workflows that chain LLM calls with plain TypeScript logic.

## Opening question

> Q: What does a normal day with Mastra AI actually look like?

The morning usually starts in the local dev playground, running an agent against a handful of saved prompts to see what changed. From there it is mostly TypeScript: editing tools, tweaking a workflow step, then re-running the same scenario. The tracing view gets opened a lot when an agent picks the wrong tool.

## On the workflow

> Q: How do you start a new agent or workflow project?
​
Scaffold it with the Mastra CLI and keep the generated structure. Agents go in one folder, workflows in another, tools separately. The one thing worth doing early is wiring up a real model provider in the config instead of leaning on defaults, because half the odd behavior people report traces back to that.

> Q: What does the middle of a working session look like?

Lots of small loops. Change a tool's input schema, re-run the workflow in the playground, read the trace. The step-by-step trace is the useful part: when a multi-step workflow misbehaves, you can see exactly which step returned what, instead of guessing from the final output.

> Q: How do you wrap up and ship something?
​
Evaluation sets are where it ends. Before merging, the workflow gets run against a fixed set of test cases with a scorer attached, so a prompt tweak that fixes one case does not quietly break three others. Then it is a normal deploy, since everything is just TypeScript in the existing app.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Workflows | worth learning before agents |
| Tracing | the real debugging tool |
| Eval scores | best kept at defaults at first |
| Memory | overrated for internal tools |
| Tool schemas | worth tightening early |

## Closing question

> Q: What would you tell someone starting with Mastra AI today?

Set up an evaluation set on day one, even a tiny one with five cases. It feels like overhead until the first prompt change that looks fine in the playground and silently degrades real answers. After that, you will not run a workflow change without it.

## Notes

Mastra AI is an open source project maintained by its own team. This page is an independent write-up and is not affiliated with or endorsed by the Mastra AI maintainers. Product names and trademarks belong to their respective owners.

<!-- m:dbefdb7852 -->

