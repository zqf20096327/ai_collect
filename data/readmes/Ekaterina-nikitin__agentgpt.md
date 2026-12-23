<h1 align="center">Agentgpt - Autonomous Browser Automation Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-dc2626?style=flat" alt="Version 2026"></p>

<p align="center"><i>Agentgpt, browser automation, autonomous agents, Windows developer tools, web task automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Agentgpt on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Get Started on Windows</h2>

<p align="center">
  <a href="https://ekaterina-nikitin.github.io/agentgpt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA automation engineer who has used Agentgpt for about fourteen months, mostly to build browser agents that handle repetitive regression checks, form submissions, and data pulls from client portals.
​
## Opening question

> Q: What does a normal day with Agentgpt actually look like for you?

Most mornings I write one or two goal prompts and let the agent walk through a portal while I watch the action log. The part I lean on is the goal decomposition view, where Agentgpt splits a plain sentence like "log in and download last month's invoices" into named steps I can inspect before anything runs.

## On the workflow

> Q: How do you start a new automation project in Agentgpt?
​
I open a fresh agent session and write the goal in plain language first, then check the task tree Agentgpt generates. If the decomposition looks wrong I edit the goal wording rather than the steps, because the planner usually corrects itself faster that way. Only then do I attach credentials and a start URL.

> Q: What does the middle of a working session look like?

It is mostly babysitting the run log. When a selector breaks, the agent pauses on that step and I use the element inspector to repoint it, then resume from the failed node instead of restarting the whole goal. That resume-from-step behaviour saves me most of the time I used to lose on reruns.

> Q: How do you finish and hand off a task?
​
I export the finished run as a reusable agent definition, with the goal, step overrides, and variables bundled together. For clients I also export the run transcript as a log file, because the transcript is what proves the agent did what it claims. Then the definition goes into our shared task library.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Prompt length | shorter goals beat longer ones |
| Headless runs | overrated until the flow is stable |
| Selectors | worth learning early |
| Retries | best kept at defaults |
| Action logs | read them every single time |

## Closing question

> Q: What would you tell someone starting with Agentgpt today?
​
Adopt one habit from day one: run every new goal in step-by-step confirmation mode for its first three runs. Watching each action before it fires teaches you how the planner thinks, and you catch bad clicks before they become bad exports. Turn confirmation off only after the flow has proven itself.

## Notes

Agentgpt is a third-party framework; all trademarks and product names belong to their respective owners. Behaviour of browser agents can vary by site, browser version, and account permissions, so verify runs against your own environment.

<!-- m:20ab95dab1 -->

