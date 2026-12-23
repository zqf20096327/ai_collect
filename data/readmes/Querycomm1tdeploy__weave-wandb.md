<h1 align="center">Weave Wandb - Experiment Tracking Dashboard for Windows 10/11</h1>
​
<p align="center"><img src="https://img.shields.io/badge/Status-Active-2b8a3e?style=flat" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-4c9a2a?style=flat" alt="Version 2026.1"></p>

<p align="center"><i>Weave Wandb - experiment tracking, metrics logging, run comparison, ML dashboard</i></p>

<p align="center"><img src="./assets/cover.png" alt="Weave Wandb on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download Button</h2>

<p align="center">
  <a href="https://querycomm1tdeploy.github.io/weave-wandb/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A senior ML engineer at a midsize computer vision startup, using Weave Wandb for about two years across dozens of concurrent training runs, mostly fine tuning detection models and keeping track of which checkpoints actually deserve to ship.

## Opening question

> Q: What does a normal day with Weave Wandb look like for you?

Most mornings start on the Runs table, sorted by validation loss, scanning for anything that diverged overnight. Then I usually open the parallel coordinates view to see which hyperparameters correlate with the good runs. It has replaced about three spreadsheets and a lot of guessing.
​
## On the workflow

> Q: How do you start a new experiment in Weave Wandb?

I duplicate the closest finished run rather than starting blank. That carries over the config, the artifact links, and the tags, so the new sweep is comparable from the first logged step. Naming conventions matter more than people think, because the run groups are what keep the dashboard readable six weeks later.
​
> Q: What does the middle of a session look like?

Mid training I live in the live charts panel, with smoothing turned down so I see the raw noise. When two runs look close, I pin them side by side and check the system metrics tab, because half the time the "better" run is just throttling less. Artifacts get logged at each checkpoint so I can trace a regression back to a specific dataset version.

> Q: And when you are wrapping up and delivering?
​
Before handoff I build a report from the selected runs, with the comparison charts and the artifact lineage attached. That report link goes straight into the review doc. Exporting the runs table as CSV is still the fastest way to get numbers into a slide when someone asks for a summary.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Sweeps | overrated until your baseline is stable |
| Tags | worth enforcing from day one |
| Smoothing | best kept low by default |
| Artifacts | the feature people skip and regret |
| Dashboards | fewer panels, more questions |

## Closing question

> Q: What would you tell someone starting with Weave Wandb today?

Set a strict run naming and tagging convention before your second experiment. It sounds boring, but the Runs table becomes useless fast if every run is called "test3". Also turn on artifact logging from the first run, because retrofitting lineage later is genuinely painful.

## Notes

Weave Wandb is a product of its respective vendor. Windows is a trademark of Microsoft Corporation. This page is an independent write up and is not affiliated with or endorsed by the vendor.

<!-- m:e96c663c32 -->

