<h1 align="center">Promptfoo - LLM Evaluation and Red-Teaming CLI for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Promptfoo - LLM testing, assertion scoring, red teaming, model comparison</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Promptfoo on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download and Install</h2>
​
<p align="center">
  <a href="https://lukmandelgado.github.io/promptfoo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An AI safety engineer at a mid-sized fintech, who has used Promptfoo for about two years to run regression suites before every prompt or model change. Most of that work is catching silent quality drops before customers do.

## Opening question

> Q: What does a normal day with Promptfoo look like for you?

Honestly, `promptfoo eval` is the first thing I run each morning. Our suite lives in a YAML config with about 220 test cases, and it grades outputs with assertions like `contains` and `llm-rubric`. If the pass rate dips, I open the viewer and read the failed cases before anyone else.

## On the workflow

> Q: How do you start a new project in Promptfoo?

I scaffold a YAML config straight from the docs and start with a handful of `tests`, not fifty. Each test gets a prompt plus at least one assertion. I run `promptfoo eval` immediately, even with bad cases, because seeing real output in the viewer teaches me more than theorising for an hour.

> Q: Where do you spend most time in the middle of a session?

The side-by-side comparison view. I list two or three model providers under `providers`, run one eval, and let the diff columns argue it out. Assertions like `similar` and `javascript` keep it honest. I tune prompts based on what actually fails, not what looks tidy in my head.

> Q: How do you wrap up and share results?

I export the eval results and the viewer output for the review. If a prompt is headed for production, I also run `promptfoo redteam` on it first and attach any findings. The config file goes into the repo, so the next person reruns the same suite with one command.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Assertions | worth writing before prompts get clever |
| redteam | run it early, not before launch |
| llm-rubric | best kept specific and short |
| Providers | pin versions, always |
| YAML | worth learning early |

## Closing question

> Q: What would you tell someone starting with Promptfoo today?

Commit your first YAML config and run `promptfoo eval` before you write a polished prompt. Adopting the habit of one assertion per test case from the first session means every later change gets checked, and the suite grows with you instead of being rebuilt later.

## Notes

Promptfoo is an open source project maintained by its own team, and this page is an independent write-up, not an official vendor page. The views above are one practitioner's opinions. Refer to the project's own documentation for current licensing and support details.

<!-- m:29598aeefe -->

