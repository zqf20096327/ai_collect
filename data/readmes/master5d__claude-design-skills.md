# Design Harness for Claude Code

A 3-layer design system for engineers who want to ship great UI without being designers. Based on Neethan Wu's ["Design Without Designing"](https://x.com/neethanwu/status/2034786360356204934).

## Install

Claude Code 2.1.275 or later:

```
/plugin install design-skills --marketplace master5d/claude-design-skills
```

Older versions:

```
/plugin marketplace add master5d/claude-design-skills
/plugin install design-skills@claude-design-skills
```

The plugin is Markdown only. It has no hooks, no scripts and no MCP servers.

---

## Layer 1 — Skills (the expertise)

Skills are instruction files that load design expertise into your agent. This plugin bundles 6 of them.

### Bundled in this plugin

Claude picks a skill by its description. To call one yourself, type `/design-skills:<name>`.

| Skill | Invoke | What it does |
|-------|--------|--------------|
| `emil-design-eng` | `/design-skills:emil-design-eng` | Emil Kowalski's animation & UI polish philosophy. Decides whether to animate, then picks the tool, easing and duration. Includes recipes and techniques. |
| `baseline-ui` | `/design-skills:baseline-ui` | Fast cleanup pass: Tailwind constraints, accessible primitives, typography and layout rules. Catches AI-generated slop. |
| `fixing-accessibility` | `/design-skills:fixing-accessibility` | ARIA, keyboard nav, focus traps, WCAG audit. |
| `fixing-metadata` | `/design-skills:fixing-metadata` | OG tags, canonical URLs, SEO, social card audit. |
| `fixing-motion-performance` | `/design-skills:fixing-motion-performance` | Compositor-only animation, layout thrash prevention, scroll perf. |
| `interface-design` | `/design-skills:interface-design` | Intent-first design of product UI. Domain exploration, visual hierarchy, tokens, states, craft checks. |

