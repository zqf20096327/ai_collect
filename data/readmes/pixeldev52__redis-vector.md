<h1 align="center">Redis Vector - Vector Search and JSON in One Store for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3fb950?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-0891b2?style=flat" alt="Version 2026"></p>

<p align="center"><i>Redis Vector, vector search on Windows, embedding index, JSON and hash data, similarity queries</i></p>

<p align="center"><img src="./assets/cover.png" alt="Redis Vector on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Setup Assistant</h2>

<p align="center">
  <a href="https://pixeldev52.github.io/redis-vector/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small recommendation startup, three years into Redis Vector, building product similarity and semantic search features on top of a catalogue that already lives in Redis.

## Opening question

> Q: What does a normal day with Redis Vector actually look like?

Most mornings I am reindexing embeddings after a catalogue refresh. I run `FT.CREATE` once with the HNSW index on the vector field, then a script pushes new hashes and the index picks them up. Afternoon is spent tuning `KNN` queries against real traffic.

## On the workflow

> Q: How do you start a new project in Redis Vector?

I sketch the schema first in `FT.CREATE`, deciding which fields are JSON paths and which are plain hashes, and pick the vector dimension and distance metric up front. Getting `DIM` and `DISTANCE_METRIC` wrong on day one means a full reindex later, so I do not rush it.

> Q: What does the middle of a working session look like?

Lots of `FT.SEARCH` with `KNN` and a filter, watching recall against a held out set. I keep `FT.INFO` open in another terminal to see indexing progress and doc counts. When a query gets slow I check whether the filter is doing the pruning or the vector scan is.

> Q: How do you finish and hand off a project?
​
I export the index definition and a small fixture set of keys into a versioned script in the repo, so a teammate can recreate the schema with one command. Then I write down the vector dimension, metric, and the recall numbers we accepted. That note saves more arguments than the code.

## Hot takes

| Topic | Hot take |
| --- | --- |
| HNSW tuning | best kept at defaults until measured |
| Hybrid filters | worth learning early |
| Recall metrics | overrated in 2024 |
| JSON vs hashes | hashes for the hot path |
| Reindexing | automate it before you need it |

## Closing question

> Q: What would you tell someone starting with Redis Vector today?

Write down your embedding dimension and distance metric in the repo README before you create the first index. I have watched two teams reindex a few million vectors because nobody recorded whether it was cosine or L2. That one habit costs nothing and saves a weekend.
​
## Notes

Redis is a trademark of Redis Ltd. Redis Vector here refers to the vector indexing and search capability built into Redis, and this page is an independent write up, not affiliated with or endorsed by Redis Ltd.

<!-- m:9d2a42b41c -->

