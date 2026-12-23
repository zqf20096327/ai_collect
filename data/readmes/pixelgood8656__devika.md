<h1 align="center">Devika - Local AI Coding Agent on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-2563eb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Devika, local AI coding agent, Windows dev workflow, autonomous task runner, code planning</i></p>

<p align="center"><img src="./assets/cover.png" alt="Devika on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Setup Assistant</h2>

<p align="center">
  <a href="https://pixelgood8656.github.io/devika/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A backend contractor who builds internal tools for small logistics firms. They have run Devika for about eight months, mostly to scaffold services, wire up scripts, and let it handle the boring middle of a feature while they review each step.

## Opening question

> Q: What does a normal working day with Devika actually look like?

They start by typing the task in plain English, something like "add pagination to the shipments endpoint." Devika's planner breaks that into steps in the Plan panel, and the user edits or drops steps before anything runs. Then it writes the code and executes commands in the terminal view while they watch.

## On the workflow

> Q: How do you kick off a new project in Devika?

They open a fresh workspace, point Devika at the repo folder, and drop a short context file with stack notes and conventions. The first prompt is usually scoped tight, like "scaffold the project structure and a health check route." Devika's step planner returns a numbered plan they can trim before hitting run.

> Q: What happens in the middle of a long session?

The Agent panel is where the work happens. Devika executes each step, and the user pauses after two or three to read diffs in the editor view. If a step goes sideways, they edit the step's prompt inline and re-run just that step rather than restarting the whole task.

> Q: How do you wrap up and hand work off?

They use the task log to check what actually changed, then run Devika's summarise step so the commit message writes itself. Anything half-done gets moved to a scratch task instead of being deleted, which keeps context around for the next morning.

## Hot takes

| Topic | Hot take |
|---|---|
| Autonomy | keep it on low until you trust the plan |
| Plan editing | worth learning early |
| Context files | best kept short and blunt |
| Terminal view | overrated once logs are clean |
| Multi-step tasks | split them smaller than feels natural |
​
## Closing question

> Q: What would you tell someone starting with Devika today?

Turn on step confirmation before anything else. Watching Devika propose its plan and approving each step one at a time teaches you where it guesses, and after a week you can loosen it. Skipping that setting first is how people end up with surprise diffs.

## Notes

Devika is an independent project; Windows and GitHub are trademarks of their respective owners. Behaviour and available options may differ between releases, so check the project's own documentation for the current version.

<!-- m:bc7d620ff5 -->
