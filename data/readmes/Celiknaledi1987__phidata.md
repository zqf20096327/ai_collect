<h1 align="center">Phidata - AI Agent Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-3178c6?style=flat&labelColor=1f2328" alt="Release 2026"></p>

<p align="center"><i>Phidata, AI agents, agent teams, Python framework, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Phidata on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Open Install Guide</h2>

<p align="center">
  <a href="https://celiknaledi1987.github.io/phidata/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend developer who builds internal support bots for a small logistics firm. Two years with Phidata, mostly wiring tool calls to models and keeping memory across sessions. Runs everything locally on a Windows 11 workstation before anything touches a server.

## Opening question

> Q: What does a normal day with Phidata actually look like for you?

Most mornings I poke at one agent in a plain Python file, swap a tool in, see what breaks. Phidata's `Agent` class with `memory=True` keeps the conversation context across runs, which is the one thing I check first every day. Then I move to the team setup and make two agents argue about a ticket.

## On the workflow

> Q: How do you start a new Phidata project?

I copy a two file template: one for the agent, one for the tools. Instantiate `Agent` with a model, a system prompt, and a `tools=[...]` list. The `run()` output is enough to know if the tool schema is right. I never scaffold more than that until something works end to end.
​
> Q: What happens mid session when something misbehaves?

I print the `response.messages` list and read the tool calls in order. Nine times out of ten it is a bad docstring on the tool function, so the model picks it wrong. Phidata reads the docstring to build the schema, so I fix that before touching the prompt or the model.

> Q: How do you wrap up and hand something over?

I switch the storage from the default to a SQLite `storage=SqliteStorage(...)` on the agent or the team, run the same script once more, and confirm the history survives a restart. Then the file goes to whoever owns the bot, with a note on which model string it was pinned to.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Agent teams | worth learning early |
| Memory defaults | best kept at defaults until it breaks |
| Tool docstrings | the whole game, treat them as prompts |
| Model switching | overrated in 2024, pin one and move on |
| Local runs | the fastest way to debug tool calls |

## Closing question
​
> Q: What would you tell someone starting with Phidata today?

Write the tool docstring before the tool function. Phidata builds the schema from those docstrings, and every confused model call I have seen traced back to a lazy one. Adopt that habit from day one and you will spend your time on the agent logic instead of guessing why a tool fired.
​
## Notes

Phidata is the product of its respective maintainers. Windows, Python, and model provider names are trademarks of their owners. Behaviour can differ between Phidata versions, so check the release notes for the one you are running.

<!-- m:786bb3d11c -->

