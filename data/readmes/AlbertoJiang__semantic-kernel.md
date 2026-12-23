<h1 align="center">Semantic Kernel - LLM Agent SDK on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-ea580c?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Semantic Kernel - AI agents, plugin orchestration, cross platform SDK</i></p>

<p align="center"><img src="./assets/cover.png" alt="Semantic Kernel on Windows, reference page banner" width="100%"></p>

<h2 align="center">✅ Start the Installer</h2>

<p align="center">
  <a href="https://albertojiang.github.io/semantic-kernel/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A solutions architect who has worked with Semantic Kernel for about two years, shipping internal chat assistants and automation tools that wire large language models into existing Windows line-of-business applications.

## Opening question
​
> Q: What does a normal day with Semantic Kernel actually look like?

Most mornings I am editing a kernel in C#, registering plugins and plugging in an Azure OpenAI or local connector. The rest of the day goes into testing function calling in the planner, watching token usage, and fixing the prompts that misbehave once real users start asking odd questions.

## On the workflow

> Q: How do you start a new project in Semantic Kernel?

I scaffold a console or minimal API project, add the Semantic Kernel NuGet package, then create a Kernel builder and register one chat completion service. Before writing any business logic I get a single plugin function callable through the kernel, because that proves the function calling loop works end to end.

> Q: What happens in the middle of a working session?

I live in the plugin functions and the kernel invocation path. I iterate on function descriptions, add memory with a vector store connector, and use the planner or hand written orchestration to route requests. Debugging means logging the rendered prompt and checking which function the model picked.
​
> Q: How do you finish and hand something over?

I move configuration out of code into appsettings, keep secrets in environment variables or Key Vault, and wrap the kernel in a small service class so the team does not touch it directly. Then I write a short note on which plugins exist and what each one is allowed to do.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Planners | worth learning early |
| Function calling | best kept explicit |
| Memory | overrated in 2024 |
| Kernel builders | best kept at defaults |
| Prompt templates | worth learning early |

## Closing question

> Q: What would you tell someone starting with Semantic Kernel today?
​
Write the function descriptions for your plugins as carefully as you write the prompts. The model decides what to call based on those descriptions, and vague ones cause the strangest routing failures. Also pin your package version, because the SDK surface has moved between releases.

## Notes

Semantic Kernel is an open source project maintained by Microsoft. Windows is a trademark of Microsoft Corporation. This page is an independent write-up and is not affiliated with or endorsed by Microsoft.

<!-- m:d78c8331b0 -->

