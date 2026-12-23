<h1 align="center">Llm Cli Simonw - Prompt Streaming CLI for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3fb950?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Llm Cli Simonw, prompt piping, token usage reporting, scripted LLM calls, Windows CLI tool</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llm Cli Simonw on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Get It for Windows 10/11</h2>
​
<p align="center">
  <a href="https://mehmet-team16.github.io/llm-cli-simonw/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer who runs batch summarization and log triage scripts against several LLM providers. Has used Llm Cli Simonw for about two years, mostly inside scheduled jobs and CI steps where a shell script has to talk to an API and exit cleanly.

## Opening question

> Q: What does a normal day with Llm Cli Simonw actually look like for you?

Most mornings start with `simonw prompt --stream` piped from a file of log excerpts. The reply streams to stdout so I can watch it land, and the token counts print to stderr at the end. That separation matters: my scripts read stdout, my eyes read stderr.

## On the workflow

> Q: How do you start a new script or project that uses Llm Cli Simonw?

I keep a small `simonw.toml` per repo with the default model, temperature, and a named profile for each provider. Then it is just `simonw prompt --profile staging -f notes.md`. Profiles save me from retyping flags, and committing the file means the whole team runs the same defaults.

> Q: What does the middle of a working session look like?

Lots of iteration on the prompt file, with `simonw prompt --stream --usage` in one terminal. The `--usage` line is the one I check constantly, because a prompt that looks fine at 4k input tokens can quietly balloon once I add examples. I trim until the count stops surprising me.

> Q: How do you finish or hand off the output?
​
I write results with `simonw prompt -o out.jsonl --json` so each reply lands as one line. Downstream scripts parse that with jq. Before anything ships, I run the same command with `--dry-run` to confirm flags and resolved model, which has caught more than one copy-paste mistake.

## Hot takes

| Topic | Hot take |
|---|---|
| Streaming | Worth it for interactive runs, noise in batch jobs |
| Profiles | Worth learning early |
| Token budgets | Overrated until you pay the bill |
| JSON output | Best kept at defaults |
| Retries | Keep them short, fail loud |
​
## Closing question

> Q: What would you tell someone starting with Llm Cli Simonw today?

Set `max_tokens` in your profile from day one. Not because you will hit it, but because it forces you to think about reply length before the first surprise invoice. Everything else in the tool is easy to add later.

## Notes

Llm Cli Simonw is an independent command line tool. Model names, provider APIs, and pricing belong to their respective vendors and may change. Check the project release notes for behavior changes between versions.

<!-- m:9a645f9360 -->
