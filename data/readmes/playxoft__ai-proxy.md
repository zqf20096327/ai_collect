# AI proxy

A proxy on Cloudflare Workers for the OpenAI, Anthropic and Gemini APIs. Your
apps keep the official SDKs and change only the base URL and the key; the
proxy holds the provider keys, sends each call from a region the providers
serve, retries in another region when one fails, and gives every app its own
key, model list, rate limit, monthly budget, usage log and alerts. A
dashboard, public docs and a small public site come with it.

## Why

A Worker runs in whichever Cloudflare data center the visitor's network
reaches. When that is in a place the providers don't serve (Hong Kong,
mainland China, Macau), the call fails:

```text
AI_APICallError (HTTP 400): User location is not supported for the API use.
```

Cloudflare can't keep a Worker out of a data center, but it can pin one
Worker to one cloud region. So the proxy is a small router plus five Workers
pinned to regions the providers serve. Every app calls the router, and the
router picks the region nearest the app's user.

## How it works

```text
your apps (Workers, Next.js, Node servers)
        │  HTTPS + the project's proxy key (PX_AI_KEY)
        ▼
router: PUBLIC_HOST                runs at the edge nearest the caller
        │                          checks the key, picks a region, retries,
        │                          logs usage, enforces limits, sends alerts
        │  service binding .fetch()
        ├─► us   aws:us-east-1          (Virginia)
        ├─► eu   gcp:europe-west1       (Belgium)
        ├─► in   gcp:asia-south1        (Mumbai)
        ├─► sg   aws:ap-southeast-1     (Singapore)
        └─► au   aws:ap-southeast-2     (Sydney)
                    │
                    ▼
        api.openai.com · api.anthropic.com · generativelanguage.googleapis.com
```

- **One codebase, six Workers.** Wrangler environments build the router and
  the five regions from the same source (`wrangler.toml`).
- **Native passthrough.** `/api/openai/v1`, `/api/anthropic`, `/api/gemini`
  forward each provider's own API unchanged: every model, streaming, tools,
  structured output, images. `/api/v1` is one OpenAI-style endpoint for all
  three (`docs/unified.md`).
- **Routing.** The app sends its user's country in `x-px-user-country`; the
  router picks the nearest region (India → `in`, East Asia → `sg`, …) and
  fails over once to the next nearest (`docs/regions.md`).
- **Per project:** any number of proxy keys, stored provider keys or bring
  your own key (BYOK), a model allowlist, regions, a rate limit, a monthly
  budget, stored prompts, alerts to Telegram, Discord and Slack.
- **A public site, docs and a dashboard** on the router: a home page, About
  and FAQ (`/`, `/about/`, `/faq/`, built from `web/pages/`, with SEO tags,
  JSON-LD, `robots.txt`, `sitemap.xml` and `llms.txt`), the docs at `/docs`
  (public; their live data needs a sign-in), and the dashboard at `/admin`,
  behind an email and password sign-in through Neon Auth. No sign-up:
  admins add people. A deployment's own private docs pages are shown to its
  admins only.

## Security model

- The proxy forwards only to the three provider hosts, and only for a valid
  project key: never an open relay. Browsers can't call it (no CORS).
- Proxy keys are stored as SHA-256 hashes only. Provider keys are encrypted
  with AES-GCM under `PROXY_MASTER_KEY`, bound to their project and
  provider. The master key is on the router only; regions accept only the
  router's calls (`ROUTER_SECRET`).
- Prompt and response text are never logged unless a project turns it on.
- Sign-in accounts and their hashed passwords live in Neon Auth; the proxy
  stores no passwords. Sessions are encrypted cookies, every dashboard
  change needs CSRF headers, and admin actions are in an audit log.

Details: `docs/security.md`. Reporting a problem: `SECURITY.md`.

## Self-hosting quickstart

You need a Cloudflare account on Workers Paid with a zone (domain) on it,
Node 22.18 or later, and a Neon project for the sign-in. The full guide is
`docs/self-hosting.md`; in short:

```sh
git clone https://github.com/playxoft/ai-proxy.git && cd ai-proxy
npm ci
cp wrangler.example.toml wrangler.toml   # then set APP_NAME, PUBLIC_HOST, REGION_HOST_TEMPLATE, SOURCE_URL and the routes
npx wrangler login                       # or CLOUDFLARE_API_TOKEN

mkdir -p .secrets                        # gitignored
for name in PROXY_MASTER_KEY ROUTER_SECRET DEBUG_TOKEN; do
  printf '%s=%s\n' "$name" "$(openssl rand -base64 32)" >> .secrets/production.env
done
# add NEON_AUTH_URL=… (docs/self-hosting.md, "Sign in with Neon Auth") to the same file

node --env-file=.secrets/production.env scripts/deploy.ts
```

The deploy checks the secrets and Neon Auth first, then deploys the five
regions, applies the D1 migrations, deploys the router, pushes the secrets
and checks `/health` on every host. Then sign in at `https://<PUBLIC_HOST>/`,
create a project and follow `docs/quickstart.md`.

## Configuration

**Vars** (`[env.router.vars]` in `wrangler.toml`; the Worker, the build and
the scripts all read them from there):

