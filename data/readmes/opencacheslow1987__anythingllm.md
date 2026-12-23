<h1 align="center">Anythingllm - Private Document Chat App for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-1668b0?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Anythingllm, local AI workspace, document chat, team knowledge base, single API</i></p>

<p align="center"><img src="./assets/cover.png" alt="Anythingllm on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Grab the Installer</h2>

<p align="center">
  <a href="https://opencacheslow1987.github.io/anythingllm/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A support lead at a twelve-person accounting firm, using Anythingllm for about eighteen months. The firm points it at policy PDFs, onboarding notes and client templates, so staff can ask questions in plain English instead of digging through folders.

## Opening question

> Q: What does a normal day with Anythingllm actually look like?

Most mornings start in the Workspaces view, where each department has its own chat tied to a folder of documents. The user drops in new policy files, lets embedding run, then tests with a few pointed questions before telling the team it is ready. Afternoon is spent answering "why did it say that" messages.
​
## On the workflow

> Q: How do you start a new project in Anythingllm?

Create a workspace, name it after the department, then use the document upload panel to point at the right folder. The user keeps one workspace per topic rather than one giant library, because retrieval gets muddy fast when tax memos and HR policies share the same space. A test question before rollout is non-negotiable.

> Q: What does the middle of a session look like?
​
Usually it is a loop of asking, reading the cited sources, and correcting. The user leans on the citation panel to check which chunk answered the question, and when a reply is vague, re-chunks or re-uploads the offending document. Thread history gets used heavily to keep follow-ups from drifting.

> Q: How do you wrap up and hand work off?

At the end of a build, the user exports the workspace settings and keeps a short note on which documents were embedded and when. The API key gets shared with the internal tools team so their ticket system can query the same workspace. Old workspaces get archived rather than deleted, in case someone asks later.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunk size | best kept at defaults |
| One mega workspace | overrated in 2024 |
| Citations | worth learning early |
| Local models | fine for drafting, not for policy |
| API access | underused by most teams |

## Closing question

> Q: What would you tell someone starting with Anythingllm today?

Split workspaces by topic from day one, and resist the urge to dump every document into one place. Also set the similarity threshold before anyone else touches it, because the default lets too much marginal context through and the answers get vague in a way that is hard to diagnose later.

## Notes

Anythingllm is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by the Anythingllm team.

<!-- m:b3d951b04c -->
