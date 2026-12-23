<h1 align="center">Griptape - Agent Framework for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-f59e0b?style=flat" alt="Version 2026"></p>

<p align="center"><i>Griptape, AI agents, Python workflows, local LLMs, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Griptape on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Launch the Installer</h2>

<p align="center">
  <a href="https://martha-dev-2745.github.io/griptape/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A contract Python developer who builds internal automation tools for small logistics firms. They have used Griptape for about eighteen months, mostly wiring LLM agents into order-tracking and document-triage workflows that run on office desktops.

## Opening question

> Q: What does a normal day with Griptape actually look like for you?

Most mornings start with a prompt I want to test against a local model. I run it through a small `Agent` with a `PromptTask`, watch the output, then attach a `Tool` only when the task genuinely needs to touch something outside the model. The rest of the day is editing task structures and re-running them.

## On the workflow

> Q: How do you start a new project in Griptape?

I create a fresh environment, drop in a `requirements.txt`, and write a single Python file with one `Agent` and one `PromptTask` before anything else. If the bare prompt does not produce something useful, no amount of tool wiring will save it. I also keep a `config` directory for model settings from the start.

> Q: What does the middle of a session look like?

Lots of iteration on `Tasks` and `Structures`. When a chain gets messy I switch to a `Pipeline` and print each task's output as it runs. The `Workflow` class with its parent and child task relationships is what I reach for when steps depend on each other. Debugging is mostly reading printed `Task` output.

> Q: How do you finish and hand over a project?
​
I pin model settings in a config file, write a short `run.py` entry point, and make sure the `Agent` can run fully offline against a local model so the client is not dependent on an API key. Then I record a two-minute screen capture of the tool answering a real question.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Prompt tasks | best kept simple |
| Tool counts | overrated past three |
| Local models | worth the setup time |
| Workflows | worth learning early |
| Logging | turn it on from day one |

## Closing question
​
> Q: What would you tell someone starting with Griptape today?

Start with one `PromptTask` and a local model before you touch anything else. Get comfortable reading its output and adjusting the prompt. Add a `Tool` only when the task cannot be done with text alone. The habit of testing small saves you from building large structures that quietly do nothing.

## Notes

Griptape is an open source project maintained by Griptape, Inc. Model providers and local runtimes referenced here belong to their respective owners. Behaviour may differ across framework versions.

<!-- m:d37d79fdd8 -->
