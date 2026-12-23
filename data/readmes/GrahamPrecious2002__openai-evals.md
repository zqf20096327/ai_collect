<h1 align="center">Openai Evals - LLM Evaluation Framework for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-44cc11?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-ff8c00?style=flat&labelColor=555" alt="Release 2026"></p>

<p align="center"><i>Openai Evals, LLM testing, prompt evaluation, model benchmarking, eval registry</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Openai Evals on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Get Started on Windows</h2>

<p align="center">
  <a href="https://grahamprecious2002.github.io/openai-evals/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A machine learning engineer at a small document-processing startup, using Openai Evals for about two years to regression-test extraction prompts and compare model versions before shipping changes to production.

## Opening question

> Q: What does a normal day with Openai Evals look like for you?

Most mornings start with `oaieval` pointed at a fresh prompt variant and a registry eval like `fact.yaml`. I scan the per-sample results for regressions, then decide whether the change is real or noise. That loop, prompt edit, run eval, read samples, repeats more than anything else.

## On the workflow

> Q: How do you start a new project or eval from scratch?

I copy the closest registry eval into a local folder, rename it, and edit the YAML. The eval registry works as a reference here: seeing how other people structured their graders saves time. Then I register a new eval class and run it against a small slice before running the whole thing.

> Q: What does the middle of a working session look like?

Heavy iteration. I use `oaieval gpt-4o my-eval` in one terminal and keep the JSONL output in another, spot-checking samples as they land. When something looks off, I tweak the classification or match grader and rerun only the failing subset. The per-sample metrics in `oaievalset` matter more to me than the final score.

> Q: How do you finish up and hand results to the team?

I benchmark the final candidates with `oaievalset`, export the JSONL, and drop a summary into our doc. The exact-match and includes graders give clean numbers, and the recorded samples let reviewers sanity-check edge cases. Nothing gets shipped without a report attached.

## Hot takes

| Topic | Hot take |
|-------|----------|
| Model-graded evals | worth learning early |
| Registry evals | good reference, not gospel |
| Sample review | more valuable than final scores |
| Custom graders | write your own before tuning prompts |
| Eval count | fewer, sharper evals beat many broad ones |

## Closing question

> Q: What would you tell someone starting with Openai Evals today?
​
Start with the registry evals, but adopt one habit from day one: always inspect the per-sample JSONL output, not just the aggregate accuracy. The scores lie by omission; the samples tell you why a prompt actually fails. That habit shaped every eval I have written since.

## Notes

Openai Evals is an open-source project maintained by OpenAI. OpenAI and related names are trademarks of their respective owner. This page is an independent write-up and is not affiliated with or endorsed by OpenAI.

<!-- m:db4d91efe8 -->
