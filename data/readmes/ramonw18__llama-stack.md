<h1 align="center">Llama Stack - Local Inference API Layer on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-166534?style=flat" alt="Release v1.0"></p>
​
<p align="center"><i>Llama Stack, unified provider API, open model inference, agent workflows, Windows setup</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llama Stack on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Open the Setup Guide</h2>

<p align="center">
  <a href="https://ramonw18.github.io/llama-stack/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

The user is an independent ML engineer who builds internal tooling for small language model apps. They have run Llama Stack on Windows for about eight months, mostly wiring local inference behind a single API so their tools stay provider-agnostic.

## Opening question

> Q: What does a normal day with Llama Stack actually look like for you?

Most mornings start with a quick check that the inference endpoint is up, then I spend the day switching between providers without touching app code. The provider abstraction is the whole point for me: my client talks to one API, and I decide per request whether it hits a local model or a hosted one.

## On the workflow

> Q: How do you start a new project in Llama Stack?

I scaffold from the Windows setup scripts, then define providers in the stack config before writing any app logic. Getting the provider list settled first sounds boring, but it saves rework later when a model swap turns out to be a one-line config change instead of a refactor.

> Q: What does the middle of a working session look like?

Lots of tool calling loops. I watch the agent turn over requests, check which tools fired, and tweak the tool definitions when a call misfires. The tool calling support is where most of my time goes, and being able to log every tool invocation has caught more bugs than any debugger.

> Q: How do you finish and hand off a project?

I run the eval workflow before calling anything done. A fixed set of prompts goes through the eval runner, and I compare scores across providers so I know a downgrade is actually reasonable. Then the stack config and eval results ship together, which makes handoff to a colleague painless.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Provider abstraction | worth learning early |
| Tool calling | where the real work is |
| Eval workflows | skip them and regret it |
| Config files | best kept at defaults |
| Model swapping | overrated in 2024 |
​
## Closing question

> Q: What would you tell someone starting with Llama Stack today?

Pin your provider config as a file from day one, not per-machine settings. I learned that after hunting a bug that only reproduced on a colleague's laptop. Once the stack config lives in the repo, onboarding and provider swaps both get dramatically calmer.

## Notes
​
Llama Stack is an open source project; Windows setup scripts and provider integrations may change between releases. This page is an independent write-up and is not affiliated with or endorsed by the project's maintainers.

<!-- m:24566801d6 -->

