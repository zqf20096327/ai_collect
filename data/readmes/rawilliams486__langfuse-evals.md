<h1 align="center">Langfuse Evals - LLM Evaluation and Score Tracking on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-2ea44f?style=flat" alt="Release v1.0"></p>

<p align="center"><i>Langfuse Evals, LLM evaluation, prompt scoring, experiment comparison, dataset testing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Langfuse Evals on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Click to Install</h2>

<p align="center">
  <a href="https://rawilliams486.github.io/langfuse-evals/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An ML platform engineer working in-house for a coding assistant product, using Langfuse Evals for about a year to compare prompt versions and dataset runs before anything ships.
​
## Opening question

> Q: What does a typical day-to-day session look like for you?

I usually start with a few queued runs in the Experiments view. I open one run, scan the score columns, and jump into the traces where a grader flagged something odd. Most of my mornings are comparing two prompt versions side by side before deciding which one goes into the release.

## On the workflow

> Q: How do you start a new evaluation project?

I create a dataset first, usually by importing a JSONL file through the Datasets panel, then attach a prompt version from the Prompts tab. I set the scoring criteria before running anything, because backfilling scores after the fact is a chore nobody on the team wants to do twice.

> Q: What do you lean on in the middle of a session?
​
The Score Configs screen. When two runs disagree on the same example, I pull the trace side by side and check which rubric the model grader is actually applying. Half the time the disagreement is a vague rubric, not a bad model output. Fixing the rubric beats rerunning everything.

> Q: How do you wrap up and hand results off?

I export a comparison CSV and drop it into the review doc. If we are shipping, I link the winning run and the specific traces behind it. The other team can regrade without asking me for access, which saves us a meeting on Friday.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Numeric scores | Overrated on their own |
| LLM-as-a-judge | Best kept at defaults |
| Rubrics | Worth learning early |
| Dataset size | 100 examples beats 10,000 |
| Prompt versions | Tag every single one |

## Closing question

> Q: What would you tell someone starting with Langfuse Evals today?
​
Set a version tag on every prompt before your first run. Not later, not "once it works." The moment you have two untagged runs with similar names in the Experiments list, you will lose an afternoon figuring out which was which. Tags take five seconds and save that.

## Notes

Langfuse is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or endorsed by the Langfuse project or its maintainers.

<!-- m:f0a1510805 -->

