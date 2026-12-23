<h1 align="center">Portkey AI - Open Source LLM Gateway for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2563eb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-6366f1?style=flat&labelColor=1f2328" alt="Version 2026.1"></p>

<p align="center"><i>Portkey AI - LLM gateway, provider routing, fallback caching, Windows backend</i></p>

<p align="center"><img src="./assets/cover.png" alt="Portkey AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Install Wizard for Windows</h2>

<p align="center">
  <a href="https://krivera44.github.io/portkey-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small B2B SaaS company, three years into Portkey AI, routing chat and summarization requests across four model providers for an app that serves about 40,000 daily users from a Windows dev box and Linux production nodes.

## Opening question

> Q: What does Portkey AI actually do for you on a normal day?

It sits between my app and every model provider. Requests go through the gateway, and I get routing rules, fallbacks, and cache in one place instead of scattered across the codebase. Most days I touch the routing config, check request logs, and adjust a cache rule or two. Nothing exciting, which is the point.

## On the workflow

> Q: How do you start a new project in Portkey AI?
​
I create a workspace, add provider keys under Virtual Keys, and define a Config with a target and a fallback target. The Config gets a slug, and from then on every request just references that slug. Takes about ten minutes for a fresh integration, and switching models later is a config edit, not a deploy.
​
> Q: What does the middle of a working session look like?

I watch the Logs view filtered by config slug, mostly for latency spikes and fallback triggers. If one provider starts timing out, I check whether the fallback is firing as expected. When prompt caching matters, I flip the cache mode on the config and rerun a few requests to see hit rates settle.

> Q: How do you wrap up and hand things off?

Before a release I export the config as JSON and commit it alongside the app's own config files, so the routing behaviour is versioned. Then I take a last look at the Logs export for the day and note any fallback events worth mentioning in the release notes.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Fallbacks | worth learning early |
| Caching | best kept at defaults at first |
| Virtual Keys | non negotiable |
| Load balancing | overrated for small apps |
| Config slugs | name them properly |

## Closing question
​
> Q: What would you tell someone starting with Portkey AI today?

Set up Virtual Keys on day one and keep every provider secret in Portkey rather than in your app's environment files. It feels like an extra step for a single model, but the moment you add a second provider or rotate a key, you will be glad the gateway owns that layer.

## Notes

Portkey AI is an open source project; its name and any provider names mentioned belong to their respective owners. This page is an independent write-up and is not affiliated with the Portkey AI maintainers.

<!-- m:a7a70c539d -->
