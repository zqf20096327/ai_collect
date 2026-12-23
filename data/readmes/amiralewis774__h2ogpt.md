<h1 align="center">H2ogpt - Private Document Q&A Server for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0a65c2?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-ea580c?style=flat&labelColor=24292e" alt="Version 2026"></p>

<p align="center"><i>H2ogpt, local LLM server, private chatbot, document retrieval, embeddings</i></p>

<p align="center"><img src="./assets/cover.png" alt="H2ogpt on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Grab the Installer</h2>

<p align="center">
  <a href="https://amiralewis774.github.io/h2ogpt/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

An internal knowledge manager at a mid-sized engineering consultancy, three years into using H2ogpt to run the firm's document chatbot. The work is mostly contract clauses, safety manuals, and project handover notes that can't leave the building.

## Opening question

> Q: What does a normal day with H2ogpt look like for you?

Most mornings start by dropping new PDFs into a watched folder and letting H2ogpt re-index them with its embedding pipeline. Then I spend the day in the web UI asking the chat what a specific clause says, and pasting the answers into emails. The sources panel is what makes it trustworthy.

## On the workflow
​
> Q: How do you start a new project in H2ogpt?

I create a fresh collection and point the ingestion at just that project's folder. Keeping collections separate matters, because a shared index means the model starts pulling answers from last year's site. The document upload panel handles batch adds fine, but I always check the file count before moving on.

> Q: What does the middle of a session look like?

Lots of back and forth in one chat thread, then I crop the context. When answers drift, I open the document viewer beside the chat and confirm which chunk was retrieved. The similarity score and chunk preview in the sources pane tell me whether it's my question or a bad OCR job.

> Q: How do you finish and hand work off?

I export the chat transcript to markdown for the project file, then save the collection settings so the next person gets the same chunk size and overlap. The per-collection config is the real deliverable, honestly. The transcript is just the receipt.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunk overlap | worth tuning early |
| Temperature | best kept at defaults |
| Model choice | bigger isn't always better |
| OCR quality | the real bottleneck |
| Prompt templates | overrated in 2024 |

## Closing question

> Q: What would you tell someone starting with H2ogpt today?

Set your chunk size and overlap before you ingest anything. Re-indexing a large collection later takes an afternoon you didn't budget for, and the defaults are tuned for general text, not dense contract language. Pick a small model first and only upgrade once retrieval feels right.

## Notes
​
H2ogpt is an open source project maintained by its own contributors. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by the H2ogpt maintainers.

<!-- m:a07f293811 -->
