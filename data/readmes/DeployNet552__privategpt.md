<h1 align="center">Privategpt - Offline Document Q&A Tool on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-dc2626?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Privategpt - local document chat, offline AI assistant, private RAG, Windows desktop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Privategpt on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Get Started on Windows</h2>

<p align="center">
  <a href="https://deploynet552.github.io/privategpt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A contracts paralegal at a mid-sized engineering firm, using Privategpt for about eight months to query tender documents, safety manuals, and signed agreements without uploading anything to a third-party service.
​
## Opening question

> Q: What does a normal day with Privategpt actually look like?

Most mornings start with a document drop. The user ingests the day's PDFs into a named collection, sets the chunk size once, and then asks questions straight from the chat pane. The answers come back with source excerpts, so citations are quick to verify before anything goes into a client email.

## On the workflow

> Q: How do you start a new project in Privategpt?

Create a fresh collection before ingesting anything, and keep it scoped to one matter. The collection selector in the sidebar is the whole trick. Mixing old and new documents in one collection is the fastest way to get vague answers, so the user treats collections like folders and never reuses them.

> Q: What happens in the middle of a long working session?

The chat history becomes the reference. When an answer looks thin, the user raises the retrieved-chunks count in the settings panel and re-asks. The sources panel shows exactly which passages were pulled, which is usually enough to tell whether the question was bad or the document was.

> Q: How do you wrap up and hand work off?

Export the chat transcript as Markdown, then strip it down to the questions and cited passages. The user pastes that into the matter file. Nothing leaves the machine during this, which is the point. The exported transcript is the deliverable, not the chat window.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunk size | best kept at defaults |
| Local models | worth learning early |
| Chat history | overrated as a knowledge base |
| Collections | best kept at defaults |
| Query rephrasing | worth learning early |

## Closing question
​
> Q: What would you tell someone starting with Privategpt today?

Adopt one habit from day one: create a new collection per matter and name it with a date. It costs ten seconds and saves hours of untangling answers that quietly drew on the wrong document. Everything else in Privategpt can be tuned later; this cannot be undone cheaply.

## Notes

Privategpt is an open-source project; the name and any associated marks belong to its maintainers. This page is an independent write-up and is not affiliated with or endorsed by the project. Behaviour may differ across releases.

<!-- m:d8d238000a -->
