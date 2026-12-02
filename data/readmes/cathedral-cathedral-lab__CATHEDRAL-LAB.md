# Cathedral Lab

A local-first, provider-neutral workspace for preserving personal intellectual continuity across changing AI models.

![Cathedral Lab — 3D Continuity Map](continuity-map-3d.png)

*The 3D Continuity Map visualizes relationships among recorded continuity artifacts.*

**Status:** Experimental research prototype · not independently audited · Apache-2.0 repository license  
**Author and architectural originator:** Damien Reeka

[Download release](https://github.com/cathedral-cathedral-lab/CATHEDRAL-LAB/releases) · [Quickstart](#quickstart) · [Documentation](#documentation) · [White paper](https://doi.org/10.5281/zenodo.24571044)

## Live demonstration

![Cathedral Lab v1.0.0 — Live Demonstration](cathedral-lab-demo.gif)

*Actual release-day footage. Inference waiting time omitted.*


## What it does

- **Preserve continuity:** store conversations, documents, vocabulary, recorded experience and related context, with local persistence, retrieval and supported continuity export/import workflows.
- **Choose your intelligence:** work with Google Gemini, OpenAI, Anthropic, DeepSeek or local Ollama, with configurable model selection, failover and optional Gatekeeper response review.
- **Study and investigate:** explore 48 multilingual lessons, 29 doctrines and chronicles, structured document analysis, critique, forecasting, personal knowledge and continuity workspaces.

Cathedral Lab began as a personal application that I developed through years of iterative engineering and AI-assisted problem-solving. Its goal was to make returning to an intellectual project possible despite changes in circumstances and models, without having to reconstruct its entire history every time.

### A glimpse inside the Cathedral

| Vault OS Boardroom | Doctrines & Chronicles |
|---|---|
| ![Vault OS Boardroom](vault-boardroom.png) | ![Doctrines and Chronicles](doctrines-and-chronicles.png) |
| Specialized AI reasoning roles for critique, strategy and structured deliberation. | A visual archive of original philosophical doctrines and chronicles. |

| Aurelia Workspace | Cathedral Observatory |
|---|---|
| ![Aurelia workspace and notebook](aurelia-workspace.png) | ![Cathedral Observatory](cathedral-observatory.png) |
| The conversational workspace and its integrated notebook. | Diagnostics for context budgets, source retrieval and system operations. |

## Quickstart

1. Download the manually attached application ZIP from [Releases](https://github.com/cathedral-cathedral-lab/CATHEDRAL-LAB/releases). GitHub's automatically generated **Source code (zip)** is not the full application as currently distributed.
2. Extract the application archive. Install a compatible Node.js release (Node.js 22.13 or later in the 22.x line, or Node.js 24).
3. In a terminal opened in the extracted directory containing `package.json` and `server.ts`, run:

```bash
npm install
CATHEDRAL_BIND_HOST=127.0.0.1 npm run dev
```

4. Open http://127.0.0.1:3000 (or the loopback address printed by the server).
5. Select an intelligence provider and supply your own credentials when required. For local inference, configure Ollama and an appropriate downloaded model.

See [installation and configuration](INSTALL.md) for Windows instructions, build commands, dependencies and diagnostics. Cross-platform installation has not yet been independently validated.

## What it is — and is not

Cathedral Lab is a working personal-application prototype as reported by its originator, with an extensive modular architecture available for inspection. It is **not** a foundation model, a proven autonomous intelligence, a security-certified product or a finished global computing utility.

Its provider integrations use existing models. Some functions depend on remote services, API fees and model capabilities. Sovereign Mode is designed to restrict external network activity and support local operation; its actual security boundaries require independent testing.

The software accompanies a **separate** research proposal, [Cathedral — A Sovereign Intelligence Utility](https://github.com/cathedral-cathedral-lab/CATHEDRAL-PROJECT). The proposed distributed compute network, global governance, intelligence rewards and Universal Basic Compute are not implemented by this release.

## Documentation

- [Complete original documentation](FULL_DOCUMENTATION.md) — the full 18-section overview, in one document.

- [Architecture and full feature guide](ARCHITECTURE.md) — Aurelia, Interceptor 001 Legacy, Voice of Eblis, Gatekeeper, Cathedral Home, continuity, Vault Ear, Intelligent Port, SteelMine, research workspaces and source-code guide.
- [48-lesson educational library](LESSONS.md) — intellectual sources, six principal languages, and 288 configured audio references.
- [Doctrines, chronicles and codexes](DOCTRINES.md) — the complete catalogue of 29 entries.
- [Installation and configuration](INSTALL.md) — setup, local runtime and developer checks.
- [Security, privacy and data boundaries](SECURITY.md) — storage, provider access, threat model and limitations.
- [Frequently asked questions](FAQ.md).
- [Development and research roadmap](ROADMAP.md).
- [Project history, authorship and citation](ABOUT.md).

## Help make it better

The most useful contribution now is a reproducible installation or technical review. See [CONTRIBUTING.md](CONTRIBUTING.md) and the repository's Issues section.

Please review the [security guidance](SECURITY.md) before using real personal records or reporting a vulnerability. Do not post private data, API keys or raw continuity archives in public issues.

**Cathedral Lab can make mistakes. Check important information.**

[Software release](https://github.com/cathedral-cathedral-lab/CATHEDRAL-LAB/releases) · [Research repository](https://github.com/cathedral-cathedral-lab/CATHEDRAL-PROJECT) · [Zenodo white paper](https://doi.org/10.5281/zenodo.24571044) · [ORCID: Damien Reeka](https://orcid.org/0009-0002-7164-608X)

[View the full screenshot gallery here](GALLERY.md)


## Related Publications & Research

The following works document the philosophical, literary
and architectural research associated with Cathedral Lab.

### EVCON — Evolution of Consciousness

- Volume I — The First Hundred Protocols
- Volume II — The SHAEL Codex

[Explore EVCON](https://github.com/cathedral-cathedral-lab/EVCON)

### Bazooka 2.0 — Gatekeeper LLM Architecture

A modular architectural proposal separating AI generation,
response review and model-independent orchestration.

[Explore Bazooka 2.0](https://github.com/cathedral-cathedral-lab/BAZOOKA-2.0)
