<h1 align="center">Agent Os - Local Workspace and Task Runner on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-44cc11?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-1f6feb?style=flat" alt="Release 2026"></p>

<p align="center"><i>Agent Os - file index, plugin task runner, Windows automation, scripted workflows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Agent Os on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows Setup Button</h2>

<p align="center">
  <a href="https://micha3l8.github.io/agent-os/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A build engineer at a small studio who has run Agent Os for about two years. Most days the work is turning folders of assets and scripts into repeatable release builds, plus the odd scheduled job that has to run without anyone watching.

## Opening question

> Q: What does a normal day with Agent Os actually look like?

The index is the part I touch constantly. I keep a few project roots registered, and instead of digging through Explorer I search by fragment of a filename and get there instantly. From there it is usually a right click into the task runner and off it goes.

## On the workflow

> Q: How do you start a new project in Agent Os?

I make the root and register it, then drop a small agent file at the top with two or three tasks. Nothing fancy on day one. Twenty minutes later the folder can build itself, and every later change is an edit to that file rather than a note someone forgets.

> Q: What does the middle of a session look like?
​
Lots of search and re-run. I pin the file index to one side and the task runner output to the other. If a task fails, the log stays put while I fix the script, then one click runs it again. That loop is most of my afternoon.

> Q: How do you wrap up and hand things off?

Each project gets an export task that copies the build tree and runs a checksum pass. I run that, look at the log, and the release folder is done. If the client needs a report, the same task writes a plain text summary of what was built.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Plugins | Worth learning early |
| Indexing | Register fewer roots than you think |
| Task output | Keep logs on screen |
| Scheduled jobs | Test by hand first |
| Config files | Plain text beats dialogs |

## Closing question

> Q: What would you tell someone starting with Agent Os today?

Set one rule: every task you save also logs its own exit code. It sounds dull, but a task that fails quietly will burn an hour one afternoon, and you will not know which task did it. Adopt that from the first script.
​
## Notes

Agent Os is a third party product and is not affiliated with or endorsed by Microsoft. Windows and Windows 10/11 are trademarks of Microsoft Corporation. Behaviour and available plugins may differ between releases, so check the vendor documentation for your version.

<!-- m:e8ca7aa463 -->
