# VIGNA Automation

[![CI](https://github.com/loshithnaidu/VIGNA/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/loshithnaidu/VIGNA/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**VIGNA Automation** is an AI-first workflow automation platform that transforms plain-English instructions into structured, executable node-based workflows.

Build and connect steps on a visual canvas, follow their status as workflows run, and inspect results when a step fails. VIGNA can use local Ollama models or configured hosted AI providers to help build and troubleshoot workflows.

VIGNA combines AI-powered workflow generation with an intelligent copilot, real-time execution monitoring, and human-in-the-loop controls.

## Technical Highlights

- **AI Workflow Generation:** Convert natural-language prompts into structured automation workflows.
- **Multi-Provider AI:** Configurable model catalog with local and hosted LLM support.
- **AI Copilot:** Workflow validation, optimization suggestions, and one-click error auto-fix.
- **Semantic Content Filtering:** Score YouTube results against their original search topic with VIGNA's configured AI model before sending them downstream.
- **Reliable AI Architecture:** Automatic provider failover and rule-based fallback.
- **Real-Time Execution:** Server-Sent Events (SSE) for live node execution updates.
- **Human-in-the-Loop:** Approval checkpoints for workflows requiring human intervention.
- **Run Control:** `POST /api/workflows/:id/cancel` stops an in-flight run; per-node `timeoutMs` caps slow steps.
- **Node-by-Node Debugger:** Step through a workflow, inspect each node, and retry a failed node without rerunning everything.
- **Multi-Tenant Isolation:** Workflows, credentials and environment variables are scoped to their owner; team workspaces add role-based access. Anonymous callers only see instance-wide workflows.
- **Secret Vaulting:** Inline node API keys (including auth headers) are moved into the encrypted credential vault when a workflow is saved; legacy data is scrubbed at startup, and shares/clones never carry credentials.
- **Per-User Plugin Controls:** Enable or disable nodes per account without changing every tenant's catalog.
- **Webhook Testing & Signing:** One-click webhook testing, plus optional HMAC-SHA256 verification (`secretEnv` on the trigger, signature in `x-vigna-signature` or `x-hub-signature-256`). Signed deliveries require `x-vigna-timestamp` and `x-vigna-nonce`, are valid for five minutes, and duplicate nonces are rejected as replays. Set `WEBHOOK_REQUIRE_SECRET=true` to reject every unsigned trigger.
- **SSRF Guard:** Outbound HTTP nodes resolve their target and refuse loopback, private, link-local and cloud-metadata addresses, re-validating every redirect hop. Set `ALLOW_PRIVATE_NETWORK=true` only for fully self-hosted LAN integrations.
- **Modular Architecture:** TypeScript monorepo with `shared`, `server`, and `client` workspaces.

## Quick Start

### Local Development

Install Node.js 24 or later. Create the local configuration file from [.env.example](.env.example) before starting the app.

```bash
npm install
cp .env.example .env
npm run dev
```

- Client dev server: `http://localhost:4173` by default. Use the URL printed by Vite if that port is occupied.
- API server: `http://localhost:3001`

Health check: `GET /api/health`. Readiness (verifies the database): `GET /api/ready`.

### Build & Test

```bash
npm run build
npm test
```

### Docker Compose

```bash
docker compose up --build
```

In production, set both `AUTH_SECRET` (session signing) and `MASTER_KEY` (encryption at rest for stored credentials). The server refuses to start when `NODE_ENV=production` and either secret is missing, so tokens and stored credentials never fall back to a development key.

VIGNA is open source under the [MIT License](LICENSE). Hosted AI providers may charge for requests made with your keys.

## Third-Party Trademarks

All product names, logos, and brands referenced by VIGNA (including integrated service names and their icons) are property of their respective owners. VIGNA is not affiliated with, endorsed by, or sponsored by any of them. Integration names are used only to identify the services VIGNA can connect to.

Configure AI providers in `.env` (see `.env.example`). `NVIDIA_API_KEY` is the primary cloud model (Nemotron 3.5 Bolt, thinking disabled), local Ollama is the offline fallback, and `VIGNA_AI_URL` supports any OpenAI-compatible server. `OPENROUTER_API_KEY` and `GROQ_API_KEY` are accepted but not used by the shipped model catalog. Without any provider or a running Ollama instance, workflow generation falls back to deterministic rule-based generation.

## Testing & Verification

- All three workspaces (`shared`, `server`, and `client`) build successfully.
- `npm test` runs the server and client Vitest suites. Playwright browser tests run separately with `npx playwright test --config client/playwright.config.ts` after installing Playwright browsers and starting VIGNA on the configured test URL.
- CI runs `npm ci`, `npm run build` and `npm test` on every push (`.github/workflows/ci.yml`).

## Feedback and Contributions

Use [GitHub Issues](https://github.com/loshithnaidu/VIGNA/issues) to suggest a feature or report a bug. For bug reports, include the steps to reproduce the issue, the expected behavior, and any error messages with credentials removed. For code contributions, run `npm run build` and `npm test` before opening a pull request.

## Maintenance

- **Execution retention:** history older than `EXECUTION_RETENTION_DAYS` (default 30) is pruned at startup and every 6 hours, with at most `EXECUTION_RETENTION_PER_WORKFLOW` (default 200) runs kept per workflow. Paused approvals and running executions are never pruned.
- **Backups:** `npm run backup --workspace=server` writes a consistent snapshot with `VACUUM INTO` to `data/backups/automate-<timestamp>.db` and keeps the newest 7. In production run `node server/dist/scripts/backup.js`.
- **Restore:** stop the server, copy the chosen backup over `data/automate.db`, delete `automate.db-wal`/`automate.db-shm`, then start. Applied schema versions are recorded in the `schema_migrations` table.

## AI Cost Controls

- Daily per-user limits: `AI_DAILY_TOKEN_LIMIT` (default 200,000 tokens) and `AI_DAILY_COST_LIMIT_USD` (default $5), with `AI_COST_PER_1K_TOKENS` (default $0.002) used for accounting.
- Every copilot, validation, fix, tips, modify, generation and semantic-filter call is recorded in the `ai_usage` table; once either limit is reached no additional AI request is made.
- Anonymous (signed-out) callers are budgeted by client IP address, so AI endpoints cannot be drained without an account. Set `TRUST_PROXY` (e.g. `1`, `loopback`, or a comma-separated proxy list) when running behind a reverse proxy so `req.ip` reflects the real client; leave it unset for direct exposure to avoid IP spoofing.
- `GET /api/ai/usage` returns the caller's tokens, cost, limits and `allowed` flag for the current UTC day.

## Semantic YouTube Filtering

- Set a Filter Items node to **AI semantic relevance**, point **Array Field Path** to the YouTube result array (`videos`), and set **Original Topic Field** to `query`.
- VIGNA's configured AI model evaluates each video's title, description, channel and metadata. Only videos marked relevant with a score of 75 or higher continue; uncertain scores and unrelated results are rejected.
- Empty search results skip AI calls. If the configured model is unavailable or returns invalid structured output, the filter fails closed rather than forwarding unreviewed videos.
- The filter preserves accepted video fields and adds per-item relevance data, along with `relevanceResults`, `analyzedCount` and `rejectedCount` for execution inspection.

## Sandbox Isolation

`action:code` and custom plugin handlers are untrusted code, so they never run in the server process.

- **Backend:** `SANDBOX_BACKEND=docker` runs each execution in a throwaway container; `process` runs a child Node process with an empty environment. Production defaults to `docker` and **refuses to boot** with the process backend unless `SANDBOX_ALLOW_HOST_EXECUTION=true` is set. Development defaults to `process` so `npm run dev` needs no Docker.
- **Container hardening:** `--rm`, read-only root filesystem, `noexec,nosuid` 16 MB `/tmp`, `--cap-drop=ALL`, `no-new-privileges`, unprivileged `65534:65534`, `--pids-limit=64`, memory and CPU caps, and only `sandboxWorker.mjs` mounted (read-only). Host environment variables are never forwarded.
- **Network egress:** `--network=none` by default, so tenant code has no socket at all. To allow outbound traffic, point `SANDBOX_DOCKER_NETWORK` at a dedicated Docker network with a filtering proxy — `bridge` gives full internet access and is not recommended.
- **Inside the sandbox** the code only sees `input`, `config` and its own `result`: no `fetch`, `require`, `module` or host environment, and `vm` string code generation is disabled.
- **Boot check:** the server probes the backend at startup, logs `[sandbox] backend=…`, and exits in production when Docker is configured but unreachable.
- Memory is capped by `SANDBOX_MEMORY_MB` (default 128, max 1024), CPU by `SANDBOX_CPU_LIMIT` (default 0.5) and parallel workers by `SANDBOX_MAX_CONCURRENCY` (default 4, max 32).
- Code (200k chars), input (512 KB) and output (1 MB) are bounded; a node that exceeds them is killed instead of buffering without limit.

## Air-Gapped / Offline Mode

VIGNA can run with no outbound network access:

- Set `VIGNA_AI_URL` to a local OpenAI-compatible server (Ollama) and leave cloud keys empty.
- Use `SANDBOX_DOCKER_NETWORK=none` (default) so tenant code has no socket.
- Disable cloud providers; workflow generation falls back to deterministic rule-based generation.
- The only external calls are optional (email, AI); none are required for core automation.

## Sessions

- Tokens carry a per-user session version; `POST /api/auth/logout-all` increments it, invalidating every previously issued token immediately even before its expiry.
- `POST /api/auth/register` and `/api/auth/login` are throttled by `AUTH_RATE_LIMIT` (default 10 requests per minute per IP and route) and return `429` with `Retry-After`.

## Account Lifecycle

- **Email verification:** registration issues a 24-hour single-use token and emails `${APP_URL}/verify-email?token=…`; `POST /api/auth/verify-email` marks the account verified, and `POST /api/auth/verify-email/resend` re-sends it.
- **Password reset:** `POST /api/auth/password-reset/request` always answers identically (no account enumeration) and emails a 30-minute single-use link; `POST /api/auth/password-reset/confirm` sets the new password and revokes every existing session. Tokens are stored only as SHA-256 hashes.
- **Two-factor auth:** `POST /api/auth/mfa/setup` returns a TOTP secret and `otpauth://` URI, `…/mfa/enable` confirms a code and returns 10 single-use recovery codes, `…/mfa/disable` requires the password. Login then returns `401 { mfaRequired: true }` until a TOTP or recovery code is supplied.
- **Email delivery:** set `SMTP_URL` (any provider's SMTP endpoint) and `MAIL_FROM`; with no `SMTP_URL` the links are written to the server log, so the flows work in development with no account or budget.
- **Google sign-in:** create OAuth 2.0 Web credentials in Google Cloud Console, add `https://your-domain.example/api/auth/google/callback` to the authorized redirect URIs, and set `OAUTH_GOOGLE_CLIENT_ID` and `OAUTH_GOOGLE_CLIENT_SECRET`. The sign-in button appears automatically when both values are configured. Existing accounts are linked by verified email address.

## Reliability and Shared Credentials

- **Idempotent runs:** send `Idempotency-Key` (≤200 chars) to `POST /api/workflows/:id/run`. The first result is stored for that workflow+key and replayed with `Idempotent-Replay: true`; a concurrent duplicate gets `409` instead of running twice. A failed execution is still recorded, so the key stays stable.
- **Dead-letter queue:** `GET /api/queue` now returns `deadLetter` (failed jobs). `POST /api/queue/:id/retry` moves one back to `queued` so the default runner can attempt it again.
- **Workspace credentials:** credentials saved with a `workspaceId` are listed to every workspace member and can be resolved by any workflow in that workspace, while non-members get `403` on creation and can never resolve them. Ownerless credentials remain instance-wide.

## Failure Alerts

- A workflow opts in by saving `notifyOnFailure: { email: true, slack: true }` through the normal workflow API; each channel is independent.
- Email goes to `FAILURE_NOTIFY_EMAIL`, or the workflow owner's address when that is unset; Slack posts to `FAILURE_SLACK_WEBHOOK_URL`. With neither configured, nothing is sent and the run is unaffected.
- Alerts fire when a saved execution ends in `error`, and when a queued job moves to the dead-letter queue. Delivery failures are logged, never thrown into the run.
- A workflow that alerted and later succeeds sends one **recovery** message ("Workflow recovered", including the last error) to the same channels, then clears the open-failure state; subsequent successes stay quiet.
