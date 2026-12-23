<h1 align="center">Trulens - LLM Evaluation and Observability on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-6f42c1?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Trulens, LLM observability, feedback functions, trace scoring, Windows dashboard</i></p>

<p align="center"><img src="./assets/cover.png" alt="Trulens on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 One-Click Setup</h2>

<p align="center">
  <a href="https://kofingo6701.github.io/trulens/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An ML engineer at a small applied research group, three years into building retrieval and chat assistants in Python. They use Trulens to record LLM traces, score them with feedback functions, and review the results locally on a Windows 11 workstation.
​
## Opening question

> Q: What does a typical day with Trulens actually look like for you?

Most mornings I wrap the app's entry point in `TruSession` and `TruChain`, then run a batch of prompts against the indices. In the afternoon I check the local dashboard and open the records that scored low on relevance, grading or groundedness, before I touch a prompt or a retriever.

## On the workflow

> Q: How do you start a new project in Trulens?
​
I begin with a tiny script that wraps only the chain I am debugging, with `TruRecorder` around the app and two or three feedback functions picked from the `trulens_eval` feedback library. That gives me a first comparable run quickly, and I only add more instrumentation once I can see what the records look like.
​
> Q: What happens in the middle of a working session?

I keep the dashboard open on a second monitor and re-run evaluation runs while I edit system prompts. Looking at record-level feedback scores side by side is where the real work happens. I use the record view to pull a single chain's inputs and outputs, compare it with an earlier run, and decide whether a change was worth keeping.

> Q: How do you wrap up and hand results to someone else?

Once a run is stable I export the app records from the dashboard or serialize the `TruSession` data to a file, and attach the feedback distribution to the review note. For a team review I usually pull a shortlist of low-scoring groundedness records into a CSV rather than sending the whole board.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Feedback functions | Start with three, not thirty |
| Dashboard | Worth opening daily |
| Groundedness | Best first metric to check |
| Trace depth | Trim it, read it faster |
| Custom scorers | Write them late, not early |

## Closing question

> Q: What would you tell someone starting with Trulens today?

Pick one feedback function you actually trust and attach it to every run from day one. Consistency across runs matters more than metric coverage, so a single groundedness score over a full week of traces will teach you more than a dozen uncorrelated ones.

## Notes

Trulens is an open source project maintained by its contributors. Python, Windows, and any third-party model or API names mentioned here are trademarks of their respective owners. This page is an independent write-up and is not an official Trulens document.

<!-- m:65158c0a66 -->
