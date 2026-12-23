<h1 align="center">Autogen - Multi Agent LLM Workflow Builder for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-23a5d5?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Autogen, multi agent workflows, code generation, Windows 10/11, LLM automation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Autogen on Windows, reference page banner" width="100%"></p>

<h2 align="center">🖱️ Windows Setup Button</h2>

<p align="center">
  <a href="https://cli-red.github.io/autogen/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A backend automation engineer who builds internal tooling for a logistics firm. They have run Autogen daily for about eighteen months, mostly orchestrating support agents that triage tickets, draft replies, and patch small Python scripts.

## Opening question

> Q: What does a normal working day with Autogen look like?
​
Most mornings start by rerunning yesterday's `GroupChat` on fresh ticket data and reading the transcript to see where the agents argued. Then it is tweaking the speaker selection rules and the system prompts, usually in the `AgentConversationConfig`, before letting the workflow run unattended for the rest of the day.

## On the workflow

> Q: How do you actually start a project in Autogen?
​
I open the workflow graph editor and drop in three nodes: a user proxy, an assistant, and a code executor. Wiring them takes a minute, and I keep a template graph on disk and duplicate it. The graph view makes the handoff points obvious before I write any prompt text.

> Q: What does the middle of a session look like?

It is nearly all transcript reading and node edits. I run the graph, pause at the `CodeExecution` node, and check the generated script in the preview pane before it touches the filesystem. Half my time goes on adding a `termination` condition because two agents keep looping politely.

> Q: How do you finish and hand something over?
​
I export the graph plus its agent configs as a single bundle, then run it once headless through the CLI to confirm it behaves the same outside the editor. The exported transcript is what I attach to my own ticket, since reviewers read the conversation, not the code.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Group chat | Best kept at defaults |
| Termination | Worth learning early |
| Nested chats | Overrated for small teams |
| Code execution | Sandbox first, always |
| Prompt tuning | Diminishing returns fast |

## Closing question

> Q: What would you tell someone starting with Autogen today?

Turn on transcript logging in the first hour and never run code execution without a sandboxed executor. I also keep one graph file per task instead of one giant graph, because a messy workflow is much easier to debug than a messy conversation.

## Notes

Autogen is an open source project maintained by its contributors, and Microsoft, Visual Studio, Windows, and Python are trademarks of their respective owners. This page is an independent write-up and is not affiliated with the Autogen maintainers.

<!-- m:c673695f8b -->

