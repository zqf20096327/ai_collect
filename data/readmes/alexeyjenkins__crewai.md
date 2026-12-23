<h1 align="center">Crewai - Multi-Agent Orchestration Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Crewai, multi-agent workflows, role-based agents, task delegation, Windows automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Crewai on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">One-Click Setup</h2>

<p align="center">
  <a href="https://alexeyjenkins.github.io/crewai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
The user is a workflow automation engineer at a small logistics consultancy, three years into Crewai. They build agent crews that triage support tickets, pull data from internal APIs, and write handover reports, mostly as internal tools for operations teams.

## Opening question

> Q: What does a normal day with Crewai actually look like for you?

Most mornings start in the crew definition file, adjusting a role prompt or a task description. The concrete feature I lean on daily is task delegation: the manager agent hands subtasks to specialists and I can watch each handoff in the execution trace to see where reasoning went sideways.

## On the workflow

> Q: How do you start a new project in Crewai?

I sketch the crew as a YAML config first, one agent per responsibility, and wire tools only after the roles are stable. Starting in the Crew Studio visualizer helps, because I can see the task graph before any LLM call burns tokens on a bad structure.

> Q: What does the middle of a working session look like?
​
Mid-session is mostly trace reading. I keep the execution log open in a second terminal and step through each task's output. When an agent loops, I tighten its goal and add an explicit expected output schema, which usually fixes it in one rerun instead of five.
​
> Q: How do you finish and deliver a crew's output?

Delivery is the final task's expected output, usually structured JSON, which I validate before writing it to the shared drive. I set the crew's process to sequential for anything auditable, so the report lands in the same order every run and downstream tooling never breaks.

## Hot takes

| Topic | Hot take |
|---|---|
| Role prompts | worth learning early |
| Agent count | fewer than you think |
| Tool binding | best kept at defaults |
| Verbose mode | on during debugging |
| Custom tools | overrated in 2025 |

## Closing question

> Q: What would you tell someone starting with Crewai today?

Set `verbose=True` on every agent from day one and never turn it off while developing. Seeing each agent's reasoning in the console is the fastest way to learn how delegation actually behaves, and it saves hours of guessing when a crew quietly goes off script.

## Notes

Crewai is a trademark of its respective owner. This page is an independent overview and is not affiliated with or endorsed by the Crewai project. Behavior can differ between releases, so check the official documentation for current details.

<!-- m:328b5f6498 -->
