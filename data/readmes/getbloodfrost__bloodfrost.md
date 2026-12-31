<div align="center">
  <img src="website/assets/bloodfrost-logo-dark.svg#gh-dark-mode-only" alt="Bloodfrost" height="56">
  <img src="website/assets/bloodfrost-logo-light.svg#gh-light-mode-only" alt="Bloodfrost" height="56">
  <br><br>
  <strong>Clean-room, zero-dependency, single-binary LLM gateway written in Blood 0.0.28.</strong>
  <br>
  OpenAI &amp; Anthropic Translation · 6 Providers · Streaming SSE · MCP Gateway · Virtual Keys &amp; Budgets · Embedded Admin Console
  <br><br>
  <a href="https://github.com/getbloodfrost/bloodfrost/actions/workflows/ci.yml"><img src="https://github.com/getbloodfrost/bloodfrost/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-cf3036" alt="Apache-2.0 License"></a>
  <img src="https://img.shields.io/badge/Blood-0.0.28-93c5fd?labelColor=10141e" alt="Blood 0.0.28">
  <br><br>
  <a href="https://www.bloodfrost.ai/">Website</a> ·
  <a href="https://www.bloodfrost.ai/docs/">Docs</a> ·
  <a href="https://github.com/getbloodfrost/bloodfrost/releases">Releases</a> ·
  <a href="https://www.bloodfrost.ai/migrate/bifrost/">Migrate from Bifrost</a> ·
  <a href="#editions">Enterprise &amp; Cloud</a>
</div>

<br>

> **Pre-alpha security notice:** Bloodfrost is built on Blood 0.0.28, a pre-alpha toolchain whose standard-library cryptography (`std.crypto`) is unaudited. Terminate TLS in a hardened reverse proxy and bind management endpoints to loopback or a private mesh — see [SECURITY.md](SECURITY.md).

## Features

