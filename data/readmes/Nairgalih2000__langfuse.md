<h1 align="center">Langfuse - LLM Observability and Trace Debugging for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Langfuse, LLM observability, prompt tracing, model evaluation, Windows SDK</i></p>

<p align="center"><img src="./assets/cover.png" alt="Langfuse on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>
​
<p align="center">
  <a href="https://nairgalih2000.github.io/langfuse/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A platform engineer at a twelve person AI startup, running a support assistant that answers customer tickets. They have used Langfuse for about a year, mostly to find out why the assistant gives a wrong answer on a Tuesday morning and not on a Monday afternoon.

## Opening question

> Q: What does a normal day with Langfuse actually look like for you?

The day usually starts in the Traces view, filtered to the last hour of production traffic. A support question came in overnight, the answer was bad, and I want to see the exact prompt, the retrieved context, the model response, and the latency. From there it is mostly clicking through spans until one of them looks wrong.

## On the workflow

> Q: How do you start a new project?

Sparse, deliberately. I create the project, copy the key pair into our secret store, and wire the SDK into a single service first. I add session and user IDs to the trace metadata before touching anything else, because without those two fields the trace list is just a wall of noise nobody can read later.

> Q: What happens in the middle of a working session, when you are actually debugging?

I stay in the trace detail view and expand spans one at a time, comparing the prompt that was sent against the prompt template in the repository. If the mismatch is real, I open a prompt version in the Prompts section and test a change against a saved dataset. That loop is where most of my time goes.
​
> Q: How do you finish a session or hand findings to someone else?

Scores are how I close things out. I attach a score to the trace, add a short comment, and create a saved filter or a dataset item so it can be replayed later. When I hand it to a colleague, I send the filtered trace URL rather than a screenshot. The URL carries the filter, the span, and the score.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Trace sampling | keep everything until it hurts |
| Scores | worth adopting early |
| Prompt versions | overrated at small scale |
| Dashboards | best kept at defaults |
| Self hosting | more work than it sounds |


## Closing question

> Q: What would you tell someone starting with Langfuse today?

Tag every call with a session ID and a user ID from the very first request. It costs one line in the SDK and it turns a flat list of traces into something you can actually search during an incident. Everything else, including scores and prompt versions, is easier once that habit is in place.

## Notes
​
Langfuse is developed and maintained by the Langfuse team. This page is an independent write up and is not affiliated with or endorsed by the project. Windows is a trademark of Microsoft Corporation.

<!-- m:dc802eb832 -->
