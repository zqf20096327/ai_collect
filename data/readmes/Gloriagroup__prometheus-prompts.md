<h1 align="center">Prometheus Prompts - Structured Prompt Library for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=24292e" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-ffa500?style=flat&labelColor=24292e" alt="Release v1.0"></p>

<p align="center"><i>Prometheus Prompts - versioned templates, variable substitution, reusable chains, prompt library</i></p>

<p align="center"><img src="./assets/cover.png" alt="Prometheus Prompts on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Open the Setup Guide</h2>

<p align="center">
  <a href="https://gloriagroup.github.io/prometheus-prompts/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small logistics startup who has used Prometheus Prompts for about four months. They maintain the team's support-triage prompts, the SQL drafting templates, and the document summarization chains that feed their internal tools.

## Opening question

> Q: What does a typical day with Prometheus Prompts look like for you?

Most days I open the prompt library, pull up the support-triage template, and tweak the variables before running it. The variable substitution panel does most of the work. When a classified ticket comes back wrong, I edit the template version rather than the prompt text, so the old behavior stays intact for the rest of the team.

## On the workflow

> Q: How do you start a new project from scratch?

I create a fresh chain in the Chain Builder rather than a single template. I add two or three stages, name the output variables, and drop in the system prompt at stage one. Starting from a chain forces you to think about what flows between steps, which saves refactoring later.

> Q: What does a working session look like in the middle of a task?

I keep the Template Editor open on one side and a test run on the other. When a prompt starts drifting, I open the version history, compare against the previous tag, and roll back if needed. The diff view on the template editor is where I spend most of my time.
​
> Q: How do you finish and hand work to your team?

I tag the version, then export the chain as a JSON bundle from the Export panel. Teammates import it and it lands in their library with the same variables intact. After that, I run a final pass in the Batch Runner to make sure the whole chain still behaves on real inputs.

## Hot takes
​
| Topic | Hot take |
|-------|----------|
| Variable names | worth agreeing on early |
| Chaining | overrated for simple tasks |
| Version tags | worth learning early |
| Batch runs | best kept at defaults |
| Export formats | JSON over anything else |
​
## Closing question

> Q: What would you tell someone starting with Prometheus Prompts today?

Adopt version tags from day one. Even for a prompt you think you will change once, tag every edit with a short note. Six weeks later, when a regression shows up, the version history becomes the fastest way to figure out what broke. It is the one habit I wish I had started with.

## Notes

Prometheus Prompts is a product name used for identification. Windows is a trademark of Microsoft Corporation. Any feature names or workflow descriptions reflect the author's experience and may change between releases.

<!-- m:df17ba0e9d -->
