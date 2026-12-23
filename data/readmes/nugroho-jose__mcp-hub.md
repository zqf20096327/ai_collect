<h1 align="center">Mcp Hub - Local MCP Server Manager for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-166534?style=flat&labelColor=161b22" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-4c9a2a?style=flat&labelColor=161b22" alt="Release v1.0"></p>

<p align="center"><i>Mcp Hub - MCP server manager, local AI tool hub, desktop MCP client connector, tool permissions</i></p>
​
<p align="center"><img src="./assets/cover.png" alt="Mcp Hub on Windows, reference page banner" width="100%"></p>

<h2 align="center">💾 Install Wizard for Windows</h2>

<p align="center">
  <a href="https://nugroho-jose.github.io/mcp-hub/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A freelance data analyst who builds small automation helpers for clients. They have run Mcp Hub for about eight months, mainly wiring local MCP servers into desktop AI clients and keeping track of which tools each client is allowed to call.

## Opening question

> Q: What does a normal day with Mcp Hub actually look like for you?

Most mornings start with the Servers panel open. The analyst checks which MCP servers are running, restarts the one that crashed overnight, and confirms each AI client is still pointed at the right endpoint. After that it is mostly tool calls: approving a new filesystem tool once, then letting the session run.

## On the workflow

> Q: How do you start a new project in Mcp Hub?

> The analyst usually adds the server config first, in the Connections tab, then names the workspace so client and server stay paired. A saved profile per client keeps the project from leaking tools into unrelated work. It takes a minute and saves an hour of cleanup later.

> Q: What does the middle of a working session look like?

> Tools get called constantly, so the Tool Activity log is where the analyst lives. When a client asks for something unexpected, the log shows which server exposed it and what arguments were sent. Pinning frequently used tools to the toolbar cuts out a lot of scrolling between panels.

> Q: How do you wrap up and hand work over?

> At the end of a project the analyst exports the workspace as a single config bundle, so the client's own machine gets the same server list and permission rules. Before that, they disable anything temporary in the Tool Registry, because a leftover test server is the classic thing that breaks a handover.
​
## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Auto start | overrated, start servers by hand |
| Permissions | worth learning early |
| Tool naming | readability beats brevity |
| Multiple clients | one workspace each, always |
| Log verbosity | best kept at defaults |
​
## Closing question

> Q: What would you tell someone starting with Mcp Hub today?

> Set up one workspace per AI client from day one, with its own permission rules. The analyst's rule is simple: if two clients share a workspace, one of them eventually calls a tool it should not. Ten minutes of separation up front avoids a confusing afternoon later.

## Notes

Mcp Hub is a desktop application for managing Model Context Protocol servers locally. Model Context Protocol and related marks belong to their respective owners. Behavior of connected AI clients and third party servers is governed by their own documentation and terms.

<!-- m:6a8ff1f805 -->
