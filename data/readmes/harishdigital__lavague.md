<h1 align="center">Lavague - Browser Automation Agent Framework on Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a65c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Lavague, web agents, browser automation, natural language navigation, open source framework</i></p>

<p align="center"><img src="./assets/cover.png" alt="Lavague on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows Install Guide</h2>

<p align="center">
  <a href="https://harishdigital.github.io/lavague/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A QA automation lead at a mid-size insurance software vendor, three years with Lavague. The user builds browser agents that fill internal claims forms, pull policy data from legacy portals, and run nightly regression checks on customer-facing web apps.

## Opening question

> Q: What does a typical day with Lavague actually look like for you?
​
Most mornings start with a task that broke overnight. The agent that fills the claims intake form hit a redesigned field, so the user opens the YAML task definition, rewrites one instruction in plain English, reruns it headless, and watches the action log to confirm the fix. Afternoon is usually spent on new flows for the underwriting portal.

## On the workflow

> Q: How do you start a new agent project in Lavague?

> Q: What does the middle of a working session look like?

> Q: How do you wrap up and deliver an agent to your team?

The user begins with `lavague init`, picks the OpenAI or local model backend, and writes a first task in the YAML file. The scaffolded example task is edited rather than replaced, because the comments explain each field. Before adding any complexity, the user runs the task once in headed mode to watch the browser and confirm selectors resolve.

Mid-session is a loop between the action log and the YAML. When a step misses, the user inspects the recorded DOM snapshot, adjusts the instruction, and reruns just that task with the `--task` flag. Long sessions lean on the headless mode for speed, flipping to headed only when a selector needs eyeballing.

Delivery means packaging the YAML tasks and a pinned requirements file into the team repo. The user runs the full suite in CI against a staging URL, checks the HTML report, and tags the release. The README in the repo explains the environment variables the agent needs, so nobody debugs credentials on a Friday.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Headless mode | best kept at defaults |
| Task YAML | worth learning early |
| Local models | overrated for form filling |
| Action log | the real debugger |
| Prompt length | shorter than you think |

## Closing question

> Q: What would you tell someone starting with Lavague today?

> Q: What would you tell someone starting with Lavague today?

Adopt one habit from day one: keep the action log open in a second window on every run, even passing ones. It costs nothing and it is where every selector problem announces itself before it becomes a broken nightly. The second habit is versioning your task YAML in git, which takes ten seconds and saves an hour.
​
## Notes

Lavague is an open source project maintained by its contributors. Windows, browser engine names, and any model provider references are trademarks of their respective owners. Behavior described here reflects the user's experience; check the project repository for current documentation.

<!-- m:68d9d7c201 -->

