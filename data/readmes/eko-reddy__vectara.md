<h1 align="center">Vectara - RAG Answer APIs for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-4c9a2a?style=flat&labelColor=1f2328" alt="Version 2026"></p>

<p align="center"><i>Vectara, RAG API, grounded answers, cited responses, document indexing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Vectara on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Windows Setup Button</h2>

<p align="center">
  <a href="https://eko-reddy.github.io/vectara/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small legal tech shop who has used Vectara for just over two years. The work is contract search: tens of thousands of PDFs indexed, with answers returned to a case review tool and citations checked by paralegals.

## Opening question

> Q: What does a normal day with Vectara actually look like?

Most mornings start in the console, checking query logs and reading the retrieval summaries for yesterday's traffic. Then it is usually one corpus change or a filter tweak, tested against a saved query set before it goes anywhere near the case review app.

## On the workflow

> Q: How do you start a new project in Vectara?

> A: One corpus per document collection, created in the console, then the API key scoped to just that corpus. I upload a small sample first and read the returned document IDs before writing any application code. Getting the metadata schema right at creation saves a reindex later.

> Q: What does the middle of a working session look like?
​
> A: It is mostly query tuning. I run the same twenty questions through the Query endpoint, vary the reranker and the lambda setting, and compare the returned citations side by side. The retrieval debug view in the console is where I spend most of that hour.

> Q: How do you finish and hand something over?

> A: I export the query results as JSON, attach the citation list, and drop it into the pull request so reviewers can see what changed. The API key and corpus ID go into the team's secret store, never into the repo. That is the whole handover.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunking | best kept at defaults |
| Reranking | worth learning early |
| Filters | underrated |
| Metadata | decide before indexing |
| Summaries | read them, do not trust them |

## Closing question
​
> Q: What would you tell someone starting with Vectara today?

> A: Set your metadata schema on day one and keep it flat. Every filter you add later depends on it, and changing it means a full reindex. I learned that the hard way with a corpus of contracts.

## Notes

Vectara is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or endorsed by the vendor. Behaviour and interface details may differ between releases.

<!-- m:1ba24d455a -->

