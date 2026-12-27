<div align="center">
  <img src="src/assets/README_imgs/githubreadme.png" alt="ShadowHorn" width="68%" />

  <h1>ShadowHorn</h1>

  <p><strong>Open-Source OSINT, Attack-Surface Recon, and Cyber Threat Intelligence platform with interactive entity graphs, multi-provider AI analysis, and a fast Go CLI.</strong></p>

  <p>
    <a href="https://shadowhorn-project.github.io/">Website &amp; Docs</a> &middot;
    <a href="#quick-start">Quick Start</a> &middot;
    <a href="#capabilities">Capabilities</a> &middot;
    <a href="#cli-reference">CLI</a> &middot;
    <a href="#optional-api-keys">API Keys</a> &middot;
    <a href="#testing">Testing</a> &middot;
    <a href="https://discord.gg/AxBskSe5Yb">Discord</a>
  </p>

  <p>
    <a href="https://github.com/ShadowHorn-Project/ShadowHorn/releases"><img src="https://img.shields.io/github/v/release/ShadowHorn-Project/ShadowHorn?color=18181b&label=release" alt="Latest Release" /></a>
    <a href="https://github.com/ShadowHorn-Project/ShadowHorn/actions/workflows/ci.yml"><img src="https://github.com/ShadowHorn-Project/ShadowHorn/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
    <a href="https://opensource.org/licenses/MIT"><img src="https://img.shields.io/badge/license-MIT-18181b" alt="MIT License" /></a>
    <a href="https://discord.gg/AxBskSe5Yb"><img src="https://img.shields.io/badge/Discord-Shadow%20HNR-5865F2" alt="Discord" /></a>
  </p>
</div>

---

## Overview

Most open-source intelligence workflows fragment across half a dozen terminal scripts, browser tabs, spreadsheets, and separate threat-intel portals. **ShadowHorn** puts the full investigation loop in one unified platform:

- **Keyless recon out of the box** — 454-site username enumeration (94 JSON API-backed), email posture & breach intelligence, and passive/active domain attack-surface recon run immediately with zero API keys.
- **One persistent dossier per target** — the Unified Target Profiler correlates handles, emails, domains, IPs, and CVEs into an editable profile with analyst notes, tags, manual artifacts, and incremental re-enrichment.
- **Interactive vector-logo entity graphs** — Cytoscape-powered Tree/Sub-Tree and Force graphs with 25+ platform logos, collapsible category groups, live pivot transforms, and persistent Graph Cases.
- **Multi-provider AI analyst** — bring your own key for Google Gemini, Anthropic Claude, OpenAI, DeepSeek, or OpenRouter (or build with offline local FLAN) to generate executive briefs, attack paths, inferred edges, and next-step pivots.
- **SOC-ready Cyber Threat Intelligence (CTI)** — multi-feed IOC enrichment (VirusTotal, Shodan, AbuseIPDB, AlienVault OTX, abuse.ch, CISA KEV + EPSS, NVD/CVE) with unified 0–100 risk scoring, STIX 2.1, CSV, and PDF exports.
- **Single-binary Go CLI** — install once, launch the stack with `shadowhorn`, and run terminal scans (`shadowhorn scan <target> --open`) straight into the web graph.

<div align="center">
  <img src="src/assets/README_imgs/Workflow.png" alt="ShadowHorn Investigation Architecture" width="82%" />
</div>

---

## Quick Start

### Option 1: ShadowHorn CLI (Recommended)

