# Mailfit: AI newsletters, workflows and transactional emails

Mailfit is an AI newsletter and AI email tool: it writes one version of every email for each group of readers. It
reads your contacts and the data you connect (payments, product usage, CRM), sorts the contacts into groups of
readers, and has an AI write one version per group. Each person receives the version written for their group.

It covers three kinds of email:

| Email | What it is | Sent through |
|---|---|---|
| Newsletters | One announcement, one version per group | Your own newsletter tool, or directly through Amazon SES or Resend |
| Workflows | Emails that go out on their own when a person does something: a sign-up, a payment that fails, a trial that ends | Amazon SES or Resend |
| Transactional emails | One person at a time, triggered by your product through the API or the MCP server: a welcome email, a receipt, a reminder | Amazon SES or Resend |

Mailfit is a layer on top of the tools you already send with: it runs no sending server of its own.

![Contacts screen of the sample workspace, dark theme](docs/images/contacts-graph.png)

*The Contacts screen of the sample workspace: a fictional company and its `@example.com` contacts.*

**Status: young project.** It is recent and moves fast. Expect breaking changes, and read
[docs/architecture.md](docs/architecture.md) before a large contribution.

**License: source-available.** Free for your own use, commercial use included; you may not resell it or offer
it as a hosted service, and the "Personalized with Mailfit" notice in emails stays. See
[docs/licensing.md](docs/licensing.md) for the plain-language version and [LICENSE.md](LICENSE.md) for the text.

## Quick start

Requirements:

| Tool | Version |
|---|---|
| Node.js | 26.x (see `.nvmrc`) |
| npm | the one shipped with Node.js 26 |
| A C/C++ toolchain | only if npm cannot download a prebuilt `better-sqlite3` for your platform |

```sh
git clone https://github.com/Mailfit-ai/Mailfit.ai.git mailfit
cd mailfit
npm ci
npm run setup
npm run dev
```

`npm run setup` creates `.env` with fresh secrets (`npm run dev` runs it too when `.env` is missing). `npm run dev` starts two servers, both on 127.0.0.1 only:

| Server | Address |
|---|---|
| Interface | http://127.0.0.1:5311 |
| API | http://127.0.0.1:5310 |

Set `API_PORT`, `WEB_PORT` and `PUBLIC_URL` to use other ports.

### Try it without any key

No API key is needed to explore the product:

1. Open http://127.0.0.1:5311 and create your account with the name of your organization. The first account
   owns the installation: sign-up closes behind it (teammates join by invitation link), and no address
   confirmation is asked.
2. Click "Try with sample data". This loads a fictional company with `@example.com` contacts, past campaigns
   and simulated statistics. Nothing is sent.
3. Without an AI setting, the AI answers with recorded replies (demo mode), so the whole newsletter flow works
   offline. Transactional emails and turning a workflow on need Amazon SES or Resend. Part of the sample data is in French.

