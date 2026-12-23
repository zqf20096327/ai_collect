<h1 align="center">Langsmith - LLM Tracing and Evaluation for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat" alt="Release 2026"></p>

<p align="center"><i>Langsmith, LLM tracing, agent evaluation, datasets, feedback collection</i></p>

<p align="center"><img src="./assets/cover.png" alt="Langsmith on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">🚀 Setup and Launch</h2>

<p align="center">
  <a href="https://olddat4bird05.github.io/langsmith/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A platform engineer at a mid-sized fintech, running about seven months with Langsmith. The work is agent pipelines for internal support tools, and most days end with the user reading traces to work out why a run went sideways.

## Opening question

> Q: What does a normal day of Langsmith use actually look like?

Most mornings start in the trace view, filtering recent runs down to the ones that ended in an error or a feedback score below three. From there the user opens a single run, walks the nested spans, and reads the prompt and tool calls side by side until the bad step shows itself.

## On the workflow

> Q: How do you start a new project in Langsmith?

Name the project after the pipeline, not the model. The user sets up one dataset before writing any code, seeds it with the last twenty real failures, and adds a couple of evaluators to it. That way the first experiment has something to compare against instead of a blank score.

> Q: What does the middle of a session look like?

A lot of time in the comparison view of two experiments, diffing outputs on the same dataset rows. When a change looks promising, the user saves the failing traces back into the dataset via the add to dataset button so the next run has to face them again.

> Q: How do you finish and deliver something?
​
Pick the experiment that wins, annotate the run with a release note, then export the results as a CSV for the pull request. The user also shares a filtered trace link in the ticket so reviewers can see the before and after without an account.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Online evaluators | worth learning early |
| Token counts | best kept at defaults |
| Trace naming | overrated in 2024 |
| Annotation queues | worth learning early |
| Custom metrics | overrated in 2024 |

## Closing question

> Q: What would you tell someone starting with Langsmith today?

Turn on feedback collection on day one, even if it is only a thumbs up and down from internal testers. The user says the trace data is useful, but the feedback column is what turns a pile of runs into a dataset you can actually evaluate against.

## Notes

Langsmith is a product of LangChain, Inc. All trademarks belong to their respective owners. Screens, panels, and evaluator names referenced here reflect the author's own experience and may change between releases.

<!-- m:431f26b7b3 -->
