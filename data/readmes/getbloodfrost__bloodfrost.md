<div align="center">
  <img src="website/assets/bloodfrost-logo-dark.svg#gh-dark-mode-only" alt="Bloodfrost" height="56">
  <img src="website/assets/bloodfrost-logo-light.svg#gh-light-mode-only" alt="Bloodfrost" height="56">
  <br><br>
  <strong>Clean-room, zero-dependency, single-binary OpenAI-compatible LLM gateway written in Blood 0.0.25.</strong>
  <br>
  Streaming SSE · Model Alias Rewriting · Argon2id Accounts · Teams &amp; RBAC · <code>bfrost_</code> Virtual Keys · Budgets · Embedded Admin Console
  <br><br>
  <a href="https://github.com/getbloodfrost/bloodfrost/actions/workflows/ci.yml"><img src="https://github.com/getbloodfrost/bloodfrost/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache--2.0-cf3036" alt="Apache-2.0 License"></a>
  <img src="https://img.shields.io/badge/Blood-0.0.25-93c5fd?labelColor=10141e" alt="Blood 0.0.25">
</div>

<br>

> **Pre-alpha security notice:** Bloodfrost is built on Blood 0.0.25, a pre-alpha toolchain whose standard-library cryptography (`std.crypto`) is unaudited. Terminate TLS in a hardened reverse proxy and bind management endpoints to loopback or a private mesh — see [SECURITY.md](SECURITY.md).

## Features

- **OpenAI-Compatible Streaming Proxy** — `POST /v1/chat/completions`, `POST /v1/embeddings`, `GET /v1/models`, `GET /health` with incremental SSE streaming, exact HTTP/1.1 framing, 16 MiB request body limit, and prompt disconnect cleanup.
- **Multi-Upstream Failover & Alias Rewriting** — Configure ordered upstream targets via `--config config.json` (or `--upstream` + `--models local/mistral=mistral-5-nano`) with transparent failover on connect failure / `502`/`503`/`504`, plus `GET /api/providers`.
- **Accounts, Teams & Strict RBAC** — Persistent file-locked state (`--state DIR`), salted Argon2id password hashing, constant-time secret verification, 24h session TTL, self-service password change, admin user disable/enable, team-scoped keys and logs, and admin-only audit logs.
- **Virtual Keys, Token Accounting & Rate Limits** — `bfrost_`-prefixed keys with instant key rotation, revocation, per-team model allowlists, live JSON + SSE token accounting, and `max_requests` / `max_tokens` / `rpm_limit` (`429 Too Many Requests`) enforcement.
- **Embedded Admin Console** — Self-contained dark-mode console at `GET /admin` covering Overview, Providers & Routing, Virtual Keys, Teams & Models, Users, Usage & Budgets, Request Logs, Audit Logs, and Account Password management with zero external CDN requests.
- **Apache-2.0 Open-Core** — Independently engineered clean-room open-source gateway in Blood with zero external runtime dependencies.

## Quickstart

Requires **Blood 0.0.25** (Linux x86_64 or macOS).

```sh
git clone https://github.com/getbloodfrost/bloodfrost.git
cd bloodfrost/src
TERM=dumb blood check && TERM=dumb blood --json lint && TERM=dumb blood test
blood build --release -o ../bloodfrost
```

Start the gateway pointing at a local or remote OpenAI-compatible inference engine (e.g. `vLLM` on `127.0.0.1:8000`):

```sh
cd ..
./bloodfrost \
  --listen 127.0.0.1:8081 \
  --upstream 127.0.0.1:8000 \
  --models local/mistral=mistral-5-nano \
  --state ~/.local/state/bloodfrost
```

Open `http://127.0.0.1:8081/admin` in your browser, select **First-run setup** to bootstrap the initial administrator, create a team with an allowed model, and issue a `bfrost_` virtual key. Then send your first request:

```sh
curl -sS http://127.0.0.1:8081/v1/chat/completions \
  -H 'Authorization: Bearer bfrost_YOUR_KEY' \
  -H 'Content-Type: application/json' \
  -d '{"model":"local/mistral","messages":[{"role":"user","content":"Hello"}]}'
```

## Importing from Bifrost

Bloodfrost includes a zero-dependency importer (`bloodfrost import-bifrost`) plus a stdlib-only Python SQLite extractor (`tools/extract_bifrost.py`). It transfers only what maps cleanly to Bloodfrost without force-fitting unsupported semantics, and prints a JSON report listing every imported and skipped item.

```sh
# 1. Optional: extract Bifrost SQLite databases (read-only) into a JSON bundle
python3 tools/extract_bifrost.py \
  --config-db /path/to/config.db \
  --logs-db /path/to/logs.db \
  --out /tmp/bifrost-bundle.json

# 2. Preview what transfers vs. what is skipped (no files modified)
./bloodfrost import-bifrost \
  --input /tmp/bifrost-bundle.json \
  --state ~/.local/state/bloodfrost \
  --out-config ./gateway.json \
  --dry-run

# 3. Run the import (also works directly on a Bifrost config.json)
./bloodfrost import-bifrost \
  --input /tmp/bifrost-bundle.json \
  --state ~/.local/state/bloodfrost \
  --out-config ./gateway.json
```

