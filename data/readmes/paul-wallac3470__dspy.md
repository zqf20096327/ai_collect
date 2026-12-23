<h1 align="center">Dspy - Prompt Optimization Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2ea44f?style=flat&labelColor=1f2328" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-3178c6?style=flat&labelColor=1f2328" alt="Release v1.0"></p>

<p align="center"><i>Dspy, LLM pipelines, prompt compiler, declarative programming, Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Dspy on Windows, reference page banner" width="100%"></p>

<h2 align="center">🚀 Launch the Installer</h2>
​
<p align="center">
  <a href="https://paul-wallac3470.github.io/dspy/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A contract ML engineer building retrieval and classification pipelines for small legal tech clients. They have run Dspy on Windows for a bit over a year, mostly against OpenAI and a local Ollama endpoint, and ship two or three compiled programs a quarter.
​
## Opening question

> Q: What does a normal day with Dspy actually look like for you?

Most mornings start by rerunning an evaluation script against last week's compiled program to see if a model swap broke anything. Then the afternoon goes into writing a new Signature, a few examples, and letting BootstrapFewShot do the pessimistic work of finding demonstrations I would never have written by hand.
​
## On the workflow
​
> Q: How do you start a new project in Dspy?

> Q: What does the middle of a working session look like?

> Q: How do you finish and hand something over?

I write the Signature first and nothing else. Input fields, output fields, a one line docstring. Only after that compiles and gives me a readable trace do I touch the module structure. Starting with the optimizer is how people end up debugging prompts instead of debugging their data.

Roughly an hour of writing examples, then a compile run with BootstrapFewShot or MIPROv2 and watching the metric move. When it plateaus I open the trace, find the example that is quietly wrong, and fix that instead of tweaking the instruction string. It is less glamorous and it works.

A compiled program is just a JSON artifact. I save it with `program.save()` next to the script, pin the model and temperature in a small config module, and hand the client a repo with an eval script they can run themselves. If the metric drops after a few weeks, I recompile rather than patch.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Hand written prompts | Overrated once your metric exists |
| Optimizers | Worth learning early |
| Signatures | Spend the most time here |
| Trace inspection | The actual debugging tool |
| Model swaps | Recompile, do not patch |

## Closing question

> Q: What would you tell someone starting with Dspy today?

> Set up one small eval set before you write a single Signature. Ten examples with a clear pass or fail metric will teach you more than any optimizer setting, and it is the only thing that tells you whether a compile run actually helped.

## Notes

Dspy is an open source project maintained by its own contributors. Windows, OpenAI, Ollama and other product names mentioned here are trademarks of their respective owners. Behavior differs between releases, so check the changelog before upgrading a pinned project.

<!-- m:74f3d6ca70 -->
