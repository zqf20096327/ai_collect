<h1 align="center">Swarm Openai - Multi-Agent Orchestration Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1f6feb?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Swarm Openai - agent handoffs, shared memory, parallel routing, Python LLM workflows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Swarm Openai on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Install Wizard for Windows</h2>

<p align="center">
  <a href="https://ngofatou.github.io/swarm-openai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small automation studio, writing Python LLM workflows for clients for about eighteen months with Swarm Openai. Most days are spent routing tickets between specialist agents and keeping their shared memory from turning into a mess.

## Opening question

> Q: What does a normal day with Swarm Openai actually look like for you?

Most mornings start in the handoff graph, tracing which agent passed a task to which. I lean on the shared memory store constantly, because half my bugs are one agent writing a key another agent expected to be shaped differently. Once the graph looks sane, I run the routed batch and watch the parallel branches finish.

## On the workflow

> Q: How do you start a new Swarm Openai project?

I sketch the agent roster first, then wire the handoff rules before touching any prompts. The routing function is the first thing I write, because it decides who gets what, and getting it wrong means rewriting every agent downstream. Only then do I fill in instructions.

> Q: What does the middle of a session look like?
​
Lots of stepping through the handoff graph one node at a time. When a branch stalls, I isolate that agent, replay its input from the memory snapshot, and read the routing decision it made. Nine times out of ten it is a routin
g condition I wrote too loosely.

> Q: How do you wrap up and hand work off?

I pin the memory snapshot to the run record so whoever picks it up sees the exact state. Then I export the handoff trace alongside the output. Clients rarely read the trace, but the next engineer on the project always does, and it saves an hour of guessing.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Agent count | fewer agents, clearer handoffs |
| Shared memory | schema it before you write it |
| Parallel routing | worth learning early |
| Prompt length | overrated past a page |
| Trace logging | on from day one |

## Closing question
​
> Q: What would you tell someone starting with Swarm Openai today?

Cap the handoff depth on day one. Without a limit, agents bounce a task back and forth and burn tokens until you notice. Set a maximum hop count in the routing config, let it fail loudly, and you will debug ten times faster than anyone reading logs after the fact.

## Notes

Swarm Openai is an open source framework maintained by its contributors. OpenAI is a trademark of OpenAI, L.L.C. This page is an independent write-up and is not affiliated with or endorsed by OpenAI.

<!-- m:b1d77662fa -->
