# TechFusion Governance & Content Guardian Angel

TechFusion is a pre-publication brand governance platform and real-time **Content Guardian Angel**. A Manager uploads a brand rulebook (PDF or TXT). A Creator types or pastes content, and immediately sees:
- **Which words and phrases break the rules** (highlighted in place with dual signifiers)
- **Why they were flagged** (with plain-English explanations tied to style guide pages)
- **What to write instead** (with one-click suggestion chips directly below the input)
- **How closely the text follows the guidelines** (via a transparent 0Ã¢â‚¬â€œ100 Guideline Alignment score alongside the cryptographic publication gate)

Approval produces a tamper-evident, publicly verifiable **Trust Certificate**.

The release contains one Python/FastAPI service, a vanilla JavaScript interface (no Node, no build step, no CDN), local CSS and a verified Inkloom ONNX model. Campaigns, artwork and decisions live in SQL. The regular audit runs offline after installation.

## Content Guardian Angel Features

- **TrustGraph (Neo4j AuraDB)**: A live knowledge graph of governing rules, approved facts, grounding passages, evidence lineage, and impact analysis. PostgreSQ/SQLite remains the sole source of truth; Neo4j holds a derived projection of rulebook content, hashes, and IDs (never draft text). Features pre-save blast radius impact preview, an evidence path ("Why this?") popover with radial SVG graph, rule health and override memory, fact contradiction detection, vector-expanded GraphRAG, and a cryptographic provenance seal (`evidence_graph_hash`) sealed at approval.
- **Bhasha Bridge (Sarvam AI)**: Audits Indian-language and code-mixed (Hinglish) copy across 22 scheduled languages with the same rigor as English. Translates masked copy through an English pivot (`mayura:v1`), maps findings back to sentence-level Indic spans, enforces a translation number drift guard, provides voice dictation (`saaras:v3`) and spoken readouts (`bulbul:v3`), and issues bilingual Trust Certificates. Offline by default with fail-closed release gates.
- **Rulebook Upload (.pdf & .txt)**: Upload style guides up to 5 MiB (30 pages). Automatically extracts candidate terminology, tone rules, and approved facts with source page and sentence citations.
- **Inline Highlight Editor**: Mirrored editor with exact Unicode code-point alignment (supporting emoji and special characters), color-coding by severity (`ERROR`, `WARNING`, `INFO`), and dual indicators (underlines + badge icons).
- **Suggestions Panel**: Positioned directly beneath the editor, providing one row per finding with replacement chips and location buttons.
- **Guideline Alignment Score (0Ã¢â‚¬â€œ100)**: Transparent 5-part composite metric (Terminology 40%, Claims 25%, Tone 20%, Semantic RAG 10%, Readability 5%).
- **Rewrite to Comply**: Proposes an approved compliant revision and re-audits the text before applying.
- **Cover Landing Page & Quick Check**: Comprehensive task cards and a 15-second Quick Check demo requiring no credentials.

## Start locally

Use Python 3.12. Unzip the release, open a terminal in the directory containing `start.py`, and run:

```sh
python start.py
```

Open `http://127.0.0.1:8000`. The launcher creates a virtual environment and installs the pinned dependencies on first use. Subsequent launches reuse it. With dependencies already installed, `python run_server.py` starts the same service directly.

On a fresh local setup the service generates separate random JWT and certificate keys in a private `.env`, enables the shared demo logins, and creates `data/techfusion.sqlite3`. Keep both the database and keys across restarts. For manual configuration, use `.env.example` and supply your own keys. A manually configured database requires explicit secrets.

### Accounts and workspaces

| Account | Access |
|---|---|
| Creator | Own campaigns, revisions, Studio, image screening, comments, exception requests and submission |
| Reviewer | Workspace review queue, revision comparisons, evidence, decisions and certificates |
| Manager | Profile, rulebook, palette, assets, knowledge ingestion, insights and reviewer actions |
| Public visitor | Certificate verification by ID and its QR image |

The demo identities are `creator@demo.invalid`, `reviewer@demo.invalid` and `manager@demo.invalid`. **Enabling one-click demo access grants all three roles to any visitor in the shared demo workspaces.** Use fictional content there. The shipped Render blueprint enables shared demo access. Individual Manager accounts are required for destructive operations. Disabling it also rejects already-issued demo tokens. Named accounts use bcrypt passwords and two-hour bearer tokens. The server looks up each tokenÃ¢â‚¬â„¢s account, role and workspace membership for the request.

Create individual accounts from an administrative shell with the same database configuration. The command prompts privately for the password. Grant an existing individual account access to another workspace with `--grant-only`.

