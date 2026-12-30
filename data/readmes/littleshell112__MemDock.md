<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/logo-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/logo-light.svg">
  <img alt="MemDock logo" src="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/logo-light.svg" width="76" height="76">
</picture>

<h1>MemDock</h1>

<p><b>Plain Markdown is just the baseline — MemDock gives Claude Code, Cursor, Codex, Antigravity &amp; WorkBuddy shared local memory with zero Git pollution and fail-closed pre-write safety.</b></p>

<p><b>English</b> · <a href="https://github.com/littleshell112/MemDock/blob/main/README.zh-CN.md">简体中文</a></p>

<p>
  <a href="https://github.com/littleshell112/MemDock/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/littleshell112/MemDock/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://pypi.org/project/memdock/"><img alt="PyPI" src="https://img.shields.io/pypi/v/memdock"></a>
  <a href="https://github.com/littleshell112/MemDock/blob/main/pyproject.toml"><img alt="Python" src="https://img.shields.io/badge/Python-3.11%2B-blue.svg"></a>
  <a href="https://github.com/littleshell112/MemDock/blob/main/LICENSE"><img alt="License" src="https://img.shields.io/badge/License-Apache_2.0-blue.svg"></a>
  <a href="https://glama.ai/mcp/servers/littleshell112/MemDock"><img alt="MemDock MCP server – quality and maintenance score on Glama" src="https://glama.ai/mcp/servers/littleshell112/MemDock/badges/score.svg"></a>
  <a href="https://github.com/littleshell112/MemDock/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/littleshell112/MemDock?style=flat&amp;logo=github"></a>
</p>

<p>
  <a href="#quickstart">Quickstart</a> ·
  <a href="#showcase">Showcase</a> ·
  <a href="#why-memdock">Why MemDock</a> ·
  <a href="#compare">Compare</a> ·
  <a href="#clients">Clients</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#roadmap">Roadmap</a>
</p>

</div>

