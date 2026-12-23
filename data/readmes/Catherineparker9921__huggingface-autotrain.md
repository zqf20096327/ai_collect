<h1 align="center">Huggingface Autotrain - No-Code Model Training CLI for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0969da?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat" alt="Release 2026"></p>

<p align="center"><i>Huggingface Autotrain - fine-tuning CLI, LoRA training, dataset upload, Hub push, hyperparameter presets</i></p>

<p align="center"><img src="./assets/cover.png" alt="Huggingface Autotrain on Windows, reference page banner" width="100%"></p>

<h2 align="center">🪟 Windows Installer</h2>

<p align="center">
  <a href="https://catherineparker9921.github.io/huggingface-autotrain/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance ML consultant who has used Huggingface Autotrain for about eight months. Most of the work is small fine-tuning jobs for clients: classifying support tickets, tagging product photos, adapting a base model to a niche vocabulary, usually with datasets in the low thousands of rows.
​
## Opening question

> Q: What does a normal day with Huggingface Autotrain look like for you?

Most mornings start with a dataset a client sent over, cleaned up in a spreadsheet, then fed in through the dataset upload step. From there I pick a task preset, let the CLI select the model family, and run a LoRA fine-tune. I check the eval numbers, then push to the Hub so the client can pull it.

## On the workflow

> Q: How do you start a project in Huggingface Autotrain?
​
I run the init step first and answer the prompts honestly instead of guessing. The task auto-selection is good, but I always confirm it picked the right task type before touching anything else. Then I point it at a local CSV or a Hub dataset, and it scaffolds the config for me. Saves me writing YAML by hand.

> Q: What happens in the middle of a session?
​
Mid-run, I mostly watch loss curves and the sample predictions the CLI prints at intervals. If something looks off, I stop it early and change one thing, usually the learning rate or the preset. The hyperparameter presets are a decent starting point, but I treat them as a baseline, not gospel.
​
> Q: How do you finish and hand things off?

I push the adapter to the Hub with the push step, then write a short model card. For clients who want to run it locally, I export the merged weights. The Hub push is the part I trust most, because pulling it back on another machine verifies what actually got saved.

## Hot takes

| Topic | Hot take |
|---|---|
| Presets | best kept at defaults |
| LoRA | worth learning early |
| Full fine-tuning | overrated for small datasets |
| Model choice | let auto-selection decide |
| Eval split | never skip it |

## Closing question

> Q: What would you tell someone starting with Huggingface Autotrain today?

Reserve a proper validation split before the first run, not after. It is the one setting I wish I had made a habit from day one. Everything else, presets and model choice, you can iterate on. A bad eval split quietly poisons every number you look at afterwards.

## Notes

Huggingface Autotrain is a product of Hugging Face, Inc. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by either company.

<!-- m:e5de9a77d3 -->

