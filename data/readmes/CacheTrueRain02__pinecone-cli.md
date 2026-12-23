<h1 align="center">Pinecone Cli - Terminal Vector Index Manager on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-4c9a2a?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><i>Pinecone Cli, vector database CLI, index management, record upsert, Windows terminal tool</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Pinecone Cli on Windows, reference page banner" width="100%"></p>

<h2 align="center">⬇️ Run the Setup</h2>

<p align="center">
  <a href="https://cachetruerain02.github.io/pinecone-cli/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A retrieval engineer at a small search startup, three years into Pinecone Cli, mostly rebuilding and reshaping indexes for internal RAG projects and cleaning up the records that come out of them.

## Opening question
​
> Q: What do you actually do with Pinecone Cli on a normal day?

Most mornings start with `pc index list` to see which namespaces survived the night's ingestion scripts. After that it is usually `pc records query` with a few test vectors, just to confirm the embeddings still land where I expect before I touch anything.

## On the workflow
​
> Q: How does a new project usually start for you?

I create the index from the CLI rather than the console, mostly because `pc index create` lets me pin dimension and metric in a script I can re-run. Keeping that as a checked-in shell file means a new environment takes one command.

> Q: What does the middle of a session look like?

Lots of `pc records upsert` from JSONL dumps, then `pc records fetch` on a handful of IDs to spot check. When a batch looks off I delete by ID prefix with `pc records delete` and re-run the upsert. The loop is boring, which is what I want.

> Q: And how do you wrap up?

I export a namespace with `pc records export` to a dated JSONL file, then run `pc index describe` and paste the stats into a short note. That file is the artifact. If someone wants to rebuild, they have the records and the dimension, nothing hidden.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Namespaces | worth the discipline early |
| Metadata filters | overrated for small corpora |
| Batch upserts | best kept at defaults |
| Query top_k | start at 10, not 50 |
| Index recreates | cheaper than you think |

## Closing question

> Q: What would you tell someone starting with Pinecone Cli today?

Name your indexes and namespaces with a date or schema version from day one. I use a `pc config` profile per environment, so nothing ever points at production by accident. Both habits cost five minutes and have saved me entire afternoons.

## Notes

Pinecone Cli is a command line client for the Pinecone vector database. Pinecone is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or endorsed by that vendor.

<!-- m:06f8b8bb3c -->