Requires only [Docker](https://docs.docker.com/get-docker/) (on Linux/Kali, the CLI also offers guided Docker & Compose v2 setup if missing).

**Linux / macOS:**
```bash
curl -fsSL https://raw.githubusercontent.com/ShadowHorn-Project/ShadowHorn/main/scripts/install.sh | sh
shadowhorn
```

**Windows (PowerShell):**
```powershell
irm https://raw.githubusercontent.com/ShadowHorn-Project/ShadowHorn/main/scripts/install.ps1 | iex
shadowhorn
```

On first run, `shadowhorn` runs a short setup wizard, generates a unique `JWT_SECRET` and initial admin password in `~/.shadowhorn/`, starts the containers, waits for `/api/health`, and opens `http://127.0.0.1:8080`.

> **First-Time Credentials:** Default user: `shadowhorn`. Installed via CLI? Run `shadowhorn creds --reveal` to display your generated password (and `shadowhorn login` if you later change it in the Web UI).

Once running, you can scan targets directly from your terminal:

```bash
# Scan a username across 454+ platforms and open the interactive Tree Graph
shadowhorn scan torvalds --open

# Scan a domain or email and output raw JSON for scripting
shadowhorn scan scanme.nmap.org --json

# Run a full Unified Target Profile and open its linked Graph Case
shadowhorn profile security@example.com --open
```

### Option 2: Docker Compose (From Source)

```bash
git clone https://github.com/ShadowHorn-Project/ShadowHorn.git
cd ShadowHorn
docker compose up -d --build
```

Open `http://localhost:8080`. Default Compose credentials are `shadowhorn` / `ShadowHorn@2026` (password rotation is enforced on first sign-in).

---

## Capabilities

### 1. Recon Suite (Zero API Keys Required)

| Module | What It Collects |
| --- | --- |
| **Username Engine** | Async enumeration across **454 sites (94 JSON API-backed)** with false-positive filtering (audited weekly via GitHub Actions), bio/avatar/location extraction, website & social link mining, and GitHub commit email discovery. |
| **Email Intelligence** | MX/SPF/DMARC DNS posture, mail provider detection, Gravatar profile/linked accounts, OpenPGP keyserver lookup, XposedOrNot breach history, HudsonRock info-stealer check, and GitHub commit attribution. |
| **Domain & Infrastructure Recon** | DNS-over-HTTPS records + DNSSEC, multi-source passive subdomains (crt.sh, HackerTarget), active HTTP probing & technology stack detection, TLS certificate inspection, HTTP security header grading, RDAP/ASN/BGP ownership, `security.txt`/`robots.txt`/Wayback endpoints, and Shodan InternetDB open ports & CVEs. |

### 2. Unified Target Profiler & Persistent Graph Cases

- Enter a username, email, domain, or IP once; ShadowHorn chains the relevant recon engines, deduplicates entities (`www.` normalization, email/domain linking), scores risk, and stores a persistent profile in MongoDB.
- Edit profiles over time: attach analyst notes, tags, manual artifacts, or re-enrich with new clues (`PATCH` / `POST /enrich`).
- Promote any profile into a **Graph Case** with one click (`linked_case_id` syncs new nodes idempotently without losing manual layout positions).

### 3. Entity Graph & Vector-Logo Tree Visualization

- Switch between **Tree: Left -> Right**, **Tree: Top -> Down**, and **Force** layouts with orthogonal connectors.
- Renders crisp inline SVG brand icons for 25+ platforms (GitHub, GitLab, Reddit, X, LinkedIn, Medium, StackOverflow, HackerOne, Keybase, Telegram, etc.) plus typed icons for emails, domains, IPs, ports, CVEs, and breaches.
- Automatic collapsible category sub-trees (`Accounts (N)`, `Subdomains (N)`, `CVEs (N)`) keep large investigations readable; double-click to collapse/expand, right-click or use the side panel to pivot live, or export to HTML, Markdown, JSON, or PNG.

### 4. Multi-Provider AI Analyst & Correlation

Configure any supported provider under **Settings -> API Keys**:

| Provider | Example Models | Notes |
| --- | --- | --- |
| **Google Gemini (Direct)** | `gemini-2.5-flash` | Free tier available via Google AI Studio |
| **OpenRouter** | Claude, Gemini, GPT-4o Mini, DeepSeek, `openrouter/free` | Single key routes across multiple model families |
| **Anthropic Claude (Direct)** | `claude-haiku-5.5`, `claude-sonnet-5.6` | Direct Anthropic API key |
| **OpenAI (Direct)** | `gpt-4o-mini`, `gpt-4.1-mini` | Direct OpenAI API key |
| **Offline Local FLAN** | `flan-t5-small` | 100% air-gapped via `INSTALL_LOCAL_AI=true` |

In **Entity Graph**, the **AI Analyst** panel produces an executive summary, clickable attack/exposure paths, dashed violet AI-inferred edges, and one-click recommended pivots. In **Data Correlation**, choose between Fast, Deep, Deep Clean (SSE streaming), or Self-Defined prompt modes.

### 5. Threat Intelligence (CTI) & Reporting

- Simultaneous lookups for IPs, domains, URLs, SHA256/SHA1/MD5 hashes, and CVEs across **VirusTotal**, **Shodan** (with keyless InternetDB fallback), **AbuseIPDB**, **AlienVault OTX**, **abuse.ch** (ThreatFox, URLhaus, MalwareBazaar), **CISA KEV + EPSS**, and **NVD/CVE**.
- Group IOCs into named Investigations, compute aggregated 0–100 threat scores, and export **STIX 2.1 bundles**, **formula-safe CSV**, **JSON**, or **dark-themed PDF reports**.

### 6. Batch Data Collection

Collect and persist raw platform records across 12 sources (`Username Hunter`, `Email Intel`, `Domain Recon`, `GitHub`, `Reddit`, `StackOverflow`, `Compromise Check`, `Medium`, `Twitter`, `Snapchat`, `Search Engines`, `BreachDirectory`) with per-platform alias mapping:

```text
generic=alice;github=alice-dev;reddit=alice_sec
```

Resilient collectors gracefully handle missing optional keys, upstream rate limits (including automatic public JSON search fallbacks for Search Engines when DuckDuckGo HTML throttles datacenter IPs), and read-only storage mounts without exposing raw tracebacks.

---

## CLI Reference

| Command | Description |
| --- | --- |
| `shadowhorn` | Smart launch (first-time setup wizard, or start & print status) |
| `shadowhorn scan <target> [--open] [--json]` | Run fast username, email, or domain recon from the terminal |
| `shadowhorn profile <target> [--open] [--hint ...]` | Build a full Unified Target Profile and optionally open its Graph Case |
| `shadowhorn status` | Show container state, backend health, and web URLs |
| `shadowhorn stop` / `restart` | Stop or restart the stack (preserves all MongoDB volumes) |
| `shadowhorn doctor [--fix]` | Check Docker, Compose v2, ports, config, and backend health |
| `shadowhorn logs [backend\|frontend\|mongo] -f` | Stream container logs |
| `shadowhorn creds [--reveal]` / `creds reset` | Inspect credentials or rotate the admin password |
| `shadowhorn config show` / `config set port 9090` | View or update `~/.shadowhorn/config.json` |
| `shadowhorn upgrade` | Pull the latest container images without touching data |
| `shadowhorn reset` | Stop services and wipe database volumes (requires confirmation) |

---

## Optional API Keys

ShadowHorn runs immediately with **zero API keys** for Recon Suite, Username Engine (454 sites), Email Intel, Domain Recon, Shodan InternetDB, abuse.ch, CISA KEV/EPSS, NVD/CVE, StackOverflow, Reddit, Medium, and Compromise Check.

Add optional free-tier keys in **Settings -> API Keys** to unlock higher rate limits, AI analysis, and deeper CTI enrichment:

| Service | Tier | Free Limit | Purpose |
| --- | --- | --- | --- |
| **Google Gemini** | Free tier | Generous RPM/RPD | AI Graph Analyst, Profile Assessment & Correlation |
| **OpenRouter** | Free + PAYG | Free models + multi-provider | Route to Claude, Gemini, GPT, or DeepSeek with one key |
| **GitHub PAT** | Free | 5,000 req/hr | Avoid 60 req/hr unauthenticated GitHub limit |
| **VirusTotal** | Free | 500 lookups/day | Multi-AV file hash, URL, IP, and domain reputation |
| **Shodan** | Free | Query credits | Deep host banners & service data (InternetDB fallback is keyless) |
| **AbuseIPDB** | Free | 1,000 checks/day | IP abuse confidence scores & ISP telemetry |
| **AlienVault OTX** | Free | 10,000 req/day | Community threat pulses & passive DNS |
| **Twitter / X** | Optional | Developer Bearer Token | Twitter/X profile & tweet collection |
| **BreachDirectory** | Optional | RapidAPI subscription | Additional credential breach records |

---

## Offline Local AI Build & Manual Setup

### Offline Local FLAN Build (Air-Gapped AI)

```bash
INSTALL_LOCAL_AI=true docker compose build --no-cache
GUNICORN_WORKERS=1 GUNICORN_TIMEOUT=600 docker compose up -d
```

| Deployment | Frontend | Backend | MongoDB | Total |
| --- | --- | --- | --- | --- |
| Standard (API AI or Keyless) | ~73 MB | ~410 MB | ~878 MB | ~1.36 GB |
| With Offline Local FLAN (`torch` + `flan-t5-small`) | ~73 MB | ~5.6 GB | ~878 MB | ~6.55 GB |

### Manual Development Setup

Requires Python 3.13+, Node.js 22+, Go 1.23+ (for CLI), and MongoDB 7.

```bash
# Backend (:5000)
cd backend
python3 -m venv venv && source venv/bin/activate
pip install -r requirements.txt
python app.py

# Frontend (:5173)
npm install
npm run dev
```

---

## Testing

ShadowHorn includes automated unit tests across Python and Go plus a 20-check live Docker end-to-end smoke test suite:

```bash
# Python backend unit tests (63 tests)
python -m unittest discover -s backend/tests -v

# Go CLI vet & unit tests (16 tests)
cd cli && go vet ./... && go test -race -v ./...

# Live Docker E2E smoke test (health, auth, all 12 collectors, profiler, graph cases)
docker compose exec backend python scripts/smoke_e2e.py \
  --url http://frontend:80 --username shadowhorn --password <your-password>
```

---

## Walkthrough Video & Community

- **Video guide:** [Installation & Basic Usage on YouTube](https://www.youtube.com/watch?v=SGoNOTvT9C0)
- **Website & Full Documentation:** [shadowhorn-project.github.io](https://shadowhorn-project.github.io/)
- **Discord:** [Join Shadow HNR](https://discord.gg/AxBskSe5Yb) (`#installation-help`, `#feature-requests`, `#general-chat`)

## Contributing

Issues and pull requests are welcome. Please keep PRs focused on a single fix or capability and verify that `backend/tests`, `cli` tests, and `npm run build` pass before opening a PR.

## License & Legal Notice

Released under the [MIT License](LICENSE).

ShadowHorn is built for authorized security assessments, defensive threat intelligence, and educational research. Users are solely responsible for ensuring their investigations comply with applicable laws and organizational authorization.
