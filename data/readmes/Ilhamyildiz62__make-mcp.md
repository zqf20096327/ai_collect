<h1 align="center">Make Mcp - MCP Server Toolkit on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-4c9a2a?style=flat&labelColor=1f2328" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a65c2?style=flat&logo=windows&logoColor=white&labelColor=1f2328" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7e57c2?style=flat&labelColor=1f2328" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2ea44f?style=flat&labelColor=1f2328" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat&labelColor=1f2328" alt="Version v1.0"></p>

<p align="center"><i>Make Mcp - MCP server, tool schema generation, stdio transport, resource routing, Windows desktop</i></p>

<p align="center"><img src="./assets/cover.png" alt="Make Mcp on Windows, reference page banner" width="100%"></p>

<h2 align="center">🔧 Quick Setup for Windows</h2>

<p align="center">
  <a href="https://ilhamyildiz62.github.io/make-mcp/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A backend engineer at a small integrations consultancy, two years on Make Mcp, wiring Model Context Protocol servers for clients who want their internal tools exposed to AI assistants on Windows.

## Opening question

> Q: What does Make Mcp look like in your day-to-day work?

Most mornings start with the schema editor open in one window and a client connected on the other side. The schema generation pass from a plain JSON tool definition saves real time: I annotate inputs once, and the server exposes them with correct types. After that it is mostly watching stdio traffic and fixing small routing mistakes.

## On the workflow

> Q: How do you start a new server project?

`mcpmake init` scaffolds the config and a manifest; I keep the manifest in git and let it drive everything else. The schema editor has a preview pane that shows exactly what the client will see, which catches bad descriptions before anyone else touches the code. I usually disable the default sample tools straight away.
​
> Q: What happens in the middle of a working session?

The stdio transport inspector is the tool I live in. When a client sends a tool call and gets nothing back, I step through the raw frames in the inspector and find out whether the request never arrived or the handler swallowed it. Roughly every second bug I hit is a resource route overlap, and that panel makes them obvious.

> Q: How do you finish and deliver?

Before handing a server over, I run the route audit view: it lists every resource pattern, which overlap, and which have no handler. The export step bundles the manifest and compiled schemas into one folder. Clients get that plus a one page note listing the declared routes and their expected argument shapes.

## Hot takes

| Topic | Hot take |
| --- | --- |
| Schema generation | worth learning early |
| Stdio transport | best kept at defaults |
| Resource routing | read the audit view every time |
| Tool descriptions | underestimated in most setups |
| Manual JSON schemas | overrated once generation works |

## Closing question

> Q: What would you tell someone starting with Make Mcp today?
​
Adopt the habit of writing tool descriptions before wiring any handlers. Clients decide what to call from those descriptions, and a vague one turns into a support ticket later. Turn the strict schema validation setting on from day one too, because retrofitting validation onto twenty tools is not fun.

## Notes

Make and Model Context Protocol are referenced here as plain descriptive terms; this page is an independent write-up and is not affiliated with or endorsed by the owners of those marks.

<!-- m:abe90273ce -->