- **Imported:** teams, plaintext/decrypted `sk-bf-*` virtual keys (hashed with BLAKE3 and accepted via both `Authorization: Bearer` and `x-bf-vk`), 1-minute (`1m`/`60s`) request RPM limits, plain-HTTP OpenAI-compatible upstreams & routes, cumulative key usage totals, recent request logs (up to the 500-entry retention cap), and audit logs.
- **Explicitly skipped & reported:** HTTPS/API-key cloud providers and non-OpenAI provider protocols, USD rolling budgets, customer hierarchies, non-1m rate limits, wildcard `"*"` or conflicting per-key model allowlists, encrypted/unresolved `env.*` secrets, user password hashes/SSO identities, and unsupported feature sections (MCP, plugins, guardrails, cache, webhooks, etc.).

## Supported API Endpoints

| Group | Endpoints |
|---|---|
| Gateway | `GET /health`, `GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/embeddings`, `GET /api/providers` |
| Auth | `POST /api/auth/bootstrap`, `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/auth/me`, `POST /api/auth/change-password` |
| Governance | `POST/GET /api/users`, `PUT /api/users/{id}/status`, `POST/GET /api/teams`, `POST /api/teams/{id}/members`, `POST/GET /api/virtual-keys`, `POST /api/virtual-keys/{id}/rotate`, `DELETE /api/virtual-keys/{id}`, `GET /api/governance/usage`, `GET /api/governance/logs`, `GET /api/governance/audit-logs` |
| Console | `GET /admin`, `GET /` |

## Open-Core, Enterprise Plugins & Cloud

Bloodfrost follows a three-repository open-core model: **100% Apache-2.0** for the core gateway and governance console in this repository, commercial Enterprise plugins in private `getbloodfrost/bloodfrost-enterprise` built against [`src/plugin.blood`](src/plugin.blood), and EU-sovereign multi-tenant managed hosting in private `getbloodfrost/bloodfrost-cloud`.

| Capability | Bloodfrost OSS (`Apache-2.0`) | Bloodfrost Enterprise (`Commercial`) |
|---|---|---|
| OpenAI-compatible SSE proxy (`/v1/chat/completions`, `/v1/embeddings`, `/v1/models`, `/health`) | Included | Included (inherits OSS core) |
| Multi-upstream failover (`--config`), alias rewriting & `GET /api/providers` | Included | Weighted/latency routing, semantic caching |
| Argon2id accounts, 24h sessions, password change, teams & basic RBAC | Included | **OIDC / SAML 2.0 SSO**, custom RBAC policies |
| User lifecycle & team APIs (`/api/users`, `/api/teams`) | Included | **SCIM 2.0** automated provisioning & offboarding |
| `bfrost_` virtual keys, key rotation, token/RPM limits, request & audit logs | Included | Hierarchical org budgets, **SIEM / webhook audit export** |
| Request/response safety | Header stripping & 16 MiB cap | **Custom request/response guardrails** (PII/DLP, prompt safety) |
| State backend & hosting | Atomic file-locked `fsync` state | **Multi-node HA clustering** & shared Postgres/Valkey state (plus **Bloodfrost Cloud** managed shared pool & dedicated silos) |
| Embedded `/admin` console v2 (zero CDN, `.textContent`, WCAG AA) | Included | Enterprise console tabs (SSO, SCIM, Guardrails, License) |
| Plugin SDK & license verification interface (`src/plugin.blood`) | Included | Signed `bflic1` / `BLOODFROST_LICENSE` keys & SLA |

### Plugin Lifecycle Hooks (`src/plugin.blood`)

- **`before_auth`** — Intercept credentials (OIDC/SAML/mTLS) prior to local `bfrost_` authentication.
- **`before_route`** — Override primary upstream/model targets or enforce custom RBAC routing policies while preserving failover lists.
- **`before_forward`** — Inspect or rewrite outbound request bodies (PII redaction, DLP, prompt guardrails).
- **`after_response`** — Guaranteed **strict reverse-order unwinding** for every plugin entered in `before_forward`, receiving the real HTTP status while preserving non-buffered SSE streaming.
- **`on_audit`** — Observe committed audit events and emit structured SIEM/webhook exports.
- **`custom_routes`** — Serve enterprise endpoints (`/api/enterprise/*`, `/scim/v2/*`, `/api/auth/oidc/*`) while protecting reserved OSS routes.
- **Zero-Overhead OSS Fast Path & Signed License Interface** — `PluginHost.Noop` short-circuits in O(1) when no plugins are active, and `verify_license_envelope` verifies `bflic1.<payload>.<sig>` Ed25519 envelopes with zero hardcoded commercial keys in OSS.

See [docs/enterprise-architecture.md](docs/enterprise-architecture.md) for the full architecture, hook signatures, unwinding guarantees, and license specification.

## Project Layout

- `src/` — Blood 0.0.25 gateway source, plugin hook SDK (`src/plugin.blood`), & unit tests
- `docs/` — Architecture & design specifications ([`docs/enterprise-architecture.md`](docs/enterprise-architecture.md))
- `website/` — Self-contained static landing page (`website/index.html`)
- `AGENTS.md` — Engineering, security, and Conventional Commits guidelines

## Contributing

Bloodfrost is issues-first: file a structured [bug report or feature request](https://github.com/getbloodfrost/bloodfrost/issues/new/choose). Pull requests are accepted from maintainers and invited collaborators. See [CONTRIBUTING.md](CONTRIBUTING.md) and [AGENTS.md](AGENTS.md). All commits and pull request titles follow [Conventional Commits 1.0.0](https://www.conventionalcommits.org/).

## License

Apache-2.0 — see [LICENSE](LICENSE). Bloodfrost is an independent clean-room open-source project.
