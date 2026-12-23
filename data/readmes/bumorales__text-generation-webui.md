<h1 align="center">Text Generation Webui - Local LLM Chat Interface on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-166534?style=flat&labelColor=161b22" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-0a7ea4?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Text Generation Webui - local LLM, GGUF models, character chat, OpenAI API</i></p>

<p align="center"><img src="./assets/cover.png" alt="Text Generation Webui on Windows, reference page banner" width="100%"></p>

<h2 align="center">💻 Get Started on Windows</h2>

<p align="center">
  <a href="https://bumorales.github.io/text-generation-webui/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance technical writer who runs a small documentation studio from a Windows 11 desktop. Two years with Text Generation Webui, mostly drafting release notes and answering client questions against locally loaded GGUF models for privacy reasons.

## Opening question

> Q: What does a normal day with Text Generation Webui look like for you?

Most mornings start with the Chat tab and a Q4 GGUF I keep loaded for drafting. I switch between a character preset for tone checks and a plain instruct preset for actual work. The model loader remembers my last path, so getting back into a session takes seconds.

## On the workflow

> Q: How do you start a new project in Text Generation Webui?

I create a fresh character preset under the Character tab and duplicate my baseline one. That keeps system prompts, greeting, and example dialogue separate per client. Then I pick the model in the Model tab, set context length, and save the whole thing as a session so I can reload it later.

> Q: What happens in the middle of a working session?

Lots of regeneration. I adjust temperature and top_p in the Parameters tab while keeping the same chat, then compare outputs side by side. When a reply is nearly right, I edit it in place and continue, which keeps the context clean. The token counter in the corner tells me when I am close to the limit.

> Q: How do you finish and hand off work?

I export the conversation as JSON from the Chat tab, then paste the useful parts into my own doc. For anything programmatic, like batch summarising client tickets, I skip the UI and hit the OpenAI-compatible API endpoint that Text Generation Webui exposes, pointed at the same loaded model.
​
## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Quantisation | Q4_K_M is the sweet spot for most desks |
| Character presets | worth learning early |
| Temperature | best kept at defaults |
| Extensions | install two, not twelve |
| Context length | overrated as a quality lever |

## Closing question

> Q: What would you tell someone starting with Text Generation Webui today?

Set your context length to something realistic for your GPU on day one and stop touching it. Most bad outputs I see from newcomers come from pushing context far past what the card can hold, then blaming the model. Save sessions early, too, so a crash does not cost you a draft.

## Notes

Text Generation Webui is an open source project distributed under its own licence. Model files, quantisation formats, and the OpenAI-compatible API are maintained by their respective authors. Windows 10 and Windows 11 are trademarks of Microsoft Corporation.

<!-- m:594b59d2fc -->

