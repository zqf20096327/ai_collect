<h1 align="center">Mlflow Tracing - LLM Run Observability on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-2563eb?style=flat" alt="Release 2026"></p>
​
<p align="center"><i>Mlflow Tracing - LLM observability, agent debugging, span inspection, run traces</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Mlflow Tracing on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://chauh332.github.io/mlflow-tracing/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An ML platform engineer at a small document automation shop, on Windows, who has used Mlflow Tracing for about a year to debug retrieval agents and chat pipelines that keep failing in subtle, data-dependent ways.

## Opening question

> Q: What does a normal day of tracing look like for you?
​
The mornings usually start in the trace viewer, filtering runs from overnight traffic by duration or error status. If a retrieval chain went sideways, the span tree shows exactly which document lookup or tool call returned junk, and the inputs and outputs recorded on each span make the root cause obvious without adding print statements.

## On the workflow

> Q: How do you start a fresh project?

I don't overthink it. `mlflow.set_experiment("doc-agent")` goes at the top of the entry point, then a single `@mlflow.trace` decorator on the top-level agent function. The automatic span nesting for called functions and LLM clients handles the rest, and I get a usable tree within minutes.

> Q: What do you actually look at mid-session?
​
The span detail pane, mostly. When a run stalls or returns nonsense, I open the slowest child span and read the recorded inputs and outputs side by side. I also tag runs with `mlflow.update_current_trace` at branch points so I can filter for the exact code path that misbehaved.

> Q: How does a session end or a fix get delivered?

Before handing a bug to a teammate, I grab the run ID from the trace view and paste it in the ticket. `mlflow.search_traces` also lets me pull matching runs into a DataFrame for a quick postmortem, so the reproduction is anchored to a real recorded execution.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Nested spans | worth learning early |
| LLM autologging | best kept at defaults |
| Run filtering | underrated in day to day use |
| Trace size | easier to read than dashboards |
| Custom tags | do it from day one |

## Closing question

> Q: What would you tell someone starting with Mlflow Tracing today?

Add one custom tag or metadata key on every top-level trace from the first day, something like the document type or user tier. Six months in, that one field turns a noisy pile of traces into the only filter you actually use when a bug report lands.

## Notes

Mlflow and Mlflow Tracing are tools from the MLflow open source project. Windows 10 and Windows 11 are trademarks of Microsoft Corporation. All opinions here are the user's own.

<!-- m:485ceecae2 -->
