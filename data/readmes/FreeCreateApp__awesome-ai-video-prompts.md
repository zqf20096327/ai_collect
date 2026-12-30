<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,2,30&height=200&section=header&text=Awesome%20AI%20Video%20Prompts&fontSize=42&fontColor=ffffff&fontAlignY=38&desc=108%20curated%20%2B%202509%20imported%20%C2%B7%209%20models%20(2026-12-30)%20%C2%B7%20MCP%20server%20%2B%20translator%20%2B%20linter&descSize=16&descAlignY=60&descColor=cccccc" alt="Awesome AI Video Prompts" width="100%">

# 🎬 Awesome AI Video Prompts

**Two layers: 108 hand-written prompts that diff 12 scenes across 9 video models, and 2509 attributed prompts imported from 10 open-source collections. Includes a zero-dependency CLI, structural translator, linter, FreeCreate Studio deep-link builder, and read-only MCP server.**

[![Website](https://img.shields.io/badge/website-freecreate.app-7c3aed?style=flat-square&logo=safari&logoColor=white)](https://freecreate.app)
[![Curated](https://img.shields.io/badge/curated-108-f97316?style=flat-square)](prompts/generated.json)
[![Imported](https://img.shields.io/badge/imported-2509-06b6d4?style=flat-square)](prompts/library.json)
[![MCP](https://img.shields.io/badge/MCP-ready%20(7%20read--only%20tools)-8b5cf6?style=flat-square)](#-mcp-server-quick-start)
[![Tests](https://img.shields.io/badge/tests-76%20passing-22c55e?style=flat-square)](test)
[![Node](https://img.shields.io/badge/node-%3E%3D%2018-3b82f6?style=flat-square)](package.json)
[![Dependencies](https://img.shields.io/badge/dependencies-0-22c55e?style=flat-square)](package.json)
[![License](https://img.shields.io/badge/license-MIT-22c55e?style=flat-square)](LICENSE)

[🌐 Browse online](https://freecreateapp.github.io/awesome-ai-video-prompts/) ·
[🔌 MCP Quick-Start](#-mcp-server-quick-start) ·
[🚀 Quick start](#-quick-start) ·
[📚 Curated scenes](#-layer-1--curated-scenes) ·
[🗃 Imported library](#-layer-2--imported-library) ·
[📊 Corpus analysis](docs/CORPUS-ANALYSIS.md) ·
[🔁 Translator](#-cross-model-translation) ·
[✅ Validator](#-validate-before-you-spend-credits) ·
[📜 Attribution](#-attribution)

</div>

---

## Why this exists

Most prompt collections on GitHub write one prompt in one dialect and copy-paste it across every video generator. That breaks because **models parse structure, audio, and length differently**:

- **Veo 3.1** generates synchronized dialogue and ambience on every clip. Leave out `no music` and it invents a score.
- **HappyHorse 1.1 / 1.0** degrades past ~55 words. Pasting a 200-word Seedance paragraph dilutes the subject.
- **Kling 4.5 / 3.0** expects labeled blocks (`Scene:`, `Characters:`, `Action:`, `Camera:`, `Audio & Style:`, `Negative:`). Flattening it into prose loses camera control.
- **Wan 3.0 / 2.7** treats `Sound:` as a first-class block. Omit it and it generates background music.
- **Sora 2**'s layered structure was clear — and OpenAI shut down the Videos API on **24 September 2026**, leaving older tutorials stranded.

This repo solves that in two layers plus tooling:

**Layer 1 — curated (108 prompts).** Twelve scenes, one file each, written natively for all nine model profiles side by side. Diff two models on the same anchor to see only what changed in dialect.

**Layer 2 — imported (2509 prompts).** Pulled from ten MIT-licensed open-source collections, retaining exact upstream source, license, credit, and confidence tier. Nothing is re-graded.

**Tooling (0 runtime dependencies, `node >= 18`).** Local CLI, structural translator, prompt linter, safe stateless FreeCreate Studio deep-link builder, and a read-only stdio MCP server.

---

## 🔌 MCP Server Quick-Start

Run the zero-dependency read-only MCP server (`aivp mcp`) directly in Claude Desktop, Cursor, or VS Code. It speaks JSON-RPC 2.0 over stdio (both newline-delimited JSON and `Content-Length` framing) with zero API keys, zero OAuth, and `readOnlyHint: true` on all 7 tools.

### Claude Desktop (`claude_desktop_config.json`) / Cursor (`.cursor/mcp.json`)

```json
{
  "mcpServers": {
    "freecreate-aivp": {
      "command": "npx",
      "args": ["-y", "github:FreeCreateApp/awesome-ai-video-prompts", "mcp"]
    }
  }
}
```

### VS Code (`.vscode/mcp.json`)

```json
{
  "servers": {
    "freecreate-aivp": {
      "type": "stdio",
      "command": "npx",
      "args": ["-y", "github:FreeCreateApp/awesome-ai-video-prompts", "mcp"]
    }
  }
}
```

### 7 Read-Only MCP Tools

| Tool | Scope | What it returns |
|---|---|---|
| `aivp_search_prompts` | Local | Search curated scenes (108) and/or imported library (2,509) with model/family/category filters |
| `aivp_get_scene_diff` | Local | 7-field scene anchor + side-by-side prompts & authoring notes for 2+ models |
| `aivp_translate_prompt` | Local | Deterministic structural translation (accepts aliases like `kling-4.5`, `seedance-2.6`, `wan-3.0`) |
| `aivp_validate_prompt` | Local | 0–100 lint score + actionable diagnostics (placeholders, contradictions, labels, I2V lock) |
| `aivp_list_models` | Local | 2026-12-30 verified model registry (optional `activeOnly: true`) |
| `aivp_build_freecreate_deeplink` | Local | Safe stateless Studio deep link (`auto_submit: false`, `requires_user_click_to_spend_credits: true`) |
| `aivp_get_freecreate_catalog` | Read-only GET | Live [freecreate.app/.well-known/ai-catalog.json](https://freecreate.app/.well-known/ai-catalog.json) with offline bundled fallback |

Resources exposed: `aivp://models`, `aivp://scenes`, `aivp://translation-guide`.
Hosted MCP docs & catalog spec: **[freecreate.app/mcp](https://freecreate.app/mcp)** · **[freecreate.app/.well-known/ai-catalog.json](https://freecreate.app/.well-known/ai-catalog.json)**.

---

## 🚀 Quick start

```bash
git clone https://github.com/FreeCreateApp/awesome-ai-video-prompts.git
cd awesome-ai-video-prompts

# Curated layer (canonical IDs and modern aliases both work)
node bin/cli.mjs list --models
node bin/cli.mjs show scene-11-ecommerce-runway --model kling-4.5
node bin/cli.mjs search "architectural dusk"

# Imported layer
node bin/cli.mjs library                      # sources, families, confidence tiers
node bin/cli.mjs find "rain neon" --limit 5
node bin/cli.mjs find "product" --family kling
node bin/cli.mjs get "lanshu-video-kit::sd-001"
node bin/cli.mjs credits --source zerolu-seedance

# Deep link & MCP server
node bin/cli.mjs deeplink kling-4.5 "Slow 24mm push-in on a cedar pavilion at dusk" --json
node bin/cli.mjs mcp

# Local interactive site
npm run build:site && npm run site            # → http://127.0.0.1:8080
```

As a JS module (zero runtime dependencies):

```js
import {
  search, promptFor, translate, validate, resolveModelId,
  buildStudioDeeplink, fetchLiveCatalog, createMcpHandler,
  searchLibrary, libraryRecord, libraryIndex,
} from "awesome-ai-video-prompts";

resolveModelId("kling-4.5");                               // "kling-3.0"
promptFor("scene-11-ecommerce-runway", "seedance-2.6");    // resolves alias automatically

translate({ prompt: mySoraPrompt, from: "sora-2", to: "kling-4.5" });
validate(myPrompt, "wan-3.0");
buildStudioDeeplink({ model: "kling-4.5", prompt: myPrompt, surface: "video" });

searchLibrary("wong kar-wai", { family: "seedance" });
libraryRecord("lanshu-video-kit::sd-001").upstreamCredit;
```

---

## 📚 Layer 1 — Curated scenes

Twelve distinct production problems. Each file in [`prompts/scenes/`](prompts/scenes) holds all nine model prompts, the shared 7-field `anchor` (`subject`, `scene`, `motion`, `mood`, `camera`, `audio`, `light`), and a per-model authoring note.

| # | Scene | Category | What it stresses | Hardest part |
|---|-------|----------|------------------|--------------|
| 01 | [Luxury product hero](prompts/scenes/scene-01-product-hero.json) | product-commercial | Glass refraction, 360° orbit | Keeping the label locked while the bottle turns |
| 02 | [Espresso macro](prompts/scenes/scene-02-food-macro.json) | product-commercial | Liquid merging, crema | Two streams merging into one, cleanly |
| 03 | [Character portrait](prompts/scenes/scene-03-character-portrait.json) | portrait | Face stability, two-source lighting | Not inventing a different face each run |
| 04 | [Two-person dialogue](prompts/scenes/scene-04-two-person-dialogue.json) | narrative | Overlapping speech, emotional turn | Who speaks when, and who laughs first |
| 05 | [Image to video](prompts/scenes/scene-05-image-to-video.json) | image-to-video | Preservation vs. motion | Saying what must *not* change |
| 06 | [Motion control](prompts/scenes/scene-06-motion-control.json) | motion-control | Retargeting choreography | Identity survival through limb transfer |
| 07 | [Skate kickflip](prompts/scenes/scene-07-action-sports.json) | action-sports | Physics, four-beat timing | The pop that makes the flip readable |
| 08 | [Mountain time-lapse](prompts/scenes/scene-08-nature-timelapse.json) | landscape | Light progression | Three stages of dawn in one take |
| 09 | [Liquid chrome](prompts/scenes/scene-09-abstract-liquid.json) | abstract | Surface tension, return-to-pool | Ending the shot instead of freezing |
| 10 | [Wuxia duel](prompts/scenes/scene-10-wuxia-duel.json) | wuxia | Chinese semantics, grounded physics | Forbidding wire work that models add by default |
| 11 | [E-commerce lookbook](prompts/scenes/scene-11-ecommerce-runway.json) | ecommerce-fashion | Face & garment lock, fabric drape | Keeping lapel geometry intact on the turn |
| 12 | [Architectural relight](prompts/scenes/scene-12-architectural-relight.json) | architecture | Day-to-dusk ramp, rectilinear push-in | Keeping vertical mullions plumb through twilight |

The `anchor` is invariant. Comparing two models on the same scene isolates prompt dialect differences without confounding idea differences.

### Model registry & format families (`2026-12-30`)

Canonical IDs remain backward-compatible; CLI, JS API, and MCP resolve modern aliases automatically.

| Model (2026-12-30) | Canonical ID | Aliases | Format Family | Native Audio | Studio Page |
|---|---|---|---|---|---|
| **Kling 4.5 / 3.0** | `kling-3.0` | `kling-4.5`, `kling-4.0`, `kling-v3` | Labeled blocks (`Scene`/`Characters`/`Action`/`Camera`/`Audio & Style`/`Negative`) | Optional | [kling-4-5](https://freecreate.app/models/kling-4-5) |
| **Seedance 2.6 / 2.0** | `seedance-2.0` | `seedance-2.6`, `seedance-2.5` | Eight-element prose (1 dense paragraph) | Always-on default | [seedance-2-6](https://freecreate.app/models/seedance-2-6) |
| **Wan 3.0 / 2.7** | `wan-2.7` | `wan-3.0`, `wan-3-0` | Four-block (`Entity`/`Scene`/`Motion`/`Sound`) | Built-in or `audio_url` | [wan-3-0](https://freecreate.app/models/wan-3-0) |
| **Veo 3.1** | `veo-3.1` | `veo-3-1`, `veo-3.1-lite` | Prose + `Dialogue:` / `Audio:` | Always generated | [veo-3-1](https://freecreate.app/models/veo-3-1) |
| **Google Omni 1.2 Flash** | `gemini-omni` | `omni-1.2-flash`, `omni-flash` | Instruction-style, iterable | Native audio | [omni-1-2-flash](https://freecreate.app/models/omni-1-2-flash) |
| **MiniMax H3 / Hailuo 2.3** | `hailuo-02` | `minimax-h3`, `hailuo-2.3` | Terse prose (1–3 sentences) | Native on H3 Max / ref on H3 | [minimax-h3](https://freecreate.app/models/minimax-h3) |
| **HappyHorse 1.1 / 1.0** | `happyhorse-1.0` | `happyhorse-1.1`, `happyhorse-1-1` | Compact prose (30–55 words) | Triggered by sound cues | [happyhorse-1-1](https://freecreate.app/models/happyhorse-1-1) |
| **Runway Gen-4.5 / Aleph 2.0** | `runway-gen4.5` | `runway`, `aleph-2.0` | Prose + edit verbs (`add`/`remove`/`re-light`) | None (post-production) | [freecreate.app/video](https://freecreate.app/video) |
| **Sora 2 / Sora 2 Pro** ⏹ | `sora-2` | `sora`, `sora-2-pro` | Labeled blocks (`Style`/`Cinematography`/`Actions`) | Retired `2026-09-24` | Migrate → `veo-3.1` / `kling-4.5` |

Machine-readable capability specs live in [`prompts/models.json`](prompts/models.json), and corpus + late-2026 studio families (`vidu-q3-pro`, `vidu-s3`, `pixverse-v7`) live in [`prompts/families.json`](prompts/families.json).

---

## 🗃 Layer 2 — Imported library

2509 prompts from ten MIT-licensed collections, normalized into one schema without losing provenance.

```bash
$ aivp library
Imported corpus: 2509 records from 10 sources (87 rejected at import)

Sources:
  lanshu-video-kit       596  MIT  https://github.com/cclank/lanshu-awesome-ai-video-kit
  learnprompt-seedance   879  MIT  https://github.com/LearnPrompt/awesome-seedance
  minimax-h3-cases       684  MIT  https://github.com/SkyNotSilent/awesome-MiniMax-H3-cases
  wan-3.0-prompts        157  MIT  https://github.com/flaqai/awesome_wan-3-0-prompts
  awesome-sora2-prompt    47  MIT  https://github.com/zhangchenchen/awesome_sora2_prompt
  huy-seedance-prompts    44  MIT  https://github.com/HuyLe82US/awesome-seedance-prompts
  wan-prompts             33  MIT  https://github.com/casimirvance5/wan-prompts
  veo3-prompts            27  MIT  https://github.com/liu-kaining/Awesome-Veo3-Prompts
  zerolu-seedance         24  MIT  https://github.com/ZeroLu/awesome-seedance
  zerolu-seedance-2.5     18  MIT  https://github.com/ZeroLu/awesome-seedance-2.5

By model family:
  seedance 1096 · minimax 722 · wan 213 · happyhorse 100 · kling 94
  sora 83 · veo 67 · runway 24 · hunyuan 22 · jimeng 22 · pika 22
  gemini-omni 9 · higgsfield 9 · cogvideox 8 · ltx-video 8 · mochi 8 · luma 2
```

Every imported record carries `sourceId`, `sourceUrl`, `license`, `upstreamId`, `upstreamCredit`, `upstreamUrl`, `upstreamTier` (preserved verbatim), `model` (verbatim), `modelFamily`, `modelVariant`, and `kind` (`prompt` vs `snippet`).

The importer refuses sources outside `MIT`, `Apache-2.0`, `CC0-1.0`, or `CC BY 4.0`, and writes all 87 rejected records with explicit reasons to `prompts/library-report.json`. Rebuilding from committed `data/snapshots/` is offline and deterministic (`npm run build` twice produces zero diff).

Full source table and excluded collections are documented in [ATTRIBUTION.md](ATTRIBUTION.md) and measured in [docs/CORPUS-ANALYSIS.md](docs/CORPUS-ANALYSIS.md).

---

## 📊 Corpus analysis

```bash
$ aivp stats
family              n  words p50  words p90   cams     dur%  med dur   dlg%   aud%   neg%   ref%  timeline%
------------------------------------------------------------------------------------------------------------
seedance         1096        271        815   1.04      47%       15    26%    58%    46%    17%        39%
minimax           722        269       1041   0.81      43%       15    26%    57%    41%    20%        41%
wan               213        150        269   0.47      69%       10    20%    48%    54%    17%        38%
happyhorse        100         35         50   0.48      18%        8     7%    43%     4%     1%        15%
kling              94         88        255   0.71      32%       20    26%    73%    17%     6%        15%
sora               83         83        173   0.52      12%       20     7%    46%     2%     7%        12%
veo                67        145        294   0.58      12%       14    51%    79%    13%    10%        12%
```

1. **Two length cultures.** HappyHorse sits at a 35-word median vs. ~271 words for Seedance and MiniMax.
2. **Audio direction is a family habit, not hardware.** Veo prompts include dialogue 51% of the time vs. 7% for HappyHorse.
3. **Negative constraints vary by 20×.** Pika-family prompts carry exclusions 91% of the time vs. 4% for HappyHorse.

---

## 🔁 Cross-model translation

```bash
aivp translate sora-2 kling-4.5 ./my-prompt.txt   # labeled → labeled: deterministic
aivp translate sora-2 wan-3.0   ./my-prompt.txt   # labeled → four-block
aivp translate sora-2 veo-3.1   ./my-prompt.txt   # adds explicit Dialogue/Audio
cat prompt.txt | aivp translate kling-4.5 seedance-2.6 --json
```

**Scope, stated plainly:**
- Labeled → labeled is deterministic.
- Unstructured prose sources are **returned unchanged with a warning** instead of guessed into fake labels.
- Missing fields are **omitted and reported**, never invented.

For semantic rewriting via an LLM, see [docs/PROMPT-TRANSLATION.md](docs/PROMPT-TRANSLATION.md).

---

## ✅ Validate before you spend credits

```bash
$ aivp validate kling-4.5 prompt.txt
score 96  words 118  OK

$ aivp validate --all
108 prompts checked — 0 errors, 0 warnings
```

Catches unresolved placeholders (`[BRAND NAME]`, `{CITY}`), visual contradictions (4K + film grain, slow-mo + high-speed, cinematic dolly + shaky handheld, "no zoom" + "push in"), director style pile-ups, missing labeled blocks, length envelope overflow, missing audio cues on audio-native models, image-to-video preservation omissions, motion-control missing clip references, and retired models.

---

## 🗂 Repository layout

```text
awesome-ai-video-prompts/
├── prompts/
│   ├── models.json            # 2026-12-30 verified capability registry
│   ├── families.json          # corpus + extended studio families
│   ├── generated.json         # curated aggregate (built)
│   ├── library.json           # imported corpus with provenance (built)
│   ├── library-report.json    # importer rejections with reasons (built)
│   └── scenes/                # 12 curated scene files (source of truth)
├── data/snapshots/            # committed upstream bytes (offline reproducible)
├── src/
│   ├── models.mjs             # registry loading & alias resolution
│   ├── search.mjs             # BM25-lite scorer for curated scenes
│   ├── library.mjs            # imported-corpus search + attribution + stats
│   ├── analyze.mjs            # prompt anatomy: camera, audio, duration
│   ├── translate.mjs          # labeled ↔ four-block ↔ prose renderers
│   ├── validate.mjs           # deterministic prompt lint rules
│   ├── deeplink.mjs           # stateless FreeCreate Studio deep-link + live catalog
│   ├── mcp-server.mjs         # zero-dep read-only MCP server (stdio JSON-RPC 2.0)
│   └── index.mjs              # public API
├── scripts/
│   ├── import-library.mjs     # snapshots → library.json
│   ├── build-data.mjs         # scenes/ → generated.json
│   ├── build-analysis.mjs     # library.json → docs/CORPUS-ANALYSIS.md
│   ├── build-site.mjs         # → site/index.html + site/library.json
│   └── serve-site.mjs         # local preview server
├── bin/cli.mjs                # aivp CLI
├── site/index.html            # GitHub Pages studio UI (zero deps)
├── docs/
│   ├── PROMPT-TRANSLATION.md
│   └── CORPUS-ANALYSIS.md
├── ATTRIBUTION.md
└── test/                      # 76 passing tests
```

---

## 🤝 Contributing & verification

```bash
npm run build                  # curated + imported + site + corpus analysis
npm run lint:data              # 108 curated prompts (0 errors) + corpus summary
npm test                       # 76 tests
```

---

## 🔗 Links

| | |
|---|---|
| 🌐 Interactive Docs | [freecreateapp.github.io/awesome-ai-video-prompts](https://freecreateapp.github.io/awesome-ai-video-prompts/) |
| 🔌 FreeCreate MCP | [freecreate.app/mcp](https://freecreate.app/mcp) · [ai-catalog.json](https://freecreate.app/.well-known/ai-catalog.json) |
| 🎬 Video Studio | [freecreate.app/video](https://freecreate.app/video) · [image-to-video](https://freecreate.app/image-to-video-generator) · [motion control](https://freecreate.app/motion-control-ai) |
| 🖼 Image Tools | [freecreate.app/image-tools](https://freecreate.app/image-tools) |
| 📖 Translation Guide | [docs/PROMPT-TRANSLATION.md](docs/PROMPT-TRANSLATION.md) |
| 📜 Attribution | [ATTRIBUTION.md](ATTRIBUTION.md) |

---

<div align="center">

**MIT** · maintained by [FreeCreate](https://freecreate.app)

</div>
