<h1 align="center">Llamaindex - RAG Pipeline Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-166534?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-e11d48?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Llamaindex, RAG framework, document indexing, retrieval pipelines, query engines</i></p>

<p align="center"><img src="./assets/cover.png" alt="Llamaindex on Windows, reference page banner" width="100%"></p>

<h2 align="center">Install Guide for Windows 10/11</h2>

<p align="center">
  <a href="https://andrea-ellis1991.github.io/llamaindex/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user
​
A backend engineer at a small document analytics shop who has used Llamaindex for about two years. Most of the work is RAG: turning messy internal PDFs and wikis into retrieval pipelines that answer questions with citations.
​
## Opening question

> Q: What does a typical day with Llamaindex actually look like for you?

Most mornings start in a notebook, poking at a retrieval pipeline on a fresh document set. I'll build an index, run a few test queries through a query engine, and check whether the retrieved chunks actually support the answer. The rest of the day is usually spent tuning chunking and reranking until the citations stop embarrassing me.

## On the workflow

> Q: How do you start a new project in Llamaindex?

I begin with `SimpleDirectoryReader` on a small sample of the corpus, just ten or twenty files, and get a `VectorStoreIndex` built before touching anything fancy. Seeing real retrieved chunks early tells me more than any amount of reading docs. Only after that do I add persistence so I'm not re-embedding on every run.

> Q: What does the middle of a working session look like?

It's mostly iteration on retrieval quality. I'll swap the retriever, try `SentenceWindowNodeParser` against plain chunking, and compare answers side by side in the same notebook. The query engine abstractions make it cheap to test a sub-question query engine versus a plain vector one without rewriting the pipeline.

> Q: How do you finish and hand something off?

I wrap the pipeline in a small service and keep the index persisted to disk or a vector store, never rebuilt at request time. The `ResponseSynthesizer` gets configured explicitly so the citation format is stable. Then I write down the chunk size, overlap, and top-k values, because the next person will ask.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunk size | best kept at defaults until proven wrong |
| Reranking | worth learning early |
| Agents | overrated for plain RAG |
| Metadata filters | the most underused feature |
| Notebook prototypes | always cheaper than a service |

## Closing question

> Q: What would you tell someone starting with Llamaindex today?

Adopt metadata filtering on day one. Tag every document with source and date as it's ingested, because retrofitting filters onto an existing index is painful. It's the one habit that has saved me more rework than any parser or model choice.

## Notes

Llamaindex is a project of LlamaIndex, Inc. This page is an independent write-up and is not affiliated with or endorsed by the company. Product names and trademarks belong to their respective owners.

<!-- m:c81f2b4583 -->
