<div align="center">

<img src="./assets/wormgpt-github-banner.png" alt="WormGPT Neural IDE" width="100%" />

<br />

<img src="./assets/wormgpt-terminator.svg" alt="WormGPT Emblem" width="64" />

# WormGPT — Autonomous AI Engineering & Security Infrastructure

**Cloud IDE · Multi-Tenant Docker Sandboxes · OpenAI-Compatible Inference API · Threat-Modeling Blueprints**

[![Website](https://img.shields.io/badge/Platform-worm--ai.one-00D4FF?style=for-the-badge&logo=vercel&logoColor=03060C)](https://worm-ai.one)
[![Cloud IDE](https://img.shields.io/badge/Cloud_IDE-app.worm--ai.one-1D4ED8?style=for-the-badge&logo=visualstudiocode&logoColor=white)](https://app.worm-ai.one)
[![Docs](https://img.shields.io/badge/API_Docs-docs.worm--ai.one-0D1526?style=for-the-badge&logo=readthedocs&logoColor=00D4FF)](https://docs.worm-ai.one)
[![Status](https://img.shields.io/badge/Status-status.worm--ai.one-059669?style=for-the-badge&logo=statuspage&logoColor=white)](https://status.worm-ai.one)
[![Telegram](https://img.shields.io/badge/Telegram-@WormGPT__ide-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/WormGPT_ide)

</div>

---

## Ecosystem Architecture

```mermaid
flowchart LR
    Dev["Engineers & Security Teams"] --> IDE["Cloud IDE<br/>app.worm-ai.one"]
    Dev --> API["OpenAI-Compatible API<br/>api.worm-ai.one/v1"]
    IDE --> Core["WormGPT Neural Core<br/>Multi-Provider Failover & Guardrails"]
    API --> Core
    Core --> M1["WormGPT-6.5-Turbo"]
    Core --> M2["WormGPT-Apex-Sec"]
    Core --> M3["WormGPT-Pro-Thinking"]
    Core --> M4["WormGPT-Ultra4"]
    Core --> SB["Isolated Docker Sandboxes<br/>Per-User · Read-Only RootFS"]
```

---

## Model Lineup

| Model ID | Tier | Context | Best For |
|---|---|---|---|
| `WormGPT-6.5-Turbo` | Standard | 262K | Fast daily coding, autonomous IDE loops, scripting & refactors |
| `WormGPT-Apex-Sec` | Security | 262K | Authorized threat modeling, API audits & defensive hardening |
| `WormGPT-Pro-Thinking` | Reasoning | 262K | Deep architectural analysis, multi-step debugging & formal reviews |
| `WormGPT-Ultra4` | Flagship | 262K | Highest-complexity autonomous missions & multi-agent swarms |

---

## Flagship Repositories

| Repository | Description | Stack |
|---|---|---|
| [**`wormgpt-sdk`**](https://github.com/worm-ai-one/wormgpt-sdk) | Official Node.js, TypeScript & Python SDK + Cursor/Cline configs | `Node.js` · `Python` · `SSE` |
| [**`redteam-attack-blueprints`**](https://github.com/worm-ai-one/redteam-attack-blueprints) | Authorized attack-surface diagrams, MITRE ATT&CK & OWASP API Top 10 blueprints | `Mermaid` · `AppSec` |
| [**`terminator-blue-ui`**](https://github.com/worm-ai-one/terminator-blue-ui) | Terminator Blue 3D design tokens, frosted glassmorphism HUD & React components | `React` · `Tailwind` · `3D` |
| [**`autonomous-sandbox-spec`**](https://github.com/worm-ai-one/autonomous-sandbox-spec) | Hardened multi-tenant Docker sandbox & deterministic anti-loop guard specs | `Docker` · `YAML` · `Spec` |
| [**`wormgpt-skills-hub`**](https://github.com/worm-ai-one/wormgpt-skills-hub) | Declarative playbooks & autonomous skills for audits, scraping & data pipelines | `JSON` · `Playbooks` |
| [**`wormgpt-api-examples`**](https://github.com/worm-ai-one/wormgpt-api-examples) | OpenAI/Anthropic API cookbook, cURL, Python, Node.js, OpenAPI 3.1 & Postman | `OpenAPI` · `Postman` |
| [**`wormgpt-mcp-server`**](https://github.com/worm-ai-one/wormgpt-mcp-server) | Zero-dependency MCP server for Cursor, Claude Desktop, Cline & Windsurf | `MCP` · `Node.js` |
| [**`wormgpt-pr-review-action`**](https://github.com/worm-ai-one/wormgpt-pr-review-action) | Automated GitHub Action for PR security & code quality reviews | `GitHub Action` · `AppSec` |
| [**`devrel-kit/`**](./devrel-kit) | Ready-to-publish technical articles, launch threads & directory PR templates | `DevRel` · `Docs` |

---

<div align="center">

<img src="./assets/terminator-core-render.webp" alt="WormGPT Neural Core 3D" width="420" />

<br />

**Official Contact:** [admin@worm-ai.one](mailto:admin@worm-ai.one) · **Telegram:** [@WormGPT_ide](https://t.me/WormGPT_ide) · **Web:** [worm-ai.one](https://worm-ai.one)

</div>
