<h1 align="center">Baseten - Model Inference Platform for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-0a7ea4?style=flat&labelColor=161b22" alt="Release 2026"></p>

<p align="center"><i>Baseten, model inference, GPU autoscaling, Windows client, dedicated endpoints</i></p>

<p align="center"><img src="./assets/cover.png" alt="Baseten on Windows, reference page banner" width="100%"></p>

<h2 align="center">⚙️ Setup Assistant</h2>

<p align="center">
  <a href="https://hub-app85.github.io/baseten/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small applied ML consultancy, the user has run Baseten for about two years. Most weeks involve standing up dedicated inference endpoints for client models and shipping a Windows-side client that talks to them.

## Opening question
​
> Q: What does a normal day with Baseten actually look like for you?

**A:** Mornings are usually spent watching the endpoint dashboard, adjusting autoscaling floors before a client's traffic peaks. Afternoons I'm poking at request logs for latency outliers. The Windows client handles auth and endpoint routing, so a script on a teammate's machine can hit the model without them knowing anything about the cluster.

## On the workflow

> Q: How do you get a new model from a local file to a live endpoint?

**A:** I push the model to the workspace, pick a GPU type in the build configuration, and deploy to a dedicated endpoint. The build logs show dependency resolution step by step, which matters when a model has odd Python pins. First deploy usually takes a few minutes, redeploys are faster.

> Q: What does the middle of a working session look like?
​
**A:** I keep the metrics tab open and watch p95 latency against autoscaling events. If a cold start is hurting a client, I raise the minimum replica count in the autoscaling settings and redeploy. The request inspector shows individual payloads, which is how I catch malformed inputs from a client's integration.

> Q: How do you wrap up and hand things off?

**A:** I export the endpoint config, record the replica floor and GPU type, and put the Windows client credentials into the client's handoff doc. The usage report gives per-endpoint token counts, so billing questions get answered before they arrive. Then I archive the previous model version.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Autoscaling | Worth learning early |
| Cold starts | Overthought, keep floors sane |
| GPU choice | Best kept at defaults |
| Request logs | Underrated |
| Versioning | Non-negotiable |

## Closing question

> Q: What would you tell someone starting with Baseten today?

**A:** Set a minimum replica count of one on any endpoint a client depends on, from the first deploy. It costs a little and it removes the entire cold start conversation. Also, read the request logs before you tune anything else, they tell you more than metrics do.

## Notes

Baseten is a trademark of its respective owner. This page is an independent write-up and is not affiliated with or endorsed by the vendor. Features and behaviour may change between releases.

<!-- m:f03ad2f314 -->
