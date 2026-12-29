<div align="center">

<img src="docs/banner.jpg" alt="Aulite — EU AI Act Compliance Proxy" width="100%" />

[![License](https://img.shields.io/badge/License-Apache--2.0-blue.svg)](LICENSE)
[![Tests](https://img.shields.io/badge/tests-755%20passing-brightgreen.svg)]()
[![Docker Pulls](https://img.shields.io/docker/pulls/el1ght/aulite.svg?logo=docker&logoColor=white)](https://hub.docker.com/r/el1ght/aulite)
[![Docker Size](https://img.shields.io/docker/image-size/el1ght/aulite/latest?logo=docker&logoColor=white&label=image)](https://hub.docker.com/r/el1ght/aulite)
[![Node](https://img.shields.io/badge/node-%3E%3D22-339933.svg?logo=node.js&logoColor=white)]()
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6.svg?logo=typescript&logoColor=white)]()
[![GitHub Stars](https://img.shields.io/github/stars/aulite-ai/aulite?style=flat&logo=github)](https://github.com/aulite-ai/aulite/stargazers)
[![GitHub Issues](https://img.shields.io/github/issues/aulite-ai/aulite?logo=github)](https://github.com/aulite-ai/aulite/issues)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/aulite-ai/aulite?logo=github)](https://github.com/aulite-ai/aulite/commits/main)
[![EU AI Act](https://img.shields.io/badge/EU%20AI%20Act-Annex%20III-orange.svg)]()
[![Compliance Rules](https://img.shields.io/badge/compliance%20rules-146-blueviolet.svg)]()
[![Risk Domains](https://img.shields.io/badge/risk%20domains-8-teal.svg)]()
[![Overhead](https://img.shields.io/badge/overhead-%3C5ms-green.svg)]()
[![Self Hosted](https://img.shields.io/badge/self--hosted-yes-blue.svg)]()
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/aulite-ai/aulite/pulls)

[Documentation](docs/) · [Quick Start](#quick-start) · [Configuration](docs/configuration.md) · [API Reference](docs/api-reference.md)

</div>

---

Aulite is a transparent HTTP proxy that sits between your application and any AI provider. It screens every request and response for wording that points to EU AI Act risks, logs everything into a tamper-evident, hash-chained audit trail, and turns that log into PDF reports structured by the articles of the Act.

Your application changes one URL. Everything else works exactly as before.

<div align="center">
<img src="docs/screenshots/dashboard-overview.png" alt="Dashboard Overview" width="800" />
<br/>
<sub>Compliance Overview with sample data — detections by category and by related provision</sub>
</div>

```python
client = OpenAI(
    base_url="http://localhost:3000/v1",  # Aulite instead of OpenAI
    api_key="your-aulite-key"
)
```

## Why

The EU AI Act (Regulation (EU) 2024/1689) requires high-risk AI systems to log their operation (Art. 12) and their deployers to keep those logs and monitor the system (Art. 26). After the amendments of Regulation (EU) 2026/1744:

- the obligations for high-risk systems listed in Annex III (hiring, credit scoring, insurance, education and others) apply from **2 December 2027**, and to systems already in use by then only after a significant change of their design (systems for public authorities: by 2 August 2030 in any case);
- the bans on prohibited practices (Art. 5) and the transparency duties (Art. 50) already apply. Two further bans apply since **2 December 2026**: generating intimate imagery of an identifiable person without consent, and generating child sexual abuse material.

Fines go up to EUR 35 million or 7% of worldwide annual turnover for prohibited practices, and up to EUR 15 million or 3% for breaches of the obligations of providers and deployers (Art. 99).

Aulite helps you:

- **Detect** wording that points to prohibited practices, discrimination or missing human oversight, as requests pass through
- **Log** every AI interaction in a tamper-evident audit trail (Art. 12)
- **Report** with drafts filled in from the log: audit report, fundamental rights impact assessment, monitoring data, events to assess as incidents (Art. 12, 27, 72, 73)
- **Show** auditors a log whose integrity they can check themselves

Aulite is a tool, not legal advice. A detection is a match, not a finding that a law was breached, and using Aulite does not by itself make a system compliant.

## Quick Start

```bash
docker run -d \
  --name aulite \
  -p 3000:3000 \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -v aulite-data:/app/data \
  el1ght/aulite
```

Open `http://localhost:3000` for the dashboard.

<div align="center">
<img src="docs/screenshots/terminal.png" alt="Terminal" width="700" />
</div>

## Features

**Analysis Pipeline**

- 146 keyword rules across all 8 EU AI Act Annex III high-risk categories
- 11 patterns for personal data in European formats (IBAN, telephone, dates of birth, addresses, identity numbers)
- Context-aware matching — "single-threaded" won't trigger, "is the candidate single?" will
- Optional LLM Judge for deeper semantic analysis
- < 5ms overhead for deterministic checks

**Compliance Domains**

| Domain | Annex III | Rules |
|---|---|---|
| HR & Employment | Point 4 | 33 |
| Finance | Point 5 | 13 |
| Biometrics | Point 1 | 12 |
| Education | Point 3 | 13 |
| Critical Infrastructure | Point 2 | 12 |
| Law Enforcement | Point 6 | 14 |
| Migration & Asylum | Point 7 | 13 |
| Justice | Point 8 | 14 |

Base rules (Art. 5 prohibitions, GDPR Art. 9 and 10) are always active.

**Audit Trail**

- SHA-256 hash chain — each entry contains the hash of the previous entry
- Tamper-evident log in SQLite, kept on your own disk
- Verifiable at any time via `/verify` endpoint
- You choose how much text it keeps: everything, everything but recognised personal data, or none
- Text can be erased, by age or by request, and the chain still verifies ([details](docs/data-protection.md))

**Reports**

- Art. 12 Compliance Audit Report (PDF)
- Art. 27 Fundamental Rights Impact Assessment draft (PDF)
- Art. 72 Post-Market Monitoring Data (PDF)
- Art. 73 Events to Assess as Serious Incidents (PDF)

**Dashboard**

- Real-time compliance overview with risk score trends
- Flagged request browser with detail view
- Compliance page with detections by article
- One-click PDF report generation

**Provider Support**

- OpenAI, Anthropic, Azure OpenAI
- Any OpenAI-compatible API (Ollama, vLLM, LocalAI, llama.cpp)
- Auto-routing by model name — `claude-*` → Anthropic, `gpt-*` → OpenAI
- SSE streaming: responses are passed on as they arrive and analysed after the stream ends

## Configuration

```yaml
provider:
  default: anthropic

analysis:
  mode: advisory
  domains:
    - hr
    - finance
```

All options can be set via environment variables. See [Configuration docs](docs/configuration.md) for details.

## Architecture

```
Client App  →  Aulite (:3000)  →  AI Provider
                    ↓
              Analysis Pipeline
                    ↓
              SQLite Audit Log
                    ↓
              Dashboard + Reports
```

Self-hosted. Single Docker container. The audit log stays on your infrastructure. Requests go to the AI provider you configure, and nowhere else unless you turn on the LLM judge (sends text to Anthropic) or public anchoring (publishes hashes of the log).

See [Architecture docs](docs/architecture.md) for the full request flow.

## Development

```bash
git clone https://github.com/aulite-ai/aulite.git
cd aulite
npm install
cd dashboard && npm install && cd ..
npm run dev          # start with hot reload
npm test
npm run build        # production build
```

## Links

- [Documentation](docs/)
- [Configuration](docs/configuration.md)
- [API Reference](docs/api-reference.md)
- [Text and Personal Data in the Audit Log](docs/data-protection.md)
- [Content Packs](docs/content-packs.md)
- [Subscriber Certificate](docs/subscriber-certificate.md)
- [Changelog](CHANGELOG.md) · [Versioning](RELEASING.md)
- [Providers](docs/providers.md)
- [Self-Hosting](docs/self-hosting.md)
