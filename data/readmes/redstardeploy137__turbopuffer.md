<h1 align="center">Turbopuffer - Serverless Vector and Full-Text Search on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-0969da?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3fb950?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Turbopuffer - vector search, full-text search, object storage index, serverless retrieval</i></p>

<p align="center"><img src="./assets/cover.png" alt="Turbopuffer on Windows, reference page banner" width="100%"></p>

<h2 align="center">▶️ Download Button</h2>

<p align="center">
  <a href="https://redstardeploy137.github.io/turbopuffer/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A platform engineer at a small analytics consultancy, running Turbopuffer for about two years on Windows 11. Most days involve building hybrid search over client document collections from a local WSL terminal and the CLI.
​
## Opening question

> Q: What does a normal day with Turbopuffer actually look like for you?

Most mornings start with `tpuf query` against a namespace I built the week before, checking whether a client's doc set returns sensible neighbours for a handful of fixed test queries. Then I patch the index with new files, rerun the same checks, and move on. The namespace-per-client pattern keeps the day tidy.

## On the workflow

> Q: How do you start a new project in Turbopuffer?

I create a namespace per client and per environment, then write a small script that pushes the first batch with attributes like `source` and `updated_at` attached to each vector. Nothing to provision first, which still feels odd. I seed with ten or fifteen known bad queries so I have a baseline before the index grows.

> Q: What happens in the middle of a working session?
​
Mid-session I am usually tweaking filters and checking latency in the CLI. The filter syntax on attribute fields is where most of my time goes, because a sloppy `updated_at` range quietly changes which chunks come back. I keep a scratch namespace around for comparing two chunking strategies side by side.

> Q: How do you finish and hand a project over?

I export query results and the namespace schema, plus a short note on which attribute filters the client's app uses. Anything the app needs is in that filter list, not in my head. If the index is large I leave instructions for re-pushing from object storage rather than shipping a dump.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Chunking | worth learning early |
| Namespace granularity | one per client, no exceptions |
| Attribute filters | where 90 percent of bugs live |
| Hybrid search | overrated on small collections |
| Cold query latency | expected, stop fighting it |
​
## Closing question

> Q: What would you tell someone starting with Turbopuffer today?

> Q: What would you tell someone starting with Turbopuffer today?

Set your attribute schema before the first push and never add attributes casually later. I learned that after a client migration where half the docs had `source` and half had `origin`. A fixed attribute set from day one saves you a full re-index and a confused week.

## Notes

Turbopuffer is a trademark of its respective owner. This page is an independent interview-style write-up and is not affiliated with or endorsed by the vendor. Behaviour and interface details may change between releases.

<!-- m:a66998d716 -->

