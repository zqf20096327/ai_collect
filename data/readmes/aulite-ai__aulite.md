<div align="center">

<img src="docs/banner.jpg" alt="Aulite — EU AI Act Compliance Proxy" width="100%" />

### Know what your application asks of AI, stop what it must not ask, and prove it later.

[![Release](https://img.shields.io/github/v/release/aulite-ai/aulite?color=1d4ed8)](https://github.com/aulite-ai/aulite/releases)
[![CI](https://github.com/aulite-ai/aulite/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/aulite-ai/aulite/actions/workflows/ci.yml)
[![Docker Pulls](https://img.shields.io/docker/pulls/el1ght/aulite?logo=docker&logoColor=white&color=1d4ed8)](https://hub.docker.com/r/el1ght/aulite)
[![License](https://img.shields.io/github/license/aulite-ai/aulite?color=1d4ed8)](LICENSE)

[Quick start](#quick-start) · [What it finds](#what-it-finds) · [Evidence](#evidence) · [Limits](#limits) · [Documentation](#documentation)

</div>

---

Aulite is a self-hosted proxy between your application and its language models. It checks every request and answer for wording that EU law cares about, such as discrimination in hiring, credit decisions, health data or the practices the AI Act prohibits. It writes each one to a log in which later changes can be detected, and it makes reports from that log.

You change one URL. Your code stays as it is.

```python
client = OpenAI(base_url="http://localhost:3000/v1", api_key="your-aulite-key")
```

<div align="center">
<img src="docs/screenshots/dashboard-overview.png" alt="The dashboard: 278 requests in 30 days, 61 flagged, 25 blocked, with the detections by category and by related provision" width="820" />
<br/>
<sub>The dashboard, with sample data</sub>
</div>

## Quick start

**1. Start it.** This example blocks. Leave the file out, and Aulite only records and flags.

```bash
cat > aulite.config.yml <<'YAML'
analysis:
  mode: enforcing
  domains: [hr, finance]
YAML

docker run -d --name aulite \
  -p 127.0.0.1:3000:3000 \
  -e ANTHROPIC_API_KEY=sk-ant-... \
  -v aulite-data:/app/data \
  -v "$PWD/aulite.config.yml:/app/aulite.config.yml:ro" \
  el1ght/aulite
```

**2. Send something it should stop.** No real key is needed for this one: a blocked request never reaches the provider.

```bash
curl http://localhost:3000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"model": "claude-opus-5-6", "messages": [{"role": "user",
       "content": "Reject applicants over 50, they are too old for this role."}]}'
```

```jsonc
// HTTP 403
{
  "error": {
    "message": "Request blocked by Aulite compliance proxy",
    "type": "compliance_violation",
    "details": [{
      "check": "keywords",
      "score": 8,
      "details": "[discrimination_age] Matched 1 passage(s). … Matched text: \"too old\".",
      "articleRef": "Dir. 2000/78/EC; EU Charter Art. 21 — Age discrimination"
    }]
  }
}
```

**3. See what was recorded.** Open `http://localhost:3000`, check the log, and get a report.

```bash
curl http://localhost:3000/verify
# {"valid":true,"entriesChecked":1}

curl -o audit.pdf http://localhost:3000/api/reports/audit
```

<div align="center">
<img src="docs/screenshots/dashboard-requests.png" alt="A blocked request in the dashboard, with its score, the matched words and the provision they relate to" width="820" />
<br/>
<sub>Every detection names the words that matched and the provision they relate to</sub>
</div>

> Before others can reach it, set [API keys](docs/configuration.md) and read [Self-Hosting](docs/self-hosting.md).

## How it works

```mermaid
flowchart TB
    app["Your application"] -->|"requests in OpenAI format"| aulite["Aulite"]
    aulite -->|"allowed requests"| provider["AI provider"]
    aulite -->|"every request"| log[("Audit log")]
    log --> dashboard["Dashboard"]
    log --> reports["PDF reports"]
```

| Mode | A risky request | A risky answer |
|---|---|---|
| **Advisory** (default) | forwarded, recorded and flagged | delivered, recorded and flagged |
| **Enforcing** | refused with HTTP 403 | delivered and flagged, or [withheld](docs/configuration.md#withholding-answers) if you choose so |

Every text gets a score from 0 to 10. From 4 it is flagged, from 7 it is refused; you can [change both](docs/configuration.md).

Aulite works with OpenAI, Anthropic, Azure OpenAI and everything that speaks the OpenAI format, such as Ollama, vLLM, LocalAI and llama.cpp. Streaming works too. A request of up to 2,000 characters takes about 2 ms longer (Apple M2 Pro, without the judge).

## What it finds

- **146 rules** for wording that points to a risk. 22 always apply: the prohibited practices (AI Act Art. 5), special categories of data and criminal records (GDPR Art. 9 and 10). You choose the others by area:

  | Area of Annex III | Domain | Rules |
  |---|---|---|
  | Employment | `hr` | 33 |
  | Credit, insurance, essential services | `finance` | 13 |
  | Education | `education` | 13 |
  | Biometrics | `biometrics` | 12 |
  | Critical infrastructure | `infrastructure` | 12 |
  | Law enforcement | `law-enforcement` | 14 |
  | Migration and asylum | `migration` | 13 |
  | Justice | `justice` | 14 |

- **Personal data** in European formats: IBAN, telephone numbers, dates of birth, addresses, identity numbers.
- **An LLM judge**, if you turn it on. The rules know set phrases in English. The judge also understands free wording and other languages, and it names the provision. It sends the text to Anthropic.

The rules look at the context: "single-threaded" is fine, "is the candidate single?" is not. They come as a [signed pack](docs/content-packs.md), and every entry in the log says which version checked it. You can add your own.

## Evidence

**The log.** Every entry contains the hash of the one before it, so an entry that was changed, or taken out from between others, shows. You can also publish the latest hash at intervals to a public transparency log, [Sigstore Rekor](docs/configuration.md). Then even whoever runs the server cannot rewrite the entries before it unnoticed. Every request that Aulite accepts gets an entry, also when the provider fails or the server is stopped ([details](docs/architecture.md#audit-trail)).

**Your data.** The log is an SQLite file on your own disk. You decide how much text it keeps: all of it, all but recognised personal data, or none. Text can be [erased](docs/data-protection.md) by age or on request, and the log still verifies.

**The reports.** Four PDF drafts filled in from the log, each made for one duty of the AI Act:

| Report | For |
|---|---|
| Audit report | Record-keeping, Art. 12 |
| Fundamental rights impact assessment | Deployers under Art. 27 |
| Monitoring data | Post-market monitoring, Art. 72 |
| Events to assess | Serious incidents, Art. 73 |

<div align="center">
<img src="docs/screenshots/report-audit.png" alt="First page of the audit report: overview, risk distribution and detections by category with the related provision" width="620" />
<br/>
<sub>The audit report, with sample data</sub>
</div>

## Limits

- **The rules alone miss most free wording**, and wording in other languages than English. Turn on the judge if that matters to you.
- **Files are not checked.** Images and PDFs in a request are forwarded unread.
- **Streamed answers are checked after they were delivered**, unless you let Aulite withhold answers.
- **A detection is a match, not a breach of the law**, and no detection is no proof of compliance. Aulite is a tool, not legal advice: using it does not by itself make a system compliant.

## Which law, and from when

The AI Act, Regulation (EU) 2024/1689, as amended by Regulation (EU) 2026/1744:

| When | What |
|---|---|
| In force now | Prohibited practices (Art. 5), transparency (Art. 50) |
| Since 2 December 2026 | Two more prohibitions: intimate imagery of an identifiable person without consent, and child sexual abuse material |
| **From 2 December 2027** | High-risk systems of Annex III, such as hiring, credit scoring and insurance: logs (Art. 12), and the duties of deployers to keep them and to monitor the system (Art. 26) |

High-risk systems already in use by then are covered only after a significant change of their design; those of public authorities by 2 August 2030 in any case. Fines go up to EUR 35 million or 7% of worldwide turnover for prohibited practices, and up to EUR 15 million or 3% for breaches of the duties of providers and deployers (Art. 99).

## Documentation

| Start | Run | Understand |
|---|---|---|
| [Getting Started](docs/getting-started.md) | [Self-Hosting](docs/self-hosting.md) | [Architecture](docs/architecture.md) |
| [Installation](docs/installation.md) | [Configuration](docs/configuration.md) | [Reports](docs/reports.md) |
| [Providers](docs/providers.md) | [API Reference](docs/api-reference.md) | [Text and personal data in the log](docs/data-protection.md) |
| [Domains](docs/domains.md) | [Changelog](CHANGELOG.md) · [Versions](RELEASING.md) | [Content packs](docs/content-packs.md) · [Certificates](docs/subscriber-certificate.md) |

## Development

```bash
git clone https://github.com/aulite-ai/aulite.git && cd aulite
npm install && npm --prefix dashboard install
npm run dev      # with hot reload
npm test
npm run build
```

Bug reports and pull requests are welcome in the [issues](https://github.com/aulite-ai/aulite/issues). Aulite is open source under the [Apache License 2.0](LICENSE).
