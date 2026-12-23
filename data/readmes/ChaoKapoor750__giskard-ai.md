<h1 align="center">Giskard AI - ML Model Bias and Security Testing for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a65c2?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Giskard AI, model testing, bias detection, vulnerability scanning, ML audit</i></p>

<p align="center"><img src="./assets/cover.png" alt="Giskard AI on Windows, reference page banner" width="100%"></p>

<h2 align="center">Launch the Installer</h2>
​
<p align="center">
  <a href="https://chaokapoor750.github.io/giskard-ai/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A risk analyst at a mid-sized insurance company, three years with Giskard AI, who vets credit scoring and claims triage models before they go anywhere near production.

## Opening question

> Q: What does a normal day with Giskard AI actually look like for you?

Most mornings start with the scan dashboard. I load the model build the data team pushed overnight, run the bias scan across protected attributes, and read the flagged slices. The demographic parity panel usually tells me in ten minutes whether the build is worth a deeper audit or goes straight back.
​
## On the workflow

> Q: How do you start a new project in Giskard AI?

I create a project, point the dataset loader at the training and test sets, and register the model artifact. Naming the sensitive features in the dataset panel early matters, because every scan downstream reads from that configuration. Skipping it means re-running scans later, which wastes an afternoon.

> Q: What happens in the middle of a session, when something looks wrong?

When a slice lights up, I switch to the slice explorer and drill into the failing subgroup. The what-if tester lets me nudge a single feature and watch the prediction move. That is usually where I find out whether it is a real problem or a noisy slice from small sample counts.

> Q: How do you wrap up and hand results to the team?

I run the vulnerability scan, then export the full report as PDF for the model governance file and push the scan summary to our tracker. The SARIF export is what the security team actually reads, so I generate that last, after the bias findings are written up.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Slice depth | best kept at defaults |
| Drift alerts | overrated early on |
| Test suite templates | worth learning early |
| Severity scores | treat as hints, not verdicts |
| Text models | slower than tabular, plan ahead |

## Closing question

> Q: What would you tell someone starting with Giskard AI today?

Define your sensitive attributes and slice definitions before the first scan, not after. I keep a small config file with those definitions and load it into every new project. It takes twenty minutes once and saves hours of re-running scans with inconsistent slices.

## Notes

Giskard AI is a product of Giskard. Windows 10 and 11 are trademarks of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by either company.

<!-- m:b3685c914e -->