```sh
python -m scripts.account editor@example.org CREATOR fieldnote --name "Editorial team"
python -m scripts.account reviewer@example.org REVIEWER fieldnote
python -m scripts.account manager@example.org MANAGER fieldnote enterprise
python -m scripts.account editor@example.org CREATOR enterprise --grant-only
```

**Fieldnote Paper Co.** is a fictional stationery publisher with a price list, page counts, launch date, editorial terminology, colour pair and registered stamp. **TechFusion Enterprise** retains the supplied enterprise guidelines, terminology, approved facts, brand-book passages, example campaigns, comments and history. Its imported historical approval predates signed certificates. The manager can create more workspaces from the profile editor.

## Five-step judge walkthrough

Sign in with **Demo creator**, select **Fieldnote Paper Co.**, and use the numbered controls on **Home**. Return to Home between steps.

1. **Audit sample copy.** The app saves a campaign with a branded image and alt text. Its first revision contains a terminology issue and a price that differs from the approved Ã¢â€šÂ¹480.
2. **Apply safe fixes and re-audit.** The catalogue term is corrected and a second revision is saved. Compare the actual word edits, resolved findings and remaining price discrepancy.
3. **Submit the revision.** The server verifies the receipt signature, input hash and current workspace configuration.
4. **Review and approve with an override.** The demo control signs into the separate reviewer account. Inspect the receipt, choose an override category, enter a meaningful note of at least ten characters and approve. An override records an editorial exception. It leaves the discrepancy visible in the signed record.
5. **Verify the Trust Certificate.** Open the public page or scan its QR code. The campaign review screen also offers the signed PDF.

To demonstrate a hard stop, remove the image alt text in a draft and audit it. To demonstrate staleness, audit a draft and then edit a workspace rule or fact before submitting. The automated tests also modify an isolated stored snapshot and check the public **TAMPERED** result.

## Architecture

```mermaid
flowchart TD
    UI["Studio, review queue and AI Lab"] --> API["FastAPI identity and workspace checks"]
    API --> Book["Workspace rulebook"]
    Book --> Audit["Unified preflight"]
    Audit --> Text["Rules, typed numbers and readability"]
    Audit --> Model["Inkloom ONNX and hybrid retrieval"]
    Audit --> Image["Pillow image screening"]
    Audit --> Optional["Consented, masked provider review"]
    Audit --> Receipt["Signed audit receipt"]
    Receipt --> Gate["Submission and review gate"]
    Gate --> Cert["Signed approval snapshot"]
    Cert --> Verify["Public verification, QR and PDF"]
    API --> SQL["SQLite or PostgreSQL"]
    Receipt --> SQL
    Cert --> SQL
```

SQLAlchemy manages workspaces, memberships, rules, approved facts, passages, palettes, pairs, asset registrations, image bytes, campaigns, revisions, receipts, comments and decisions. The same backend serves the static interface. The browser needs no CDN, Node installation or frontend build.

### What each engine establishes

| Component | Evidence produced | Interpretation |
|---|---|---|
| DB rules | A matching character span, rule code, configured severity and action | Managers control active patterns and approved substitutions. Descriptive rules can also be retrieved as guidance. |
| Numeric checker | Typed amount, percentage, count or date, comparison status, matching fact and source | Uses units and nearby subject terms. Missing or ambiguous evidence calls for human review. Currency units are distinct. |
| Inkloom ML | BAD, GOOD and NEEDS_CONTEXT probabilities for each sentence | An unchanged MiniLM-L6-v2 encoder feeds the original fitted multinomial logistic regression coefficients. The service uses ONNX Runtime, tokenizers and NumPy. |
| Hybrid RAG | Ranked source passages and similarity scores | Combines lexical TF-IDF cosine with dense MiniLM similarity. Numeric evidence can support or contradict a value. Other retrieved prose is labelled related context. |
| Readability | English Flesch reading ease, approximate grade and long sentences | A writing aid. The score has no independent power to authorise release. |
| Image screening | Dominant swatches, nearest palette values, safe-zone heuristic, registered logo comparison and region measurements | The original pixels supply the colour values. The operator identifies text or logo regions. |
| Optional LLM | An explicitly labelled editorial observation from the configured provider | The user opts in per draft. Only pattern-masked campaign copy is sent. An unavailable optional provider is visible in the receipt. |

Findings carry category, severity, rule reference, evidence, source engine, action and confidence where meaningful. Text spans use Unicode code-point offsets into the submitted copy. An image finding uses pixel bounds when available. A document-wide or missing-input finding can have no character span. A missing confidence is displayed as unknown. Retrieval relevance and classifier probability represent different quantities.

A one-click replacement requires an approved nonempty substitution and a matching source span. The implementation excludes numeric and external-link substitutions, prevents overlapping edits, and leaves numeric disputes, ML advice and readability instructions for manual review. The UI rechecks that the draft still matches the audit. The overall score is a deterministic summary of the findings. Gate decisions come from findings and receipt integrity.