| Var | What it is |
|---|---|
| `APP_NAME` | Product name on the public pages, in the dashboard, docs and alerts |
| `PUBLIC_HOST` | The router's host, e.g. `ai-proxy.example.com` |
| `ALIAS_HOSTS` | Optional: other hosts the router also answers on, comma separated (e.g. `aiproxy.example.com`); each needs its own custom domain route and Neon Auth trust |
| `REGION_HOST_TEMPLATE` | Each region's host, e.g. `ai-proxy-{region}.example.com`; every region env's `routes` must match it |
| `WORKER_ZONE` | Optional: the zone of `PUBLIC_HOST` when it isn't the host's last two labels (e.g. `example.co.uk`) |
| `SOURCE_URL` | Where users get the source of what you run (AGPL-3.0 section 13); linked from every page and the dashboard |
| `OPERATOR_NAME`, `OPERATOR_URL`, `CONTACT_EMAIL`, `OPERATOR_APPS` | Optional: who runs this deployment, their site, a contact and their apps (comma separated), for the public pages and the footer; empty values read as "its operator", with no contact |
| `REGION_TRANSPORT` | `binding` (service bindings, default) or `domain` (fetch the region hosts) |
| `STREAM_FIRST_BYTE_TIMEOUT_MS` | A stream with no headers within this time fails over (default 20000) |
| `TURNSTILE_SITE_KEY` | Optional Cloudflare Turnstile site key for the sign-in screens |

**Secrets** (from the environment; `npm run secrets:push` gives each Worker
its own):

| Secret | Workers | Required |
|---|---|---|
| `PROXY_MASTER_KEY` | router | yes: `openssl rand -base64 32`, never regenerated |
| `ROUTER_SECRET` | all six | yes: `openssl rand -base64 32` |
| `NEON_AUTH_URL` | router | yes: the Neon Auth branch for sign-in |
| `DEBUG_TOKEN` | all six | no: unlocks `/api/debug/*` |
| `TURNSTILE_SECRET_KEY` | router | no: with `TURNSTILE_SITE_KEY` |
| `TELEGRAM_BOT_TOKEN`, `TELEGRAM_CHAT_ID`, `DISCORD_WEBHOOK_URL`, `SLACK_WEBHOOK_URL` | router | no: alert channels (or set them in the dashboard) |
| `PROBE_OPENAI_KEY`, `PROBE_ANTHROPIC_KEY`, `PROBE_GEMINI_KEY` | regions | no: the egress check only |

**Bindings** (router; `src/env.ts` mirrors them): `PROJECTS` (KV: project
records, key index, prompts), `USAGE_DB` (D1: usage, spend, key records,
audit and alert logs; `migrations/`), `RATE_LIMITER` (Durable Object),
`ASSETS` (the built dashboard and docs), `REGION_US` … `REGION_AU` (service
bindings to the regions), and an hourly cron that sweeps revoked keys from
KV.

The scripts read secrets from the environment: an env file
(`node --env-file=.secrets/production.env scripts/<name>.ts`) or any secret
manager's run command. In a repo with a `.xecret.yaml` and the
[Xecret](https://xecret.playxoft.com) CLI installed, `npm run deploy` and
`npm run secrets:push` run themselves under `xecret run --` when the
secrets are missing; nothing else needs Xecret.

## Local development

```sh
npm ci
npm run dev:setup -- --gemini   # once: .dev.vars, local D1, a local project; asks for NEON_AUTH_URL and a Gemini key (hidden)
npm run dev                     # http://localhost:8787 (home page at /, docs at /docs/, dashboard at /admin/)
npm run try                     # in a second terminal: a sample message to every provider
```

Nothing touches your Cloudflare account: Wrangler runs the Workers runtime
locally, with KV, D1 and Durable Objects in `.wrangler/state`, and the region
code runs inside the router (`REGION_TRANSPORT=inline`), so calls leave from
your machine. Sign in with an account on your Neon Auth `dev` branch (use
`localhost`, not `127.0.0.1`). `.dev.vars.example` lists every local
variable. Add `x-px-user-country: IN` to a call to see the region follow the
user. To start over, delete `.dev.vars` and `.wrangler/state`.

```sh
npm run check   # typecheck, lint, tests, dry-run bundles of all six Workers
```

Contributing: `CONTRIBUTING.md`. Admin scripts: `scripts/README.md`. AI-agent
guides (a Claude Code plugin, `AGENTS.md`, `GEMINI.md`, `llms.txt`):
`guides/README.md`.

## License

Copyright (C) 2026 Playxoft and contributors.

The proxy is free software under the GNU Affero General Public License,
version 3 only (`AGPL-3.0-only`, `LICENSE`). If you run a modified version
as a network service, offer its source to its users: set `SOURCE_URL` to
it. The agent guides in `guides/` are MIT (`guides/LICENSE`), so they can
be copied into any project. The Inter font in `web/fonts/` is under the SIL
Open Font License 1.1. `REUSE.toml` and `NOTICE` have the details.

## Contributors

Thanks to everyone who has helped. Contributors are recognised with the
[all-contributors](https://allcontributors.org) convention (`CONTRIBUTING.md`
says how to be added).

<!-- ALL-CONTRIBUTORS-LIST:START - Do not remove or modify this section -->
<!-- prettier-ignore-start -->
<!-- markdownlint-disable -->
<table>
  <tbody>
    <tr>
      <td align="center" valign="top" width="14.28%"><a href="https://github.com/playxoft"><img src="https://avatars.githubusercontent.com/u/268326301?v=4?s=100" width="100px;" alt="Playxoft"/><br /><sub><b>Playxoft</b></sub></a><br /><a href="https://github.com/playxoft/ai-proxy/commits?author=playxoft" title="Code">💻</a> <a href="https://github.com/playxoft/ai-proxy/commits?author=playxoft" title="Documentation">📖</a> <a href="#infra-playxoft" title="Infrastructure (Hosting, Build-Tools, etc)">🚇</a> <a href="#maintenance-playxoft" title="Maintenance">🚧</a> <a href="#projectManagement-playxoft" title="Project Management">📆</a></td>
    </tr>
  </tbody>
</table>

<!-- markdownlint-restore -->
<!-- prettier-ignore-end -->

<!-- ALL-CONTRIBUTORS-LIST:END -->
