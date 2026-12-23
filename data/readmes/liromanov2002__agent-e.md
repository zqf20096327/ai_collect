<h1 align="center">Agent E - Desktop Task Automation and App Control on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-8957e5?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Agent E - task scheduling, scripted workflows, app control, Windows desktop automation</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Agent E on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Start the Installer</h2>

<p align="center">
  <a href="https://liromanov2002.github.io/agent-e/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A operations coordinator at a small logistics firm, three years on Agent E. Runs nightly report pulls, reconciles spreadsheets across three apps, and schedules recurring desktop jobs that used to eat whole mornings.

## Opening question

> Q: What does a normal day with Agent E actually look like for you?

Most mornings start with the Task Scheduler queue. I check what fired overnight, confirm the report pulls landed in the right folders, and re-run anything that tripped. The rest of the day I build or tweak workflows in the Workflow Builder, usually when someone asks for a new export or a handoff between two apps.

## On the workflow

> Q: How do you start a new automation project?

I open the Workflow Builder and start from a blank canvas rather than a template. First I drop in the App Control step for whichever program I am driving, map the window and the fields, then add a Schedule trigger. Getting the trigger right at the start saves rework later.

> Q: What does the middle of a working session look like?

Lots of time in the Step Inspector. I run the workflow in Test Mode on a single record, watch the log pane for failures, and adjust wait times or selectors. When something breaks, the run log usually points straight at the step, so debugging is mostly reading rather than guessing.

> Q: How do you wrap up and hand off?

Before I call it done I run a full pass in the Run History, check that outputs match the previous manual run, then export the workflow as a package so a colleague can import it. I also add a short note in the workflow description, because future me forgets why a wait is there.

## Hot takes

| Topic | Hot take |
|---|---|
| Templates | overrated, blank canvas is faster |
| Wait timers | best kept at defaults |
| Global variables | worth learning early |
| Log verbosity | turn it up, always |
| Nested loops | avoid unless truly needed |
​
## Closing question

> Q: What would you tell someone starting with Agent E today?

Set your log retention to 30 days on day one. You will not care until a workflow fails at 2am and you need to see what happened the night before. Everything else you can learn as you go, but the log history is the thing you cannot get back.

## Notes

Agent E is a third-party desktop automation tool. Windows, Excel, and other application names are trademarks of their respective owners. Workflow behavior may change between Agent E releases, so check the changelog after updates.

<!-- m:3fc65a6977 -->
