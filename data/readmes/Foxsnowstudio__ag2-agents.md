<h1 align="center">Ag2 Agents - Multi-Agent Orchestration Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-3178c6?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Ag2 Agents, multi-agent orchestration, agent conversations, tool calling, Windows workflows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Ag2 Agents on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Windows Install Guide</h2>

<p align="center">
  <a href="https://foxsnowstudio.github.io/ag2-agents/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A backend engineer at a small logistics software shop, three years into Ag2 Agents, building internal tools where several agents split up research, data pulls, and report drafting.

## Opening question

> Q: What does a normal day with Ag2 Agents actually look like for you?

Most mornings I'm in the GroupChat manager, wiring a planner agent to two worker agents and watching the transcript pane to see where the conversation derails. The thing I lean on daily is message routing: setting who speaks next and when the loop terminates, so a run doesn't spin forever.
​
## On the workflow

> Q: How do you start a new project in Ag2 Agents?

I begin in the agent config editor, defining each agent's system message and tool list before touching any orchestration. Then I sketch the conversation graph in the workflow canvas and run a single-agent smoke test. If one agent can't call its tool cleanly alone, the group won't fix it.

> Q: What does the middle of a session look like when things get messy?

Debugging, mostly. I open the run trace, step through each agent message, and check the tool call log for malformed arguments. The replay feature is what saves me: I can rerun from a specific turn after editing one agent's instructions instead of starting the whole conversation over.

> Q: How do you finish and hand something off?

I export the workflow as a runnable bundle and generate the JSON conversation spec alongside it. For handoffs to teammates I keep the trace attached, because the transcript explains intent better than any README. The CLI runner then executes the same bundle in CI, which catches drift before deployment.

## Hot takes

| Topic | Hot take |
| --- | --- |
| GroupChat | best kept at defaults |
| Temperature | overrated in 2024 |
| Termination | worth learning early |
| Tool schemas | test before orchestrating |
| Trace replay | the real killer feature |

## Closing question

> Q: What would you tell someone starting with Ag2 Agents today?

Set a hard max-turn limit on every group chat from day one. It feels paranoid for the first week, then you hit your first runaway agent loop and understand. After that, name your agents by role in the config, never agent1 and agent2, because transcripts get unreadable fast.

## Notes

Ag2 Agents is a framework name used here for descriptive purposes. Agent orchestration behavior, available tools, and export formats depend on the version you run, so check the release notes for your build.

<!-- m:dbddf17da3 -->

