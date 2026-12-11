# Shadow AI

A curated list of open-source tools for discovering shadow AI agents: agents, MCP servers, and AI integrations that teams build or install without security's knowledge.

## Multi-surface discovery

- [Trustabl Discover Shadow AI](https://www.trustabl.ai/shadow-ai-agents/) — Finds shadow AI agents on laptops, in SaaS and low-code automations, in the cloud, and in source code, links each one to an owner and its access, and gives it a 0–100 risk score. Source: [trustabl/agent-reliability-analyzer](https://github.com/trustabl/agent-reliability-analyzer).
- [agent-bom](https://github.com/koda-ai-studio/agent-bom) — Maps each agent to its MCP servers, tools, packages, and credentials, then ranks vulnerabilities by what the agent can reach.

## Capability comparison

![Comparison of 12 open-source shadow AI discovery tools across ten capabilities: endpoint agents and MCP configs, source code, cloud, identity and credentials, fleet-wide view, MCP and skill risk, runtime processes, agent catalog with owners, risk score, and network traffic](assets/shadow-ai-tools-comparison.png)

✓ supported · ◐ partial · – not covered. As of December 2026. Maintained by [reliableagents.org](https://reliableagents.org); open a pull request to suggest a change.

<details>
<summary>Comparison as a table</summary>

| Tool | Endpoint agents & MCP configs | Source code | Cloud | Identity & credentials | Fleet-wide view | MCP & skill risk | Runtime / processes | Agent catalog with owners | Risk score | Network traffic |
|---|---|---|---|---|---|---|---|---|---|---|
| Trustabl Discover Shadow AI | ✓ | ✓ | ✓ | ✓ | ✓ | ◐ | – | ✓ | ✓ | ◐ |
| agent-bom | ✓ | ✓ | ✓ | ◐ | ◐ | ✓ | ◐ | ◐ | ◐ | – |
| mcp-audit | ✓ | – | – | – | ◐ | ✓ | – | ◐ | – | – |
| Imperva ShadowAI-Watch | – | – | – | – | – | – | ✓ | – | – | ✓ |
| osquery | ✓ | – | – | – | ◐ | – | ◐ | – | – | – |
| Snyk Agent Scan | ✓ | – | – | – | – | ✓ | – | – | – | – |
| AgentBOM | – | ✓ | – | – | – | ◐ | – | – | ✓ | – |
| ai-bom | – | ✓ | – | – | – | – | – | – | ◐ | ◐ |
| Bifrost | – | – | – | – | ◐ | – | – | – | – | ✓ |
| cdxgen | – | ✓ | – | – | – | ◐ | – | – | – | – |
| Cisco DefenseClaw | ◐ | – | – | – | – | ✓ | – | – | – | – |
| Cisco MCP Scanner | – | ◐ | – | – | – | ✓ | – | – | ◐ | – |

</details>

## Endpoint discovery

- [mcp-audit](https://github.com/apisec-inc/mcp-audit) — Scans the MCP configurations on a machine to show what AI agents can access, flags exposed secrets and shadow APIs, and produces AI-BOMs for compliance.
- [Imperva ShadowAI-Watch](https://github.com/ThalesGroup/shadowai-watch) — Passively watches a Linux host for AI coding agents and logs the LLM endpoints, processes, files, and network connections they use.
- [osquery](https://github.com/osquery/osquery) — Exposes the operating system as SQL tables, so a fleet can be queried for agent processes, installed tools, and configuration files.
- [Snyk Agent Scan](https://github.com/snyk/agent-scan) — Discovers agents, MCP servers, and skills on a machine and scans them for prompt injection and vulnerabilities.

## Code and AI-BOM

- [AgentBOM](https://github.com/vlcak27/agentbom) — Offline AI agent bill of materials and attack-surface scanner for repositories, now continuing as AigenGuard, a pre-commit guard for risky prompts, MCP permissions, and leaked keys.
- [ai-bom](https://github.com/Trusera/ai-bom) — Inventories the AI agents, models, and API integrations in code and infrastructure and produces an AI bill of materials.
- [cdxgen](https://github.com/cdxgen/cdxgen) — CycloneDX BOM generator for source and containers, with an AI/ML BOM mode that catalogs prompts, models, and MCP configs.

## Gateways

- [Bifrost](https://github.com/maximhq/bifrost) — Open-core AI gateway that routes LLM, MCP, and agent traffic through one API, giving a central record of which models and tools are in use.

## MCP vetting

- [Cisco DefenseClaw](https://github.com/cisco-ai-defense/defenseclaw) — Governance layer for AI coding agents that scans skills, MCP servers, and plugins before they run, enforces policy, and records audit evidence.
- [Cisco MCP Scanner](https://github.com/cisco-ai-defense/mcp-scanner) — Scans MCP server tools, prompts, and resources for threats using YARA rules, LLM analysis, and the Cisco AI Defense API.

## From discovery to control

- **Inventory every agent** across endpoints, SaaS, cloud, and code, and merge duplicates into one record per agent.
- **Find an owner** for each agent and flag agents whose owner has left.
- **Map what each agent can reach**: credentials, OAuth scopes, cloud roles, and MCP servers.
- **Act on risk**: monitor low-risk agents, add guardrails, or isolate high-risk agents in a sandbox.

## Related

- [Reliable Agents](https://github.com/ReliableAgent-Tools/Reliable-Agents) — Curated list of open-source tools for improving the reliability of AI agents.

## Contributions

Contributions are welcome. Suggest open-source tools that help discover, inventory, or assess shadow AI agents. Include a short description and the section it belongs in. To change the capability comparison, edit the table in your pull request; maintainers will update the chart image to match.

> Tool capabilities and project status can change. Check each project's documentation and license before adopting it.
