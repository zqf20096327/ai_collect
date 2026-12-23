<h1 align="center">Bentoml - Model Serving Framework for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2ea44f?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-166534?style=flat" alt="Version 2026"></p>

<p align="center"><i>Bentoml - python model serving, inference API, adaptive batching, multi-model deployment</i></p>

<p align="center"><img src="./assets/cover.png" alt="Bentoml on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup on Windows 10/11</h2>
​
<p align="center">
  <a href="https://chaoteam861.github.io/bentoml/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>
​
## The user

A backend engineer at a mid-size logistics company who has run Bentoml in production for about two years, mostly wrapping pricing and demand-forecast models into HTTP services that other teams call from their own applications.

## Opening question

> Q: What does Bentoml look like in your day to day?

Most days it is one service per model, defined in a single `service.py` with a `@bentoml.service` class and a couple of `@bentoml.api` methods. I run `bentoml serve` locally while iterating, then hand the same file to CI. The adaptive batching config lives right next to the API, which I like.

## On the workflow

> Q: How do you start a new project?

I scaffold with `bentoml new:service` and keep the generated layout. The service class goes in first, then I move the model loading into an `__init__` or a lifecycle hook so it happens once per worker instead of once per request. Getting that split right early saves real minute later.

> Q: What happens in the middle of a working session?

Lots of `bentoml serve` restarts with the reload flag on, and I watch the runner logs to tune `batchable` and `max_batch_size` on the slow endpoint. If a request shape is wrong I hit it with curl until the schema is right, then write a small test against the same client.

> Q: How do you finish and deliver?

I build a Bento with `bentoml build`, which records the model reference and the Python dependencies into a versioned bundle. Then `bentoml containerize` produces an image that CI pushes. The bundle is the artifact I can hand to the platform team and reproduce six months later.

## Hot takes

| Topic | Hot take |
|---|---|
| Adaptive batching | worth learning early |
| Multi-model services | overrated for small teams |
| YAML config | best kept at defaults |
| Runners | understand before scaling |
| Local serving | underused in code review |

## Closing question

> Q: What would you tell someone starting with Bentoml today?

Pin your model version explicitly in the service file from the first commit. A Bento that resolves the latest saved model is convenient until it is not reproducible. Also set the batch window only after you have measured, and keep it small, because a generous `max_latency_ms` quietly turns every single request into a slow one.
​
## Notes

Bentoml is an open source project maintained by its own contributors. Windows 10 and 11 are mentioned here as the reader's platform, not as an official sponsorship or endorsement of this page.

<!-- m:92a104572a -->
