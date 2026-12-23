<h1 align="center">Mirascope - LLM Prompt and Parsing Toolkit for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-4c9a2a?style=flat&labelColor=24292e" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=24292e" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat&labelColor=24292e" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-3178c6?style=flat&labelColor=24292e" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-2026-7e57c2?style=flat&labelColor=24292e" alt="Release 2026"></p>

<p align="center"><i>Mirascope, Python LLM prompts, structured response parsing, cross-platform toolkit</i></p>

<p align="center"><img src="./assets/cover.png" alt="Mirascope on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">✅ Setup on Windows 10/11</h2>

<p align="center">
  <a href="https://coolriversync.github.io/mirascope/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small analytics consultancy, four years into Python work and about eighteen months into Mirascope. They build internal tools that sit between company data and hosted LLM APIs: ticket triage, document extraction, and a chat assistant that answers questions against a customer database.

## Opening question

> Q: Walk me through a normal day. Where does Mirascope actually live in your work?

Almost every morning starts in a file called `triage.py`. I open the prompt classes, tune a sentence or two in the template, and run the same script against a folder of saved cases. The `@prompt_template` decorator is the part I touch daily, because the prompt itself is just a Python function and I can pass arguments from last week's support export straight into it.

## On the workflow

> Q: How do you start a new project rather than editing an old one?

I make a folder, drop in a `.env` with the API key, and write one prompt class before anything else. I run it once with `python -c` to see the raw text. Only after the prompt reads well do I add a response model with `@response_model`. That order keeps me from debugging parsing when the prompt was the real problem.

> Q: What does the middle of a working session look like?

Head down in the editor, mostly. I keep a scratch script that loops over twenty sample inputs and prints both the raw response and the parsed object side by side. When a field comes back empty, I look at the raw output first; usually my schema is too loose. `response_model` with a typed Pydantic class catches that fast on Windows, no path juggling.

> Q: And when you are finishing up and delivering something?

I run the batch script that writes results to a CSV, then check a sample by hand. If the client needs it live, I wrap the same prompt in a small FastAPI endpoint and test it from PowerShell with `Invoke-RestMethod`. The prompt object is unchanged between the offline loop and the endpoint, which is why the delivery step is boring in a good way.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Prompt templates | worth learning early |
| Response models | strict schemas always |
| Retries | one fallback, not three |
| Chained calls | overrated for most tasks |
| Local testing | ugly scripts beat notebooks |

## Closing question

> Q: What would you tell someone starting with Mirascope today?

Write the response model before you touch the prompt. Everyone wants to fiddle with wording first, then discovers the model is what they actually care about downstream. A typed `response_model` on day one tells you immediately when the model's output drifts, and you stop guessing whether a bug is in the prompt or the parse.

## Notes
​
Mirascope is an open source project maintained by its authors; the name and any associated marks belong to them. This page is an independent write-up and is not affiliated with or endorsed by the project. Windows and Python are trademarks of their respective owners.

<!-- m:54b517371f -->

