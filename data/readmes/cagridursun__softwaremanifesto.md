# Software Labour Manifesto

**https://softwaremanifesto.org** · Türkçe · English · Español · Français · Nederlands · Deutsch

People who design, build, test and maintain software ask for a say in the decisions that are made
while AI changes their work. This repository holds the text, its translations and the website.

**Türkçe:** Yazılımı tasarlayan, geliştiren, test eden ve ayakta tutan insanların, yapay zeka
işimizi değiştirirken alınan kararlarda söz hakkı istediği ortak metin. Soru, görüş ve önerilerini
[Discussions](https://github.com/cagridursun/softwaremanifesto/discussions) sayfasına Türkçe yazabilirsin.

- **Talk about the text:** [Discussions](https://github.com/cagridursun/softwaremanifesto/discussions)
- **Suggest a change to the text:** [open an issue](https://github.com/cagridursun/softwaremanifesto/issues/new?template=suggestion.yml)
- **Fix or improve something:** [CONTRIBUTING.md](CONTRIBUTING.md)
- **Report a security problem privately:** [SECURITY.md](SECURITY.md)

## Licence

| What | Licence |
| --- | --- |
| The manifesto, its translations, summaries and all other texts (`content/`, `config/`, `lib/i18n/`) | [CC BY 4.0](LICENSE-CONTENT) |
| Everything else: code, design, tools | [MIT](LICENSE) |

To credit the text: “Software Labour Manifesto, https://softwaremanifesto.org, CC BY 4.0”, plus a note
if you changed it. Please do not present a changed version as the original. The typeface, Special
Gothic, is installed from npm under the SIL Open Font License.

---

# The website

Website of the *Software Labour Manifesto for the Age of Artificial Intelligence* (Turkish original:
“Yapay Zeka Çağında Yazılım Emeği Manifestosu”). Visitors read the 12 principles, comment on
them, suggest changes, sign a version that is open for signature, share the manifesto or a single
principle, and follow related news and research.

**Version 1.0** of the manifesto is published and open for signature. It was written in Turkish. The site is published in Turkish, English, Spanish,
French, Dutch and German; the Turkish text is the source and prevails over every translation.

By default it runs as a **local preview** with synthetic records. Going live is described step by step
in [docs/launch-runbook.md](docs/launch-runbook.md). The site talks to no external service: no analytics, CAPTCHA,
email, third-party form or paid API.

- Next.js 16 (App Router) · TypeScript · plain CSS
- Local SQLite through `node:sqlite` (no extra package)
- Fonts are installed from npm (`@fontsource`) and served by the site itself; nothing is fetched from elsewhere at run time

All code, file names, identifiers, comments and CLI output are in English. Turkish appears only in
content (the manifesto, its translations’ source, public URL slugs) and in the Turkish dictionary.

---

## 1. Quick start

Requires **Node.js 24 LTS** (22.13 or later works).

```bash
npm install
```

```bash
npm run dev
```

The site opens at `http://127.0.0.1:3000` (`http://localhost:3000` works too). The server binds to
loopback only. Database tables are created on first request; there is no setup step.

Local production build:

```bash
npm run build
```

```bash
npm start
```

End-to-end acceptance test (after a build; runs in temporary directories and never touches
`content/` or `data/`):

```bash
npm run test:acceptance
```

> On Node 22 the console prints `ExperimentalWarning: SQLite is an experimental feature`. It is harmless.

### Commands

| Command | What it does |
| --- | --- |
| `npm run dev` | Development server on `127.0.0.1:3000` |
| `npm run build` / `npm start` | Production build and local production server |
| `npm run typecheck` | TypeScript check |
| `npm run test:acceptance` | End-to-end acceptance test (253 checks). `-- backend` runs only the API part, `-- site` only the pages |
| `npx tsx scripts/editor.ts <command>` | Editor tool (see below) |
| `npm run purge` | Deletes records past their retention period |

> **PowerShell note:** `npm run editor -- ... --summary "..."` does not work in PowerShell, because
> options starting with `--` are consumed by npm. Run the editor tool with `npx tsx scripts/editor.ts ...`.

---

## 2. Project layout

```
app/[locale]/        Pages (principles, versions, participate, privacy, news, sources, terms, contact)
app/api/             Endpoints (status, signature, reaction, suggestion, participation, recovery)
components/          UI components
lib/                 Content parsing, database, security, participation, publishing
lib/i18n/            Locales, dictionaries (tr is the source), formatting helpers
proxy.ts             Locale routing and public URL mapping
scripts/editor.ts    Editor CLI
scripts/acceptance.ts End-to-end test
content/             Manifesto, translations, versions, news, source notes
config/              Data processing configuration (privacy notice source)
deploy/              Container setup for one small server (Compose, Caddy, daily maintenance)
data/                SQLite files and trial versions (git-ignored, created on demand)
```

### Content files

| File | Content |
| --- | --- |
| `content/manifesto/tr.md` | The **single** Markdown source of the manifesto: intro, 12 principles, individual signature, company commitments, source list. Titles and body are never copied into components; pages, share cards and Open Graph images are generated from this file. |
| `content/manifesto/<locale>.md` | Translations (`en`, `es`, `fr`, `nl`, `de`), same structure as `tr.md`. |
| `content/manifesto/meta.json` | Validated metadata: version id, update date, content hash (SHA-256), the **explicit slug mapping** of principles and the state of each translation. |
| `content/leads/<locale>.json` | One-sentence summary of each principle for the overview and share cards. Not part of the signed text. |
| `content/versions/<id>/` | Immutable copy of every version (`tr.md`, translations, `version.json`). |
| `content/versions/changelog.json` | Public change history (date, version, principle, editor’s note). |
| `content/news.json` | News and research selection (Turkish). |
| `content/sources.json` | Kind labels and scope notes for the manifesto’s source list (links are read from `tr.md`). |
| `content/locales/<locale>.json` | Translations of news entries, source notes and change notes. |
| `config/data-processing.preview.json` | Synthetic data processing configuration for the preview; the privacy notice is generated from it. `…preview.<locale>.json` hold its translations. |
| `config/live-template/*.json` | Texts for live use in six languages; only the facts are `FILL_IN`. Copy them to `config/` (git-ignored there) and fill them in. |
| `config/data-processing.example.json` | Annotated example of the same structure. |

### Principle addresses

A principle’s address (`/ilkeler/<slug>`) is not derived from its title. It comes from the mapping in `meta.json`:

```json
{ "no": 3, "id": "productivity-gains", "slug": "verimlilik-hedefleri-ve-kazanimlarin-paylasimi", "aliases": [] }
```

- `no`: order in the text (`## 3. ...`). A mismatch with the text is reported as an error.
- `id`: permanent key that reactions and suggestions are attached to. Do not change it.
- `slug`: public address. It stays the same when the title or text changes, in every locale.
- `aliases`: if you deliberately change a slug, list the old one here; old links redirect.

If a principle is removed or merged, delete its row from `meta.json` and renumber. Archived versions
carry their own mapping, so `/surumler/<id>` keeps showing the text, and the removed principle’s own
address shows it from the last version that contained it.

---

## 3. Languages

| Locale | URL prefix | Public path segments |
| --- | --- | --- |
| Turkish (source) | none | `/ilkeler`, `/surumler`, `/katilim`, `/gizlilik`, `/gundem`, `/kaynaklar` |
| English, Spanish, French, Dutch, German | `/en`, `/es`, `/fr`, `/nl`, `/de` | `/principles`, `/versions`, `/participate`, `/privacy`, `/news`, `/sources` |

- Code always works with the internal (English) route names. `routePath(locale, '/news')` produces the
  public URL and `proxy.ts` maps it back. Public segments per locale are defined in
  `PUBLIC_SEGMENTS` (`lib/i18n/locales.ts`); treat them as permanent once published.
- The visitor’s language is never guessed: no cookie, no redirect by browser language. The language
  switcher links to the same page in the other locales.
- `SITE_LOCALES=tr,en` publishes only the listed locales (Turkish is always on).
- With `PUBLIC_SITE_URL` set, pages emit `hreflang` links for every published locale plus `x-default`.

### Interface strings

`lib/i18n/tr.ts` is the source dictionary; the other dictionaries must have the same shape (enforced
by the `Dictionary` type). `{name}` is a placeholder; `<b>`, `<c>`, `<a>`, `<a1>`, `<a2>` are rendered
by the `RichText` component. To add a locale: add it to `LOCALES` and the related tables in
`lib/i18n/locales.ts`, add a dictionary, register it in `lib/i18n/index.ts`, add
`content/manifesto/<locale>.md`, `content/locales/<locale>.json` and the privacy notice translation.

### Translations of the manifesto

- Every translation records which Turkish text it was made from (`sourceHash`) and its own
  `contentHash` in `meta.json`.
- States: `current`, `stale` (the Turkish text changed since), `inconsistent` (file edited without
  approval), `missing` (Turkish text is shown, marked as such).
- A translated page always states that the Turkish text prevails. **Signing in a locale is only
  possible while its translation is current**; otherwise the visitor is pointed to the Turkish text.
- A signature request carries the locale and the content hash of the text that was read; the server
  verifies both. The signature and consent records store that locale.
- Version snapshots hold frozen copies of the translations. A current copy inside a snapshot is
  never changed; a corrected translation is published with a new version id.

```bash
npx tsx scripts/editor.ts translation status
```

```bash
npx tsx scripts/editor.ts translation approve en,de
```

> **Review status:** the five translations of the manifesto, the interface, the news summaries and
> the privacy notice were produced without native-speaker review. Have them reviewed before
> publishing, and use `SITE_LOCALES` to publish only reviewed locales.

---

## 4. Changing the text and bumping the version

A published version never changes. To revise the manifesto, the editor prepares the next version in the
working text and then publishes it (section 5). The editor tool calls this working text `draft`; readers
never see it on the live site.

The version id changes **together with** the content:

1. Edit `content/manifesto/tr.md` (and `meta.json` if principles were added or removed). Update the
   translations you can.
2. Seal the working text and record the change:

```bash
npx tsx scripts/editor.ts draft seal 1.1-draft --summary "Retention period added to the privacy principle." --principle mahremiyet --locales en,de --reviewed
```

This validates text and mapping, writes the content hash to `meta.json`, creates the immutable copy
under `content/versions/1.1-draft/` and appends a row to `changelog.json`. `--locales` names the
translations you updated for the new text (`all` for every locale); the rest become `stale`.

More than one principle changed in the same version:

```bash
npx tsx scripts/editor.ts draft note --summary "Attribution sentence simplified." --principle acik-kaynak-ve-topluluk-emegi --reviewed
```

If you change the text without sealing, the site notices: the home page shows an editor warning and
signing closes.

```bash
npx tsx scripts/editor.ts draft validate
```

```bash
npx tsx scripts/editor.ts status
```

Change notes are written in the language of your choice; translations of a note go into
`content/locales/<locale>.json` under `changelog` (untranslated notes are shown as written).

### Re-identification check

`--summary` is published in the public change history. The tool rejects notes containing an email
address, a user handle, a link, a long number sequence, quotation marks, a submission id or a
fragment of raw suggestion text. The automated check is only an aid: `--reviewed` means the editor
has checked that the note contains no name of a person or workplace and no detail that could single
out the person who made a suggestion. Without it the command prints the checklist and stops.

---

## 5. Versions and signatures

Version 1.0 is the first published version. Visitors can read, share and sign it, suggest changes and
comment. A sign button appears only where a signature can really be given (`canSign` in `lib/view.ts`).

- Each principle has a short comment thread: public, without names, text only (2–500 characters, no links), one separate consent choice (`comment` purpose). On the home page the "N comments" toggle of each principle expands the thread in place (composer, newest 3, then "view all" loads the rest in the same place); the principle page shows the same thread open at `#comments`; there is no separate comments page. Authors delete their own comments in place or from the records page; the editor moderates with `comment list|hide|unhide|delete` and `report list|dismiss`. Every comment has a report form. In live mode comments are **off** until `purposes.comment.enabled` is `true`; have a lawyer check the duties of a site that hosts public comments first. `comment seed-demo` adds 5 synthetic comments to principle 1 in the preview database.
- A signature belongs to the version that was read. The request is verified against version id and
  content hash; if the version is closed or changed, nothing is recorded and the visitor is pointed
  to the current text.
- The live site lists published versions only (`publicVersions` in `lib/content.ts`).
- Signatures are never carried over to a new version. Earlier published texts stay at `/surumler/<id>`.

### Local preview: the trial version

In preview mode the app marks a copy of the current sealed text as a **trial version**
(`1.0-draft` → `1.0-trial`) so that signing and withdrawing can be exercised end to end. The copy
lives in `data/trial-versions/`, its records in `data/preview-trial.sqlite`; nothing from the trial
ever reaches the live database (`data/manifesto.sqlite`).

### Live use: publishing a version

In live mode signing is enabled only for a version the editor explicitly opened. This is how the next one is
published; opening it closes the previous version:

```powershell
$env:SITE_MODE = 'live'
npx tsx scripts/editor.ts version open 1.1 --summary "What changed since 1.0." --reviewed
```

---

## 6. Reviewing suggestions (editor)

Suggestions are private unless `purposes.suggestion.publishToGitHub` is `true` in the data processing
configuration. While it is on, each new one is opened as an issue by a GitHub App (`lib/github.ts`), without
anything that points to its author; withdrawing it removes the issue, and older private suggestions are never
published. The consent text must name GitHub, otherwise collection stays closed. Setup: `docs/launch-runbook.md`.

While suggestions are private, raw text is only readable through this local tool. There is no public
endpoint, admin screen or list; the tool does not work over the network and sends nothing to external services.

```bash
npx tsx scripts/editor.ts suggestion list
```

```bash
npx tsx scripts/editor.ts suggestion show <id>
```

```bash
npx tsx scripts/editor.ts suggestion status <id> accepted --rationale "Will be handled together with the learning-time principle."
```

```bash
npx tsx scripts/editor.ts suggestion implemented <id> --version 1.1-draft
```

```bash
npx tsx scripts/editor.ts suggestion delete <id> --yes
```

- `<id>` may be the full id or a unique prefix. The list shows the interface locale each suggestion was written in.
- Statuses: `under-review` (initial), `in-consideration`, `accepted`, `not-included`. The last two
  require `--rationale`, which only the author sees on their own **Take part** screen.
- Accepting only records the editorial decision. The text changes when the editor edits `tr.md` and publishes a new version.
- Do not paste `suggestion show` output into the repository, shared documents or external AI services.

---

## 7. Adding a news entry

Add an object to `records` in `content/news.json` and update `lastUpdated`:

```json
{
  "id": "publisher-short-topic-2026-12",
  "title": "Türkçe başlık",
  "originalTitle": "Original headline",
  "publisher": "Publisher",
  "link": "https://example.org/article",
  "date": "2026-12-03",
  "kind": "research",
  "topics": ["education", "productivity"],
  "digest": "One or two sentences in Turkish, written after reading the source’s own page.",
  "limit": "One sentence on the sample or the limits of the claim, when it matters.",
  "verification": "When and how title and date were checked."
}
```

- `date`: `YYYY-MM-DD`, or `YYYY-MM` when the source gives only a month (shown as “October 2026”; no day is invented).
- `kind`: `news`, `research`, `analysis`, `field-report`, `institutional-view`. Topics and kinds are defined at the top of the same file.
- Translations go into `content/locales/<locale>.json` under `news.records.<id>`; an entry without one is shown in Turkish.
- Do not present statements by company executives as market-wide findings; say whose assessment it is in `limit`.
- Never copy a source’s full text, paywalled content or images. The site sends no request to publishers when it loads.

**Verification note for the initial selection (12 November 2026):** the DORA, Anthropic, Daniel
Stenberg and Microsoft Research pages were opened and checked. `reuters.com` was closed to automated
access, so the two Reuters stories were confirmed from Reuters-bylined syndicated copies; the links
are the original Reuters URLs.

---

## 8. Settings

Settings are environment variables (see `.env.example`; copy it to `.env.local`).

| Variable | Default | Meaning |
| --- | --- | --- |
| `SITE_MODE` | `preview` | `preview`: synthetic data, trial version, separate database. `live`: real participation. |
| `PUBLIC_SITE_URL` | empty | Real HTTPS address of the site. Empty: no share links. `http://`, `localhost` and private network addresses are rejected. |
| `SEARCH_INDEXING` | empty | `on` (with `PUBLIC_SITE_URL`) opens search indexing. Record management and the API are always closed. |
| `TRUSTED_PROXY` | empty | `on` only behind a proxy that writes `X-Forwarded-For` itself (the Caddy setup in `deploy/`). |
| `PUBLIC_REPOSITORY_URL` | empty | `https://github.com/<owner>/<name>`. The contact page links to its Discussions and the footer to the source code. |
| `SECURITY_CONTACT` | empty | `mailto:` or `https:` contact published in `/.well-known/security.txt`. |
| `SITE_LOCALES` | all | Comma-separated published locales. |
| `CONTENT_DIR`, `DATA_DIR`, `CONFIG_DIR` | `./content`, `./data`, `./config` | Relocate directories. |

---

## 9. Sharing: X, LinkedIn, Instagram

Visitors complete every share on their own device. The site never posts on anyone’s behalf and never
reports an opened window as “published”.

- **X:** opens the share screen with editable text and the public link.
- **LinkedIn:** opens the share window with the link only; a “Copy text” button covers the text.
- **Image card:** 1080×1920 story and 1080×1350 post card preview, PNG download, “Copy caption”. Where
  `navigator.canShare({ files })` is supported, “Share on device” opens the device’s share sheet.
- **Copy link:** copies the page’s address in the current locale; without clipboard permission a selectable field is shown.
- Share data only ever contains the public address and generic text, never a record id or recovery code.

**Verifiable locally:** without `PUBLIC_SITE_URL` only the link can be copied, and the card preview works;
PNG generation in both sizes with text fitted to the card; metadata (`og:url`, `canonical`,
`hreflang`, `og:image`, `og:locale`) with `PUBLIC_SITE_URL` set (acceptance test, section 17);
1200×630 Open Graph images.

**Needs a live URL or a real phone:** X and LinkedIn windows with the real address and card
scraping by those platforms; the device share sheet and whether Instagram appears in it; the
`Secure` / `__Host-` cookie over HTTPS.

---

## 10. How participation works

- **Identity:** on first participation the server creates a random browser ID kept in an `HttpOnly`,
  `SameSite=Lax` cookie (`Secure` over HTTPS). Only a SHA-256 hash of the cookie token is stored.
  Readers get no cookie.
- **One record:** one signature per browser ID and version (`UNIQUE (participant_id, version_id)`);
  repeats and double clicks create nothing new. People are not recognised by IP address or device
  fingerprint. The counter shows browser-based records and the interface says so.
- **Recovery code:** a 25-character (125-bit) code shown once. Only its hash is stored. It is sent by
  **POST** only; never in a URL, share card or log. A wrong code and a missing record get the same reply.
- **Own records:** on the *Take part* page visitors see only their own signature, suggestions and
  reactions; they can download them as JSON, correct, withdraw one by one or delete everything.
- **Withdrawal:** the record is deleted and leaves the total. If nothing else is left, the browser
  ID, consent records, sessions and recovery hash are deleted too.
- **Suggestions:** linked to the version that was read, stored as “under review”. Raw text is never
  published and never rendered as HTML.

---

## 11. Data protection (KVKK and GDPR): design notes and go-live checklist

> This section describes **product design assumptions**. It is not legal advice or a statement of
> compliance, and the interface deliberately shows no “KVKK/GDPR compliant” badge. The data
> controller verifies everything below before live processing starts.

### 11.1 Why collection starts closed in live mode

With `SITE_MODE=live` the app validates `config/data-processing.json`. If it is missing, has an empty
field, still contains `FILL_IN`, has `synthetic` other than `false`, or lacks the controller’s approval:

- signature, reaction and suggestion endpoints return `503`, forms show a “closed” notice, no cookie is set;
- reading, news, sources, versions and sharing keep working;
- access, download and erasure of existing records stay available.

```powershell
$env:SITE_MODE = 'live'
npx tsx scripts/editor.ts status
```

Translations of the notice and consent texts go into `config/data-processing.<locale>.json`. Without
one, that locale shows the Turkish text marked as such — provide translations for every locale you
publish, or restrict `SITE_LOCALES`.

### 11.2 Data inventory

| Data | Where | Purpose | Note |
| --- | --- | --- | --- |
| Random browser ID | `participants.id` | Link records to a browser | No name; still personal data while linkable |
| Session token hash | `sessions` | Access to own records | The token itself lives only in the cookie |
| Recovery code hash | `participants.recovery_hash` | Access from another device | The code is never stored in plain text |
| Signature: version, content hash, locale, time | `signatures` | Support per version and its total | May reveal opinions (see 11.4) |
| Reaction: principle or text, time | `reactions` | Support given before signing existed; no longer offered | Not a signature |
| Comment: principle, text, locale, time | `comments` | Public, anonymous comment | Free text; the author is never shown, only the author’s browser sees which comments are theirs |
| Suggestion: title, text, rationale, principle, version, locale, status, editor note | `suggestions` | Editorial review | Free text; may contain unexpected personal data |
| Consent: purpose, text version, notice version, locale, time | `consents` | Record of explicit consent | One row per purpose |
| Security event: kind, time | `security_events` | Abuse monitoring | No identifier, IP or content |
| Tombstone: id hash, kind, time | separate file | Re-apply deletions after a restore | Irreversible hash |

**Not collected:** name, email, phone, employer, social account, date of birth, identity document,
handwritten signature. IP address and user agent are not written to the database or application
logs. For rate limiting, a hash of the network address salted with a per-process random value is
kept in memory only, for at most one hour.

### 11.3 Privacy notice and explicit consent

- The notice at `/gizlilik` is generated from the configuration: controller and representative,
  contact channel, collection method, purposes and legal bases, data categories, recipients, hosting
  and access countries, transfers, retention, data subject rights and complaint routes.
- Every form shows a short summary with a link to the full notice. **There is no “I accept the privacy notice” box.**
- If a purpose’s basis is `explicit-consent`, a separate, never pre-ticked choice is shown for that
  purpose. When signing, the personal data choice and the statement of support are separate steps.
- Consent records keep purpose, consent text version, notice version, the locale shown and the time.
  Bump `consentTextVersion` when the text changes; the choice is asked again.
- Taking part is not a condition for reading or sharing.
- The preview **assumes** explicit consent for all three purposes. The controller decides the right
  basis per purpose; with `legitimate-interest` or `other` no consent box is shown.

### 11.4 Special categories of data

A signature under a labour manifesto, support for a principle, or free text about working conditions
may, in some contexts, reveal philosophical beliefs, trade union leanings, health or workplace
information. Whether Article 9 GDPR / Article 6 KVKK applies, and under which condition processing is
lawful, **is for the data controller to assess**; a generic checkbox cannot replace that assessment.
`specialCategoryAssessment` records the outcome per purpose and must be filled in before live collection opens.

Risk-reducing design: no name or contact data; only totals are public (no list of names, no
breakdown by country or employer); the suggestion form asks people not to write personal, health or
confidential workplace information; raw text is visible to the editor only.

### 11.5 Retention, erasure and rights

Retention periods come from the configuration (`purposes.*.retentionDays`, `session.idleDays`,
`securityLog.retentionDays`, `backup.retentionDays`). The preview values are examples.

```bash
npx tsx scripts/editor.ts purge --dry-run
```

```bash
npm run purge
```

The purge deletes expired signatures, reactions, suggestions, sessions and security events, browser
IDs with nothing left, and tombstones older than the backup lifetime. Schedule it daily in production.

| Right | How |
| --- | --- |
| Access, portability | *Take part* → “Download my data (JSON)” |
| Rectification | *Take part* → “Edit” on a suggestion not yet under review |
| Withdrawal, erasure | *Take part* → withdraw individually or “Delete all my records” |
| Lost recovery code | The contact channel in the notice. Records carry no name, so details that single out the record may be asked for; no identity document is requested. The editor can delete a matching suggestion with `suggestion delete`. Signature and reaction records may not be distinguishable; they then expire with `purge`. |

`PRAGMA secure_delete = ON` is set, so deleted rows are overwritten in the database file.

### 11.6 Access and backups

- The preview makes no automatic backups. `data/` is git-ignored; do not copy it into the repository or shared folders.
- In production: restrict the database file to the application user and the editor; keep backups encrypted and limited to `backup.retentionDays`.
- Back up `manifesto.sqlite` together with its `-wal` and `-shm` files (or while the server is stopped). **Do not restore** `tombstones.sqlite` from a backup.

**After restoring a backup**, before the site is reopened:

```powershell
$env:SITE_MODE = 'live'
npx tsx scripts/editor.ts after-restore
npx tsx scripts/editor.ts purge
```

`after-restore` deletes again every record whose id hash is in the tombstone log.

### 11.7 Security measures

- Version, content hash, locale, principle, kind and status values from the client are validated on the server.
- All queries are parameterised; uniqueness and status values are enforced by SQLite constraints.
- Request bodies are limited to 16 KB and must be `application/json`.
- State-changing requests pass a same-origin check (`Origin` / `Sec-Fetch-Site`).
- Rate limits for signatures, reactions, suggestions, recovery attempts and management actions.
- Someone else’s record and a missing record receive the same `404`.
- `/katilim` (and its localized equivalents) and `/api` send `Cache-Control: no-store` and `X-Robots-Tag: noindex`.
- The content security policy only allows the site’s own origin; the site cannot be framed.
- Application logs never contain form content, IP addresses, recovery codes or personal data.

**Check separately at go-live:** the hosting layer (reverse proxy, CDN, platform) keeps its own
access logs, usually with IP addresses; include them in the data flow and the notice. A reverse
proxy must forward `Host` and `X-Forwarded-Proto` correctly.

### 11.8 External services and transfers

The preview uses no external service. For production, list hosting, backup, logging and support
services and their sub-processors under `recipients` and `hosting`. Assess access from or transfer to
other countries separately under Chapter V GDPR and Article 9 KVKK; a single server region or a
generic consent box is not sufficient.

### 11.9 Steps in case of a data breach

1. **Stop:** put the site in maintenance or close participation (`approval.controllerApproved: false` closes the forms; reading stays open).
2. **Preserve:** take an immutable copy of the database, tombstone log and hosting logs.
3. **Assess:** which tables, how many records and which period are affected (`editor.ts status` gives totals); check suggestion texts for personal data.
4. **Notify:** the controller assesses notification duties and deadlines under KVKK and, where applicable, GDPR (authority within 72 hours; data subjects where required). As no contact data is held, notice to data subjects can be given on the site itself.
5. **Invalidate:** reset sessions (emptying `sessions` sends everyone to their recovery code).
6. **Record and fix:** document the incident, its impact and the measures; remove the root cause.

### 11.10 Before going live, the data controller confirms

- [ ] Real identity, address and contact channel of the controller; representative if any
- [ ] Purpose, legal basis and data categories for each purpose
- [ ] Special category assessment and, if needed, the Article 9 GDPR / Article 6 KVKK condition
- [ ] Consent texts and versions, in every published locale
- [ ] Recipients, hosting and access countries, sub-processors
- [ ] Cross-border transfers and their mechanism
- [ ] Retention periods: signatures, reactions, suggestions, sessions, security log, backups
- [ ] Access logs kept by the hosting layer
- [ ] Backup, restore and the `after-restore` step tested
- [ ] Scheduled `purge`
- [ ] Data protection impact assessment and VERBİS registration, where required
- [ ] Editor’s access rights and confidentiality duty
- [ ] Final read of the privacy notice in every published locale and the approval fields

Official references: [GDPR (EUR-Lex)](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX%3A32016R0679) ·
[EDPB guidelines on consent](https://www.edpb.europa.eu/documents/guideline/guidelines-052020-on-consent-under-regulation-2016679_en) ·
[Law No. 6698 (KVKK)](https://www.mevzuat.gov.tr/mevzuatmetin/1.5.6698.pdf) ·
[KVKK guide on the obligation to inform](https://kvkk.gov.tr/SharedFolderServer/CMSFiles/a569a068-c079-4189-b134-f57bc727af7d.pdf) ·
[KVKK guide on transfers abroad](https://www.kvkk.gov.tr/Icerik/8143/Kisisel-Verilerin-Yurt-Disina-Aktarilmasi-Rehberi)

---

## 12. Accessibility

- Keyboard navigation, a skip link and a visible focus ring on every focusable element
- Labels on all form fields; errors tied to fields (`aria-describedby`, `aria-invalid`) and summarised at the top of the form
- Status messages announced through `role="status"` / `aria-live`
- At least 4.5:1 contrast for text and interface colours
- No horizontal overflow at 360–390 px; a sticky bar with the twelve marks and a contents list
- `lang` attributes on the page and on any text shown in another language; reduced-motion preference respected

## 13. Known limitations

- 404 responses carry the correct status and localized content, but the HTML body is rendered on the client.
- Without `PUBLIC_SITE_URL`, `og:image` metadata points at the local address (no platform ever sees it).
- Translations have not been reviewed by native speakers (see section 3).
