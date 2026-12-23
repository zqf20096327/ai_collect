<h1 align="center">Google Genkit - Open Source AI App Framework on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-2b8a3e?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-8957e5?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026-2b8a3e?style=flat" alt="Version 2026"></p>

<p align="center"><i>Google Genkit, AI flow framework, TypeScript and Go SDKs, local developer UI, generative app tooling</i></p>

<p align="center"><img src="./assets/cover.png" alt="Google Genkit on Windows, reference page banner" width="100%"></p>

<h2 align="center">Windows Install Guide</h2>

<p align="center">
  <a href="https://arkady7173.github.io/google-genkit/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A staff engineer at a small logistics software shop, on Google Genkit for about eighteen months, builds internal tools that turn support tickets and shipment notes into structured summaries and draft replies, mostly in TypeScript.

## Opening question

> Q: What does a normal working day with Google Genkit actually look like?

Most mornings start with `genkit start` and the local developer UI open in a second window. The engineer runs a flow, inspects the trace for each prompt and tool call, tweaks a prompt file, and reruns. The trace viewer is where the real debugging happens, not the terminal.

## On the workflow
​
> Q: How do you begin a new project in Google Genkit?
​
`genkit init` scaffolds the project, then the engineer picks a plugin, usually the Google AI or OpenAI provider, and registers it in one config file. Defining the first flow takes minutes. Keeping the plugin list short from the start is the part that saves trouble later.

> Q: What happens in the middle of a long working session?

Prompt files get edited constantly, and the dev UI's flow runner becomes the scratchpad. The engineer reruns a single flow with saved input rather than the whole app, and watches token counts in the trace. Dotprompt templates keep the prompt text out of code, which makes the diff readable.
​
> Q: How do you finish and hand off a flow?

Flows get exported as plain callable functions, and the team wraps them behind an HTTP handler. The engineer checks the trace one last time, confirms the output schema via a Zod schema on the flow, and commits the prompt files alongside the code. Delivery is just the repo plus a config file.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Plugins | best kept at defaults |
| Dotprompt | worth learning early |
| Tracing | the actual killer feature |
| Go SDK | catching up, not there yet |
| Local UI | better than most hosted dashboards |

## Closing question

> Q: What would you tell someone starting with Google Genkit today?

Write a Zod schema for every flow's input and output on day one. It forces you to decide what the model is actually producing before you tune a single prompt, and the dev UI validates against it automatically. Retrofitting schemas later is miserable.

## Notes

Google Genkit is an open source project maintained by Google. Windows is a supported development environment for the TypeScript and Go SDKs. Product names and trademarks belong to their respective owners.

<!-- m:fccd7419c5 -->
