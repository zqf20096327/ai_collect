<h1 align="center">Ragas - LLM Evaluation Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat&labelColor=24292e" alt="Version 2026.1"></p>

<p align="center"><i>Ragas, LLM evaluation, RAG metrics, test datasets, retrieval quality</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ragas on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download for Windows 10/11</h2>
​
<p align="center">
  <a href="https://johngoel2000.github.io/ragas/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A machine learning engineer at a small document search company, three years into building retrieval augmented generation pipelines, who has used Ragas for about eighteen months to score retrieval and generation quality before every release.

## Opening question

> Q: What does a normal day with Ragas look like for you?

Most mornings start with `ragas evaluate` on the last night's regression run. The engineer pulls the per metric breakdown from the results table, checks faithfulness and answer relevancy first, and only then reads context precision if something looks off. It is a fifteen minute ritual that decides whether the day is debugging or shipping.

## On the workflow

> Q: How do you start a project in Ragas?

> A: It starts with the `EvaluationDataset` object. The engineer builds a JSONL of question, ground truth, and retrieved contexts from a handful of real support tickets, loads it with `SingleTurnSample`, and keeps it under fifty rows. Small honest datasets beat big synthetic ones every time, because a noisy dataset makes every later metric untrustworthy.

> Q: What happens in the middle of a working session?

> A: That is where `evaluate()` and its metric wiring earn their keep. The engineer swaps the generation model, reruns the same dataset, and diffs the scores side by side. Mid session is usually spent on `context_recall` failures, tracing which retrieved chunks were missing and whether the retriever or the prompt is at fault.

> Q: How do you finish and deliver the results?

> A: Sessions end with a CSV export of the score table, usually pinned to the release tag. The engineer attaches the per sample rows to the pull request so reviewers can see which answers regressed. The habit is to link one bad example, not just the average, because averages hide the cases that get escalated.

## Hot takes

| Topic | Hot take |
|---|---|
| Synthetic data | Overrated in 2024 |
| Faithfulness | Best kept at defaults |
| Context recall | Worth learning early |
| Prompt tuning | Never the first fix |
| Score averages | Trust the worst example |

## Closing question
​
> Q: What would you tell someone starting with Ragas today?

> A: Lock your test dataset first, before touching a single metric. The engineer's rule is one JSONL file, checked into git, never edited during a scoring run. If the dataset changes between runs, no metric comparison means anything, and you will chase ghosts for a week.

## Notes

Ragas is an open source evaluation framework maintained by its project team. Metric names and results formats may change between releases, so pin a version for reproducible scoring. Windows 10 and 11 are the platforms referenced here.

<!-- m:fd9d2ba07d -->