To use a real model, see [Your own AI](#your-own-ai). Every setting is described in [.env.example](.env.example).

## The local edition

This repository runs as the **local edition** by default (`MAILFIT_EDITION=self`): Mailfit installed on your own
computer for your own emails. The hosted service runs the same code with
`MAILFIT_EDITION=cloud`. Every difference between the two is one row of `EDITION_CAPABILITIES` in
`shared/config.ts`.

What the local edition contains:

- One organization, one workspace. The first sign-up creates them; sign-up then closes. Teammates join only
  by an invitation link you copy from Settings > Team.
- No limit on personalizations, newsletters or contacts.
- Workflows and transactional emails: they work with Amazon SES or Resend ([docs/workflows.md](docs/workflows.md),
  [docs/api-emails.md](docs/api-emails.md)).
- The AI of your choice (below), the contact enrichment with your own key, the public REST API and the MCP server.
- No audience measurement: the interface loads no analytics script and the server sends no event.

What it does not contain: billing and plans, agency mode (several client workspaces), the staff back office and the
hosted legal pages. The "Personalized with Mailfit" notice is in every email and cannot be removed.

### Outgoing network calls

At startup the server calls nothing outside your computer. In use, it calls only what you set up:

| Call | When |
|---|---|
| Your AI provider | each AI task; none in demo mode |
| Your sending tool or sending provider | connecting it, reading the audience, sending, reading statistics |
| Your data sources (Stripe, HubSpot, Shopify...) | connecting them and refreshing contacts |
| Links in your newsletter | the pre-send checklist checks that each link answers |
| DNS of your sending domain | checking the sending domain in Settings > Sending |
| The enrichment provider | enriching contacts, with your key only |
| Amazon SNS certificate | receiving an Amazon SES notification, to check its signature |
| Amazon SES contact list and suppression list | every 10 minutes, without a public address, when sending through SES |
| Your webhooks | events you subscribed to through the API |

### Your own AI

**Settings > AI and enrichment** sets the AI of the installation; environment variables do the same. Four
settings:

| Setting | What you give |
|---|---|
| Any OpenAI-compatible service (OpenAI, Mistral, Ollama, LM Studio...) | base address, model, key |
| OpenRouter | key, model (optional) |
| Anthropic | key, model (optional) |
| Demo | nothing |

"Test" makes one tiny real call and says what is wrong. The key is stored encrypted and never shown again. How
answers are checked and what happens when a model lacks a capability: [docs/ai-providers.md](docs/ai-providers.md).

### Sending without a public address

Your readers cannot open an address on your computer. Three things in an email can point back to Mailfit: the
unsubscribe page (in direct mode), the images you upload, and the delivery notifications of the sending tool
(bounces, complaints), which arrive by webhook. Set **Settings > Sending > Public address** (an `https` address that
reaches this installation, through a tunnel or a server) and all three work everywhere.

Without a public address, a real send goes out only if the sending tool covers each of the three points that
concern it. The pre-send checklist names the point that is missing.

| Sending through | Unsubscribe | Uploaded images | Bounces and complaints | Real sends |
|---|---|---|---|---|
| Amazon SES | hosted by SES (subscription management of its contact list) | embedded in the email | read back from the account suppression list | yes, once SES is set up (below) |
| Brevo, Mailchimp, Klaviyo, Customer.io, ActiveCampaign (campaigns) | hosted by the tool | not covered | handled by the tool | yes, without uploaded images (logo included) |
| HubSpot Marketing, Loops (drafts to finish in the tool) | hosted by the tool | not covered | handled by the tool | the drafts, without uploaded images |
| Resend, Postmark, SendGrid, Mailgun, Mailjet (one email per contact) | not covered | not covered | not covered | no: test emails to yourself only |

Images given by an `https` address outside your computer are never blocked: they stay links. Workflows and
transactional emails (API, MCP) follow the same rules.

**Amazon SES without a public address.** What Mailfit checks before every send, and what blocks if missing:

- a contact list in the SES account (SES allows one per account; Mailfit uses it, or the one named in the
  connection's advanced settings);
- Easy DKIM on the sender's domain (SES inserts its unsubscribe link only for Easy DKIM senders);
- the account suppression list keeping both bounces and complaints (otherwise complaints would never come back);
- at most two unsubscribe links per email (SES replaces its placeholder twice at most);
- the uploaded images of one email under 2 MB in total (`LOCAL_SENDING.inlineImagesMaxBytes`).

How it works: each email is sent with `ListManagementOptions`; SES writes the unsubscribe link and the one-click
`List-Unsubscribe` headers, hosts the page, and itself stops sending to a contact who unsubscribed or whose address
is on the suppression list. Every 10 minutes (`LOCAL_SENDING.pollMinutes`), and before each launch, resume and wave,
Mailfit reads the contact list and the suppression list back and adds what it finds to its exclusions, everywhere in
the workspace. A later read never resubscribes anyone. Limits, as of this version:

- Mailfit learns of an unsubscribe or a bounce up to 10 minutes after SES does (SES itself applies it at once).
- The SES page unsubscribes from the whole list: Mailfit's unsubscribe categories are not offered there, and a
  reader who unsubscribes on it is unsubscribed from everything. A reader who opts out of any topic of the SES list
  counts as unsubscribed.
- Gmail does not pass complaints to SES (SES documentation), so they do not come back either.
- Opens and clicks do not come back without a public address.
- An automatic email that carries the unsubscribe link goes through SES's list management, so SES does not deliver it to
  a contact who unsubscribed; one without the link (kind `transactional`, for instance) is sent without it.
- This path has been tested against a simulated SES written from its documentation, not yet on a real account.

## Integrations

Sending tools. Mailfit uses the mode the tool supports: one campaign per group, drafts to review, or one email
per contact.

| Tool | Mode |
|---|---|
| Brevo | campaigns |
| Mailchimp | campaigns |
| HubSpot Marketing | drafts to review and send in HubSpot |
| Amazon SES | one email per contact |
| Resend | one email per contact |
| Klaviyo, Customer.io, ActiveCampaign | campaigns |
| Postmark, SendGrid, Mailgun, Mailjet | one email per contact |

The connectors for Klaviyo, Customer.io, ActiveCampaign, Postmark, SendGrid, Mailgun and Mailjet were written
from each provider's documentation and have not been tried on a real account yet.

Data sources, which add what Mailfit knows about each contact:

Stripe, PostHog, HubSpot CRM, Pipedrive, MongoDB, CSV import, Shopify, WooCommerce and PrestaShop. The three
e-commerce connectors were written from each provider's documentation and have not been tried on a real shop yet.

The registry of integrations and their capabilities is `shared/integrations.ts`; the interface adapts to it.
In direct mode (SES, Resend and similar), Mailfit keeps the subscriber list, the unsubscribe page and the
delivery notifications itself; without a public address, SES takes the unsubscribe page and the notifications over
(see [Sending without a public address](#sending-without-a-public-address)).

## Architecture in ten lines

1. `shared/`: configuration tables, types, messages and the integration registry, used by both sides.
2. `server/`: a Fastify API on SQLite (better-sqlite3 and Drizzle), one folder per domain.
3. `server/accounts/`, `server/auth/`: accounts, organizations, workspaces and teams with Better Auth.
4. `server/connectors/`: one file per sending tool (`platforms/`) and per data source (`sources/`).
5. `server/cohorts/`, `server/graph/`, `server/intelligence/`: groups of readers, the contact graph, memory and context.
6. `server/ai/`: the AI provider (any OpenAI-compatible service, Anthropic, OpenRouter, `claude -p` or recorded
   replies) and its prompts.
7. `server/render/`, `server/sending/`: email rendering and checks, then sending by campaign or one by one.
8. `server/api/`, `server/mcp/`: the public REST API under `/v1` (with an OpenAPI document) and an MCP server.
9. `web/src/`: the React interface (Vite, Tailwind, shadcn components), texts in `web/src/i18n/`.
10. `tests/`: Vitest suites; `scripts/e2e.ts` drives a headless Chrome through the whole flow.

More in [docs/architecture.md](docs/architecture.md).

## Commands

| Command | What it does |
|---|---|
| `npm run dev` | API and interface with hot reload |
| `npm test` | test suite |
| `npm run typecheck` | TypeScript, no emit |
| `npm run check-i18n` | every interface text exists in every language |
| `npm run build` | production build of the interface into `dist/` |
| `npm run e2e` | full flow of the hosted edition in headless Chrome, recorded AI replies, throwaway database (needs `.env`: run `npm run setup` first; set `CHROME_PATH` outside macOS) |
| `npm run e2e:self` | the local edition in headless Chrome: first account, AI settings against a fake service, a newsletter in versions, light and dark, 1440 and 390 px |
| `npm run lint` | ESLint |
| `npm run format` / `npm run format:check` | Prettier |
| `npm run deadcode` | knip: unused files, exports and dependencies |

## Roadmap

Not built yet, in no particular order:

- **One-command install**.
- **Sending through Resend without a public address**: Resend hosts no unsubscribe page for emails sent through
  its API.

## Contributing and security

Read [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request, and [SECURITY.md](SECURITY.md) to report
a vulnerability privately. Everyone taking part follows the [Code of Conduct](CODE_OF_CONDUCT.md).
