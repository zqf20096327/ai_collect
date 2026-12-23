<h1 align="center">Helicone - LLM Request Logging and Prompt Tracing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-3fb950?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6366f1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2563eb?style=flat" alt="Version 2026"></p>

<p align="center"><i>Helicone - LLM observability, prompt tracing, request logging, API traffic monitoring</i></p>

<p align="center"><img src="./assets/cover.png" alt="Helicone on Windows, reference page banner" width="100%"></p>

<h2 align="center">🛠️ Setup and Launch</h2>

<p align="center">
  <a href="https://komarov-brian52.github.io/helicone/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a twelve person SaaS company, running Helicone as a local Windows proxy for their support assistant since late last year. The work: keeping model spend visible and catching the odd request that goes sideways in production.

## Opening question

> Q: What does Helicone actually do for you on a normal day?
​
It sits between the app and the model API, so every request gets logged whether I remember to instrument anything or not. Most mornings I open the request log, sort by latency, and scan for outliers. That is the whole routine, and it has caught more problems than any dashboard I built myself.

## On the workflow

> Q: How do you start a new project in Helicone?
​
Point the SDK base URL at the local proxy and set the Helicone-Auth header. That is it. I create a separate property per environment so staging traffic does not pollute production numbers, and I add a user ID to each request early, because retrofitting user attribution later is miserable.

> Q: What does the middle of a session look like?
​
Live request logs on one side, the trace view on the other. When something looks wrong I open the trace, read the full prompt and response, and check token counts. The filter by custom property is what I use most, usually to isolate one tenant's traffic while debugging a complaint.

> Q: And when you are wrapping up?

I export filtered request logs to CSV and drop them into the weekly spend review. For anything ongoing I set a rate limit per property rather than per key, because keys get shared and limits per key stop meaning anything after a month.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Prompt logging | worth enabling from day one |
| Sampling | off by default, turn it on late |
| Dashboards | overrated, the raw log view wins |
| Custom properties | best kept to three or four |
| Cost alerts | set them before you scale traffic |

## Closing question

> Q: What would you tell someone starting with Helicone today?

Log a user ID and a session ID on every request from the first commit. It costs one line in the middleware and it is the difference between a searchable trace and a pile of anonymous requests you cannot attribute when a customer emails you at 2am.

## Notes

Helicone is a trademark of its respective owner. This page is an independent write up based on hands on use. Product behavior and pricing change over time, so check the official Helicone documentation for current details.

<!-- m:b0bbb15601 -->