### Measured model evaluation

Running `python -m scripts.evaluate` on the supplied `data/test_labeled.csv` reproduced **143 correct out of 150**, **95.33% accuracy** and **0.9535 macro-F1**. The CSV contains 50 examples of each class. Rows below are true labels and columns are predictions.

| True / predicted | BAD | GOOD | NEEDS_CONTEXT |
|---|---:|---:|---:|
| BAD | 49 | 0 | 1 |
| GOOD | 0 | 48 | 2 |
| NEEDS_CONTEXT | 0 | 4 | 46 |

These measurements describe this labelled file. The original metadata records 1,500 training examples. The training corpus and an independent replication of its split were unavailable. No new training or fine-tuning was performed. The fitted coefficients are stored as plain numerical arrays for runtime inference. The original joblib artifact is retained for provenance and is never deserialised by the service.

`python -m scripts.verify_model` checks the SHA-256 manifest for the graph, external weights, tokenizer and classifier arrays. The release contains the full **90,855,424-byte** external weight file. The model is available without downloading anything on first audit.

## Image screening

Upload a single-frame PNG, JPEG or WebP of up to 4 MiB and 3 million pixels. The server checks the decoded format, size and dimensions and applies EXIF orientation. In Studio, use **Campaign image and accessibility Ã¢â€ â€™ Text and logo regions** and enter bounds in original, orientation-corrected pixels.

