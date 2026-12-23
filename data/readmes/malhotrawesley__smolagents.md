<h1 align="center">Smolagents - Code-Writing AI Agents on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Smolagents, Python agent library, sandboxed code execution, multi-step tool calling</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Smolagents on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://malhotrawesley.github.io/smolagents/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance data analyst who has used Smolagents for about eight months, building small agents that pull from spreadsheets, query APIs, and write the cleanup scripts they run into client projects.

## Opening question

> Q: What does a typical day with Smolagents look like for you?

Most mornings start with a fresh Python script where the agent writes code to reformat a client export. I keep the sandboxed interpreter on, run the loop two or three times, and read the generated code before anything touches the real files. It saves the boring part of the job.

## On the workflow

> Q: How do you start a new agent project?

I open a single file and define the tools first, usually one for file access and one for an API call. Then I hand the task to the `CodeAgent` and let it decide the steps. Starting with plain functions rather than a big config keeps the first run short and easy to debug.

> Q: What happens in the middle of a working session?

I watch the step log in the terminal and cut runs short when the agent loops. The multi-step tool calling is where most of my time goes, checking that each call gets sensible arguments. When a tool returns something odd, I add a print and rerun the same task.

> Q: How do you finish and deliver the result?
​
Once the output is right, I switch the execution backend to a sandbox so the final run is contained, then export the generated script alongside the result. Clients get the code and the CSV, not just a summary. I keep the trace so I can explain any step later.

## Hot takes

| Topic | Hot take |
|---|---|
| Sandboxing | worth learning early |
| Tool count | fewer tools, better runs |
| Model choice | swap freely, don't overthink |
| Prompt length | best kept short |
| Step logging | overrated once it works |

## Closing question

> Q: What would you tell someone starting with Smolagents today?

Turn on sandboxed code execution from day one and read every line the agent writes before trusting it. That habit catches most surprises early. Everything else, the tool definitions and model swaps, gets easier once you actually see the code running.

## Notes

Smolagents is an open source Python library maintained by its community of contributors. Windows is a supported platform, and behaviour may differ across library versions. This page is an independent interview style write up and is not affiliated with the project maintainers.

<!-- m:ec4c05d58a -->
