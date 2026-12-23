<h1 align="center">Agentops - AI Agent Observability Workbench on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Agentops - agent trace logging, session replay, regression test suites, AI evaluation</i></p>

<p align="center"><img src="./assets/cover.png" alt="Agentops on Windows, reference page banner" width="100%"></p>

<h2 align="center">Get Started on Windows</h2>

<p align="center">
  <a href="https://deploynet2003.github.io/agentops/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A is an ML engineer at a six-person AI product team, roughly two years into Agentops. Most days involve tracing multi-step agent runs, replaying failed sessions, and keeping a regression suite honest before releases.

## Opening question

> Q: What does a normal day with Agentops look like for you?

Most mornings start in the Trace Explorer, sorting yesterday's runs by token cost and error flag. If something looks off in a tool call chain, I open the trace, read the span timeline, and usually find the culprit in minutes. The rest of the day is turning those findings into test cases.

## On the workflow

> Q: How do you start a new project or agent in Agentops?

I wire the SDK into the agent entry point first, then create the project in the dashboard and tag environments: staging and prod. That tag discipline matters more than people think. Once traces flow in, I set up the sampling rule so staging keeps everything and prod keeps a fraction.
​
> Q: What happens during a working session, when a run goes wrong?

I jump into Session Replay and step through the run message by message, including tool inputs and outputs. The span timeline shows where latency piled up. When I find a bad step, I pin the trace and annotate it, so the team sees exactly what broke without me explaining it in Slack.

> Q: How do you finish and deliver after fixing something?

Every fix gets a regression test. I pull the failing trace straight into a test suite, set the expected tool calls and final answer as assertions, and run the suite against the new build. Exporting a run bundle for the team or a reviewer is one click from the trace view.

## Hot takes

| Topic | Hot take |
|---|---|
| Trace sampling | keep everything in staging, always |
| Session replay | worth learning early |
| Test suites | best kept small and sharp |
| Dashboards | overrated in 2024 |
| Token cost tracking | best kept at defaults |

## Closing question

> Q: What would you tell someone starting with Agentops today?

Set up environment tagging on day one, before your first real trace lands. It takes ten minutes and saves you from mixing staging noise into prod dashboards later. After that, adopt the habit of turning every bug into a regression test, not a ticket comment.

## Notes
​
Agentops is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. All other product names and trademarks are the property of their respective owners.

<!-- m:78a692a746 -->
