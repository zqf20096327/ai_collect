<h1 align="center">Humanloop - Prompt Versioning and LLM Evaluation Workspace on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-8957e5?style=flat" alt="Release 2026"></p>

<p align="center"><i>Humanloop - prompt versioning, LLM evaluation, dataset logging, model comparison</i></p>

<p align="center"><img src="./assets/cover.png" alt="Humanloop on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Setup Button</h2>

<p align="center">
  <a href="https://rao271.github.io/humanloop/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An ML product engineer at a mid-sized SaaS company, using Humanloop for about eighteen months. They maintain the prompt library and run weekly evaluation passes on a support-assistant feature, mostly from a Windows 11 laptop.

## Opening question

> Q: What does a normal day with Humanloop actually look like for you?

Most mornings I open the project and check the latest logged calls from staging. The dataset view lets me filter by thumbs-down ratings, then I open a handful of those traces side by side. If a pattern shows up, I draft a prompt change and queue an evaluation run before lunch.

## On the workflow

> Q: How do you start a new project or prompt from scratch?

I create the prompt in the editor, pin a model and temperature, then immediately attach a small golden dataset I keep in a CSV. Importing that dataset is the step people skip. Without it, you are just guessing. The version history starts recording from the first save, which makes rollbacks painless later.

> Q: What happens in the middle of a working session, when you are comparing runs?

I live in the comparison view. I select two or three prompt versions, run them against the same dataset, and read the side-by-side outputs with the evaluator scores next to each row. When something looks off, I open the individual trace and check the raw input and token counts.

> Q: How do you wrap up and hand work to the rest of the team?

Before I stop for the day, I label the winning version and write a short note on what changed. Then I export the evaluation results as CSV for the PR description. The review queue helps too. I assign a few flagged traces to a teammate so they can approve or reject them on their own schedule.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Prompt versioning | worth learning early |
| Temperature | best kept at defaults |
| Dataset size | overrated past a few hundred rows |
| Online evals | overrated in 2024 |
| Review queue | the real daily driver |

## Closing question
​
> Q: What would you tell someone starting with Humanloop today?

Build a small golden dataset before you touch a single prompt. Ten to fifty labelled examples you actually trust will teach you more than any dashboard. Tag them consistently from day one, because retrofitting labels across a year of logged calls is miserable.

## Notes
​
Humanloop is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or endorsed by the vendor. Behaviour described reflects the writer's own experience on Windows 11.

<!-- m:f55e57f55d -->