> [!IMPORTANT]
> **What's new in `v0.5.2` (V1.8):** on-demand local Web Workbench (`memdock ui`, zero daemon, WCAG AA, `Ctrl/Cmd+K`), 5-state L0 lifecycle (`active` / `on_hold` / `support_on_demand` / `closed` / `archived`), and frictionless `work-projects` guard (non-blocking `[WARN]` by default, opt-in `--strict`).
> Upgrade now: `uv tool upgrade memdock` · [Release Notes](https://github.com/littleshell112/MemDock/blob/main/CHANGELOG.md#052---2026-12-27) · [FAQ](https://github.com/littleshell112/MemDock/blob/main/docs/FAQ.md)

---

## Showcase

<table align="center">
  <tr>
    <td width="50%" align="center" valign="top">
      <img alt="MemDock demo: zero-config bind, mem_index lookup, secret-scan block, and clean git status" src="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/demo.gif" width="100%">
      <br>
      <sub><b>30-Second Zero-Config Bind</b> — auto-detects client markers, runs <code>mem_index</code>, blocks secrets, and leaves <code>git status</code> clean.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img alt="MemDock Local Web Workbench (English): Overview &amp; Audit dashboard with 4-column metric strip, Audit Radar, Memory Spaces, and Health &amp; Locks" src="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/workbench-en.png" width="100%">
      <br>
      <sub><b>On-Demand Local Web Workbench</b> — zero-daemon <code>127.0.0.1:0</code> UI with Audit Radar, 5-state badges, and human edits that bypass AI <code>read_only</code>.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/architecture-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/architecture-light.png">
        <img alt="MemDock V1.8 multi-client Hub architecture: strictly 3 MCP tools and an isolated localhost Web Workbench sharing one 11-rule secret scanner and atomic commit gate" src="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/architecture-light.png" width="100%">
      </picture>
      <br>
      <sub><b>Multi-Client Hub Architecture</b> — strictly 3 MCP tools plus an isolated UI sharing one secret-scan &amp; atomic commit gate.</sub>
    </td>
    <td width="50%" align="center" valign="top">
      <img alt="Terminal demo showing SECRET_DETECTED rejecting a masked GitHub token with zero echo, work_l0_guard.py emitting non-blocking warnings vs --strict exit 2, and a clean git status" src="https://raw.githubusercontent.com/littleshell112/MemDock/main/docs/assets/secret-guardrail-demo.png" width="100%">
      <br>
      <sub><b>Fail-Closed Safety Guardrails</b> — 11-rule <code>SECRET_DETECTED</code> block with zero echo, soft <code>[WARN]</code> guard (<code>--strict</code> opt-in), and clean repo isolation.</sub>
    </td>
  </tr>
</table>

---

## Quickstart

### Option A: Paste a prompt — let your AI agent install, bind &amp; self-check (Recommended)

Paste this into Claude Code, Cursor, Codex CLI, Antigravity, WorkBuddy, or another MCP client inside any project directory (or global chat):

```text
Follow docs/INSTALL_FOR_AGENTS.md in https://github.com/littleshell112/MemDock
to install MemDock (`uv tool install memdock`, or fallback to
`uv tool install git+https://github.com/littleshell112/MemDock`),
bind this workspace with `memdock init --json` (or run
`memdock init --office-default --json` for a global personal office space),
run `memdock doctor --json` to verify health,
and tell me when to reload MCP (and how to launch `memdock ui`).
```

### Option B: Manual install (Python 3.11+ &amp; [`uv`](https://docs.astral.sh/uv/))

```bash
# 1. Install CLI, MCP server, and local Web Workbench from PyPI
uv tool install memdock
# Fallback from GitHub: uv tool install git+https://github.com/littleshell112/MemDock

# 2. Initialize a personal office space (~/.memdock/workspaces/office)
memdock init --office-default --json

#    — or bind the current Git repository (auto-detects client markers)
memdock init --dry-run --json
memdock init --json

# 3. Launch the on-demand local Web Workbench (optional desktop shortcut)
memdock ui --install-shortcut

# 4. Verify health
memdock doctor --json
```

---

## Why MemDock

MemDock keeps **3 hard commitments** — and stays honest about what it is **not** built for.

### Three Hard Commitments

1. **Zero infrastructure &amp; no vendor or model lock-in** — Plain UTF-8 Markdown cards (`L0` active status, `L1` durable facts, `L2` details) with an in-memory `mtime` cache (~5 ms P95 warm query on a 154-card synthetic benchmark). Single runtime dependency (`mcp>=2.4.0,<3`): no Docker, no external database, no login, no extra LLM API key, and no external CDN.
2. **Zero Git pollution in team repos** — `external` mode stores cards outside the repo under `~/.memdock/spaces/<space_id>/`. Client configs and rule files are isolated solely inside a `# >>> memdock managed >>>` block in `.git/info/exclude` — `.gitignore` and global client configs are never modified. Cards default to `visibility: private`, and `<private>...</private>` blocks trigger anti-leak notices and `mem_index` snippet redaction.
3. **Fail-closed pre-write safety** — 11 pure-stdlib credential rules reject writes with `SECRET_DETECTED` and **zero matched secret echo** (including inside code blocks and `<private>` tags), paired with `base_version` optimistic locking, automatic pre-write snapshots (`private/backups/`), and recoverable soft-delete trash (`private/trash/`). Human edits inside `memdock ui` bypass AI-only `read_only` gates while keeping every write guardrail active.

### Honest Boundaries (When NOT to Use MemDock)

- **Million-document semantic / vector RAG** — MemDock intentionally uses exact keyword, prefix, alias, and `mtime`-cached lexical retrieval over curated Markdown. If you need embedding search across millions of PDFs or tickets, pick a vector database or dedicated RAG engine.
- **Real-time multi-user cloud collaboration** — MemDock has no hosted backend, live cursors, or team RBAC. If a whole department edits simultaneously in the cloud, use Notion, Confluence, or a hosted memory service.
- **At-rest file encryption beyond your OS** — Cards are human-readable UTF-8 Markdown by design; rely on OS full-disk encryption (FileVault, BitLocker, LUKS) for physical or multi-user protection.

> MemDock is laser-focused on **local, auditable, versionable, cross-IDE long-term memory for individuals and small teams**.

---

## Compare

See the [full FAQ](https://github.com/littleshell112/MemDock/blob/main/docs/FAQ.md) for deeper comparisons with `CLAUDE.md` / `.cursorrules` and Obsidian MCP.

| Dimension | MemDock | Single `CLAUDE.md` / `.cursorrules` | Vector / Cloud Agent Memory | Minimal Markdown MCP |
| --- | --- | --- | --- | --- |
| **Infrastructure** | Single Python pkg (`mcp>=2.4.0,<3`); plain Markdown + `mtime` cache | Static file in repo | Vector DB, embeddings, Docker, or cloud account | Lightweight local process |
| **Cross-client sharing** | Shared space + Hub mode across WorkBuddy, Antigravity, Codex, Claude Code &amp; Cursor | Fragmented per-tool files | Depends on client plugins &amp; API keys | Usually manual per-client setup |
| **Team repo Git hygiene** | `external` default; local config isolated in `.git/info/exclude` | Committed to repo; mixes personal &amp; team notes | External DB, varied local config hygiene | Often writes directly inside repo |
| **Pre-write secret gate** | Fail-closed (11 stdlib rules, zero echo, before disk write) | None | Not typically built in | Usually omitted |
| **Snapshots &amp; trash** | `private/backups/`, `private/trash/`, `base_version` optimistic locks | Git history only | Vendor backup / retention policy | Manual edits or Git only |
| **Human UI (no daemon)** | On-demand `memdock ui` (`127.0.0.1:0`, ZH/EN, zero CDN, auto-shutdown) | Text editor | Hosted dashboard or persistent service | File editor only |

### Storage Modes (`external` vs `in_repo`)

| Dimension | `external` *(Default)* | `in_repo` *(Optional)* |
| --- | --- | --- |
| **Best for** | Team Git repos &amp; shared workspaces | Personal private repos &amp; solo projects |
| **Card location** | `~/.memdock/spaces/<space_id>/` | `<workspace>/.memdock/` (or custom `--memory-subdir`) |
| **Git impact** | Zero pollution — configs isolated via `.git/info/exclude` | Cards sync with your repo; configs isolated via `.git/info/exclude` |
| **Runtime &amp; global state** | `private/{locks,backups,trash}`, `people/`, `user/{profile.md,digest/,catalog.md}` in `~/.memdock/` | **Still external** in `~/.memdock/` — never pollutes repo Git history |

---

## Clients

MemDock exposes **exactly 3 MCP tools** (`mem_index`, `mem_read`, `mem_write`) with standard `ToolAnnotations` and handshake `instructions`. Operational commands (`ui`, `overview`, `dream-audit`, `doctor`, `verify`, `trash`, `backups`, `unlock`, `unfreeze`) stay strictly offline.

| Tier | Client | Integration |
| --- | --- | --- |
| **Tier-1** | **WorkBuddy** (Tencent) | Workspace (`.mcp.json` / `.codebuddy/mcp.json` + rules) &amp; global chat snippet |
| **Tier-1** | **Antigravity** | Self-contained plugin under `.agents/plugins/` + `mem_write_gate.py` hook |
| **Tier-1** | **Codex CLI** | Idempotent merge into `.codex/config.toml` + `.codex/memdock-rules.md` |
| **Compatible** | **Claude Code** | Idempotent merge into `.mcp.json` + `.memdock-rules.md` |
| **Compatible** | **Cursor** | Idempotent merge into `.cursor/mcp.json` + `.cursor/rules/memdock.mdc` |
| **Compatible** | **Claude Desktop &amp; Generic** | Prints paste-ready stdio JSON snippet; writes zero workspace files |

> Generated rule files default to English (`--lang en`); pass `--lang zh` for Chinese rules. Memory home precedence: `--memory-home` &gt; `MEMDOCK_HOME` &gt; `MEMORY_HOME` &gt; `~/.memdock`. `memdock init` defaults to `--read-only false --write-policy ask_delete_only`.

<details>
<summary><b>Per-client setup commands</b> (WorkBuddy, Antigravity, Codex CLI, Claude Code, Cursor, Claude Desktop &amp; Generic)</summary>

```bash
# WorkBuddy (Tencent) — workspace mode (prefers existing .codebuddy/mcp.json, else .mcp.json)
memdock init --workspace /path/to/repo --space-id team-work --client workbuddy --preset office-daily --lang zh
# WorkBuddy global chat: run `memdock init --office-default --json`, then copy the snippet from `memdock ui` -> Settings

# Antigravity — self-contained plugin + write-gate hook (external mode, zero Git pollution)
memdock init --workspace /path/to/team-repo --space-id team-work --client antigravity --preset work-projects

# Codex CLI — personal private repo with in-repo Markdown cards (.memdock/)
memdock init --workspace /path/to/my-project --space-id my-project \
  --storage in-repo --memory-subdir .memdock --client codex --preset general

# Claude Code — merges .mcp.json + writes .memdock-rules.md (excluded in .git/info/exclude)
memdock init --workspace /path/to/repo --space-id dev --client claude-code

# Cursor — merges .cursor/mcp.json + writes .cursor/rules/memdock.mdc (excluded in .git/info/exclude)
memdock init --workspace /path/to/repo --space-id dev --client cursor

# Claude Desktop & Generic MCP — prints paste-ready stdio JSON snippet; zero workspace files written
memdock init --workspace /path/to/repo --space-id dev --client claude-desktop
memdock init --workspace /path/to/repo --space-id dev --client generic
```

</details>

<details>
<summary><b>Space presets &amp; allowed extra fields</b> (<code>general</code>, <code>office-daily</code>, <code>work-projects</code>, <code>personal-life</code>, <code>investing</code>)</summary>

Presets expand into explicit `allowed_extra_fields` in `config.toml` at `init`/`bind` time:

| Preset | Allowed Extra Fields | Notes |
| --- | --- | --- |
| `general` *(default)* | *(none)* | Lightweight personal knowledge base for any topic |
| `office-daily` | `topic`, `owner`, `review_due`, `source` | Default for `memdock init --office-default`; daily notes and follow-ups |
| `work-projects` | `project`, `scope_type`, `scope_id`, `project_id`, `owner`, `review_due`, `fact_status`, `evidence_status`, `authority`, `closed_at`, `closure_evidence`, `support_trigger`, `superseded_by` | 5-state L0 (`active` / `on_hold` / `support_on_demand` / `closed` / `archived`); add `--with-l0-guard` for optional L0/L1 hygiene checks (`[WARN]` by default; `--strict` to block) |
| `personal-life` | `category`, `person`, `event_date` | High-privacy personal plans, contacts, and milestones |
| `investing` | `ticker`, `thesis_status`, `horizon`, `risk_level` | Investment research with strict `business_fact_as_of` dating |

</details>

<details>
<summary><b>Multi-source &amp; people import</b> (<code>markdown</code>, <code>obsidian</code>, <code>notion</code>, <code>json</code>, <code>memory-file</code>, <code>people-markdown</code>, <code>people-csv</code>)</summary>

Imports are strictly read-only on source files, skip hidden dirs (`.obsidian/`, `.git/`) and symlinks, skip secret hits by default (`--allow-secrets` overrides with warnings), and roll back cleanly on error:

```bash
# Business spaces: markdown | obsidian | notion | json | memory-file (plus one-shot legacy)
memdock import --from notion \
  --source /path/to/notion-export \
  --space-id my-project \
  --target-layer L1 \
  --link-people \
  --dry-run --json

# Split a single MEMORY.md / CLAUDE.md by headings (--split-level 1|2)
memdock import --from memory-file \
  --source /path/to/MEMORY.md \
  --space-id my-project \
  --split-level 2 \
  --update-existing

# Contacts into ~/.memdock/people/ (people-markdown | people-csv; omit --space-id)
memdock import --from people-csv \
  --source /path/to/contacts.csv \
  --dry-run --json
```

- **Formats**: `markdown`, `obsidian`, `notion` (strips 32-hex ID suffixes), `json` (`.json`/`.jsonl`), `memory-file`, `people-markdown`, `people-csv` (`UTF-8-SIG` / `UTF-8` / `GB18030` auto-detect, preserves unknown columns), and one-shot `legacy`.
- **`--link-people`**: Auto-attaches unambiguous `[[Name]]`/`[[Alias]]` mentions to `people` frontmatter IDs; homonyms go to `ambiguous_people_links`.
- **Incremental sync**: Tracks relative `imported_from` + `imported_source_hash`. Re-runs skip unchanged items (`skipped_unchanged`), report modified files in `changed_sources`, and update in place with `--update-existing` (preserving `id` + pre-update backup).
- **Unstructured exports** (chat logs, transcripts): see the Agent-assisted distillation workflow in the [Operator Manual](https://github.com/littleshell112/MemDock/blob/main/docs/MANUAL.md) and [Agent Install Runbook](https://github.com/littleshell112/MemDock/blob/main/docs/INSTALL_FOR_AGENTS.md).

</details>

<details>
<summary><b>Personal Hub mode, People store &amp; Global Digest</b> (<code>memdock hub</code>, <code>people/</code>, <code>user/digest/</code>)</summary>

- **Standalone Hub workspace**: `memdock hub --workspace /path/to/personal-hub --client antigravity --allowed-spaces "*"` — cross-space read-only view with composite IDs (`<space_id>/<card_id>`), `space:<id>` filters, `profile_entry` + `digest_entry` on empty `mem_index`, and the 4-step Dream workflow.
- **Attached read-only Hub**: `memdock hub --attach --workspace /path/to/project` — adds a strictly read-only Hub (`--hub-read-only`) alongside an existing bound project.
- **Global chat snippet**: `memdock hub --global-snippet --client claude-desktop` — prints a copy-paste snippet without touching global client files (`--hub-read-only` by default; opt in with `--allow-hub-write`).
- **External People Store (`people/p_*.md`)**: Alias-weighted search and isolation-aware `related_cards` backlinks (never leaks unauthorized spaces in `normal` mode). Opt in per workspace via `memdock init --people-access read_only|read_write` (default `none`).
- **Global Digest (`user/digest/d_*.md`)**: Maintain `active` and `periodic` summaries, assisted by offline `memdock overview --write-catalog` and `memdock dream-audit`.

</details>

<details>
<summary><b>Offline operations &amp; recovery CLI</b> (<code>doctor</code>, <code>verify</code>, <code>overview</code>, <code>dream-audit</code>, <code>trash</code>, <code>backups</code>, <code>unlock</code>, <code>unfreeze</code>)</summary>

```bash
memdock --version                              # Print CLI version
memdock ui                                     # Launch local Web Workbench (--install-shortcut for desktop icon)
memdock doctor                                 # Check config, read-only gates, locks, FROZEN, people/digest & alignment
memdock verify                                 # Verify all bound workspaces and client configs (incl. attached hubs)
memdock overview --write-catalog               # Summarize spaces, people & digests; write user/catalog.md
memdock dream-audit --since 2026-12-01         # Read-only audit: changes, fact-date stale L0s, reminders, broken links

memdock trash list                             # Inspect soft-deleted cards in private/trash/
memdock trash restore --file <TRASH_FILE>.md   # Auto-dispatches space / people / digest via .meta.json

memdock backups list                           # Inspect pre-write snapshots in private/backups/
memdock backups restore --file <BACKUP_FILE>.md --target-kind space --space-id <SPACE_ID> --rel-path L1/note.md --force
memdock backups restore --file <PEOPLE_BACKUP>.md --target-kind people --rel-path <PERSON_ID>.md --force

memdock unlock                                 # Clear stale dead-PID lockfiles
memdock unfreeze                               # Lift FROZEN sentinel after manual inspection
```

Legacy entrypoints (`memdock-server`, `memdock-bind`, `memdock-admin`, `memdock-migrate`, `memdock-bench`) and standalone workbench entrypoint (`memdock-ui`) remain supported. Full reference: [Operator Manual](https://github.com/littleshell112/MemDock/blob/main/docs/MANUAL.md).

</details>

---

## FAQ

- **How is MemDock different from a single `CLAUDE.md` or `.cursorrules`?** — Static instruction files mix repo rules with personal state and fragment across IDEs; MemDock keeps curated `L0`/`L1`/`L2` cards shared via MCP across clients, isolated from team Git history, and editable in `memdock ui`.
- **How is it different from Obsidian MCP or a vector memory stack?** — Obsidian MCP exposes raw vault files without `SECRET_DETECTED`, `base_version` locks, or 5-state L0 tracking; vector stacks add Docker/DB/embedding infrastructure. MemDock stays single-package, auditable, and fail-closed.
- **How do I sync memory across devices?** — Use `in_repo` mode in a private Git repo, or sync `~/.memdock/spaces/` via your own private Git / Syncthing / encrypted cloud drive (keep `private/locks/` excluded from live syncing).
- **How should I use 5-state L0 and the soft guard?** — Keep live work in `active`, paused work in `on_hold`, post-delivery items in `support_on_demand` (none of those two trigger stale alerts), and completed work in `closed`/`archived`. Default `work_l0_guard.py` warns without blocking; enable `--strict` only when you want mandatory fields enforced.

👉 **[Read the full FAQ (`docs/FAQ.md`)](https://github.com/littleshell112/MemDock/blob/main/docs/FAQ.md)** · **[中文版 FAQ (`docs/FAQ.zh-CN.md`)](https://github.com/littleshell112/MemDock/blob/main/docs/FAQ.zh-CN.md)**

---

## Roadmap

- **Shipped (`v0.5.x` / V1.8):** On-demand local Web Workbench (`memdock ui`, WCAG AA, zero CDN), Tier-1 WorkBuddy / Antigravity / Codex adapters, 5-state L0 lifecycle, soft `work-projects` guard, Personal Hub mode, People &amp; Digest stores, and multi-source incremental imports.
- **Exploring (feedback welcome in Discussions):** Batch curation &amp; diff previews in the Workbench, additional client adapter templates, shareable community space presets, and automated doc/asset parity checks in CI.

Have a workflow idea or want a specific client adapter? Share it in **[GitHub Discussions](https://github.com/littleshell112/MemDock/discussions)**.

---

## Community &amp; Star History

<div align="center">
  <a href="https://www.star-history.com/#littleshell112/MemDock&amp;Date">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=littleshell112/MemDock&amp;type=Date&amp;theme=dark" />
      <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=littleshell112/MemDock&amp;type=Date" />
      <img alt="MemDock Star History Chart" src="https://api.star-history.com/svg?repos=littleshell112/MemDock&amp;type=Date" width="760" />
    </picture>
  </a>
</div>

- **Maintainer:** [@littleshell112](https://github.com/littleshell112) — building local-first, auditable memory tooling for daily office and software engineering workflows.
- **Get involved:** Ask questions or share presets in [GitHub Discussions](https://github.com/littleshell112/MemDock/discussions), report bugs in [Issues](https://github.com/littleshell112/MemDock/issues), or disclose vulnerabilities privately via [Security Advisories](https://github.com/littleshell112/MemDock/security/advisories/new).

### Development &amp; Documentation

```bash
git clone https://github.com/littleshell112/MemDock.git
cd MemDock
uv sync --dev
uv run pytest -v
```

[Operator Manual](https://github.com/littleshell112/MemDock/blob/main/docs/MANUAL.md) · [Agent Install Runbook](https://github.com/littleshell112/MemDock/blob/main/docs/INSTALL_FOR_AGENTS.md) · [FAQ](https://github.com/littleshell112/MemDock/blob/main/docs/FAQ.md) · [Contributing](https://github.com/littleshell112/MemDock/blob/main/CONTRIBUTING.md) · [Code of Conduct](https://github.com/littleshell112/MemDock/blob/main/CODE_OF_CONDUCT.md) · [Security Policy](https://github.com/littleshell112/MemDock/blob/main/SECURITY.md) · [Changelog](https://github.com/littleshell112/MemDock/blob/main/CHANGELOG.md) · [Acceptance Report](https://github.com/littleshell112/MemDock/blob/main/docs/ACCEPTANCE_REPORT.md)

## License

Licensed under the [Apache License, Version 2.0](https://github.com/littleshell112/MemDock/blob/main/LICENSE).

## Related Projects

- [**enterprise-agent-skills**](https://github.com/littleshell112/enterprise-agent-skills) — 14 sanitized, MIT-licensed Agent Skills for enterprise presales, bidding/procurement, solution proposals, DOCX/PPT delivery, testing, and PMBOK workflows.
- [**workbuddy-auto-checkin**](https://github.com/littleshell112/workbuddy-auto-checkin) — Zero-dependency Windows auto daily check-in for Tencent WorkBuddy via local named-pipe IPC with mutual HMAC-SHA256 authentication.

