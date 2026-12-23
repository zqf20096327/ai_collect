<h1 align="center">Chatdev - Multi-Agent App Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-f59e0b?style=flat" alt="Release 2026"></p>

<p align="center"><i>Chatdev - multi-agent framework, role-based teams, chat-chain workflows, task decomposition</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chatdev on Windows, reference page banner" width="100%"></p>

<h2 align="center">Setup Button</h2>

<p align="center">
  <a href="https://malhotradarya.github.io/chatdev/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A is a solo Python developer who builds internal tools for small clients. A has run Chatdev for about a year, mostly to spin up CRUD apps and small utilities by handing a one-line brief to a team of role agents instead of writing everything by hand.

## Opening question

> Q: What does a normal day with Chatdev actually look like for you?
​
Most mornings start with a one-paragraph brief dropped into the main prompt field, then watching the role agents talk through it in the chat chain. I keep the CEO and CTO turns visible because that is where the spec gets argued into shape. The rest of the day is reviewing what the programmer and reviewer agents produced.

## On the workflow

> Q: How do you start a new project in Chatdev?

I write the brief as a single sentence with the stack named explicitly, then let the task decomposition step split it. If I leave the stack vague the agents drift, so I pin Python and the storage layer up front. Then I watch the first two or three chat turns before walking away.

> Q: What happens in the middle of a working session?

Mid-session I live in the run log, reading the chat chain turn by turn. When an agent goes off track I stop the run and edit the brief or the role prompt rather than patching the output. Re-running from the same brief is usually faster than arguing with a bad agent turn.

> Q: How do you finish and hand something over?

The reviewer agent does a pass, then I pull the generated project folder out of the workspace and treat it as a first draft. The code comments from the agents are often better than mine, so I keep them. Delivery to the client is the folder plus a short readme I write myself.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Role prompts | worth tuning early |
| Chat chain length | shorter beats exhaustive |
| Default agent count | best kept at defaults |
| Reviewer agent | skip it and regret it |
| Task decomposition | trust it less than you want to |

## Closing question
​
> Q: What would you tell someone starting with Chatdev today?

Write your brief like a ticket, not a wish. Name the stack, the storage, and one thing you do not want. Also turn on the full chat log from day one, because reading how the agents agreed on a bad decision teaches you more than any example project will.
​
## Notes
​
Chatdev is an open source project distributed under its own license terms. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by the Chatdev maintainers.

<!-- m:46135ee60a -->
