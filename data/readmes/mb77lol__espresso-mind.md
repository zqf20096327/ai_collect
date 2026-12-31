<div align="center">

# ☕ Espresso Mind

**Local long-term memory for your AI — with a tiny companion that lives in the database.**

![Version](https://img.shields.io/badge/version-1.0.1-blue?style=flat-square)
![License](https://img.shields.io/badge/license-MIT-green?style=flat-square)
![Dependencies](https://img.shields.io/badge/runtime%20deps-zero-brightgreen?style=flat-square)
![Storage](https://img.shields.io/badge/storage-local%20SQLite-orange?style=flat-square)
![Runtime](https://img.shields.io/badge/runtime-Bun%20%7C%20Node%2022.13%2B-8A2BE2?style=flat-square)
![OpenCode](https://img.shields.io/badge/OpenCode-V2-181717?style=flat-square)

<img src="assets/why-espresso-mind.svg" alt="Why Espresso Mind? A four-panel comic: you give the AI a rule, it forgets instantly, you stare blankly into your espresso, and Espresso Mind hands the AI the exact memory note." width="100%" />

</div>

A single-file OpenCode V2 plugin that gives your agent durable, searchable, private memory in a
local SQLite database. Ships with a tiny companion (moods, XP, stages) — purely cosmetic, and
`{ "voice": "off" }` removes it entirely.

## ✨ Features

- **🔒 Local-only** — one SQLite file on your disk. No account, no telemetry, no cloud sync. Even when your LLM is cloud-hosted, memories never leave your machine.
- **🪶 One file, zero runtime deps** — Node built-ins + the runtime's own SQLite (`bun:sqlite` / `node:sqlite`, auto-detected). Easy to audit, easy to uninstall.
- **⚡ Prompt-cache friendly** — static system instructions, and `<memory>` blocks replayed byte-identical after reload or compaction.
- **🌍 English + Arabic (incl. Egyptian)** — normalization, stemming, and negation-aware dedup: "use X" and "never use X" never merge.
- **🧠 Layered retrieval** — FTS5 BM25 + fuzzy/trigram matching + typo tolerance + optional loopback-only vectors + association links + a forgetting curve.
- **🛡️ Guardrails** — structural secret redaction, capped model writes, main-session-only writes, permission-gated imports.
- **🗂️ Scope done for you** — rules/preferences default to `global`, facts to the current project; `all_projects: true` searches everything.

## 🗺️ How it works

<img src="assets/how-it-works.svg" alt="Architecture: the user message feeds a static system prompt plus a memory attachment; retrieval runs against local SQLite (WAL, FTS5, fuzzy, optional loopback vectors); tool guardrails govern every write." width="100%" />

Your latest message drives retrieval. Standing rules, relevant memories and repeated-failure
reflexes ride along as a `<memory>` block; the model writes back only through `espresso_remember`,
and withdrawn notes are marked explicitly instead of silently vanishing.

## 📦 Install

### From npm (recommended)

Add it to the `plugins` array in `~/.config/opencode/opencode.jsonc`:

```jsonc
{
  "plugins": ["espresso-mind@latest"]
}
```

Or via the CLI: `opencode plugin add espresso-mind@latest`. Then restart/reload OpenCode. The `@latest` tag follows new releases automatically.

With options:

```jsonc
{
  "plugins": [
    {
      "package": "espresso-mind@latest",
      "options": {
        "voice": "subtle",
        "name": "Espresso"
      }
    }
  ]
}
```

### Manual (single file)

Copy `src/index.ts` into your plugins folder — OpenCode auto-discovers it:

```
~/.config/opencode/plugins/espresso-mind/index.ts
```

(Windows: `%USERPROFILE%\.config\opencode\...`).

> ⚠️ **Do not run both installs at once** — the manual folder copy and the npm package are the same plugin; enabling both registers every tool twice. Remove one before enabling the other.

Node 22.13+ hosts instead of Bun: `npm install && npm run build` → `dist/index.js` (ESM, still zero deps).

## ⚙️ Configuration

| Option | Default | What it does |
|---|---|---|
| `voice` | `"subtle"` | Companion persona + mood lines — `"subtle"`, `"lively"`, `"off"` |
| `name` | `"Espresso"` | Companion name (renameable via `espresso_companion`) |
| `embed` | — | Semantic vectors `{ url, model }` — **loopback-only, enforced in code** (4s timeout, redirects refused) |
| `distill` | — | Model-based fact extraction at turn end `{ providerID, id }` — a cloud model means your text goes to that provider |
| `autoCapture` | `false` | Silently stores explicit "remember this…" / «متنساش…» directives from your own messages (questions & pasted docs excluded) |
| `limits` | `900 / 1400 / 5 MB` | Rules/recall character budgets + import size cap |
| `importOnce` | — | One-time import of JSON/JSONL note files — read-only, each path imported at most once |

Data lives in `~/.config/opencode/memory/espresso/` (or `$OPENCODE_CONFIG_DIR` / `$XDG_CONFIG_HOME`)
— a standard, portable SQLite file; skills in `~/.config/opencode/skills/`. **Nothing phones home
unless you wire it yourself.**

## 🧰 Tools & commands

All tools live in the `espresso` namespace. **Write tools are main-session only** — subagents are refused.

| Tool | Purpose |
|---|---|
| `espresso_remember` | Save a durable fact/rule/decision. Model saves are importance-capped (≤ 4), never pinned. `supersedes=<id>` archives outdated notes |
| `espresso_recall` | Search memories + past sessions (typo-tolerant). Found notes get reinforced — memory that's used sticks |
| `espresso_forget` | Archive (never delete) by id — or restore with `restore: true` |
| `espresso_companion` | Companion card (stage, mood, stats) or rename |
| `espresso_import` | Import JSON/JSONL memories — gated by OpenCode's permission API |
| `espresso_skills` | List installed reusable skills |
| `espresso_learn_skill` | Write/update a `SKILL.md` for a repeatable procedure (old versions backed up) |

`/espresso-curate` folds the session into memory · `/pet` checks on your companion.

## 🛡️ Security

- **Structural secret redaction** — blanks PEM keys, URL credentials, bearer/basic headers, JWTs, `NAME=value` secrets, password phrases across many languages, and high-entropy tokens — on everything stored. It catches *shapes* of secrets, not every secret: don't paste secrets, and wrap anything sensitive in `<private>…</private>` for a guaranteed blank.
- **Capped writes** — subagents can't write; model saves cap at importance 4 and can't be pinned; tool/file/web output never enters memory; imports need your explicit permission.
- **Zero network by default** — no fetch, no telemetry, no update checks. `embed` is loopback-only; `distill` is opt-in; SQLite comes from the runtime itself (no native builds, no postinstall scripts).
- **Archive, never delete** — `forget` and "dream" archive; migrations leave old tables untouched; restoring is one call.

<details>
<summary><b>🕵️ What exactly does redaction blank out?</b></summary>

`redact()` works on shapes, not vendor lists — and runs on everything stored (memories, tags, episodes, reflex inputs/errors, imports, skill bodies):

- `<private>…</private>` / `<secret>…</secret>` blocks → `[private]` (your manual override — always respected)
- PEM private-key blocks · credentials inside URLs · `bearer`/`basic` headers · JWT-shaped tokens (`eyJ…`)
- `NAME=value` / `"name": "value"` where NAME contains a secret word (password, token, api_key, credentials…) — sparing placeholders like `string`, `null`, `${ENV_VAR}`
- Password phrases in many languages — English, Spanish, French, German, Portuguese, Italian, Dutch, Polish, Turkish, Russian, Arabic (incl. Egyptian), Hebrew, Hindi, Chinese, Japanese, Korean, Thai — followed by a digit/symbol-bearing value
- Long high-entropy tokens (20+ chars mixing letters and digits) — sparing commit hashes and UUIDs
</details>

<details>
<summary><b>🔧 Under the hood</b></summary>

- **Forgetting curve:** `retention = 0.7 + 0.3 · e^(−days_since_last_used / (45 · strength))`. Pinned = 1. Fading only affects rank — nothing is deleted.
- **Reinforcement & links:** recall bumps strength (cap 8) and links notes recalled together; links decay 5% per dream, weak ones are cut.
- **Typo tolerance:** one edit distance (two for long words) earns 0.7 credit; numbers must match exactly.
- **Reflexes:** a tool call failing repeatedly with the same input surfaces as "change approach"; a later success heals it.
- **Dreaming:** at most every 6 hours, activity-triggered — archives weak auto-captures untouched 90+ days, trims episodes to 1000, expires reflexes after 30 days.
- **Episodes:** the last user/assistant text of each turn is kept (redacted, code stripped) so "what did we decide last Tuesday?" works.
</details>

Runs on Bun (`bun:sqlite`) or Node 22.13+ (`node:sqlite`) — auto-detected; anything older refuses to
load with a clear error. FTS5 is optional (falls back to full-scan + fuzzy). Multi-instance safe: a
claim table ensures only one instance handles a given event.

These are tradeoffs, not verdicts — every tool fits a different shape of problem. ☕

## ❓ Troubleshooting

<details>
<summary><b>"My AI still forgets things — is it broken?"</b></summary>

Usually not. Memories attach to the latest user message and refresh per turn; after compaction, still-present notes are re-attached automatically. If a note was archived (`espresso_forget`, or dream-faded after 90 unused days) it leaves the ranking — `espresso_recall` + `supersedes` brings the right one back. Check the card with `/pet`.
</details>

## 📄 License

[MIT](LICENSE) © 2026 Blue. Artwork in `assets/` is original inline SVG — no third-party assets.

<div align="center">

Made by [Blue](https://github.com/mb77lol) (@mb77lol)

</div>
