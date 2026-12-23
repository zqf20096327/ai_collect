<h1 align="center">Qdrant - Vector Database and Similarity Search Engine for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-1668b0?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Qdrant, vector search, embeddings, payload filtering, similarity engine</i></p>

<p align="center"><img src="./assets/cover.png" alt="Qdrant on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Start the Installer</h2>

<p align="center">
  <a href="https://daniel-ngo82.github.io/qdrant/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A machine learning engineer who builds recommendation and retrieval systems for e-commerce clients. They have run Qdrant in production for three years, mostly for semantic product search and image similarity across catalogs of a few million vectors.

## Opening question

> Q: What does a normal day with Qdrant actually look like for you?
​
Most days start with a query I want to fix. I open the collection dashboard, write a filtered search with a payload condition like `category == "shoes"`, and check the scored results. Then I tune the HNSW index parameters or adjust the vector config, re-upsert a batch, and compare recall against yesterday's run.

## On the workflow

> Q: How do you start a new project in Qdrant?

I create the collection first with an explicit vector size and distance metric, because getting those wrong means a rebuild later. Then I define payload indexes on the fields I plan to filter on, like price or brand. Doing that before the first million points saves hours of backfilling.

> Q: What happens in the middle of a working session?

It is usually query iteration. I use the web UI or a REST call to test hybrid filters, then run a scroll with `limit` and `offset` to inspect what the payload actually stored. If recall looks off, I raise `ef` on the search request or adjust `m` and `ef_construct` in the HNSW config.

> Q: How do you finish and hand something off?

I snapshot the collection with the snapshot API, hand the snapshot file to the ops team, and export a small JSON sample of vectors and payloads for the client's acceptance check. I also record the exact collection config in the repo so the next engineer can reproduce it.
​
## Hot takes

| Topic | Hot take |
| --- | --- |
| Quantization | worth learning early |
| Payload indexes | define before ingest |
| HNSW defaults | good enough to start |
| Hybrid search | overrated in 2024 |
| Snapshot API | the real handoff tool |

## Closing question

> Q: What would you tell someone starting with Qdrant today?

Set your payload indexes on the first collection, not the fifth. Filtered search is where Qdrant earns its place, and unindexed filter fields will make you think the engine is slow when the query planner is just scanning. One indexed field from day one teaches the habit fast.
​
## Notes

Qdrant is a vector database developed and maintained by Qdrant Solutions GmbH. This page is an independent write-up for Windows users and is not an official Qdrant publication. Version behavior may differ.

<!-- m:5bfac97505 -->
