English | [简体中文](README.zh-CN.md)

# ui-deslop

A read-only-first **Agent Skill** and **standalone prompt** to spot and strip AI-generated UI slop—decorative chrome, fake telemetry, template clichés, and performative copy—without rewriting your existing design system.

## Why `ui-deslop`?

Raw checklists pasted straight into a coding agent often over-correct: the agent deletes real status dots, breaks your brand palette, or rewrites half a screen unasked. `ui-deslop` adds structure so an audit pass stays safe and predictable:

- **Audit first, edit second**: Defaults to a read-only report citing exact `file:line` locations. Nothing changes until you pick which item numbers to fix.
- **Explicit exemptions**: Spares real in-flight sync indicators, actual terminal/code monospace, documented brand palettes (`DESIGN.md`), and editorial reading surfaces.
- **Bilingual coverage (EN + ZH)**: Catches both the 8 universal English LLM UI smells and 3 high-frequency Chinese AI-interface clichés (*赋能 / 一站式* hype, oversized `01 /` headers, self-repeating button captions).

---

## 3 Ways to Use

### 1. Tell your coding agent directly (zero CLI)

Paste this into **Claude Code**, **Codex**, **Cursor**, **Antigravity**, or **DeepSeek Harness**:

> Read the GitHub repository `https://github.com/oxmumu3/ui-deslop` and follow `skills/ui-deslop/SKILL.md` to run a read-only UI smell audit on this project's frontend files. Output the numbered report first and wait for my confirmation before making edits.

### 2. Install via Agent Skills CLI

```bash
npx skills add oxmumu3/ui-deslop
```

Add `-g` to install globally across your supported local agents.

### 3. Copy the standalone prompt (any web chat)

No repo checkout or CLI needed—copy either the English or Simplified Chinese prompt straight from [PROMPT.md](PROMPT.md).

### 4. Run the zero-dependency static pre-scan (optional, Node >= 18)

Extract high-signal candidate lines cheaply before an LLM review—skips `node_modules`, build/test directories, compiled bundles, and `data:image/...` base64 payloads automatically:

```bash
node scripts/deslop-scan.mjs path/to/your-app
node scripts/deslop-scan.mjs path/to/your-app --json --max-findings 100
```

Run the unit tests:

```bash
node --test test/deslop-scan.test.mjs
```

---

## What It Checks (11 Smells · v0.2.0)

| ID | Smell | Typical Tell |
| --- | --- | --- |
| `S1` | Monospace eyebrows & CJK uppercase | `01 // OVERVIEW`, bilingual stamps, CJK `uppercase` |
| `S2` | Context, PRD & SDK leakage | PRD debates, `AGENTS.md` rules, `EventKit` / `0600` / raw enums |
| `S3` | Fake telemetry & idle pulsing | Pulsing dots on `wait`/`idle`, hijacked promo glows, static `READY` |
| `S4` | Purple/aurora, unthemed M3 & no-op blur | `#6366f1` blobs, missing Compose `MaterialTheme`, non-overlapping `blur` |
| `S5` | Fingernail cards & nesting | Colored top-edge card tabs; 3+ nested rounded card layers |
| `S6` | Emoji clutter & double icons | `🚀` / `✨` icons, `Label("✨ ...", systemImage: "cpu")`, fallback `sparkles` |
| `S7` | Performative copy & fake drafts | *Elevate / Supercharge*, hardcoded fake AI drafts, instructional disabled buttons |
| `S8` | Second-order "tasteful AI" | `#FBF9F5` + `Playfair`/`Songti SC` on ops dashboards missing `tabular-nums` |
| `C1` | Chinese hollow hype | *智能赋能 / 一站式工作台 / 极致丝滑 / 开启 AI 之旅* |
| `C2` | Decorative numbering & zero-entropy pills | Giant `01 / 核心亮点` headers; identical static `[已装机]` pill walls |
| `C3` | Echoes & guidance-reality drift | `[新建项目]` + *"点击新建"*, ≥4× viewport echoes, wrong color/direction copy |

Full definitions, before/after examples, and all 8 false-positive exemptions live in [skills/ui-deslop/references/smells-catalog.md](skills/ui-deslop/references/smells-catalog.md).

---

## Roadmap

- **`v0.1.0`**: Clean-room bilingual `SKILL.md`, 11-smell diagnostic catalog, audit report template, and standalone prompts.
- **`v0.2.0` (Current)**: Zero-dependency static pre-scan CLI ([scripts/deslop-scan.mjs](scripts/deslop-scan.mjs)) with unit tests ([test/deslop-scan.test.mjs](test/deslop-scan.test.mjs)), cross-platform SwiftUI/Compose rules, second-order `S2`/`S8`/`C3` upgrades, and 8 battle-tested false-positive exemptions.
- **`v0.3.0` (Planned)**: Interactive Before/After HTML comparison demo for visual side-by-side inspection.

---

## Acknowledgments & Design Inspiration

This repository is an independent clean-room implementation (zero text copied). Its diagnostic framing—specifically the "motivated move" principle, distributional convergence, RLHF flamboyance, context leakage, fingernail cards, and the second-order "tasteful AI" trap—was inspired by:

- **Taylor Finley (`birep`)** — [LLM UI Smells & How to Avoid Them (GitHub Gist)](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
- **Simon Willison** — [LLM UI Smells & How to Avoid Them (2026-12-07)](https://simonwillison.net/2026/Dec/7/llm-ui-smells/)

## License

[MIT](LICENSE)
