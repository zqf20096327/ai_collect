<h1 align="center">Chroma Db - Open Source Embedding Database for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-2b8a3e?style=flat&labelColor=555" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ffa500?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Chroma Db - vector database, semantic search, embeddings, metadata filtering, local RAG</i></p>

<p align="center"><img src="./assets/cover.png" alt="Chroma Db on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Windows 10/11 Setup Guide</h2>

<p align="center">
  <a href="https://bearredlabs.github.io/chroma-db/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small document search startup, three years on Chroma Db. The user runs a local prototype cluster on a Windows workstation and handles ingest, re-embedding, and query tuning for an internal knowledge base of roughly two million chunks.

## Opening question

> Q: What does a normal working day with Chroma Db look like for you?

Most mornings start in a Python REPL attached to a persistent client, checking collection counts and sampling a few records to confirm the metadata landed correctly. The real work is `collection.query` with `where` filters, tuning `n_results` and testing whether hybrid filtering returns better chunks than pure vector similarity.
​
## On the workflow

> Q: How do you start a new project in Chroma Db?

`chroma run` first, pointed at a data directory I keep beside the project. Then a `PersistentClient` in code, one collection per corpus, and a small `add` script that batches 500 documents at a time. I record the embedding model name and dimension in a notes file straight away, because mixing dimensions later is how afternoons die.

> Q: What happens in the middle of a session, once things are half built?
​
That is where `collection.get` with `limit` and `where` earns its keep. I spot check what actually got stored, because the embedding function will happily accept documents with missing metadata and you only notice at query time. When results look odd, I flip the query to `include=["distances", "metadatas"]` and read the raw distances before blaming the model.

> Q: How do you finish or hand something off?

I export with `collection.get(include=["documents", "embeddings", "metadatas"])` into a Parquet file, and I keep the chunking script in the same folder. The delivery is really the config, not the vectors. The receiving team runs `chroma run` on their own machine and re-ingests, which also proves the pipeline is reproducible.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Chunk size | 500 tokens is the safe default, tune later |
| Metadata | worth designing before first ingest |
| Hybrid search | overrated until you have real queries |
| Persistence | keep the data directory in version control |
| Embeddings | pin the model name in your notes |
​
## Closing question

> Q: What would you tell someone starting with Chroma Db today?

Set an explicit `hnsw:space` on the collection at creation and keep it in your notes alongside the embedding model. Everything downstream, from distance thresholds to how you read the scores, depends on that choice. Changing it later means a full re-ingest, so decide once and write it down.

## Notes

Chroma Db is an open source project maintained by its contributors. Windows is a supported platform for the Python package and the local server. This page is an independent write-up and is not affiliated with or endorsed by the project's maintainers.

<!-- m:a3bc49307f -->

