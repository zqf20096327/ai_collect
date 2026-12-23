<h1 align="center">Milvus - Open Source Vector Database on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat&labelColor=1f2328" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Milvus, vector search, embedding database, similarity search, RAG backend</i></p>

<p align="center"><img src="./assets/cover.png" alt="Milvus on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">Get It for Windows 10/11</h2>

<p align="center">
  <a href="https://gunesmonica86.github.io/milvus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A machine learning engineer who builds retrieval systems for document search and recommendation. They have run Milvus for about two years, mostly as a backend for RAG pipelines and image similarity demos on Windows workstations and a small Linux cluster.

## Opening question

> Q: What does a typical day with Milvus actually look like for you?
​
Most days start with a quick check on collections and index state, then it is mostly `upsert` calls from a Python script while I iterate on embeddings. I lean on `search` with filtered expressions constantly, because half the work is proving that metadata filters and vector similarity agree with what I expect.

## On the workflow

> Q: How do you begin a new project in Milvus?

I create the collection with an explicit schema instead of letting it infer anything. I set the dimension, the primary key, and one scalar field for filtering up front, pick `HNSW` for the index, and write a tiny seed script that inserts two hundred known vectors. That seed set is my sanity check for the rest of the project.

> Q: What is in the middle of a working session?

Load the collection, then run `search` and `query` side by side in a notebook. When recall looks off, I compare results with and without the filter expression, and I usually end up tuning `ef` on the search call rather than rebuilding the index. I also watch `num_entities` to confirm a batch actually landed.

> Q: How do you finish or hand off a project?

I dump the collection to a snapshot or export the vectors and IDs to Parquet for the team that owns the downstream model. I document the schema and index type in a short note, and I leave a small `docker compose` file so anyone can bring the service up on Windows and reproduce the queries.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Index choice | HNSW worth learning early |
| Schema | Pin it explicitly, no inference |
| Partition keys | Underused and worth it |
| Filter expressions | Test them before you trust them |
| GPU indexing | Overrated for small collections |

## Closing question

> Q: What would you tell someone starting with Milvus today?

Write an explicit schema from day one, including all the scalar fields you plan to filter on. Retrofitting a field after the collection is populated is the most annoying hour I have spent with it, and doing it up front costs nothing.

## Notes

Milvus is an open source project maintained by Zilliz and a broad contributor community. Windows behavior and client library versions can differ, so check the official documentation for the release you run.

<!-- m:37bc9b20e9 -->