**Sources:** [emilkowalski/skills](https://github.com/emilkowalski/skills) · [ibelick/skills](https://github.com/ibelick/skills) · [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design)

These are copies of the authors' versions as of 2026-12-31. For later changes, install from the author. Commits and
dates: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

`emil-design-eng` mentions other skills by the same author: `choreograph`, `gestures`, `improve-animations`,
`animate-expo` and `pick-ui-library`. They are not in this bundle. Install
[emilkowalski/skills](https://github.com/emilkowalski/skills) if you want them.

`interface-design` is for product UI such as dashboards, tools and settings. Its author excludes landing and marketing
pages.

### Where the skills disagree

The skills come from three authors and give opposite advice in some places. Name the skill you want in your prompt, or
use this order:

| Topic | The conflict | Use |
|---|---|---|
| Adding motion | `baseline-ui` adds no animation unless you ask. `emil-design-eng` and `interface-design` want press feedback on buttons. | `emil-design-eng` for motion work, `baseline-ui` elsewhere |
| Easing curves | `baseline-ui` forbids custom curves unless you ask. `emil-design-eng` and `interface-design` call the built-in curves too weak. | Same as above |
| Animating height | `baseline-ui` never allows it. `emil-design-eng` allows it for accordions. | `emil-design-eng`, for accordions only |
| Blur | `fixing-motion-performance` allows up to 8px. `emil-design-eng` allows up to 20px. | `fixing-motion-performance` |
| Letter-spacing | `baseline-ui` forbids changes unless you ask. `interface-design` asks for tight headlines. | Your design system, then `interface-design` |
| Shadows | `baseline-ui` prefers the Tailwind scale. `interface-design` gives its own layered shadows. | Your design system, then `interface-design` |

### Also install separately

**Impeccable** (`pbakaus/impeccable`): one `/impeccable` skill with commands such as `polish`, `audit`, `animate`, `typeset`, `layout` and `delight`.

```
/plugin marketplace add pbakaus/impeccable
```

Then open `/plugin` and install Impeccable.

---

## Layer 2 — Agent Canvas (the surface)

Design surfaces that use your agent as the kernel. No built-in AI — they expose MCP tools and let Claude do the work.

### Pencil

Git-diffable `.pen` format. Design files live in your repo, versioned like code. Supports agent swarm mode (up to 6 agents working on the canvas simultaneously).

- **Install:** [pencil.dev](https://pencil.dev) — free
- **MCP:** Installed via the Pencil desktop app (auto-registers MCP server)
- **Permission:** to skip the prompts, add `"mcp__pencil"` to `permissions.allow` in your `settings.json`

### Paper

HTML/CSS canvas — what you design is actual code, no translation layer. MCP exposes full read/write to design files.

- **Install:** [paper.design](https://paper.design) — free tier available
- **MCP:** Runs locally when the Paper desktop app is open with a file

```bash
claude plugin marketplace add paper-design/agent-plugins
claude plugin install paper-desktop@paper
```

> Paper MCP starts automatically when you open a `.paper` file in the desktop app. If tools stop responding, restart the agent session to re-establish the connection.

**Available Paper MCP tools:** `get_basic_info`, `get_selection`, `get_node_info`, `get_children`, `get_tree_summary`, `get_screenshot`, `get_jsx`, `get_computed_styles`, `create_artboard`, `write_html`, `set_text_content`, `rename_nodes`, `duplicate_nodes`, `update_styles`, `delete_nodes`

---

## Layer 3 — Inspiration (the eye)

Tools for training visual taste. Use before design work to calibrate what "good" looks like.

| Tool | URL | What it does |
|------|-----|--------------|
| **Variant** | [variant.com](https://variant.com) | Type an idea → endless non-repeating design interpretations. Style Dropper absorbs visual DNA from any design and transfers it. Export as React or copy prompts with HTML references for your coding agent. |
| **Mobbin** | [mobbin.com](https://mobbin.com) | Curated mobile + web UI patterns from top apps. Best for onboarding, settings, checkout flows. Figma plugin available. |
| **Awwwards** | [awwwards.com](https://awwwards.com) | Jury-scored cutting-edge web craft. Raises the ceiling for what's possible. |
| **Cosmos** | [cosmos.so](https://cosmos.so) | Visual inspiration board. Hex color search, vague description search, curated collections. Web, interiors, typography, photography. |

**Workflow:** Spend ~20 minutes in Variant or Cosmos before any design session. Build clusters of visual references. Then prompt your agent with specific references or export Variant components directly to code.

---

## How the layers work together

```
Inspiration (Layer 3)
  ↓ calibrates taste, gives references
Skills (Layer 1)
  ↓ encode expertise, enforce quality
Agent Canvas (Layer 2)
  ↓ Claude executes with real tools
→ shipped design
```

1. Open Variant or Cosmos, find a direction that fits your product
2. Open Pencil or Paper with a design file
3. Invoke the right skill for the task:
   - Starting fresh → `/design-skills:interface-design` (domain exploration + intent)
   - Polishing existing UI → `/impeccable delight` or `/impeccable polish`
   - Reviewing animations → `/design-skills:emil-design-eng`
   - Checking a11y → `/design-skills:fixing-accessibility`
   - Auditing overall → `/impeccable audit`
4. Let Claude work on the canvas via MCP
5. Export code directly — no handoff

---

## Credits

- [Neethan Wu](https://x.com/neethanwu) — the harness concept
- [Emil Kowalski](https://emilkowal.ski) — design engineering skill
- [Julien Thibeaut](https://x.com/ibelick) — UI Skills
- [Damola Akinleye](https://x.com/Dammyjay93) — Interface Design
- [Paul Bakaus](https://x.com/pbakaus) — Impeccable

## Licence

[MIT](LICENSE) for the bundle. Each skill keeps its author's copyright, also MIT: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
