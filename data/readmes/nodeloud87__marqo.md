<h1 align="center">Marqo - Multimodal Tensor Search on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-f59e0b?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Marqo - tensor search, vector retrieval, hybrid search, image text indexing</i></p>

<p align="center"><img src="./assets/cover.png" alt="Marqo on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 Download Button</h2>

<p align="center">
  <a href="https://nodeloud87.github.io/marqo/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A computer vision engineer who has run Marqo for about two years, mostly building product catalogues where shoppers search with a photo or a sentence and expect sensible results from both.

## Opening question

> Q: What does Marqo look like in your day to day work?

Most mornings start with a `marqo.Client` session pointed at an index that holds product text and thumbnails together. The user says the useful part is hybrid search: a shoe query narrows by keyword, then the embedding score reorders it. Without that mix, image-only results drift toward lookalike shapes.

## On the workflow
​
> Q: How do you start a new project in Marqo?

`create_index` is the first real decision, mainly the `tensor_fields` mapping. The engineer sets `modelProperties` to the OpenCLIP variant that fits the hardware, then runs a small batch through `add_documents` to check that image URLs and text fields both resolve before touching the full catalogue.

> Q: What does the middle of a working session look like?
​
Long stretches are spent tuning `search` calls. The engineer keeps two terminals open, one firing queries at the index, one watching latency. Most of the time goes into `hybridParameters` and the `alpha` value, because the default blend is too text-heavy for visual categories.
​
> Q: How do you finish and hand off an index?

Before delivery, the engineer runs, search with `searchMethod` set to TENSOR and again with LEXICAL, then keeps the HYBRID output as the reference. If the local run needs to become shared, the same index is pushed to Marqo Cloud and the client config changes.

## Hot takes

| Topic | Hot take |
|---|---|
| Hybrid alpha | worth tuning, not leaving at default |
| OpenCLIP | best kept at defaults |
| Tensor fields | worth learning early |
| Image URLs | overrated as a document key |
| Local runs | fine for triage, not for traffic |

## Closing question

> Q: What would you tell someone starting with Marqo today?

Set `tensor_fields` deliberately on the first index and never let it be everything by accident. The engineer says the habit of choosing exactly which fields get embedded, and keeping the rest lexical, saves weeks of confused ranking later.

## Notes

Marqo is an open-source project; the trademark belongs to its maintainers. Cloud, hardware, and Windows behaviour may change between releases, so check the current documentation for anything version-specific.

<!-- m:53c789ad26 -->