- **Routing and inference** — [15 provider profiles](docs/routing-rules.md), weighted targets, conditional rules, session affinity, [provider discovery](docs/discovery.md), weighted credential pools, per-upstream RPM, automatic failover, TLS and streaming. Chat and Messages support OpenAI ↔ Anthropic translation. Additional [native JSON endpoints](docs/oss-coverage.md#inference-compatibility) include Responses, Rerank, OCR, images and speech.
- **MCP Gateway** — Discover and use [tools, resources and prompts](docs/mcp-catalog.md) through one JSON-RPC endpoint with server prefixes and team allowlists.
- **Pluggable Persistence (`sqlite`, `postgres`, `file`)** — Zero-config embedded SQLite (`bloodfrost.db`, 365-day log & rollup retention by default, automatic migration from legacy JSON state), first-class PostgreSQL (`BLOODFROST_DATABASE_URL`), and legacy flat-file fallback (`--storage file`).
- **Accounts, Passkeys & RBAC** — Argon2id passwords, HttpOnly sessions, WebAuthn passkeys, team invitations, admin impersonation, and team/user isolation.
- **Virtual Keys, Budgets & Rate Limits** — `bfrost_` keys with instant rotation, expiration, model allowlists, live JSON + SSE token accounting, and [rolling and calendar spend, request and token limits](docs/limits.md) for keys, teams and parent customer groups.
- **Cache, Metrics & Metadata-Only Logging** — Bounded exact-match and [opt-in semantic caching](docs/semantic-cache.md), Prometheus `/metrics`, [OTLP and ClickHouse export](docs/telemetry.md), and metadata-only request logs (`--zero-log` to enforce metadata-only policy and redact freeform log text).
- **Embedded Admin Console** — Zero-CDN `/admin` UI for Overview, Models & Providers, Virtual Keys, Teams, Users & Invites, Analytics, Request Logs, Audit Logs, Playground with a [versioned prompt library with deployment and rollback](docs/prompts.md), and Passkeys.

## Performance

1:1 against a local `0 ms` mock SSE upstream on Linux (Ryzen 9 9950X, encrypted NVMe btrfs), median of 3 trials, **0 errors**, virtual-key auth and persistent governance enabled on both gateways (`v0.1.0-alpha.59` on Blood `0.0.25` vs `maximhq/bifrost:latest`):

| Concurrency (Streaming SSE) | Bloodfrost VK added TTFB (`p50` / `p99`) | Bifrost VK added TTFB (`p50` / `p99`) | Throughput (Bloodfrost vs Bifrost) | Post-burst RSS (`VmRSS`) |
| --- | ---: | ---: | ---: | ---: |
| `C = 1` | **`+42` / `+67 µs`** | `+403` / `+554 µs` | **`11,698`** vs `2,100 req/s` (**5.6×**) | **`6.1`** vs `293 MiB` |
| `C = 10` | **`+74` / `+232 µs`** | `+585` / `+4,638 µs` | **`41,906`** vs `9,625 req/s` (**4.4×**) | **`7.0`** vs `303 MiB` |
| `C = 50` | **`+235` / `+665 µs`** | `+1,907` / `+5,091 µs` | **`58,976`** vs `15,926 req/s` (**3.7×**) | **`7.3`** vs `329 MiB` (**1/45 the RSS**) |

Short bursts can complete before a 250 ms usage/log flush; admin, user, and key policy mutations remain synchronously `fsync`'d. See [benchmarks/README.md](benchmarks/README.md) for pinned digests, sustained flush checks, and reproduction steps.

## Quickstart

### 1. Install

Download a prebuilt archive for Linux (`x86_64`, `arm64`) or macOS (`arm64`) from [GitHub Releases](https://github.com/getbloodfrost/bloodfrost/releases):

```sh
# Replace VERSION and ARCH (linux-x86_64, linux-arm64, or macos-arm64) as needed
VERSION=0.1.0-alpha.68
ARCH=linux-x86_64
BASE="https://github.com/getbloodfrost/bloodfrost/releases/download/v${VERSION}"
PKG="bloodfrost-${VERSION}-${ARCH}"

# Linux: sha256sum -c -  |  macOS: replace with `shasum -a 256 -c -`
curl -fLO "${BASE}/${PKG}.tar.gz" &&
curl -fLO "${BASE}/SHA256SUMS.txt" &&
grep -F "  ${PKG}.tar.gz" SHA256SUMS.txt | sha256sum -c - &&
tar -xzf "${PKG}.tar.gz" &&
cd "${PKG}"
```

<details>
<summary>Run with Docker (GHCR)</summary>

```sh
docker run --rm -p 127.0.0.1:8081:8081 \
  -v bloodfrost-data:/data \
  -v "$PWD/gateway.json:/config/gateway.json:ro" \
  ghcr.io/getbloodfrost/bloodfrost:v0.1.0-alpha.68
```

</details>

<details>
<summary>Build from source (requires Blood 0.0.28)</summary>

```sh
git clone https://github.com/getbloodfrost/bloodfrost.git
cd bloodfrost/src
blood pkg fetch
TERM=dumb blood build --release -o ../bloodfrost
cd ..
```

</details>

### 2. Run & bootstrap

Point Bloodfrost at a local OpenAI-compatible upstream (for example vLLM on `127.0.0.1:8000` or Ollama on `127.0.0.1:11434`, replacing `mistral-5-nano` with your model ID), or use `--validate-config gateway.json` and `--config gateway.json` for multi-provider failover, caching, and MCP:

```sh
./bloodfrost \
  --listen 127.0.0.1:8081 \
  --upstream 127.0.0.1:8000 \
  --models local/mistral=mistral-5-nano \
  --state ~/.local/state/bloodfrost
```

Open `http://127.0.0.1:8081/admin` (**Set up Bloodfrost** → **Create administrator**; if you set `BLOODFROST_BOOTSTRAP_TOKEN`, bootstrap via `POST /api/auth/bootstrap` with `X-Bootstrap-Token` instead). Create a team with an allowed model, issue a `bfrost_` virtual key, and send a request:

```sh
curl -sS http://127.0.0.1:8081/v1/chat/completions \
  -H 'Authorization: Bearer bfrost_YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"model":"local/mistral","messages":[{"role":"user","content":"Hello"}]}'
```

### Give one model multiple names

In a JSON configuration, put client compatibility names in a route’s `aliases` list. For example, both `mistral-5-nano` and `ryzen/mistral-5-nano` can use one route.

```json
{
  "upstreams": [{"name": "ryzen", "addr": "127.0.0.1:8000"}],
  "routes": [{
    "model": "mistral-5-nano",
    "aliases": ["ryzen/mistral-5-nano"],
    "targets": [{"upstream": "ryzen", "model": "mistral-5-nano"}]
  }]
}
```

Discovery and model pickers list the canonical name once. All names on a route share its grants, pricing, ordered targets, and eligible cache entries within the same team and key. Logs preserve the name each caller used.

When combining existing routes, compare their grants, prices and failover targets first. Granting **any** name on a route allows **all** its names. Remove the duplicate route, add its name to the retained route’s `aliases`, and run `bloodfrost --validate-config gateway.json` before restarting. Keep separate routes for independent policies or pricing. Existing `--models` mappings remain independent. If you use custom authentication or routing plugins, [check their model policies](docs/enterprise-architecture.md#43-hook-signatures--data-types) against `canonical_model` before enabling aliases.

[Self-hosted feature coverage and gaps](docs/oss-coverage.md) · [Command-line client](docs/cli.md) · [Kubernetes and Helm](charts/bloodfrost/README.md)

**Docs:** [Getting Started & Configuration](https://www.bloodfrost.ai/docs/) · [Console & Governance API](docs/console-v2-api.md) · [OpenAPI](docs/openapi.json) · [Enterprise Architecture](docs/enterprise-architecture.md)

**Migrating from Bifrost?** Use `bloodfrost import-bifrost --dry-run` (plus [`tools/extract_bifrost.py`](tools/extract_bifrost.py) for SQLite databases; Python 3.9+, not bundled in release archives) to transfer teams, `sk-bf-*` keys (`Bearer` and `x-bf-vk`), [supported rolling and calendar limits](docs/limits.md), usage, and logs into a fresh state directory — see the [Bifrost Migration Guide](https://www.bloodfrost.ai/migrate/bifrost/).

## Editions

Bloodfrost follows an open-core model: the single-binary gateway in this repository is free under **Apache-2.0**, with commercial self-hosted **Enterprise** and EU-sovereign managed **Cloud** editions layered cleanly on top of the same core.

- **Bloodfrost OSS (`Apache-2.0`)** — Free single-binary gateway with embedded SQLite persistence (optional PostgreSQL or flat-file fallback), 15 provider profiles, OpenAI ↔ Anthropic translation, MCP gateway, multi-user RBAC, passkeys, virtual keys, rolling and calendar budgets, exact and semantic caching, Prometheus and OTLP metrics, and the embedded `/admin` console.
- **Bloodfrost Enterprise (`Commercial, Self-Hosted`)** — Commercial plugins compiled into a single native binary for organizations needing OIDC / SAML 2.0 SSO, SCIM 2.0 provisioning & offboarding, organization hierarchies & chargeback budgets, custom RBAC policies, in-flight PII/DLP & prompt guardrails, SIEM/webhook audit exports, multi-node HA clustering, and commercial support.
- **Bloodfrost Cloud (`Managed EU — Early Access`)** — Managed, EU-sovereign hosting on Hetzner infrastructure in Germany, built on Bloodfrost Enterprise in shared multi-tenant or isolated dedicated deployments.

> **Interested in Bloodfrost Enterprise or Bloodfrost Cloud?**
> Contact **[contact@bloodfrost.ai](mailto:contact@bloodfrost.ai)** for commercial licensing, Enterprise evaluation, or Bloodfrost Cloud early access, or see [bloodfrost.ai/#editions](https://www.bloodfrost.ai/#editions).

## Contributing

Bloodfrost is **issues-first**:

- **Bug reports & feature requests:** Open a structured issue at [GitHub Issues](https://github.com/getbloodfrost/bloodfrost/issues/new/choose).
- **Pull requests:** Restricted to repository maintainers and invited collaborators. Unsolicited pull requests are closed — describe the bug or proposal in an issue so maintainers can reproduce and land a clean-room change.
- **Clean-room & commits:** All code, tests, docs, and UI assets must be original clean-room work, and all commits and PR titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/).
- **Security vulnerabilities:** Do not open public issues. Report privately to **[security@bloodfrost.ai](mailto:security@bloodfrost.ai)** or via a [GitHub Security Advisory](https://github.com/getbloodfrost/bloodfrost/security/advisories/new) — see [SECURITY.md](SECURITY.md).

See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md) for the full contributor agreement, maintainer workflow, and verification gate.

## License

This repository (**Bloodfrost OSS**) is licensed under the **[Apache License 2.0](LICENSE)** — free to use, modify, and distribute for personal and commercial projects.

Bloodfrost is an independent clean-room open-source project. Commercial **Bloodfrost Enterprise** plugins and **Bloodfrost Cloud** are developed and licensed separately under an open-core model.
