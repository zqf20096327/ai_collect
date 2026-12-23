<h1 align="center">Llamabot - Local AI Chat Routing on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1668b0?style=flat&labelColor=555" alt="Release v1.0"></p>

<p align="center"><i>Llamabot, local language models, tool calling, chat memory, Windows desktop AI</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llamabot on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Grab the Installer</h2>

<p align="center">
  <a href="https://madisonkoc.github.io/llamabot/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A systems administrator at a mid-sized logistics firm, using Llamabot for eight months to route internal support tickets through local models. The work ranges from triaging hardware faults to drafting vendor emails, all without sending anything off the machine.

## Opening question

> Q: What does a typical morning with Llamabot actually look like for you?

The first thing I do is check the routing log to see which messages went to which model overnight. Then I open the conversation history panel and pick up where a ticket thread left off. Most mornings it handles about forty messages before I even touch my coffee.

## On the workflow
​
> Q: How do you start a new project or conversation in Llamabot?

I create a dedicated route profile first, then bind it to a specific model and tool set. The route builder walks you through it. From there I drop in the first message and let the memory store initialise. Takes about a minute.

> Q: What do you reach for mid-session when something feels off?

The tool call inspector. If a model claims it ran something and the output looks wrong, I open that panel and read the actual invocation and response. Nine times out of ten it is a bad parameter in the tool definition, not the model being weird.

> Q: How do you wrap up and deliver results at the end of a session?

I export the conversation thread with the memory snapshot attached, then archive the route under its ticket ID. The export keeps tool calls inline, which matters when someone else has to audit what happened. I drop that file straight into the ticketing system.

## Hot takes

| Topic | Hot take |
|---|---|
| Context window | overrated once you have good memory pruning |
| Temperature | best kept at defaults |
| Tool definitions | worth learning early |
| Streaming | mostly cosmetic for batch work |
| Model switching | do it per-route, never mid-thread |

## Closing question

> Q: What would you tell someone starting with Llamabot today?

Set up route profiles before anything else. A named profile per task type, with its own model and tool list, saves you from reconfiguring by hand every time. I also turn on the conversation history limit from day one so memory does not quietly grow unbounded.

## Notes

Llamabot is a desktop application for routing chat to local language models. Model names and formats referenced belong to their respective projects. Behaviour may change between releases, so check the changelog after each update.

<!-- m:3bab03c513 -->