- Missing campaign alt text blocks submission and approval. The 10Ã¢â‚¬â€œ180-character length range is an editorial heuristic.
- The palette inspector refines a sampled palette with PillowÃ¢â‚¬â„¢s K-means option, compares dominant colours with registered swatches, identifies retired colours and returns approved pairs. The 24-pixel border check is a layout heuristic.
- Text-region measurements require an opaque, two-colour sample with a uniform outer halo. A numerical ratio can be displayed before confirmation, but a text-contrast pass also requires the operator to confirm that the marked region contains text on a flat background. The pixel inspector rejects ambiguous, antialiased, multicolour, gradient, transparent and detected halftone regions. Missing bounds, ambiguous texture and mixed samples require manual review.
- Saved pairs carry a text or component role and target. A 3:1 pair is restricted to large text, a large heading or a UI component. Image text retains a conservative 4.5:1 floor because pixel dimensions alone do not establish rendered type size. Threshold comparisons use the unrounded ratio.
- Logo screening compares a marked regionÃ¢â‚¬â„¢s proportions and pixel template with active registered logos. Human review covers uncertain matches. Screening covers the marked regions and does not certify an artwork or page for WCAG conformance. [W3C contrast guidance](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

## Receipts, decisions and verification

Every saved campaign body has a revision number. Updates to the current API include `expected_revision`. A stale editor receives HTTP 409. The server serialises configuration changes and workflow writes per workspace in PostgreSQL. SQLite uses a write transaction for mutations.

A campaign receipt signs the input hash, configuration hash, completed result, user, workspace, revision and timestamp. The input includes the title, copy, team, alt text, marked regions, external-review choice and actual image digest. The configuration includes the brand profile and version, rules, facts, logo registrations, swatches, pairs, brand-book passages, verified model bundle and audit policy version. Re-auditing after a save or rulebook edit is mandatory. A standalone surface receipt cannot be substituted for a campaign-revision receipt.

| Gate | Outcome |
|---|---|
| READY | An independent reviewer may approve the submitted revision. |
| REQUIRES_OVERRIDE | Remaining warnings or errors require a reviewer note of at least 10 characters. The approval binds the note and category to the exact acknowledged findings. |
| BLOCKED | A missing, stale or invalid receipt, unavailable required audit or hard stop prevents release. An exception decision cannot bypass this gate. |

A change request requires a reason. The creator saves a new revision before resubmission. Creator exceptions use RULE_UNCLEAR, CHANNEL_EXCEPTION or FALSE_POSITIVE. A reviewer or manager records the outcome and a note. Approval locks the campaign. Word comparison reconstructs both texts, and the finding comparison preserves duplicate occurrences.

The **Trust Certificate** is a signed approval snapshot. Its HMAC-SHA256 signature covers UTF-8, sorted-key canonical JSON, including the snapshot ID, campaign and revision, receipt signature and result hash, brand configuration hash, reviewer, approval time and override details. Public verification recomputes the signature and checks the record identity. The public projection omits campaign copy, comments and the reviewerÃ¢â‚¬â„¢s private note. The authenticated PDF includes the reviewerÃ¢â‚¬â„¢s decision and QR.

The service operator holds the HMAC key. Verification establishes integrity under that key. It supplies neither blockchain consensus nor independent third-party attestation. Changing the key makes old signatures unverifiable. Keep database backups and signing-key backups together in your recovery plan.

## HTTP and compatibility

Authenticated requests use `Authorization: Bearer <token>` and `X-Brand-ID: <workspace-id>`. Omitting the workspace header selects the enterprise workspace, subject to membership. The API schema is at `/openapi.json`. Application errors include `error.code`, `error.message` and the legacy `detail` field.

| Area | Endpoints |
|---|---|
| Access | `/api/auth/settings`, `/api/auth/login`, `/api/auth/demo/{persona}`, `/api/auth/me`, `/api/brands` |
| Brand management | `/api/brand`, `/api/rulebook`, `/api/rulebook/{kind}`, `/api/rulebook/{kind}/{code}`, `/api/exchange/{export,preview,apply}` |
| Campaigns | `/api/campaigns` and `/api/campaigns/{id}`, with `audit`, `submit`, `review`, `comments`, `exceptions`, `diff` and `certificate.pdf` |
| Audit surfaces | `/api/preflight`, `/api/audit`, `/api/images`, `/api/vision/inspect`, `/api/cms/check` |
| AI Lab | `/api/rag/{ask,search,ingest,documents}`, `/api/inkloom/{predict,analyze,batch,model-info}`, `/api/tests/run` |
| Governance | `/api/insights`, `/api/audit-log`, `/verify/{id}`, `/api/verify/{id}` and `/verify/{id}/qr.png` |
| Operations | `/api/health`, `/docs`, `/openapi.json` |

Original guideline, fact, draft, action, comment, image, CMS, Inkloom, RAG, test and PDF routes remain available. Privileged calls require authentication. Legacy identity fields on draft actions and comments are ignored. Older clients can submit a saved draft with `action: "SUBMIT"` before reviewer approval. Approval can return 409 or 422 when evidence or an override note is missing. Client-supplied scores never authorise a certificate. Unapproved content can download a server-computed **Preflight report**. The original Round 2 and Round 3 PDFs remain available as historical documents.

## Database and Render

1. Provision a PostgreSQL database in Neon or Render. Give the service database account permission to create the application tables and indexes. Copy its connection string into the private `DATABASE_URL` environment variable. Use the providerÃ¢â‚¬â„¢s TLS settings, such as `sslmode=require` for an external Neon connection.
2. Push the extracted project to your own repository and create a Render Blueprint from `render.yaml`. The build installs pinned direct dependencies and verifies the model. The start command runs one Uvicorn worker. Render generates separate JWT and HMAC secrets on initial provisioning.
3. Set `PUBLIC_BASE_URL` to the canonical HTTPS origin or leave it unset to use `RENDER_EXTERNAL_URL`. The QR uses this configured origin. Keep the keys stable across deployments. Enable demo login only on an intentionally shared demonstration instance.
4. Startup applies the versioned migrations. To apply them separately, run `python -m scripts.migrate` with the same database settings. Create individual accounts from a trusted machine or administrative shell against that database. Visit `/api/health` to check database connectivity and Inkloom availability.

`schema_versions` records completed steps. The initial step creates tables and inserts seed data once. A second step registers the fictional publisherÃ¢â‚¬â„¢s stamp without replacing an existing registration. Repeated starts preserve edited and deleted rules, account passwords and campaign history. PostgreSQL startup takes a transaction-level advisory lock. Future column changes require an explicit, versioned migration alongside the model change. `create_all` by itself only creates missing tables. Back up the database before a schema upgrade.

Local SQLite persists in the working directory. Production startup requires PostgreSQL because RenderÃ¢â‚¬â„¢s free filesystem is ephemeral. Free services can spin down after 15 minutes of inactivity, and the next request can take about a minute to wake the service. Actual startup time varies. [Render free service documentation](https://render.com/docs/free)

### Environment variables

| Variable | Behaviour |
|---|---|
| `DATABASE_URL` | Local default is `data/techfusion.sqlite3`. Production accepts a PostgreSQL connection string, including `postgres://` and `postgresql://`. |
| `JWT_SECRET` | Private signing key, at least 32 bytes. Tokens expire after two hours. |
| `CERTIFICATE_SECRET` | Separate private signing key, at least 32 bytes. Protect and retain it for verification. |
| `DEMO_LOGIN_ENABLED` | Explicit `true` enables the three shared identities. Default is false unless the local first-run bootstrap generates a demo configuration. |
| `DEMO_CREATOR_PASSWORD`, `DEMO_REVIEWER_PASSWORD`, `DEMO_MANAGER_PASSWORD` | Optional ordinary-login passwords for demo accounts at first seed. Otherwise a random undisclosed password is hashed. One-click login is controlled separately by the demo flag. |
| `CORS_ORIGINS` | Comma-separated exact browser origins. Empty uses same-origin access. Wildcard configuration is rejected. |
| `PUBLIC_BASE_URL`, `RENDER_EXTERNAL_URL` | Canonical public origin for QR verification. Local fallback is `http://127.0.0.1:8000`. |
| `LLM_PROVIDER` | `none` by default, or `openai` / `gemini`. An enabled provider still requires per-draft consent. |
| `SARVAM_ENABLED` | `false` by default locally. Enables Bhasha Bridge for Indic/vernacular audits. |
| `SARVAM_API_KEY` | Private Sarvam AI API subscription key. Read only from environment; never logged or exposed. |
| `SARVAM_TRANSLATE_MODEL` | Translation model ID (`mayura:v1` default; supports `sarvam-translate:v1`). |
| `SARVAM_STT_MODEL` | Speech-to-text model ID (`saaras:v3` default; supports `saaras:v4`). |
| `SARVAM_TTS_MODEL` | Text-to-speech model ID (`bulbul:v3` default; supports `bulbul:v4-flash`). |
| `SARVAM_CHAT_MODEL` | Chat & explanation model ID (`sarvam-105b`). |
| `SARVAM_DAILY_CHAR_CAP` | In-process daily character cap per workspace (default `50000`). |
| `OPENAI_API_KEY`, `OPENAI_MODEL` | Optional OpenAI credentials and model ID. Default model ID is `gpt-4o-mini`. |
| `GEMINI_API_KEY`, `GEMINI_MODEL` | Optional Gemini credentials and model ID. Default model ID is `gemini-2.5-flash`. Select a model available to your account. |
| `AUTH_RATE`, `AUDIT_RATE` | Defaults of 15 authentication attempts per network peer and 30 audits per account per minute. A busy execution slot returns a retryable response. |
| `INKLOOM_MODEL_PATH` | Optional complete inference-bundle directory with its SHA-256 manifest. |
| `APP_ENV`, `RENDER` | Production mode or the Render runtime requires PostgreSQL and externally provided keys. |
| `HOST`, `PORT` | Local bind default `127.0.0.1:8000`. Render listens on its assigned port. |
| `TOKENIZERS_PARALLELISM`, `OPENBLAS_NUM_THREADS` | Single-worker blueprint uses `false` and `1` to bound CPU and memory. |
| `ACCOUNT_PASSWORD` | Optional private input for the account-creation command. Interactive password entry is the default. |
| `TF_TEST_PG_URL` | Optional disposable PostgreSQL database for pytest. Each API fixture creates and removes its own unique schema. |

## Verification

From the project directory with the dependencies installed:

```sh
python -m pytest -q
python -m scripts.verify_model
python -m scripts.evaluate
python test_inkloom.py
```

The release contains **102+ pytest cases**, including all original checks and 11 comprehensive offline Bhasha Bridge checks. An individual Manager can invoke diagnostics outside production. Diagnostics use temporary databases and fresh test secrets. Its result reports executed counts and actual failures. Only one expensive preflight or diagnostic operation runs at once per service process. The classifier uses small inference batches.

For optional browser acceptance checks, use a disposable demo database. Install Playwright and a Chromium browser in a development environment, start the app, and run `python scripts/browser_smoke.py --base http://127.0.0.1:8000`. `CHROMIUM_PATH` can select a local executable. This script creates a campaign, approves it and adds a rule. See `CHANGE_REPORT.md` for the measured release results.

## Security and known limitations

- **Identity and isolation.** Role and workspace membership come from database records. The browser keeps a short-lived bearer token in session storage. Self-service email recovery is available. Sessions use two-hour bearer tokens. A reverse proxy can make several users share a peer-based login limit.
- **Privacy.** Optional outbound copy review masks emails, Indian mobile numbers, UPI IDs, Aadhaar-shaped and PAN-shaped strings, and Luhn-valid card numbers. Each request gets its own placeholder map, and matching placeholders in returned text are restored. This is pattern-based, non-exhaustive masking. Names, contextual identifiers and uncommon formatting can remain visible to a provider. Stored campaign evidence can contain the original sensitive text.
- **Uploads and output.** Requests are bounded at 5 MiB, image uploads at 4 MiB, copy at 12,000 characters and neural audits at 120 sentences. The tokenizer truncates individual inputs at 256 tokens. PDF generation escapes user content. The application serves same-origin assets, specifies a content-security policy and uses safe DOM text rendering.
- **Audit scope.** Numeric comparisons are lexical and unit-aware. Negation, unusual date formats, complicated units and multiple plausible fact matches need editorial judgement. Dates with slashes use day/month/year. Retrieval similarity does not establish a passageÃ¢â‚¬â„¢s truth. Flesch is English-specific. Regex evaluation has a time and match budget.
- **Image scope.** The inspector uses manual region location and a conservative pixel test. It can send antialiased text to manual review. It cannot establish the identity of an unmarked glyph, guarantee logo authenticity, evaluate every unmarked region, determine legal conformance or certify WCAG accessibility.
- **Review evidence.** HMAC protects signed records while the signing secret is protected. Operator compromise or key loss affects trust. Historical approvals from the old demo have no retrospectively issued certificate.
- **Insights.** Audit counts include durable audits and retained standalone vision receipts. RAG and CMS previews return transient receipt IDs. Team and workspace compliance use each campaignÃ¢â‚¬â„¢s latest audited current revision and the findings recorded at audit time. A clean revision contains no warnings or errors. Two or more acknowledgements of a rule trigger a wording-review suggestion. Team labels are supplied by editors.
- **Scale and deployment.** One worker, a small in-process retrieval cache and in-process rate limits suit a demonstration service. Large libraries, long-running concurrent traffic and hosted Render performance require separate load testing. Optional provider adapters were verified at the masking and transport boundary with a test double. No live provider credentials or hosted Render deployment were used for this release.

## Roadmap

Key rotation with a verification key ring, organisation identity integration, an opt-in OCR region locator, and a larger independently labelled evaluation corpus are candidates for a future release.

## Individual accounts

Set the variables below before running the app. Open /signup, confirm the email using the button in the message, then sign in. Self-registration creates a Creator. Use python -m scripts.account for verified individual staff. Passwords require 12 characters and at most 72 UTF-8 bytes. The offline password filter includes hashed entries from the SecLists common credential corpus (github.com/danielmiessler/SecLists) and additional common phrases. For password recovery, post the email to /api/auth/forgot-password. Signed-in users can change their password or call /api/auth/logout-everywhere. Password changes and role changes revoke earlier sessions.

| Variable | Use |
|---|---|
| SIGNUP_ENABLED | Defaults to false. Set true to open registration. |
| SIGNUP_DEFAULT_WORKSPACES | Comma-separated workspace IDs, default fieldnote. An empty value grants no memberships. |
| SIGNUP_ALLOWED_DOMAINS / SIGNUP_BLOCKED_DOMAINS | Optional exact domain lists. Blocking takes precedence. |
| SIGNUP_DAILY_EMAIL_CAP | Default 200 combined delivery reservations per UTC day. Failed sends count. |
| EMAIL_BACKEND | console for local development, resend or brevo for production. |
| EMAIL_API_KEY / EMAIL_FROM | Provider credential and verified sender email. |
| PUBLIC_BASE_URL | Explicit public HTTPS origin in production. |
| TRUSTED_PROXY_IPS | Explicit immediate proxy IPs or networks. With no value, clients behind one proxy share its IP quota. |
| TURNSTILE_SECRET | Optional server-side challenge for clients supplying turnstile_token. The plain HTML form requires this setting to be off. |
| JWT_SECRET / CERTIFICATE_SECRET | Separate values of at least 32 bytes required in production and on Render. |

Use the HTTPS email APIs because free-tier hosts may restrict outbound SMTP. Email is dispatched after database commit. A provider failure is logged and the public response stays generic. Resend verification if a message does not arrive. Local console delivery prints sensitive development links. Keep proxy and hosting access logs free of query strings. Verification links expire after 24 hours, reset links after 30 minutes. GET only opens the form. Unverified accounts older than seven days are removed at startup. Per-IP and per-address rate counters are process-local for the supported one-worker deployment. The global daily delivery quota is durable. Test with python -m pytest -q.

### Storage, diagnostics and certificate settings

| Variable | Default and effect |
|---|---|
| IMAGE_QUOTA | 48 distinct stored images per workspace. Identical uploads reuse the existing image. |
| DOCUMENT_QUOTA | 96 passages per workspace, including seeded passages. An upload that would exceed the limit is rejected atomically. |
| CERTIFICATE_KID | Current signing key identifier, default legacy. Set a new identifier when rotating the signing secret. |
| CERTIFICATE_PREVIOUS_KEYS | Secret JSON mapping retired identifiers to verification keys. When upgrading older certificates, retain the old key under legacy. |

### TrustGraph (Neo4j AuraDB) settings

PostgreSQL is the source of truth; Neo4j holds a derived projection of rulebook content, hashes and IDs, never draft text.

| Variable | Default and effect |
|---|---|
| NEO4J_URI | `neo4j+s://<id>.databases.neo4j.io` URI for AuraDB instance. |
| NEO4J_USERNAME | Neo4j username (typically `neo4j`). |
| NEO4J_PASSWORD | Neo4j instance password. |
| NEO4J_DATABASE | Target database name, defaults to `neo4j`. |
| GRAPH_SYNC_ENABLED | Defaults to `false` (offline mode). Set `true` to enable background outbox synchronization. |
| GRAPH_MAX_NODES | Capacity guard, defaults to `150000` (Aura Free threshold is 200k). Pauses creation when exceeded. |
| GRAPH_RECEIPT_RETENTION_DAYS | Audit retention pruning, defaults to `90` days. Detach-deletes old receipts. |
| GRAPH_HMAC_SECRET | Secret key for deterministic user pseudonymization (`pseudo_id`). |

Public verification is limited to 60 requests per minute per network peer across HTML, JSON and QR routes. A named Manager can POST /api/certificates/{id}/revoke within their workspace. The public page shows revocation and the server blocks subsequent certificate PDF downloads. Previously downloaded PDFs point back to the live verification page. Historical audit events without a recorded user ID retain their display name. Standalone vision receipts expire after 24 hours and are pruned on startup or the next standalone vision check. RAG and CMS previews do not add database receipts. Campaign receipts retain their existing lifetime.

Normalized receipt summaries and indexes are built during startup migrations. Back up the database and allow time for existing receipt history to be processed. PostgreSQL connections use a 15-second statement timeout, 3-second lock timeout and 900-second pool recycle. Uvicorn access logging is disabled to keep verification links out of request logs. Application operational records use generated request IDs. Provider errors record the exception type without user text or credentials.


## Credit System & Payments

TechFusion includes an enterprise-grade per-action credit ledger system with Razorpay payment integration, subscription plans, top-up packs, and an append-only audit trail. Credits are consumed whenever AI-powered endpoints are invoked; every deduction is atomic, idempotent, and backed by a two-phase reserve/commit/auto-refund lifecycle.

### Required Environment Variables

Configure these environment variables in your deployment environment (e.g., Render Dashboard → Environment):

| Variable | Description |
|---|---|
| `RAZORPAY_KEY_ID` | Razorpay API Key ID (e.g. `rzp_test_*` for Test Mode, or `rzp_live_*` for Production) from dashboard.razorpay.com → Settings → API Keys. |
| `RAZORPAY_KEY_SECRET` | Razorpay API Key Secret. **Never commit this secret.** |
| `RAZORPAY_WEBHOOK_SECRET` | Webhook secret configured in Razorpay dashboard → Settings → Webhooks. Used for HMAC-SHA256 signature verification over raw request bytes. |
| `STARTER_CREDITS` | Free credits granted on verified account signup. Default: `20`. |
| `CRON_SECRET` | Shared secret header required to invoke the maintenance cron endpoint `/api/cron/process-expiries`. Generate with `python -c "import secrets; print(secrets.token_hex(32))"`. |
| `ADMIN_TOTP_SECRET` | Base32 TOTP secret for mandatory two-factor authentication on sensitive admin adjustments. Generate with `python -c "import pyotp; print(pyotp.random_base32())"`. |

### Razorpay Setup (Test Mode)

1. Create or log in to your account at [https://dashboard.razorpay.com](https://dashboard.razorpay.com).
2. Switch to **Test Mode** using the toggle in the top navigation bar.
3. Navigate to **Settings → API Keys → Generate Test Key**. Copy the Key ID and Key Secret to `RAZORPAY_KEY_ID` and `RAZORPAY_KEY_SECRET`.
4. Navigate to **Settings → Webhooks → Add New Webhook**:
   - **Webhook URL**: `https://techfusion-governance.onrender.com/api/billing/webhook`
   - **Secret**: enter a high-entropy random string and copy it to `RAZORPAY_WEBHOOK_SECRET`.
   - **Active Events**: `payment.captured`, `payment.failed`, `subscription.charged`, `subscription.cancelled`, `refund.created`, `refund.processed`, `payment.refunded`.
5. Test payments in checkout use standard test credentials:
   - **Card Number**: `4111 1111 1111 1111`
   - **Expiry**: Any future date (e.g. `12/30`)
   - **CVV**: `123`
   - **OTP**: Any 4- or 6-digit OTP (e.g. `123456`)

### Webhook Registration & Idempotency

- Webhook endpoint: `POST https://techfusion-governance.onrender.com/api/billing/webhook`
- The endpoint inspects `request.body()` in its **raw unparsed byte stream** before any JSON parsing takes place, verifying the `X-Razorpay-Signature` HMAC-SHA256 digest with constant-time equality.
- Events are checked against the `processed_webhook_events` database table. Replayed or duplicated events are recorded once and responded to with `{"status": "idempotent_skip"}` without double-granting credits.

### Configurable Action Costs

Credit costs are stored in the database (`credit_action_costs` table) and can be modified dynamically without code changes:

| Action | Action Key | Default Seed Cost | Description |
|---|---|---|---|
| Governance / brand check | `governance_check` | 1 credit | Full rulebook audit preflight check |
| AI content generation | `content_generation` | 2 credits | Studio AI rulebook-compliant rewrite |
| Indic language rewrite | `indic_rewrite` | 1 credit | Bhasha Bridge translation & cultural tone rewrite |
| CMS simulator check | `cms_check` | 1 credit | Document/Figma/WordPress preflight simulation |
| Knowledge base query | `rag_ask` | 1 credit | RAG brand knowledge query answering |
| Image inspection | `image_inspect` | 1 credit | Visual inspector palette & logo ratio check |

**How to adjust action costs:**
1. **Admin UI**: Log in as a MANAGER, navigate to **Credit Admin → Action Costs**, and edit values inline.
2. **REST API**: Send `PUT /api/credits/admin/costs` with payload `{"action_key": "governance_check", "credits_cost": 2}` (requires MANAGER authorization).
3. **Database**: Execute `UPDATE credit_action_costs SET credits_cost = 2 WHERE action_key = 'governance_check';`.

### Plans & Top-up Packs (INR)

#### Monthly Subscription Plans
| Plan | Price (INR) | Credits / Month | Rollover | Best For |
|---|---|---|---|---|
| **Free** | ₹0 | 0 | No | Exploratory testing (starts with 20 starter credits) |
| **Pro** | ₹1,499 | 500 | No (configurable) | Solo creators and professional copywriters |
| **Team** | ₹4,999 | 2,000 | No (configurable) | Workspaces with shared credit pools & member spend caps |

*Plan credits refill at each 30-day billing cycle. By default, unused plan credits expire at cycle end.*

#### One-Time Top-up Packs (Permanent)
| Pack ID | Price (INR) | Amount in Paise | Permanent Credits |
|---|---|---|---|
| `pack_100` | ₹299 | 29900 | 100 |
| `pack_500` | ₹1,199 | 119900 | 500 |
| `pack_2000` | ₹3,999 | 399900 | 2,000 |

*Top-up credits **never expire** and are consumed only after expiring plan credits are exhausted.*

### Spending Order & Balance Architecture

When an action consumes credits:
1. **Target Selection**: If the user is currently working inside a Team workspace and has not reached their monthly member cap, credits are deducted from the **Team shared pool**. Otherwise, credits are deducted from their **Personal balance**.
2. **Bucket Consumption Hierarchy**:
   - **Expiring Buckets First**: Buckets with an `expires_at` timestamp are consumed in order of closest expiration (`expires_at ASC`).
   - **Permanent Buckets Second**: Non-expiring buckets are consumed in FIFO order (`created_at ASC`).
3. **Two-Phase Lifecycle (`credit_guard`)**:
   - `reserve_credits`: Atomically deducts credits and persists a `CreditReservation(status="RESERVED")`. If balance is insufficient, immediately raises `HTTP 402 Payment Required` (`INSUFFICIENT_CREDITS`) without making the AI call.
   - `commit_reservation`: Upon successful completion of the AI task, transitions reservation to `COMMITTED`.
   - `refund_reservation`: If the AI task raises an unhandled exception or times out, the reservation is marked `REFUNDED` and the reserved credits are immediately credited back to their origin buckets.

### Scheduled Background Jobs (Maintenance & Expiries)

An in-process scheduler (`APScheduler`) executes recurring maintenance:
- **Hourly**: Scans `credit_buckets` for past-due `expires_at` dates, marks expired balances to 0, logs `type="expire"` transactions in the ledger, and cleans up any abandoned reservations older than 10 minutes.
- **Monthly**: Refills active plan allowances and applies cycle rollover rules.

For Render's free tier (where inactive web dynos sleep), configure an external cron job or Render Cron Job hitting:
```http
POST https://techfusion-governance.onrender.com/api/cron/process-expiries
X-Cron-Secret: <CRON_SECRET>
```
Schedule: `0 * * * *` (every hour).

### Render Deployment Instructions

1. Push your changes to the master branch.
2. In the [Render Dashboard](https://dashboard.render.com), navigate to your `techfusion-governance` web service.
3. Open **Environment** and add the required environment variables:
   - `RAZORPAY_KEY_ID`
   - `RAZORPAY_KEY_SECRET`
   - `RAZORPAY_WEBHOOK_SECRET`
   - `STARTER_CREDITS=20`
   - `CRON_SECRET`
   - `ADMIN_TOTP_SECRET`
4. The deployment will auto-trigger via `render.yaml`.
5. Once live, open a Render Shell and run:
   ```bash
   python -c "from app.database import connect; from app.seed import migrate; f = connect(); migrate(f)"
   ```
   This runs migration 008, creates all 11 credit tables, seeds default action costs, sets up subscription plans & top-up packs, and grants starter credits to existing accounts.
