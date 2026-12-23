<h1 align="center">Weaviate - Open Source Vector Database for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat&labelColor=24292e" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-0891b2?style=flat&labelColor=24292e" alt="Version v1.0"></p>

<p align="center"><i>Weaviate - vector database, semantic search, hybrid search, self-hosted Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Weaviate on Windows, reference page banner" width="100%"></p>

<h2 align="center">🧰 Windows Setup Button</h2>

<p align="center">
  <a href="https://hemantdong9179.github.io/weaviate/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A backend engineer at a small legal-tech shop, running Weaviate on Windows for two years. The user indexes contract clauses and case summaries for a semantic search product used by a dozen law firms, and maintains the whole stack solo.
​
## Opening question

> Q: What does a normal day with Weaviate actually look like for you?

Most mornings start with the Weaviate console in the browser, checking collection stats and running a few test queries. The user leans on nearVector and hybrid searches to confirm that merged contract text still returns sensible clause matches. Afternoons go to ingestion, tuning the vectorizer module settings, and reviewing logs.

## On the workflow

> Q: How do you start a new project in Weaviate?

A fresh Docker container on the Windows machine, then a schema file pushed through the REST API. The user defines collections by hand rather than auto-schema, because explicit property types and vectorizer settings save debugging later. A small seed dataset goes in first to validate the schema before bulk import.

> Q: What happens in the middle of a working session?

The user runs a lot of GraphQL queries against the local instance, especially hybrid searches with alpha adjusted per collection. When a query returns odd neighbors, the batch delete endpoint clears a collection and re-imports. The Weaviate console is open the whole time for quick sanity checks.

> Q: How do you finish or hand off a project?

A snapshot backup via the backup API, then the collection schema and a sample query pack go into the repo. The user exports a few saved hybrid queries as examples for the client team. Before delivery, one last pass over the logs to confirm no import errors slipped through.
​
## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Auto-schema | overrated once you know your data |
| Hybrid search | worth learning early |
| Chunking | the real make-or-break decision |
| Batch imports | best kept at defaults |
| Backup API | test it before you need it |

## Closing question

> Q: What would you tell someone starting with Weaviate today?

Set your vectorizer module config explicitly in the schema from day one, even if defaults feel fine. The user regrets weeks lost to silent re-vectorization after switching modules. A locked-in schema with named vector spaces makes every later change cheap.

<!-- m:dbe47702f4 -->

