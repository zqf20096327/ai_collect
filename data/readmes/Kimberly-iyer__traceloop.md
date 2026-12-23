<h1 align="center">Traceloop - LLM observability and agent tracing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ffa500?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Traceloop - LLM tracing, agent debugging, token tracking, prompt monitoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Traceloop on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ PowerShell Setup Button</h2>

<p align="center">
  <a href="https://kimberly-iyer.github.io/traceloop/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A senior backend engineer at a small e-commerce company who has been running Traceloop on a Windows workstation for about a year. Most of the work is triaging customer-facing agents, hunting bad traces, and tightening token spend before each release.

## Opening question

> Q: What does Traceloop look like on a normal Monday morning?

The first thing the engineer does is open the live trace feed and filter to yesterday's failed tool calls. Three or four agent runs usually need a second look. Clicking a trace walks the prompt, the model response, and the token count in one panel, so there is no digging through log files just to see what the model was actually asked.

## On the workflow

> Q: How does a new project get set up in Traceloop?

A new agent gets its own project and an environment tag before the first prompt ever ships. The engineer keeps staging and production apart from day one, because a shared project turns the trace feed into noise. Instrumenting with the SDK is a one-line change on the client, then the first traces show up within a minute.

> Q: What happens mid-session when an agent starts misbehaving?

The usual move is to open the trace view, pin the strange run, and compare it side by side with a healthy one from the same hour. The prompt panel makes the difference obvious, often a tool result that came back empty. From there the engineer adds a quick filter on that span type so the next occurrence is easy to spot.

> Q: How does a session end or ship?

Before a release, the engineer exports a filtered trace set to hand to QA, and saves the filters they used as a saved view so the next release starts from the same screen. The token spend dashboard gets checked against the previous week. If a specific prompt caused a spike, it gets flagged in the shared workspace.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Span naming | worth learning early |
| Alert thresholds | best kept at defaults |
| Sampling | overrated for small projects |
| Prompt versioning | underrated |
| Token dashboards | too many metrics |

## Closing question
​
> Q: What would you tell someone starting with Traceloop today?

Enable a per-environment project split on day one and never merge it back. A single shared staging and production project feels fine for the first week and becomes unreadable the first time an incident happens. The environment tag on every trace costs nothing to add early and is painful to retrofit later.

## Notes

Traceloop is a trademark of its respective owner. This page is an independent write-up for Windows users and is not affiliated with or endorsed by the Traceloop team. Product behavior may change between releases.

<!-- m:6c1711298b -->
