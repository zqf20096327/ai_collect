<h1 align="center">AI Visual Prompt Cookbook</h1>

<p align="center">
  <img src="assets/hero-collage.jpg" alt="AI Visual Prompt Cookbook: collage of AI image style prompts for Nano Banana Pro, GPT Image and Midjourney">
</p>

<p align="center">
  English |
  <a href="README.zh-CN.md">简体中文</a> |
  <a href="README.zh-TW.md">繁體中文</a> |
  <a href="README.ja.md">日本語</a> |
  <a href="README.ko.md">한국어</a> |
  <a href="README.id.md">Bahasa Indonesia</a>
</p>

<p align="center">
  <img alt="Styles" src="https://img.shields.io/badge/styles-344-ff5a7a?style=flat-square">
  <img alt="Previews" src="https://img.shields.io/badge/previews-688-4cc9f0?style=flat-square">
  <img alt="Format" src="https://img.shields.io/badge/format-style.json-111111?style=flat-square">
  <img alt="Languages" src="https://img.shields.io/badge/languages-6-f7b801?style=flat-square">
</p>

<p align="center">
  <strong>Copy a JSON, get a style.</strong> Drop one <code>style.json</code> into ChatGPT, Claude, Nano Banana Pro, or any LLM image workflow. Replace the variables, keep the visual system.
</p>

<p align="center">
  A curated library of plug-and-play visual prompt styles for AI image generation, distilled from visual design references and structured for more consistent, reusable output.
</p>

<p align="center">
  Curated by <a href="https://x.com/VigoCreativeAI">@VigoCreativeAI</a>, structured with assistance from OpenAI Codex. Star this repo to follow new style drops.
</p>

<p align="center">
  🖼️ <strong><a href="https://prompts.vigocreativeai.com/site/">Browse the online gallery</a></strong> · or jump to the <a href="#all-styles">All Styles gallery</a> / <a href="docs/CATALOG.md">full catalog</a> below.
</p>

<p align="center">
  💬 Made something with a style? <a href="https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook/discussions/categories/show-and-tell">Share it in Show and tell</a> · Want a style that isn't here? <a href="https://github.com/VigoZhao/AI-Visual-Prompt-Cookbook/discussions/categories/ideas">Request it</a>
</p>

## Quick Links

| Category | Good for | Start with |
| --- | --- | --- |
| Photo + Doodle | Social snapshots, lifestyle scenes, playful overlays | [Playful Mascot Doodle Snapshot](#playful-mascot-doodle-snapshot-style), [Cozy Bedroom Doodle Companion](#cozy-bedroom-doodle-companion-snapshot-style) |
| Zine + Collage | Fashion posters, music visuals, maximalist editorial layouts | [K-pop Apocalypse Ransom Zine](#k-pop-apocalypse-ransom-zine-style), [Y2K Grunge Hip-hop Cutout Poster](#y2k-grunge-hiphop-cutout-poster-style) |
| Type Posters | Big headline systems, loud campaign graphics, visual punch | [Impact Burst Halftone Comic Poster](#impact-burst-halftone-comic-poster-style), [Neon Kinetic Typographic Poster](#neon-kinetic-typographic-poster-style) |
| Travel + City | Destination posters, street scenes, urban diaries | [Clean Triptych Travel Vlog Thumbnail](#clean-triptych-travel-vlog-thumbnail-style), [Tokyo Kawaii Travel Collage Poster](#tokyo-kawaii-travel-collage-poster-style) |
| Editorial + Minimal | Cleaner compositions, structured layouts, quieter art direction | [Tri Color Hardcut Portrait Poster](#tri-color-hardcut-portrait-poster-style), [Soft Analog Future Editorial Poster](#soft-analog-future-editorial-poster-style) |
| Product + Campaign | Launch ads, product heroes, retail graphics | [Sunlit Coastal Product Blitz](#sunlit-coastal-product-blitz), [Electric Blue Silhouette Product Launch](#electric-blue-silhouette-product-launch-style) |

## Why This Exists

Most AI image prompts are one-off text blobs: hard to reuse, hard to compare, and hard to iterate on. This repo takes a different approach: each visual style is distilled into a structured `style.json` you can drop into any LLM-based image generation workflow. Same JSON, more consistent style direction across generations.

## Quick Start

1. Browse the [Featured Styles](#featured-styles), [Quick Links](#quick-links), or [All Styles](#all-styles).
2. Open a style folder and copy the `style.json`.
3. Paste the full JSON into ChatGPT, Claude, Nano Banana Pro, or any LLM-based image workflow.
4. Provide your own values for the variables declared in `environment_variables`, or edit a case in `examples[*].values`.
5. Generate the final image prompt and send it to your image model.

See the [Complete Example](#complete-example) below for a full input-to-output walkthrough.

### Recommended Image Models

This workflow works best with end-to-end multimodal image models that can read long structured JSON prompts and generate the final image in one step.

- ChatGPT Images 2 (OpenAI, gpt-image-2) — strong text rendering, 2K/4K output, reasoning before generation
- Nano Banana Pro (Google, Gemini 3 Pro Image) — 4K output, multilingual text accuracy, strong subject consistency

Other multimodal LLMs that accept long JSON prompts may also work but are not the primary recommendation.

## Complete Example

### Input → Output Walkthrough

This example uses [Mono Noir Type Portrait Poster Style](styles/mono-noir-type-portrait-poster-style/).

#### Step 1 — The Style

<details>
<summary>prompt_template excerpt</summary>

```text
Create a {ASPECT_RATIO} monochrome editorial poster in the Mono Noir Type Portrait Poster Style. Style fidelity lock: {STYLE_FIDELITY_ANCHORS}. Source content to avoid: {SOURCE_CONTENT_TO_AVOID}. Scene: {SUBJECT} {SUBJECT_ACTION} with {PRODUCT_OR_PROP} in {LOCATION}. Background elements: {BACKGROUND_ELEMENTS}. Wardrobe and styling: {WARDROBE_STYLE}. Composition: one large high-contrast black-and-white photographic subject, close crop, deep charcoal background, sparse negative space, shallow depth of field, serious noir editorial mood. If the aspect ratio is 16:9, make a landscape poster with the subject weighted to the right side and the headline block on the left. If the aspect ratio is 9:16, make a vertical poster with the headline stacked in the upper-left or middle-left field and the subject cropped large on the right or lower-right. Typography: render the exact readable lowercase headline text "{MAIN_TEXT}" as three short left-aligned lines...
```

</details>

#### Step 2 — Your Variables

```text
SUBJECT = a tired architect with silver hair
SUBJECT_ACTION = studying a folded blueprint in a late-night pause
PRODUCT_OR_PROP = a rolled plan tube and a pencil held low
LOCATION = a dim concrete studio after midnight
BACKGROUND_ELEMENTS = soft charcoal wall gradient, blurred drafting table edge, deep empty space
MAIN_TEXT = focus / outlasts / noise.
SECONDARY_TEXT = studio log 02:14
ACCENT_SYMBOL = a tiny white plus
WARDROBE_STYLE = dark work jacket over a plain black shirt
ASPECT_RATIO = 16:9
```

#### Step 3 — The Final Prompt

```text
Create a 16:9 monochrome editorial poster in the Mono Noir Type Portrait Poster Style. Style fidelity lock: black-and-white photographic portrait, deep charcoal background, giant lowercase left-aligned headline, first word in a white label, remaining words in white, high contrast, sparse negative space, close crop. Source content to avoid: no young woman with blunt bangs, no freckles close-up, no discipline beats procrastination text, no copied face or exact source crop. Scene: a tired architect with silver hair studying a folded blueprint in a late-night pause with a rolled plan tube and a pencil held low in a dim concrete studio after midnight. Background elements: soft charcoal wall gradient, blurred drafting table edge, deep empty space. Wardrobe and styling: dark work jacket over a plain black shirt. Composition: one large high-contrast black-and-white photographic subject, close crop, deep charcoal background, sparse negative space, shallow depth of field, serious noir editorial mood. If the aspect ratio is 16:9, make a landscape poster with the subject weighted to the right side and the headline block on the left. If the aspect ratio is 9:16, make a vertical poster with the headline stacked in the upper-left or middle-left field and the subject cropped large on the right or lower-right. Typography: render the exact readable lowercase headline text "focus
outlasts
noise." as three short left-aligned lines with tight leading; put the first headline word as black type inside a crisp white rectangular label, then set the remaining lines in heavy white type directly on the dark background. Add "studio log 02:14" only as tiny unobtrusive white microcopy if it fits. Use a tiny white plus only as a minimal typographic mark. Keep type sharp, flat, square-cornered, and massive. Photo treatment: realistic black-and-white studio photography, strong shadow falloff, visible facial or fabric texture, subtle grain, no color, no illustration, no collage, no extra panels, no logos, no watermark.
```

#### Step 4 — The Result

<img src="assets/thumbs/mono-noir-type-portrait-poster-style-16x9.jpg" alt="Mono Noir Type Portrait Poster Style result preview">

## Copy Prompt Library

Prefer the short path? Browse the generated [Copy Prompt Library](docs/copy-prompts/README.md) for a copy-ready prompt per style. The full reusable style systems still live in each `style.json`.

## Featured Styles

<!-- BEGIN GENERATED: featured (generated by scripts/generate-readme.py from data/catalog.json; do not edit by hand) -->
Six visual systems to start with. Every style ships as one JSON plus two preview images. Browse the complete set of 344 in the [All Styles](#all-styles) gallery below.

<!-- HTML table used for rich image+link cells -->

<table>
<tr>
<td width="33%" valign="top">
<a href="styles/tourney-cover"><img src="assets/thumbs/tourney-cover-16x9.jpg" alt="Tourney Cover preview"></a>
<h3>Tourney Cover</h3>
<p>Fake vintage sports-magazine covers for invented medieval extreme sports: a painterly-realistic adult athlete in polished plate armour painted with heraldic enamel racing livery, overlapping a huge navy blackletter masthead on off-white paper, with crimson blackletter cover lines, a 1500s issue date and a barcode block.</p>
<p><a href="styles/tourney-cover/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/tourney-cover.md">Copy Prompt</a> · <a href="styles/tourney-cover">Folder</a></p>
</td>
<td width="33%" valign="top">
<a href="styles/thread-bloom"><img src="assets/thumbs/thread-bloom-16x9.jpg" alt="Thread Bloom preview"></a>
<h3>Thread Bloom</h3>
<p>Arthouse film key art where a tight black-and-white photographic portrait is hand-embroidered with loose, scribbly thread flowers in vermilion, lemon, cobalt, sage and lavender, set on a flat cobalt field with a white paper border and a vermilion condensed-serif title.</p>
<p><a href="styles/thread-bloom/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/thread-bloom.md">Copy Prompt</a> · <a href="styles/thread-bloom">Folder</a></p>
</td>
<td width="33%" valign="top">
<a href="styles/loudmouth-gig-ink-h3"><img src="assets/thumbs/loudmouth-gig-ink-h3-16x9.jpg" alt="Loudmouth Gig Ink H3 preview"></a>
<h3>Loudmouth Gig Ink H3</h3>
<p>Hand-drawn underground gig posters: one giant shouting ink cartoon hero, flat hot pink, lemon yellow and cyan spot colours on cream paper, wobbly marker and brush lettering with the event info drawn into the picture.</p>
<p><a href="styles/loudmouth-gig-ink-h3/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/loudmouth-gig-ink-h3.md">Copy Prompt</a> · <a href="styles/loudmouth-gig-ink-h3">Folder</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a href="styles/roughhouse-pop-h3"><img src="assets/thumbs/roughhouse-pop-h3-16x9.jpg" alt="Roughhouse Pop H3 preview"></a>
<h3>Roughhouse Pop H3</h3>
<p>A loud adult movement campaign fusing colour-band typography, monochrome photo cutouts, body-entangled flat doodles and serif lettering hijacked by neon scribbles.</p>
<p><a href="styles/roughhouse-pop-h3/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/roughhouse-pop-h3.md">Copy Prompt</a> · <a href="styles/roughhouse-pop-h3">Folder</a></p>
</td>
<td width="33%" valign="top">
<a href="styles/modular-current-print"><img src="assets/thumbs/modular-current-print-16x9.jpg" alt="Modular Current Print preview"></a>
<h3>Modular Current Print</h3>
<p>Bold two- or three-ink geometric exhibition posters: a densely packed, flowing motif zone occupies roughly half the poster; open ivory paper outside it supplies the silence.</p>
<p><a href="styles/modular-current-print/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/modular-current-print.md">Copy Prompt</a> · <a href="styles/modular-current-print">Folder</a></p>
</td>
<td width="33%" valign="top">
<a href="styles/scarlet-ink-operative-dossiers"><img src="assets/thumbs/scarlet-ink-operative-dossiers-16x9.jpg" alt="Scarlet Ink Operative Dossiers preview"></a>
<h3>Scarlet Ink Operative Dossiers</h3>
<p>Segmented scarlet character dossiers with compact cream-on-black archive tabs, Swiss rails, local acid-yellow ink evidence and cold cinematic graphite 3D heroes.</p>
<p><a href="styles/scarlet-ink-operative-dossiers/style.json"><strong>Open style.json</strong></a> · <a href="docs/copy-prompts/scarlet-ink-operative-dossiers.md">Copy Prompt</a> · <a href="styles/scarlet-ink-operative-dossiers">Folder</a></p>
</td>
</tr>
</table>
<!-- END GENERATED: featured -->

## Package Shape

```text
styles/<style-slug>/
  style.json          # Machine-readable prompt template
  preview-16x9.jpg    # Landscape preview
  preview-9x16.jpg    # Portrait preview
```

## style.json v2.1 / v2.2

Every `style.json` is self-contained: copy the whole file into your LLM, then provide values for the variables declared in `environment_variables` or edit one of the `examples[*].values` cases.

- `prompt_template` is the reusable style prompt with `{VARIABLE}` placeholders.
- `environment_variables` declares every placeholder the template can use.
- Newer styles set `"schema_version": "2.2"` and declare only the variables their template uses (for example `SUBJECT`, `MAIN_TEXT`, `DESIGN_DIRECTION`); older v2.1 styles use the ten standard variables.
- `examples` contains ready-to-edit cases; each case stores only `case_name` and `values`.
- `style_fidelity_anchors` and `source_content_to_avoid` tell the model what to preserve and what not to copy.
- `negative_prompt` keeps watermarks, logos, direct source recreations, and off-style outputs away.

Rendered prompts such as `prompt_9x16`, `prompt_16x9`, or `full_prompt` are intentionally not stored. They are derived at generation time from `prompt_template` plus chosen values, so the JSON stays compact and does not drift.

Validate the library with:

```bash
python3 scripts/validate-style-json.py .
```


## All Styles

<!-- BEGIN GENERATED: all-styles (generated by scripts/generate-readme.py from data/catalog.json; do not edit by hand) -->
Browse all 344 styles below.

The complete library, including the featured styles above. Parts of a series share one card. For full descriptions and all file links per style, see [docs/CATALOG.md](docs/CATALOG.md).

<!-- HTML table used for rich image+link cells -->

<table>
<tr>
<td width="33%" valign="top">
<a id="tourney-cover"></a>
<a href="styles/tourney-cover"><img src="assets/thumbs/tourney-cover-16x9.jpg" alt="Tourney Cover preview"></a>
<p><strong><a href="styles/tourney-cover">Tourney Cover</a></strong><br>
<em>Fake vintage sports-magazine covers for invented medieval extreme sports: armoured athletes in heraldic racing livery under a huge navy blackletter masthead with crimson cover lines.</em><br>
<a href="styles/tourney-cover/style.json">style.json</a> · <a href="docs/copy-prompts/tourney-cover.md">prompt</a> · <a href="styles/tourney-cover/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="thread-bloom"></a>
<a href="styles/thread-bloom"><img src="assets/thumbs/thread-bloom-16x9.jpg" alt="Thread Bloom preview"></a>
<p><strong><a href="styles/thread-bloom">Thread Bloom</a></strong><br>
<em>Arthouse film key art: black-and-white portrait photos hand-embroidered with scribbly multicolour thread flowers on a flat cobalt field with a vermilion condensed-serif title.</em><br>
<a href="styles/thread-bloom/style.json">style.json</a> · <a href="docs/copy-prompts/thread-bloom.md">prompt</a> · <a href="styles/thread-bloom/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="loudmouth-gig-ink-h3"></a>
<a href="styles/loudmouth-gig-ink-h3"><img src="assets/thumbs/loudmouth-gig-ink-h3-16x9.jpg" alt="Loudmouth Gig Ink H3 preview"></a>
<p><strong><a href="styles/loudmouth-gig-ink-h3">Loudmouth Gig Ink H3</a></strong><br>
<em>Hand-drawn underground gig posters: one giant shouting ink cartoon hero in hot pink, lemon and cyan spot colours, with wobbly marker lettering drawn into the picture.</em><br>
<a href="styles/loudmouth-gig-ink-h3/style.json">style.json</a> · <a href="docs/copy-prompts/loudmouth-gig-ink-h3.md">prompt</a> · <a href="styles/loudmouth-gig-ink-h3/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="roughhouse-pop-h3"></a>
<a href="styles/roughhouse-pop-h3"><img src="assets/thumbs/roughhouse-pop-h3-16x9.jpg" alt="Roughhouse Pop H3 preview"></a>
<p><strong><a href="styles/roughhouse-pop-h3">Roughhouse Pop H3</a></strong><br>
<em>Loud adult movement campaign mixing colour-band type, monochrome photo cutouts, body-entangled flat doodles and serif lettering hijacked by neon scribbles.</em><br>
<a href="styles/roughhouse-pop-h3/style.json">style.json</a> · <a href="docs/copy-prompts/roughhouse-pop-h3.md">prompt</a> · <a href="styles/roughhouse-pop-h3/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="modular-current-print"></a>
<a href="styles/modular-current-print"><img src="assets/thumbs/modular-current-print-16x9.jpg" alt="Modular Current Print preview"></a>
<p><strong><a href="styles/modular-current-print">Modular Current Print</a></strong><br>
<em>Bold two- or three-ink geometric exhibition posters: a dense, flowing modular motif zone fills half the sheet while open ivory paper supplies the silence.</em><br>
<a href="styles/modular-current-print/style.json">style.json</a> · <a href="docs/copy-prompts/modular-current-print.md">prompt</a> · <a href="styles/modular-current-print/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="scarlet-ink-operative-dossiers"></a>
<a href="styles/scarlet-ink-operative-dossiers"><img src="assets/thumbs/scarlet-ink-operative-dossiers-16x9.jpg" alt="Scarlet Ink Operative Dossiers preview"></a>
<p><strong><a href="styles/scarlet-ink-operative-dossiers">Scarlet Ink Operative Dossiers</a></strong><br>
<em>Segmented scarlet character dossiers: graphite 3D operatives with cream-on-black archive tabs, Swiss rails and local acid-yellow ink evidence marks.</em><br>
<a href="styles/scarlet-ink-operative-dossiers/style.json">style.json</a> · <a href="docs/copy-prompts/scarlet-ink-operative-dossiers.md">prompt</a> · <a href="styles/scarlet-ink-operative-dossiers/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="quiet-vector-operatives"></a>
<a href="styles/quiet-vector-operatives"><img src="assets/thumbs/quiet-vector-operatives-16x9.jpg" alt="Quiet Vector Operatives preview"></a>
<p><strong><a href="styles/quiet-vector-operatives">Quiet Vector Operatives</a></strong><br>
<em>Cool-toned cinematic character dossiers with large quiet fields, strong outlines, restrained technical type and local 3D-to-ink-line transitions, built from four fused sources.</em><br>
<a href="styles/quiet-vector-operatives/style.json">style.json</a> · <a href="docs/copy-prompts/quiet-vector-operatives.md">prompt</a> · <a href="styles/quiet-vector-operatives/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="signal-rupture-dossier"></a>
<a href="styles/signal-rupture-dossier"><img src="assets/thumbs/signal-rupture-dossier-16x9.jpg" alt="Signal Rupture Dossier preview"></a>
<p><strong><a href="styles/signal-rupture-dossier">Signal Rupture Dossier</a></strong><br>
<em>Cinematic sci-fi character dossiers mixing cold steel space, vermilion black blocks, acid-yellow offset ink lines and oversized narrow name type: ballast pilot, rail courier, archive keeper, orbital rigger.</em><br>
<a href="styles/signal-rupture-dossier/style.json">style.json</a> · <a href="docs/copy-prompts/signal-rupture-dossier.md">prompt</a> · <a href="styles/signal-rupture-dossier/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="scarlet-diagonal-character"></a>
<a href="styles/scarlet-diagonal-character"><img src="assets/thumbs/scarlet-diagonal-character-16x9.jpg" alt="Scarlet Diagonal Character preview"></a>
<p><strong><a href="styles/scarlet-diagonal-character">Scarlet Diagonal Character</a></strong><br>
<em>Scarlet sci-fi character dossiers with grayscale brush-rendered heroes, giant slanted solid and outline lettering, technical marginalia and forceful layered cropping.</em><br>
<a href="styles/scarlet-diagonal-character/style.json">style.json</a> · <a href="docs/copy-prompts/scarlet-diagonal-character.md">prompt</a> · <a href="styles/scarlet-diagonal-character/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="vermilion-marker-folk"></a>
<a id="vermilion-marker-folk-part-02"></a>
<a href="styles/vermilion-marker-folk"><img src="assets/thumbs/vermilion-marker-folk-16x9.jpg" alt="Vermilion Marker Folk preview"></a>
<p><strong><a href="styles/vermilion-marker-folk">Vermilion Marker Folk</a></strong><br>
<em>Full-bleed vermilion folk event posters with uneven thick black marker strokes, naive round-headed figures sharing one action, dense dot textures and a compact two-typeface hierarchy.</em><br>
<a href="styles/vermilion-marker-folk/style.json">style.json</a> · <a href="docs/copy-prompts/vermilion-marker-folk.md">prompt</a> · <a href="styles/vermilion-marker-folk/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/vermilion-marker-folk-part-02">Part 2</a></p>
</td>
<td width="33%" valign="top">
<a id="salvage-signal-editorial"></a>
<a href="styles/salvage-signal-editorial"><img src="assets/thumbs/salvage-signal-editorial-16x9.jpg" alt="Salvage Signal Editorial preview"></a>
<p><strong><a href="styles/salvage-signal-editorial">Salvage Signal Editorial</a></strong><br>
<em>White-space industrial editorial posters with tactile salvage machinery and organic life, painted realism, vermilion condensed type and sparse technical marks.</em><br>
<a href="styles/salvage-signal-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/salvage-signal-editorial.md">prompt</a> · <a href="styles/salvage-signal-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="oxblood-halftone-manifesto"></a>
<a href="styles/oxblood-halftone-manifesto"><img src="assets/thumbs/oxblood-halftone-manifesto-16x9.jpg" alt="Oxblood Halftone Manifesto preview"></a>
<p><strong><a href="styles/oxblood-halftone-manifesto">Oxblood Halftone Manifesto</a></strong><br>
<em>Two-color oxblood and gray-white manifesto poster with coarse halftone photography crossing a modular grid, ultra-narrow tall type, generous white space and worn folded-paper texture.</em><br>
<a href="styles/oxblood-halftone-manifesto/style.json">style.json</a> · <a href="docs/copy-prompts/oxblood-halftone-manifesto.md">prompt</a> · <a href="styles/oxblood-halftone-manifesto/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="cobalt-lime-run-brand-board"></a>
<a href="styles/cobalt-lime-run-brand-board"><img src="assets/thumbs/cobalt-lime-run-brand-board-16x9.jpg" alt="Cobalt Lime Run Brand Board preview"></a>
<p><strong><a href="styles/cobalt-lime-run-brand-board">Cobalt Lime Run Brand Board</a></strong><br>
<em>Flat-vector sports-nutrition brand board: a black-lined runner crossing a hand-cut cream paper wordmark on cobalt or acid lime, with liquid splashes, sparkle stars and white sticker badges.</em><br>
<a href="styles/cobalt-lime-run-brand-board/style.json">style.json</a> · <a href="docs/copy-prompts/cobalt-lime-run-brand-board.md">prompt</a> · <a href="styles/cobalt-lime-run-brand-board/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="amber-ring-wearable-campaign"></a>
<a href="styles/amber-ring-wearable-campaign"><img src="assets/thumbs/amber-ring-wearable-campaign-16x9.jpg" alt="Amber Ring Wearable Campaign preview"></a>
<p><strong><a href="styles/amber-ring-wearable-campaign">Amber Ring Wearable Campaign</a></strong><br>
<em>Premium sports-wearable launch: low-key studio photos of athletic hands and wrists on an amber-to-black glow, with frosted-glass rings and a geometric wordmark.</em><br>
<a href="styles/amber-ring-wearable-campaign/style.json">style.json</a> · <a href="docs/copy-prompts/amber-ring-wearable-campaign.md">prompt</a> · <a href="styles/amber-ring-wearable-campaign/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="amber-scan-editorial"></a>
<a id="amber-scan-editorial-part-02"></a>
<a id="amber-scan-editorial-part-03"></a>
<a id="amber-scan-editorial-part-04"></a>
<a href="styles/amber-scan-editorial"><img src="assets/thumbs/amber-scan-editorial-16x9.jpg" alt="Amber Scan Editorial preview"></a>
<p><strong><a href="styles/amber-scan-editorial">Amber Scan Editorial</a></strong><br>
<em>Warm amber photography with horizontal slit-scan smears, giant softened headlines, small crisp white copy, thin orbit lines and light halftone on paper grain.</em><br>
<a href="styles/amber-scan-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/amber-scan-editorial.md">prompt</a> · <a href="styles/amber-scan-editorial/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/amber-scan-editorial-part-02">Part 2</a> · <a href="styles/amber-scan-editorial-part-03">Part 3</a> · <a href="styles/amber-scan-editorial-part-04">Part 4</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="amber-scan-editorial-part-02-set-02"></a>
<a href="styles/amber-scan-editorial-part-02-set-02"><img src="assets/thumbs/amber-scan-editorial-part-02-set-02-16x9.jpg" alt="Amber Scan Editorial — Part 2 Set 02 preview"></a>
<p><strong><a href="styles/amber-scan-editorial-part-02-set-02">Amber Scan Editorial — Part 2 Set 02</a></strong><br>
<em>Part 2 Set 2: lifting weight, a surging dry ocean, mending weather and rebirth, in warm amber slit-scan photography with two-scale headlines and fine geometric lines.</em><br>
<a href="styles/amber-scan-editorial-part-02-set-02/style.json">style.json</a> · <a href="docs/copy-prompts/amber-scan-editorial-part-02-set-02.md">prompt</a> · <a href="styles/amber-scan-editorial-part-02-set-02/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="split-scan-editorial"></a>
<a href="styles/split-scan-editorial"><img src="assets/thumbs/split-scan-editorial-16x9.jpg" alt="Split Scan Editorial preview"></a>
<p><strong><a href="styles/split-scan-editorial">Split Scan Editorial</a></strong><br>
<em>Full-bleed sensuous fashion photography displaced into irregular vertical strips beneath intact white extended grotesk type, applied to music, material, botany and movement.</em><br>
<a href="styles/split-scan-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/split-scan-editorial.md">prompt</a> · <a href="styles/split-scan-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="velocity-type-sport"></a>
<a id="velocity-type-sport-part-02"></a>
<a id="velocity-type-sport-part-03"></a>
<a id="velocity-type-sport-part-04"></a>
<a id="velocity-type-sport-part-05"></a>
<a id="velocity-type-sport-part-06"></a>
<a id="velocity-type-sport-part-07"></a>
<a id="velocity-type-sport-part-08"></a>
<a id="velocity-type-sport-part-09"></a>
<a id="velocity-type-sport-part-10"></a>
<a id="velocity-type-sport-part-11"></a>
<a href="styles/velocity-type-sport"><img src="assets/thumbs/velocity-type-sport-16x9.jpg" alt="Velocity Type Sport preview"></a>
<p><strong><a href="styles/velocity-type-sport">Velocity Type Sport</a></strong><br>
<em>Extreme-perspective sports photos woven through giant white oblique type, with a bright color haze in a dark field.</em><br>
<a href="styles/velocity-type-sport/style.json">style.json</a> · <a href="docs/copy-prompts/velocity-type-sport.md">prompt</a> · <a href="styles/velocity-type-sport/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/velocity-type-sport-part-02">Part 2</a> · <a href="styles/velocity-type-sport-part-03">Part 3</a> · <a href="styles/velocity-type-sport-part-04">Part 4</a> · <a href="styles/velocity-type-sport-part-05">Part 5</a> · <a href="styles/velocity-type-sport-part-06">Part 6</a> · <a href="styles/velocity-type-sport-part-07">Part 7</a> · <a href="styles/velocity-type-sport-part-08">Part 8</a> · <a href="styles/velocity-type-sport-part-09">Part 9</a> · <a href="styles/velocity-type-sport-part-10">Part 10</a> · <a href="styles/velocity-type-sport-part-11">Part 11</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters"></a>
<a id="chromatic-gesture-characters-part-02"></a>
<a id="chromatic-gesture-characters-part-03"></a>
<a id="chromatic-gesture-characters-part-04"></a>
<a id="chromatic-gesture-characters-part-05"></a>
<a id="chromatic-gesture-characters-part-06"></a>
<a id="chromatic-gesture-characters-part-07"></a>
<a id="chromatic-gesture-characters-part-08"></a>
<a id="chromatic-gesture-characters-part-09"></a>
<a id="chromatic-gesture-characters-part-10"></a>
<a id="chromatic-gesture-characters-part-11"></a>
<a id="chromatic-gesture-characters-part-12"></a>
<a id="chromatic-gesture-characters-part-13"></a>
<a id="chromatic-gesture-characters-part-14"></a>
<a id="chromatic-gesture-characters-part-15"></a>
<a id="chromatic-gesture-characters-part-16"></a>
<a id="chromatic-gesture-characters-part-17"></a>
<a id="chromatic-gesture-characters-part-18"></a>
<a id="chromatic-gesture-characters-part-19"></a>
<a id="chromatic-gesture-characters-part-20"></a>
<a id="chromatic-gesture-characters-part-21"></a>
<a id="chromatic-gesture-characters-part-22"></a>
<a id="chromatic-gesture-characters-part-23"></a>
<a id="chromatic-gesture-characters-part-24"></a>
<a id="chromatic-gesture-characters-part-25"></a>
<a id="chromatic-gesture-characters-part-26"></a>
<a id="chromatic-gesture-characters-part-27"></a>
<a id="chromatic-gesture-characters-part-28"></a>
<a id="chromatic-gesture-characters-part-29"></a>
<a id="chromatic-gesture-characters-part-30"></a>
<a id="chromatic-gesture-characters-part-31"></a>
<a id="chromatic-gesture-characters-part-32"></a>
<a id="chromatic-gesture-characters-part-33"></a>
<a id="chromatic-gesture-characters-part-34"></a>
<a id="chromatic-gesture-characters-part-35"></a>
<a href="styles/chromatic-gesture-characters"><img src="assets/thumbs/chromatic-gesture-characters-16x9.jpg" alt="Chromatic Gesture Characters preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters">Chromatic Gesture Characters</a></strong><br>
<em>Exaggerated geometric character posters with sculptural color blocks, minimal black faces, hot-pink clashes, airbrushed shadows and fine print grain.</em><br>
<a href="styles/chromatic-gesture-characters/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters.md">prompt</a> · <a href="styles/chromatic-gesture-characters/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/chromatic-gesture-characters-part-02">Part 2</a> · <a href="styles/chromatic-gesture-characters-part-03">Part 3</a> · <a href="styles/chromatic-gesture-characters-part-04">Part 4</a> · <a href="styles/chromatic-gesture-characters-part-05">Part 5</a> · <a href="styles/chromatic-gesture-characters-part-06">Part 6</a> · <a href="styles/chromatic-gesture-characters-part-07">Part 7</a> · <a href="styles/chromatic-gesture-characters-part-08">Part 8</a> · <a href="styles/chromatic-gesture-characters-part-09">Part 9</a> · <a href="styles/chromatic-gesture-characters-part-10">Part 10</a> · <a href="styles/chromatic-gesture-characters-part-11">Part 11</a> · <a href="styles/chromatic-gesture-characters-part-12">Part 12</a> · <a href="styles/chromatic-gesture-characters-part-13">Part 13</a> · <a href="styles/chromatic-gesture-characters-part-14">Part 14</a> · <a href="styles/chromatic-gesture-characters-part-15">Part 15</a> · <a href="styles/chromatic-gesture-characters-part-16">Part 16</a> · <a href="styles/chromatic-gesture-characters-part-17">Part 17</a> · <a href="styles/chromatic-gesture-characters-part-18">Part 18</a> · <a href="styles/chromatic-gesture-characters-part-19">Part 19</a> · <a href="styles/chromatic-gesture-characters-part-20">Part 20</a> · <a href="styles/chromatic-gesture-characters-part-21">Part 21</a> · <a href="styles/chromatic-gesture-characters-part-22">Part 22</a> · <a href="styles/chromatic-gesture-characters-part-23">Part 23</a> · <a href="styles/chromatic-gesture-characters-part-24">Part 24</a> · <a href="styles/chromatic-gesture-characters-part-25">Part 25</a> · <a href="styles/chromatic-gesture-characters-part-26">Part 26</a> · <a href="styles/chromatic-gesture-characters-part-27">Part 27</a> · <a href="styles/chromatic-gesture-characters-part-28">Part 28</a> · <a href="styles/chromatic-gesture-characters-part-29">Part 29</a> · <a href="styles/chromatic-gesture-characters-part-30">Part 30</a> · <a href="styles/chromatic-gesture-characters-part-31">Part 31</a> · <a href="styles/chromatic-gesture-characters-part-32">Part 32</a> · <a href="styles/chromatic-gesture-characters-part-33">Part 33</a> · <a href="styles/chromatic-gesture-characters-part-34">Part 34</a> · <a href="styles/chromatic-gesture-characters-part-35">Part 35</a></p>
</td>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-27-set-02"></a>
<a href="styles/chromatic-gesture-characters-part-27-set-02"><img src="assets/thumbs/chromatic-gesture-characters-part-27-set-02-16x9.jpg" alt="Chromatic Gesture Characters — Part 27 Set 02 preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-27-set-02">Chromatic Gesture Characters — Part 27 Set 02</a></strong><br>
<em>Part 27 Set 2: a rhino with cloud horns, dice footprints, an opened heart and a palm cactus as exaggerated geometric figures in pink colour-clash grainy print.</em><br>
<a href="styles/chromatic-gesture-characters-part-27-set-02/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-27-set-02.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-27-set-02/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-32-set-02"></a>
<a id="chromatic-gesture-characters-part-32-set-03"></a>
<a href="styles/chromatic-gesture-characters-part-32-set-02"><img src="assets/thumbs/chromatic-gesture-characters-part-32-set-02-16x9.jpg" alt="Chromatic Gesture Characters — Part 32 Set 02 preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-32-set-02">Chromatic Gesture Characters — Part 32 Set 02</a></strong><br>
<em>Part 32 Set 2: a reflection walking out of a mirror, a shadow doorway, a fold making volume and a giant balanced on blank space as exaggerated geometric figures in pink colour-clash grainy print.</em><br>
<a href="styles/chromatic-gesture-characters-part-32-set-02/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-32-set-02.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-32-set-02/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/chromatic-gesture-characters-part-32-set-03">Set 3</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-33-set-02"></a>
<a href="styles/chromatic-gesture-characters-part-33-set-02"><img src="assets/thumbs/chromatic-gesture-characters-part-33-set-02-16x9.jpg" alt="Chromatic Gesture Characters Part 33 Set 02 — Ordinary Things Unexpected Possibilities preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-33-set-02">Chromatic Gesture Characters Part 33 Set 02 — Ordinary Things Unexpected Possibilities</a></strong><br>
<em>Part 33 Set 2: a paperclip bird, candle butterfly, dice stairway and paint doorway as everyday objects with one impossible event, in monumental cut-shape print.</em><br>
<a href="styles/chromatic-gesture-characters-part-33-set-02/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-33-set-02.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-33-set-02/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-36-set-02"></a>
<a href="styles/chromatic-gesture-characters-part-36-set-02"><img src="assets/thumbs/chromatic-gesture-characters-part-36-set-02-16x9.jpg" alt="Chromatic Gesture Characters Part36 Set02 — Inside Out preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-36-set-02">Chromatic Gesture Characters Part36 Set02 — Inside Out</a></strong><br>
<em>Part 36 Set 2: untangling brows, holding back a comment, releasing a breath and opening protective hands, shown through huge pink faces and compact blue-green bodies.</em><br>
<a href="styles/chromatic-gesture-characters-part-36-set-02/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-36-set-02.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-36-set-02/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-36-set-03"></a>
<a href="styles/chromatic-gesture-characters-part-36-set-03"><img src="assets/thumbs/chromatic-gesture-characters-part-36-set-03-16x9.jpg" alt="Chromatic Gesture Characters Part36 Set03 — Beyond the Frame preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-36-set-03">Chromatic Gesture Characters Part36 Set03 — Beyond the Frame</a></strong><br>
<em>Part 36 Set 3: stretched human silhouettes pushing a frame open, meeting across distance, stepping out of a circuit and resting across pause bars, in pink, cobalt and emerald.</em><br>
<a href="styles/chromatic-gesture-characters-part-36-set-03/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-36-set-03.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-36-set-03/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="chromatic-gesture-characters-part-36-set-04"></a>
<a href="styles/chromatic-gesture-characters-part-36-set-04"><img src="assets/thumbs/chromatic-gesture-characters-part-36-set-04-16x9.jpg" alt="Chromatic Gesture Characters Part36 Set04 — Small Rebellions preview"></a>
<p><strong><a href="styles/chromatic-gesture-characters-part-36-set-04">Chromatic Gesture Characters Part36 Set04 — Small Rebellions</a></strong><br>
<em>Part 36 Set 4: sparse surreal jokes: a reclining shadow, hands wringing a raincloud, a person emerging through paper and an anvil carried like a balloon.</em><br>
<a href="styles/chromatic-gesture-characters-part-36-set-04/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-gesture-characters-part-36-set-04.md">prompt</a> · <a href="styles/chromatic-gesture-characters-part-36-set-04/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="blue-veil-editorial"></a>
<a id="blue-veil-editorial-set-02"></a>
<a id="blue-veil-editorial-set-03"></a>
<a id="blue-veil-editorial-set-04"></a>
<a href="styles/blue-veil-editorial"><img src="assets/thumbs/blue-veil-editorial-16x9.jpg" alt="Blue Veil Editorial preview"></a>
<p><strong><a href="styles/blue-veil-editorial">Blue Veil Editorial</a></strong><br>
<em>Ice-blue monochrome photography seen through hammered glass: clear apertures cut into diffused midnight-blue masses, with compact white hand-cut lettering.</em><br>
<a href="styles/blue-veil-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/blue-veil-editorial.md">prompt</a> · <a href="styles/blue-veil-editorial/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/blue-veil-editorial-set-02">Set 2</a> · <a href="styles/blue-veil-editorial-set-03">Set 3</a> · <a href="styles/blue-veil-editorial-set-04">Set 4</a></p>
</td>
<td width="33%" valign="top">
<a id="chromatic-halftone-haze"></a>
<a id="chromatic-halftone-haze-set-02"></a>
<a id="chromatic-halftone-haze-set-03"></a>
<a id="chromatic-halftone-haze-set-04"></a>
<a id="chromatic-halftone-haze-set-05"></a>
<a id="chromatic-halftone-haze-set-06"></a>
<a id="chromatic-halftone-haze-set-07"></a>
<a id="chromatic-halftone-haze-set-08"></a>
<a id="chromatic-halftone-haze-set-09"></a>
<a href="styles/chromatic-halftone-haze"><img src="assets/thumbs/chromatic-halftone-haze-16x9.jpg" alt="Chromatic Halftone Haze preview"></a>
<p><strong><a href="styles/chromatic-halftone-haze">Chromatic Halftone Haze</a></strong><br>
<em>High-contrast photography rebuilt from dense CMYK halftone dots, with creamy blurred megatype crossing the subject against sharp tight black text, in sound, force, bloom and concrete themes.</em><br>
<a href="styles/chromatic-halftone-haze/style.json">style.json</a> · <a href="docs/copy-prompts/chromatic-halftone-haze.md">prompt</a> · <a href="styles/chromatic-halftone-haze/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/chromatic-halftone-haze-set-02">Set 2</a> · <a href="styles/chromatic-halftone-haze-set-03">Set 3</a> · <a href="styles/chromatic-halftone-haze-set-04">Set 4</a> · <a href="styles/chromatic-halftone-haze-set-05">Set 5</a> · <a href="styles/chromatic-halftone-haze-set-06">Set 6</a> · <a href="styles/chromatic-halftone-haze-set-07">Set 7</a> · <a href="styles/chromatic-halftone-haze-set-08">Set 8</a> · <a href="styles/chromatic-halftone-haze-set-09">Set 9</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="monumental-editorial-set-03"></a>
<a href="styles/monumental-editorial-set-03"><img src="assets/thumbs/monumental-editorial-set-03-16x9.jpg" alt="Monumental Editorial — Set 03 preview"></a>
<p><strong><a href="styles/monumental-editorial-set-03">Monumental Editorial — Set 03</a></strong><br>
<em>Set 3: wet clay, fire, sunlit architecture and airborne silk, in clean condensed white monumental type that shifts material, scale and color field per case.</em><br>
<a href="styles/monumental-editorial-set-03/style.json">style.json</a> · <a href="docs/copy-prompts/monumental-editorial-set-03.md">prompt</a> · <a href="styles/monumental-editorial-set-03/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="slice-signal-editorial"></a>
<a id="slice-signal-editorial-set-02"></a>
<a href="styles/slice-signal-editorial"><img src="assets/thumbs/slice-signal-editorial-16x9.jpg" alt="Slice Signal Editorial preview"></a>
<p><strong><a href="styles/slice-signal-editorial">Slice Signal Editorial</a></strong><br>
<em>Experimental editorial posters with oversized condensed headlines, scarlet blocks, and photograph subjects cut by vertical slices.</em><br>
<a href="styles/slice-signal-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/slice-signal-editorial.md">prompt</a> · <a href="styles/slice-signal-editorial/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/slice-signal-editorial-set-02">Set 2</a></p>
</td>
<td width="33%" valign="top">
<a id="cream-curve-editorial"></a>
<a id="cream-curve-editorial-set-02"></a>
<a href="styles/cream-curve-editorial"><img src="assets/thumbs/cream-curve-editorial-16x9.jpg" alt="Cream Curve Editorial preview"></a>
<p><strong><a href="styles/cream-curve-editorial">Cream Curve Editorial</a></strong><br>
<em>Sunlit editorial posters shaped by monumental condensed cream lettering, elastic curves, and subject/type depth exchanges.</em><br>
<a href="styles/cream-curve-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/cream-curve-editorial.md">prompt</a> · <a href="styles/cream-curve-editorial/preview-9x16.jpg">9:16</a></p>
<p>Series: <a href="styles/cream-curve-editorial-set-02">Set 2</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="blurred-speed-megatype"></a>
<a href="styles/blurred-speed-megatype"><img src="assets/thumbs/blurred-speed-megatype-16x9.jpg" alt="Blurred Speed Megatype preview"></a>
<p><strong><a href="styles/blurred-speed-megatype">Blurred Speed Megatype</a></strong><br>
<em>Sports gear frozen in sharp close-up while long-exposure streaks, gradient color fields and giant white geometric type convey speed.</em><br>
<a href="styles/blurred-speed-megatype/style.json">style.json</a> · <a href="docs/copy-prompts/blurred-speed-megatype.md">prompt</a> · <a href="styles/blurred-speed-megatype/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="elastic-type-aperture"></a>
<a href="styles/elastic-type-aperture"><img src="assets/thumbs/elastic-type-aperture-16x9.jpg" alt="Elastic Type Aperture preview"></a>
<p><strong><a href="styles/elastic-type-aperture">Elastic Type Aperture</a></strong><br>
<em>Elastic white megatype on black opens a dynamic window around low-angle full-color street-life photography of riders, courts and movement.</em><br>
<a href="styles/elastic-type-aperture/style.json">style.json</a> · <a href="docs/copy-prompts/elastic-type-aperture.md">prompt</a> · <a href="styles/elastic-type-aperture/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="acid-serif-playground"></a>
<a href="styles/acid-serif-playground"><img src="assets/thumbs/acid-serif-playground-16x9.jpg" alt="Acid Serif Playground preview"></a>
<p><strong><a href="styles/acid-serif-playground">Acid Serif Playground</a></strong><br>
<em>Grainy ground-level lifestyle action layered with monumental white serif words, electric-green calligraphic interruptions and one playful tactile symbol per poster.</em><br>
<a href="styles/acid-serif-playground/style.json">style.json</a> · <a href="docs/copy-prompts/acid-serif-playground.md">prompt</a> · <a href="styles/acid-serif-playground/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="kinetic-ribbon-megatype"></a>
<a href="styles/kinetic-ribbon-megatype"><img src="assets/thumbs/kinetic-ribbon-megatype-16x9.jpg" alt="Kinetic Ribbon Megatype preview"></a>
<p><strong><a href="styles/kinetic-ribbon-megatype">Kinetic Ribbon Megatype</a></strong><br>
<em>Dark oversized italic type on cold white with a realistic floating subject and fluorescent 3D ribbons that become motion, scent or sound waves for each theme.</em><br>
<a href="styles/kinetic-ribbon-megatype/style.json">style.json</a> · <a href="docs/copy-prompts/kinetic-ribbon-megatype.md">prompt</a> · <a href="styles/kinetic-ribbon-megatype/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="gilded-extrusion-athlete-type"></a>
<a href="styles/gilded-extrusion-athlete-type"><img src="assets/thumbs/gilded-extrusion-athlete-type-16x9.jpg" alt="Gilded Extrusion Athlete Type preview"></a>
<p><strong><a href="styles/gilded-extrusion-athlete-type">Gilded Extrusion Athlete Type</a></strong><br>
<em>Black and warm-metal typography treated as spatial architecture, surfaces or sequential slices around athlete photography of fencers, gymnasts, volleyball and sprinters.</em><br>
<a href="styles/gilded-extrusion-athlete-type/style.json">style.json</a> · <a href="docs/copy-prompts/gilded-extrusion-athlete-type.md">prompt</a> · <a href="styles/gilded-extrusion-athlete-type/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="cyan-halftone-street-action"></a>
<a href="styles/cyan-halftone-street-action"><img src="assets/thumbs/cyan-halftone-street-action-16x9.jpg" alt="Cyan Halftone Street Action preview"></a>
<p><strong><a href="styles/cyan-halftone-street-action">Cyan Halftone Street Action</a></strong><br>
<em>Playful extreme-wide street-sport photography with cold cyan architecture, white diagonal repeat-text ribbons and oversized condensed type under a fine black halftone screen.</em><br>
<a href="styles/cyan-halftone-street-action/style.json">style.json</a> · <a href="docs/copy-prompts/cyan-halftone-street-action.md">prompt</a> · <a href="styles/cyan-halftone-street-action/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="kraft-interior-perspective-type"></a>
<a href="styles/kraft-interior-perspective-type"><img src="assets/thumbs/kraft-interior-perspective-type-16x9.jpg" alt="Kraft Interior Perspective Type preview"></a>
<p><strong><a href="styles/kraft-interior-perspective-type">Kraft Interior Perspective Type</a></strong><br>
<em>Immersive inside-package photography where folded kraft walls become the type stage around a bright opening, with a person and meaningful object crossing between outside and lens.</em><br>
<a href="styles/kraft-interior-perspective-type/style.json">style.json</a> · <a href="docs/copy-prompts/kraft-interior-perspective-type.md">prompt</a> · <a href="styles/kraft-interior-perspective-type/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="retro-grossout-pop-cartoon"></a>
<a href="styles/retro-grossout-pop-cartoon"><img src="assets/thumbs/retro-grossout-pop-cartoon-16x9.jpg" alt="Retro Gross-Out Pop Cartoon preview"></a>
<p><strong><a href="styles/retro-grossout-pop-cartoon">Retro Gross-Out Pop Cartoon</a></strong><br>
<em>Retro American novelty-cartoon poster with one oversized absurd character, elastic anatomy, huge slanted lettering, checkerboard bands, starbursts and a cream-red-yellow palette.</em><br>
<a href="styles/retro-grossout-pop-cartoon/style.json">style.json</a> · <a href="docs/copy-prompts/retro-grossout-pop-cartoon.md">prompt</a> · <a href="styles/retro-grossout-pop-cartoon/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="pastel-pulp-triptych-action-poster-style"></a>
<a href="styles/pastel-pulp-triptych-action-poster-style"><img src="assets/thumbs/pastel-pulp-triptych-action-poster-style-16x9.jpg" alt="Pastel Pulp Triptych Action Poster Style preview"></a>
<p><strong><a href="styles/pastel-pulp-triptych-action-poster-style">Pastel Pulp Triptych Action Poster Style</a></strong><br>
<em>Retro comic poster with overlapping panels, extreme close-ups, a full-body action beat, pastel cyan-pink-mustard blocking, heavy ink contours and distressed screenprint texture.</em><br>
<a href="styles/pastel-pulp-triptych-action-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/pastel-pulp-triptych-action-poster-style.md">prompt</a> · <a href="styles/pastel-pulp-triptych-action-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="neon-liquid-interface-dossier-style"></a>
<a href="styles/neon-liquid-interface-dossier-style"><img src="assets/thumbs/neon-liquid-interface-dossier-style-16x9.jpg" alt="Neon Liquid Interface Dossier preview"></a>
<p><strong><a href="styles/neon-liquid-interface-dossier-style">Neon Liquid Interface Dossier</a></strong><br>
<em>Cyber-editorial poster with a monumental monochrome portrait, liquid-metal anatomy, one molten neon color event, geometric type, halftone inspection lenses and fine interface annotations.</em><br>
<a href="styles/neon-liquid-interface-dossier-style/style.json">style.json</a> · <a href="docs/copy-prompts/neon-liquid-interface-dossier-style.md">prompt</a> · <a href="styles/neon-liquid-interface-dossier-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="gritty-mint-fisheye-newsstand-editorial"></a>
<a href="styles/gritty-mint-fisheye-newsstand-editorial"><img src="assets/thumbs/gritty-mint-fisheye-newsstand-editorial-16x9.jpg" alt="Gritty Mint Fisheye Newsstand Editorial preview"></a>
<p><strong><a href="styles/gritty-mint-fisheye-newsstand-editorial">Gritty Mint Fisheye Newsstand Editorial</a></strong><br>
<em>Late-1960s counterculture magazine cover with an oversized cream masthead, circular fisheye documentary photo, mint reflective surfaces, angled black captions and a red stamp.</em><br>
<a href="styles/gritty-mint-fisheye-newsstand-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/gritty-mint-fisheye-newsstand-editorial.md">prompt</a> · <a href="styles/gritty-mint-fisheye-newsstand-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="mint-low-angle-editorial"></a>
<a href="styles/mint-low-angle-editorial"><img src="assets/thumbs/mint-low-angle-editorial-16x9.jpg" alt="Mint Low-Angle Editorial preview"></a>
<p><strong><a href="styles/mint-low-angle-editorial">Mint Low-Angle Editorial</a></strong><br>
<em>Photographic editorial poster with a monumental low-angle portrait, fluorescent mint condensed type, smoky grey-lavender haze, masked headline depth and sparse asymmetric event info.</em><br>
<a href="styles/mint-low-angle-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/mint-low-angle-editorial.md">prompt</a> · <a href="styles/mint-low-angle-editorial/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="riot-ink-screenprint-collage"></a>
<a href="styles/riot-ink-screenprint-collage"><img src="assets/thumbs/riot-ink-screenprint-collage-16x9.jpg" alt="Riot Ink Screenprint Collage preview"></a>
<p><strong><a href="styles/riot-ink-screenprint-collage">Riot Ink Screenprint Collage</a></strong><br>
<em>Punk-zine poster with an oversized thresholded photo hero, carbon-black, acid-yellow, scarlet and cream spot inks, a monumental lower headline band and hand-painted screenprint distress.</em><br>
<a href="styles/riot-ink-screenprint-collage/style.json">style.json</a> · <a href="docs/copy-prompts/riot-ink-screenprint-collage.md">prompt</a> · <a href="styles/riot-ink-screenprint-collage/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="charcoal-volt-open-frame-photo-poster-style"></a>
<a href="styles/charcoal-volt-open-frame-photo-poster-style"><img src="assets/thumbs/charcoal-volt-open-frame-photo-poster-style-16x9.jpg" alt="Charcoal Volt Open-Frame Photo Poster Style preview"></a>
<p><strong><a href="styles/charcoal-volt-open-frame-photo-poster-style">Charcoal Volt Open-Frame Photo Poster Style</a></strong><br>
<em>Sparse low-key photo poster with a charcoal field, one bottom-centered subject, monumental volt-lime geometric type and a thin interrupted frame linking image and message.</em><br>
<a href="styles/charcoal-volt-open-frame-photo-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/charcoal-volt-open-frame-photo-poster-style.md">prompt</a> · <a href="styles/charcoal-volt-open-frame-photo-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="editorial-photo-mask-wordstack"></a>
<a href="styles/editorial-photo-mask-wordstack"><img src="assets/thumbs/editorial-photo-mask-wordstack-16x9.jpg" alt="Editorial Photo-Mask Wordstack preview"></a>
<p><strong><a href="styles/editorial-photo-mask-wordstack">Editorial Photo-Mask Wordstack</a></strong><br>
<em>Fashion-editorial poster with three stacked rows of monumental rounded grotesk letters clipping one continuous macro photograph, white gutters, vertical metadata and an oxblood-neutral palette.</em><br>
<a href="styles/editorial-photo-mask-wordstack/style.json">style.json</a> · <a href="docs/copy-prompts/editorial-photo-mask-wordstack.md">prompt</a> · <a href="styles/editorial-photo-mask-wordstack/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="violet-manga-character-dossier"></a>
<a href="styles/violet-manga-character-dossier"><img src="assets/thumbs/violet-manga-character-dossier-16x9.jpg" alt="Violet Manga Character Dossier preview"></a>
<p><strong><a href="styles/violet-manga-character-dossier">Violet Manga Character Dossier</a></strong><br>
<em>Collectible character-profile poster with a dominant cel-ink hero portrait, oversized cropped type, modular dossier panels, a narrow identity rail and violet-black print on warm white.</em><br>
<a href="styles/violet-manga-character-dossier/style.json">style.json</a> · <a href="docs/copy-prompts/violet-manga-character-dossier.md">prompt</a> · <a href="styles/violet-manga-character-dossier/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="white-halftone-megatype-fashion-poster-style"></a>
<a href="styles/white-halftone-megatype-fashion-poster-style"><img src="assets/thumbs/white-halftone-megatype-fashion-poster-style-16x9.jpg" alt="White Halftone Megatype Fashion Poster preview"></a>
<p><strong><a href="styles/white-halftone-megatype-fashion-poster-style">White Halftone Megatype Fashion Poster</a></strong><br>
<em>High-key fashion poster on a white halftone stage with one monumental ultra-condensed black headline, pale perspective echoes, event microcopy and a full-body subject with a sculptural prop.</em><br>
<a href="styles/white-halftone-megatype-fashion-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/white-halftone-megatype-fashion-poster-style.md">prompt</a> · <a href="styles/white-halftone-megatype-fashion-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="editorial-national-team-matchday-collage"></a>
<a href="styles/editorial-national-team-matchday-collage"><img src="assets/thumbs/editorial-national-team-matchday-collage-16x9.jpg" alt="Editorial National Team Matchday Collage preview"></a>
<p><strong><a href="styles/editorial-national-team-matchday-collage">Editorial National Team Matchday Collage</a></strong><br>
<em>Refined football matchday poster with warm paper space, an asymmetric stack of hard-edged photo panels, three athlete scales, a partly hidden display-serif word and sparse metadata.</em><br>
<a href="styles/editorial-national-team-matchday-collage/style.json">style.json</a> · <a href="docs/copy-prompts/editorial-national-team-matchday-collage.md">prompt</a> · <a href="styles/editorial-national-team-matchday-collage/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="noir-type-wall-statue-collage-style"></a>
<a href="styles/noir-type-wall-statue-collage-style"><img src="assets/thumbs/noir-type-wall-statue-collage-style-16x9.jpg" alt="Noir Type Wall Statue Collage Style preview"></a>
<p><strong><a href="styles/noir-type-wall-statue-collage-style">Noir Type Wall Statue Collage Style</a></strong><br>
<em>Dark streetwear drop poster with a repeated headline stacked into a full-canvas wall of heavy condensed rows, solid and outline, behind a monumental rust-bronze statue photo.</em><br>
<a href="styles/noir-type-wall-statue-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/noir-type-wall-statue-collage-style.md">prompt</a> · <a href="styles/noir-type-wall-statue-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="neon-fluid-cyber-diagnostic-poster-style"></a>
<a href="styles/neon-fluid-cyber-diagnostic-poster-style"><img src="assets/thumbs/neon-fluid-cyber-diagnostic-poster-style-16x9.jpg" alt="Neon Fluid Cyber Diagnostic Poster preview"></a>
<p><strong><a href="styles/neon-fluid-cyber-diagnostic-poster-style">Neon Fluid Cyber Diagnostic Poster</a></strong><br>
<em>Retro-futurist technical dossier poster: monochrome industrial photo, one liquid-spectrum glow, cropped square type, circular magnifiers, circuit annotations and photocopy grain.</em><br>
<a href="styles/neon-fluid-cyber-diagnostic-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/neon-fluid-cyber-diagnostic-poster-style.md">prompt</a> · <a href="styles/neon-fluid-cyber-diagnostic-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="crimson-grid-gloss-macro-tech-poster-style"></a>
<a href="styles/crimson-grid-gloss-macro-tech-poster-style"><img src="assets/thumbs/crimson-grid-gloss-macro-tech-poster-style-16x9.jpg" alt="Crimson Grid Gloss Macro Tech Poster preview"></a>
<p><strong><a href="styles/crimson-grid-gloss-macro-tech-poster-style">Crimson Grid Gloss Macro Tech Poster</a></strong><br>
<em>Dense retro-future poster pairing an oversized glossy macro photograph with a narrow technical rail, thin white rounded grids, saturated crimson field and light print grain.</em><br>
<a href="styles/crimson-grid-gloss-macro-tech-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/crimson-grid-gloss-macro-tech-poster-style.md">prompt</a> · <a href="styles/crimson-grid-gloss-macro-tech-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="navy-crimson-halftone-character-dossier-style"></a>
<a href="styles/navy-crimson-halftone-character-dossier-style"><img src="assets/thumbs/navy-crimson-halftone-character-dossier-style-16x9.jpg" alt="Navy Crimson Halftone Character Dossier preview"></a>
<p><strong><a href="styles/navy-crimson-halftone-character-dossier-style">Navy Crimson Halftone Character Dossier</a></strong><br>
<em>Dense anime dossier poster with a large cel-shaded portrait, three narrow cinematic panels, cropped crimson lettering, paper-cut symbols and red trajectory lines on navy halftone.</em><br>
<a href="styles/navy-crimson-halftone-character-dossier-style/style.json">style.json</a> · <a href="docs/copy-prompts/navy-crimson-halftone-character-dossier-style.md">prompt</a> · <a href="styles/navy-crimson-halftone-character-dossier-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="electric-blue-selection-fashion-editorial"></a>
<a href="styles/electric-blue-selection-fashion-editorial"><img src="assets/thumbs/electric-blue-selection-fashion-editorial-16x9.jpg" alt="Electric Blue Selection Fashion Editorial preview"></a>
<p><strong><a href="styles/electric-blue-selection-fashion-editorial">Electric Blue Selection Fashion Editorial</a></strong><br>
<em>Monochrome fashion-magazine cover with an oversized blurred environmental portrait, a sharp color subject inset, condensed type and an electric-blue dashed selection marquee.</em><br>
<a href="styles/electric-blue-selection-fashion-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/electric-blue-selection-fashion-editorial.md">prompt</a> · <a href="styles/electric-blue-selection-fashion-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="pixel-select-editorial-cover"></a>
<a href="styles/pixel-select-editorial-cover"><img src="assets/thumbs/pixel-select-editorial-cover-16x9.jpg" alt="Pixel Select Editorial Cover preview"></a>
<p><strong><a href="styles/pixel-select-editorial-cover">Pixel Select Editorial Cover</a></strong><br>
<em>Fashion-magazine cover where a monochrome photo breaks into coarse pixel mosaic while a sharp soft-colored portrait sits in a vivid blue selection marquee, with oversize masthead type.</em><br>
<a href="styles/pixel-select-editorial-cover/style.json">style.json</a> · <a href="docs/copy-prompts/pixel-select-editorial-cover.md">prompt</a> · <a href="styles/pixel-select-editorial-cover/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="azure-distorted-serif-anime-editorial"></a>
<a href="styles/azure-distorted-serif-anime-editorial"><img src="assets/thumbs/azure-distorted-serif-anime-editorial-16x9.jpg" alt="Azure Distorted Serif Anime Editorial preview"></a>
<p><strong><a href="styles/azure-distorted-serif-anime-editorial">Azure Distorted Serif Anime Editorial</a></strong><br>
<em>Cool anime editorial poster pairing oversized distorted high-fashion serif type with quiet cel-shaded character scenes, cream margins, cyan architectural panels and navy shadows.</em><br>
<a href="styles/azure-distorted-serif-anime-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/azure-distorted-serif-anime-editorial.md">prompt</a> · <a href="styles/azure-distorted-serif-anime-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="monumental-cutout-travel-editorial"></a>
<a href="styles/monumental-cutout-travel-editorial"><img src="assets/thumbs/monumental-cutout-travel-editorial-16x9.jpg" alt="Monumental Cutout Travel Editorial preview"></a>
<p><strong><a href="styles/monumental-cutout-travel-editorial">Monumental Cutout Travel Editorial</a></strong><br>
<em>Retro travel-editorial poster with a monumental low-angle photo, oversized pale-blue type, a subject cutout crossing layers, a scenic photo window and aged-paper grain.</em><br>
<a href="styles/monumental-cutout-travel-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/monumental-cutout-travel-editorial.md">prompt</a> · <a href="styles/monumental-cutout-travel-editorial/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="acid-yellow-monument-punk-collage-style"></a>
<a href="styles/acid-yellow-monument-punk-collage-style"><img src="assets/thumbs/acid-yellow-monument-punk-collage-style-16x9.jpg" alt="Acid Yellow Monument Punk Collage preview"></a>
<p><strong><a href="styles/acid-yellow-monument-punk-collage-style">Acid Yellow Monument Punk Collage</a></strong><br>
<em>Dense underground-editorial poster with a monumental monochrome cutout, one horizontal photo splice, acid-yellow type attacks, technical micrographics and rough photocopy grain.</em><br>
<a href="styles/acid-yellow-monument-punk-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/acid-yellow-monument-punk-collage-style.md">prompt</a> · <a href="styles/acid-yellow-monument-punk-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="minimal-grain-speedline-sports-poster"></a>
<a href="styles/minimal-grain-speedline-sports-poster"><img src="assets/thumbs/minimal-grain-speedline-sports-poster-16x9.jpg" alt="Minimal Grain Speedline Sports Poster preview"></a>
<p><strong><a href="styles/minimal-grain-speedline-sports-poster">Minimal Grain Speedline Sports Poster</a></strong><br>
<em>Sparse sports poster with an expansive warm-white grain field, one low high-contrast action photo, long horizontal speed bands, tiny tracked uppercase type and one accent color.</em><br>
<a href="styles/minimal-grain-speedline-sports-poster/style.json">style.json</a> · <a href="docs/copy-prompts/minimal-grain-speedline-sports-poster.md">prompt</a> · <a href="styles/minimal-grain-speedline-sports-poster/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="pink-anime-f1-driver-dossier-style"></a>
<a href="styles/pink-anime-f1-driver-dossier-style"><img src="assets/thumbs/pink-anime-f1-driver-dossier-style-16x9.jpg" alt="Pink Anime F1 Driver Dossier Style preview"></a>
<p><strong><a href="styles/pink-anime-f1-driver-dossier-style">Pink Anime F1 Driver Dossier Style</a></strong><br>
<em>Collectible F1 poster pairing an open-wheel car in low three-quarter view with an anime-cartoon driver holding a helmet, giant italic driver-name type and pink palette.</em><br>
<a href="styles/pink-anime-f1-driver-dossier-style/style.json">style.json</a> · <a href="docs/copy-prompts/pink-anime-f1-driver-dossier-style.md">prompt</a> · <a href="styles/pink-anime-f1-driver-dossier-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="pink-anime-performance-car-spec-poster-style"></a>
<a href="styles/pink-anime-performance-car-spec-poster-style"><img src="assets/thumbs/pink-anime-performance-car-spec-poster-style-16x9.jpg" alt="Pink Anime Performance Car Spec Poster Style preview"></a>
<p><strong><a href="styles/pink-anime-performance-car-spec-poster-style">Pink Anime Performance Car Spec Poster Style</a></strong><br>
<em>Collectible car dossier poster pairing a glossy low three-quarter performance car with a full-body cel-shaded anime heroine, giant italic model code on cream and hot magenta.</em><br>
<a href="styles/pink-anime-performance-car-spec-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/pink-anime-performance-car-spec-poster-style.md">prompt</a> · <a href="styles/pink-anime-performance-car-spec-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="neon-sky-fisheye-type-poster"></a>
<a href="styles/neon-sky-fisheye-type-poster"><img src="assets/thumbs/neon-sky-fisheye-type-poster-16x9.jpg" alt="Neon Sky Fisheye Type Poster preview"></a>
<p><strong><a href="styles/neon-sky-fisheye-type-poster">Neon Sky Fisheye Type Poster</a></strong><br>
<em>Photo poster from extreme low-angle fisheye shots, one foreshortened subject, enormous fluorescent-yellow grotesk type on a saturated cyan-blue field with grainy print finish.</em><br>
<a href="styles/neon-sky-fisheye-type-poster/style.json">style.json</a> · <a href="docs/copy-prompts/neon-sky-fisheye-type-poster.md">prompt</a> · <a href="styles/neon-sky-fisheye-type-poster/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="neon-teal-crimson-manga-slice-poster"></a>
<a href="styles/neon-teal-crimson-manga-slice-poster"><img src="assets/thumbs/neon-teal-crimson-manga-slice-poster-16x9.jpg" alt="Neon Teal Crimson Manga Slice Poster preview"></a>
<p><strong><a href="styles/neon-teal-crimson-manga-slice-poster">Neon Teal Crimson Manga Slice Poster</a></strong><br>
<em>Manga poster with a single foreshortened character, cyan-teal cel shading, deep navy shadows, crimson display lettering and thick black diagonal slices on pure black.</em><br>
<a href="styles/neon-teal-crimson-manga-slice-poster/style.json">style.json</a> · <a href="docs/copy-prompts/neon-teal-crimson-manga-slice-poster.md">prompt</a> · <a href="styles/neon-teal-crimson-manga-slice-poster/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="cyan-cream-barcode-sport-editorial"></a>
<a href="styles/cyan-cream-barcode-sport-editorial"><img src="assets/thumbs/cyan-cream-barcode-sport-editorial-16x9.jpg" alt="Cyan Cream Barcode Sport Editorial preview"></a>
<p><strong><a href="styles/cyan-cream-barcode-sport-editorial">Cyan Cream Barcode Sport Editorial</a></strong><br>
<em>High-energy sport ad poster with saturated low-angle fashion photography, massive black geometric headline type, cream margins, cyan color bands and barcode-like edge marks.</em><br>
<a href="styles/cyan-cream-barcode-sport-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/cyan-cream-barcode-sport-editorial.md">prompt</a> · <a href="styles/cyan-cream-barcode-sport-editorial/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="electric-blue-liquid-frame-product-poster-style"></a>
<a href="styles/electric-blue-liquid-frame-product-poster-style"><img src="assets/thumbs/electric-blue-liquid-frame-product-poster-style-16x9.jpg" alt="Electric Blue Liquid Frame Product Poster preview"></a>
<p><strong><a href="styles/electric-blue-liquid-frame-product-poster-style">Electric Blue Liquid Frame Product Poster</a></strong><br>
<em>Saturated blue commercial poster placing a clean central product and bold white type in a tilted window framed by glossy liquid product fragments, bubbles and droplets.</em><br>
<a href="styles/electric-blue-liquid-frame-product-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/electric-blue-liquid-frame-product-poster-style.md">prompt</a> · <a href="styles/electric-blue-liquid-frame-product-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="skyborne-woven-megasculpt-playground-style"></a>
<a href="styles/skyborne-woven-megasculpt-playground-style"><img src="assets/thumbs/skyborne-woven-megasculpt-playground-style-16x9.jpg" alt="Skyborne Woven Megasculpt Playground Style preview"></a>
<p><strong><a href="styles/skyborne-woven-megasculpt-playground-style">Skyborne Woven Megasculpt Playground Style</a></strong><br>
<em>Surreal high-altitude 3D poster with floating platforms over a cloud ocean, enormous white woven sculptures, tiny human figures, sky-blue gradients and optimistic advertising light.</em><br>
<a href="styles/skyborne-woven-megasculpt-playground-style/style.json">style.json</a> · <a href="docs/copy-prompts/skyborne-woven-megasculpt-playground-style.md">prompt</a> · <a href="styles/skyborne-woven-megasculpt-playground-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="scarlet-pixel-megatype-product-poster-style"></a>
<a href="styles/scarlet-pixel-megatype-product-poster-style"><img src="assets/thumbs/scarlet-pixel-megatype-product-poster-style-16x9.jpg" alt="Scarlet Pixel Megatype Product Poster Style preview"></a>
<p><strong><a href="styles/scarlet-pixel-megatype-product-poster-style">Scarlet Pixel Megatype Product Poster Style</a></strong><br>
<em>Product poster on off-white with colossal scarlet block type, an oversized isometric pixel-art product hero, thick stair-step outlines, arcade color panels and a hard shadow.</em><br>
<a href="styles/scarlet-pixel-megatype-product-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/scarlet-pixel-megatype-product-poster-style.md">prompt</a> · <a href="styles/scarlet-pixel-megatype-product-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="saturated-diagonal-poster"></a>
<a href="styles/saturated-diagonal-poster"><img src="assets/thumbs/saturated-diagonal-poster-16x9.jpg" alt="Saturated Diagonal Poster preview"></a>
<p><strong><a href="styles/saturated-diagonal-poster">Saturated Diagonal Poster</a></strong><br>
<em>Editorial poster with a single oversized cropped subject, hard diagonal color panels, monumental compressed type, sparse white icons and print-textured photomontage lighting.</em><br>
<a href="styles/saturated-diagonal-poster/style.json">style.json</a> · <a href="docs/copy-prompts/saturated-diagonal-poster.md">prompt</a> · <a href="styles/saturated-diagonal-poster/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="hot-orange-doodle-type-poster-style"></a>
<a href="styles/hot-orange-doodle-type-poster-style"><img src="assets/thumbs/hot-orange-doodle-type-poster-style-16x9.jpg" alt="Hot Orange Doodle Type Poster Style preview"></a>
<p><strong><a href="styles/hot-orange-doodle-type-poster-style">Hot Orange Doodle Type Poster Style</a></strong><br>
<em>Loud two-color screenprint poster with a hot orange field, oversized distressed black display type, thick cartoon line art and small hand-cut marks in a dense event hierarchy.</em><br>
<a href="styles/hot-orange-doodle-type-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/hot-orange-doodle-type-poster-style.md">prompt</a> · <a href="styles/hot-orange-doodle-type-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="electric-gradient-lowpoly-editorial-poster-style"></a>
<a href="styles/electric-gradient-lowpoly-editorial-poster-style"><img src="assets/thumbs/electric-gradient-lowpoly-editorial-poster-style-16x9.jpg" alt="Electric Gradient Lowpoly Editorial Poster Style preview"></a>
<p><strong><a href="styles/electric-gradient-lowpoly-editorial-poster-style">Electric Gradient Lowpoly Editorial Poster Style</a></strong><br>
<em>Sparse editorial poster with a rounded field, cobalt-to-violet gradients, one oversized low-poly subject, a heavy black negative-space block and acid-yellow sans type.</em><br>
<a href="styles/electric-gradient-lowpoly-editorial-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/electric-gradient-lowpoly-editorial-poster-style.md">prompt</a> · <a href="styles/electric-gradient-lowpoly-editorial-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="acid-yellow-brush-comic-zine-style"></a>
<a href="styles/acid-yellow-brush-comic-zine-style"><img src="assets/thumbs/acid-yellow-brush-comic-zine-style-16x9.jpg" alt="Acid Yellow Brush Comic Zine preview"></a>
<p><strong><a href="styles/acid-yellow-brush-comic-zine-style">Acid Yellow Brush Comic Zine</a></strong><br>
<em>Flat comic-zine poster on acid-yellow paper with huge black brush lettering, gray halftone shapes, pink rubber-hose cartoon figures and one grayscale photocopied prop insert.</em><br>
<a href="styles/acid-yellow-brush-comic-zine-style/style.json">style.json</a> · <a href="docs/copy-prompts/acid-yellow-brush-comic-zine-style.md">prompt</a> · <a href="styles/acid-yellow-brush-comic-zine-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="luminous-atlas-bureau"></a>
<a href="styles/luminous-atlas-bureau"><img src="assets/thumbs/luminous-atlas-bureau-16x9.jpg" alt="Luminous Atlas Bureau preview"></a>
<p><strong><a href="styles/luminous-atlas-bureau">Luminous Atlas Bureau</a></strong><br>
<em>Clean editorial poster with oversized black institutional type, pale paper, narrow archival marginalia and a single luminous violet-blue specimen rendered like a dream object.</em><br>
<a href="styles/luminous-atlas-bureau/style.json">style.json</a> · <a href="docs/copy-prompts/luminous-atlas-bureau.md">prompt</a> · <a href="styles/luminous-atlas-bureau/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="bold-black-type-fisheye-retail-poster-style"></a>
<a href="styles/bold-black-type-fisheye-retail-poster-style"><img src="assets/thumbs/bold-black-type-fisheye-retail-poster-style-16x9.jpg" alt="Bold Black Type Fisheye Retail Poster Style preview"></a>
<p><strong><a href="styles/bold-black-type-fisheye-retail-poster-style">Bold Black Type Fisheye Retail Poster Style</a></strong><br>
<em>Clean retail poster with massive black condensed type on white, studio cutout photography, fisheye product reach, saturated wardrobe accents and one circular sale badge.</em><br>
<a href="styles/bold-black-type-fisheye-retail-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/bold-black-type-fisheye-retail-poster-style.md">prompt</a> · <a href="styles/bold-black-type-fisheye-retail-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="grainy-ui-polaroid-lookbook-style"></a>
<a href="styles/grainy-ui-polaroid-lookbook-style"><img src="assets/thumbs/grainy-ui-polaroid-lookbook-style-16x9.jpg" alt="Grainy UI Polaroid Lookbook Style preview"></a>
<p><strong><a href="styles/grainy-ui-polaroid-lookbook-style">Grainy UI Polaroid Lookbook Style</a></strong><br>
<em>Vertical fashion-lookbook collage on a dark gritty field, with an oversized rounded social-card frame, layered instant photos, handwritten callouts, gray-blue type and clean product cutouts.</em><br>
<a href="styles/grainy-ui-polaroid-lookbook-style/style.json">style.json</a> · <a href="docs/copy-prompts/grainy-ui-polaroid-lookbook-style.md">prompt</a> · <a href="styles/grainy-ui-polaroid-lookbook-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="y2k-fisheye-ui-scribble-collage-style"></a>
<a href="styles/y2k-fisheye-ui-scribble-collage-style"><img src="assets/thumbs/y2k-fisheye-ui-scribble-collage-style-16x9.jpg" alt="Y2K Fisheye UI Scribble Collage Style preview"></a>
<p><strong><a href="styles/y2k-fisheye-ui-scribble-collage-style">Y2K Fisheye UI Scribble Collage Style</a></strong><br>
<em>Dense Y2K collage of fisheye flash photos, fictional desktop and mobile UI fragments, thick electric-blue marker contours, white graffiti handwriting and photocopy grain.</em><br>
<a href="styles/y2k-fisheye-ui-scribble-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/y2k-fisheye-ui-scribble-collage-style.md">prompt</a> · <a href="styles/y2k-fisheye-ui-scribble-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="nocturne-luminous-folded-forms"></a>
<a href="styles/nocturne-luminous-folded-forms"><img src="assets/thumbs/nocturne-luminous-folded-forms-16x9.jpg" alt="Nocturne Luminous Folded Forms preview"></a>
<p><strong><a href="styles/nocturne-luminous-folded-forms">Nocturne Luminous Folded Forms</a></strong><br>
<em>Surreal literary-cover illustration with layered nocturnal terrain, glowing folded geometric objects, high-contrast serif type, cool teal grain and magenta-lime edge light.</em><br>
<a href="styles/nocturne-luminous-folded-forms/style.json">style.json</a> · <a href="docs/copy-prompts/nocturne-luminous-folded-forms.md">prompt</a> · <a href="styles/nocturne-luminous-folded-forms/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="blue-photocopy-sticker-zine-poster-style"></a>
<a href="styles/blue-photocopy-sticker-zine-poster-style"><img src="assets/thumbs/blue-photocopy-sticker-zine-poster-style-16x9.jpg" alt="Blue Photocopy Sticker Zine Poster preview"></a>
<p><strong><a href="styles/blue-photocopy-sticker-zine-poster-style">Blue Photocopy Sticker Zine Poster</a></strong><br>
<em>Raw 1990s street-zine poster on faded blue paper with jagged off-white sticker cutouts, crushed black photocopy collage, loose graffiti lettering, CMYK speckle and scanned flyer wear.</em><br>
<a href="styles/blue-photocopy-sticker-zine-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/blue-photocopy-sticker-zine-poster-style.md">prompt</a> · <a href="styles/blue-photocopy-sticker-zine-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="blue-slab-photo-editorial-poster-style"></a>
<a href="styles/blue-slab-photo-editorial-poster-style"><img src="assets/thumbs/blue-slab-photo-editorial-poster-style-16x9.jpg" alt="Blue Slab Photo Editorial Poster Style preview"></a>
<p><strong><a href="styles/blue-slab-photo-editorial-poster-style">Blue Slab Photo Editorial Poster Style</a></strong><br>
<em>Grainy editorial poster on warm cream paper with massive cobalt rounded slab type, one hard-edged teal photographic panel, sparse black microcopy and a small red stamp.</em><br>
<a href="styles/blue-slab-photo-editorial-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/blue-slab-photo-editorial-poster-style.md">prompt</a> · <a href="styles/blue-slab-photo-editorial-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="scarlet-cloth-marker-flyer-style"></a>
<a href="styles/scarlet-cloth-marker-flyer-style"><img src="assets/thumbs/scarlet-cloth-marker-flyer-style-16x9.jpg" alt="Scarlet Cloth Marker Flyer Style preview"></a>
<p><strong><a href="styles/scarlet-cloth-marker-flyer-style">Scarlet Cloth Marker Flyer Style</a></strong><br>
<em>Raw handmade flyer on scarlet cloth or paper with one oversized flat cutout-like object, rough black marker lettering, doodle callouts, wrinkles and nightlife-poster grain.</em><br>
<a href="styles/scarlet-cloth-marker-flyer-style/style.json">style.json</a> · <a href="docs/copy-prompts/scarlet-cloth-marker-flyer-style.md">prompt</a> · <a href="styles/scarlet-cloth-marker-flyer-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="shaggy-burst-ransom-collage-style"></a>
<a href="styles/shaggy-burst-ransom-collage-style"><img src="assets/thumbs/shaggy-burst-ransom-collage-style-16x9.jpg" alt="Shaggy Burst Ransom Collage preview"></a>
<p><strong><a href="styles/shaggy-burst-ransom-collage-style">Shaggy Burst Ransom Collage</a></strong><br>
<em>Outdoor action collage from a low fisheye view with shaggy tactile foreground forms, a tiny airborne subject, particle spray, torn red-blue paper type and screenprint grain.</em><br>
<a href="styles/shaggy-burst-ransom-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/shaggy-burst-ransom-collage-style.md">prompt</a> · <a href="styles/shaggy-burst-ransom-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="cyan-motion-echo-type-poster-style"></a>
<a href="styles/cyan-motion-echo-type-poster-style"><img src="assets/thumbs/cyan-motion-echo-type-poster-style-16x9.jpg" alt="Cyan Motion Echo Type Poster Style preview"></a>
<p><strong><a href="styles/cyan-motion-echo-type-poster-style">Cyan Motion Echo Type Poster Style</a></strong><br>
<em>Flat cyan type poster with a tiny information grid, one enormous cropped lowercase word and stacked translucent echo trails falling like offset ink registration.</em><br>
<a href="styles/cyan-motion-echo-type-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/cyan-motion-echo-type-poster-style.md">prompt</a> · <a href="styles/cyan-motion-echo-type-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="mono-red-cutout-type-poster"></a>
<a href="styles/mono-red-cutout-type-poster"><img src="assets/thumbs/mono-red-cutout-type-poster-16x9.jpg" alt="Mono Red Cutout Type Poster preview"></a>
<p><strong><a href="styles/mono-red-cutout-type-poster">Mono Red Cutout Type Poster</a></strong><br>
<em>High-contrast monochrome photo poster with one huge deep-red condensed type layer, an extreme close crop and a single angular pasted fragment, like paper photomontage.</em><br>
<a href="styles/mono-red-cutout-type-poster/style.json">style.json</a> · <a href="docs/copy-prompts/mono-red-cutout-type-poster.md">prompt</a> · <a href="styles/mono-red-cutout-type-poster/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="scarlet-shard-photo-type-poster-style"></a>
<a href="styles/scarlet-shard-photo-type-poster-style"><img src="assets/thumbs/scarlet-shard-photo-type-poster-style-16x9.jpg" alt="Scarlet Shard Photo Type Poster Style preview"></a>
<p><strong><a href="styles/scarlet-shard-photo-type-poster-style">Scarlet Shard Photo Type Poster Style</a></strong><br>
<em>Editorial poster on a scarlet grain field with oversized white geometric shards, cyan-tinted cropped photography and stacked modern sans type around a fractured aperture.</em><br>
<a href="styles/scarlet-shard-photo-type-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/scarlet-shard-photo-type-poster-style.md">prompt</a> · <a href="styles/scarlet-shard-photo-type-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="hot-pink-manga-panel-action-cover-style"></a>
<a href="styles/hot-pink-manga-panel-action-cover-style"><img src="assets/thumbs/hot-pink-manga-panel-action-cover-style-16x9.jpg" alt="Hot Pink Manga Panel Cute Action Cover Style preview"></a>
<p><strong><a href="styles/hot-pink-manga-panel-action-cover-style">Hot Pink Manga Panel Cute Action Cover Style</a></strong><br>
<em>Cute-heroine action cover mixing a realistic close-lens female lead, black-and-white manga panel collage, oversized hot-pink tabloid type, acid-green scraps and gritty halftone damage.</em><br>
<a href="styles/hot-pink-manga-panel-action-cover-style/style.json">style.json</a> · <a href="docs/copy-prompts/hot-pink-manga-panel-action-cover-style.md">prompt</a> · <a href="styles/hot-pink-manga-panel-action-cover-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="dark-polaroid-social-card-collage-style"></a>
<a href="styles/dark-polaroid-social-card-collage-style"><img src="assets/thumbs/dark-polaroid-social-card-collage-style-16x9.jpg" alt="Dark Polaroid Social Card Collage Style preview"></a>
<p><strong><a href="styles/dark-polaroid-social-card-collage-style">Dark Polaroid Social Card Collage Style</a></strong><br>
<em>Dark grunge photo collage in a large rounded social-card frame, with layered instant snapshots, small product sketch cards, powder-blue script type and concrete texture.</em><br>
<a href="styles/dark-polaroid-social-card-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/dark-polaroid-social-card-collage-style.md">prompt</a> · <a href="styles/dark-polaroid-social-card-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="blue-ink-riso-photo-collage-style"></a>
<a href="styles/blue-ink-riso-photo-collage-style"><img src="assets/thumbs/blue-ink-riso-photo-collage-style-16x9.jpg" alt="Blue Ink Riso Photo Collage Style preview"></a>
<p><strong><a href="styles/blue-ink-riso-photo-collage-style">Blue Ink Riso Photo Collage Style</a></strong><br>
<em>Warm off-white riso poster mixing grainy photographic cutout objects with cobalt circular serif type, wavy contour fields, small red letterpress blocks and checkerboard accents.</em><br>
<a href="styles/blue-ink-riso-photo-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/blue-ink-riso-photo-collage-style.md">prompt</a> · <a href="styles/blue-ink-riso-photo-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="high-end-beverage-torn-paper-collage-style"></a>
<a href="styles/high-end-beverage-torn-paper-collage-style"><img src="assets/thumbs/high-end-beverage-torn-paper-collage-style-16x9.jpg" alt="High End Beverage Torn Paper Collage Style preview"></a>
<p><strong><a href="styles/high-end-beverage-torn-paper-collage-style">High End Beverage Torn Paper Collage Style</a></strong><br>
<em>Upscale beverage poster with layered torn paper, fibrous edges, ivory and kraft stock, absorbed drink stains, oversized ghost type, menu microtype and premium drink photography.</em><br>
<a href="styles/high-end-beverage-torn-paper-collage-style/style.json">style.json</a> · <a href="docs/copy-prompts/high-end-beverage-torn-paper-collage-style.md">prompt</a> · <a href="styles/high-end-beverage-torn-paper-collage-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="red-studio-sneaker-nameplate-editorial"></a>
<a href="styles/red-studio-sneaker-nameplate-editorial"><img src="assets/thumbs/red-studio-sneaker-nameplate-editorial-16x9.jpg" alt="Red Studio Sneaker Nameplate Editorial preview"></a>
<p><strong><a href="styles/red-studio-sneaker-nameplate-editorial">Red Studio Sneaker Nameplate Editorial</a></strong><br>
<em>Premium sports-fashion sneaker ad on a saturated red studio cyclorama with glossy reflections, monumental shoe scale, a human-product action and a compact upper-center nameplate.</em><br>
<a href="styles/red-studio-sneaker-nameplate-editorial/style.json">style.json</a> · <a href="docs/copy-prompts/red-studio-sneaker-nameplate-editorial.md">prompt</a> · <a href="styles/red-studio-sneaker-nameplate-editorial/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="emerald-splash-blockbuster-ad-poster-style"></a>
<a href="styles/emerald-splash-blockbuster-ad-poster-style"><img src="assets/thumbs/emerald-splash-blockbuster-ad-poster-style-16x9.jpg" alt="Emerald Splash Blockbuster Ad Poster Style preview"></a>
<p><strong><a href="styles/emerald-splash-blockbuster-ad-poster-style">Emerald Splash Blockbuster Ad Poster Style</a></strong><br>
<em>High-energy product ad poster in saturated emerald green with giant white extruded block type, a diagonal glossy hero product, frozen transparent splashes and condensed italic headlines.</em><br>
<a href="styles/emerald-splash-blockbuster-ad-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/emerald-splash-blockbuster-ad-poster-style.md">prompt</a> · <a href="styles/emerald-splash-blockbuster-ad-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="cloud-carnival-3d-game-banner-style"></a>
<a href="styles/cloud-carnival-3d-game-banner-style"><img src="assets/thumbs/cloud-carnival-3d-game-banner-style-16x9.jpg" alt="Cloud Carnival 3D Game Banner Style preview"></a>
<p><strong><a href="styles/cloud-carnival-3d-game-banner-style">Cloud Carnival 3D Game Banner Style</a></strong><br>
<em>Bright mobile-game key visual with candy-colored cloud worlds, glossy chibi 3D mascots, floating fantasy rides and a left-heavy blue-white-yellow 3D title block.</em><br>
<a href="styles/cloud-carnival-3d-game-banner-style/style.json">style.json</a> · <a href="docs/copy-prompts/cloud-carnival-3d-game-banner-style.md">prompt</a> · <a href="styles/cloud-carnival-3d-game-banner-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="cute-pet-pool-party-3d-poster-style"></a>
<a href="styles/cute-pet-pool-party-3d-poster-style"><img src="assets/thumbs/cute-pet-pool-party-3d-poster-style-16x9.jpg" alt="Cute Pet Pool Party 3D Poster Style preview"></a>
<p><strong><a href="styles/cute-pet-pool-party-3d-poster-style">Cute Pet Pool Party 3D Poster Style</a></strong><br>
<em>Saturated summer event poster with toy-like pets in ultra-wide perspective, splashes, swim rings, neon yellow doodle lines and giant white italic headlines top and bottom.</em><br>
<a href="styles/cute-pet-pool-party-3d-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/cute-pet-pool-party-3d-poster-style.md">prompt</a> · <a href="styles/cute-pet-pool-party-3d-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="sunny-toy-splash-social-poster-style"></a>
<a href="styles/sunny-toy-splash-social-poster-style"><img src="assets/thumbs/sunny-toy-splash-social-poster-style-16x9.jpg" alt="Sunny Toy Splash Social Poster Style preview"></a>
<p><strong><a href="styles/sunny-toy-splash-social-poster-style">Sunny Toy Splash Social Poster Style</a></strong><br>
<em>Mobile youth-campaign poster with glossy toy-like 3D characters, a tilted rounded screen portal, saturated summer colors, thick block headline and playful sticker doodles.</em><br>
<a href="styles/sunny-toy-splash-social-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/sunny-toy-splash-social-poster-style.md">prompt</a> · <a href="styles/sunny-toy-splash-social-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="mint-cyber-gadget-festival-poster-style"></a>
<a href="styles/mint-cyber-gadget-festival-poster-style"><img src="assets/thumbs/mint-cyber-gadget-festival-poster-style-16x9.jpg" alt="Mint Cyber Gadget Festival Poster Style preview"></a>
<p><strong><a href="styles/mint-cyber-gadget-festival-poster-style">Mint Cyber Gadget Festival Poster Style</a></strong><br>
<em>Glossy C4D tech-festival poster with mint-turquoise gradient, oversized black block type, floating gadget sculptures, jelly bubbles, capsule icons and tiny UI badges.</em><br>
<a href="styles/mint-cyber-gadget-festival-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/mint-cyber-gadget-festival-poster-style.md">prompt</a> · <a href="styles/mint-cyber-gadget-festival-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="candy-plastic-retro-desk-diorama-style"></a>
<a href="styles/candy-plastic-retro-desk-diorama-style"><img src="assets/thumbs/candy-plastic-retro-desk-diorama-style-16x9.jpg" alt="Candy Plastic Retro Desk Diorama Style preview"></a>
<p><strong><a href="styles/candy-plastic-retro-desk-diorama-style">Candy Plastic Retro Desk Diorama Style</a></strong><br>
<em>High-saturation miniature tabletop 3D scene with glossy candy-plastic devices, toy-like props, dense desk ephemera, pixel-era nostalgia and bright daylight.</em><br>
<a href="styles/candy-plastic-retro-desk-diorama-style/style.json">style.json</a> · <a href="docs/copy-prompts/candy-plastic-retro-desk-diorama-style.md">prompt</a> · <a href="styles/candy-plastic-retro-desk-diorama-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="glossy-retro-terminal-toy-3d-style"></a>
<a href="styles/glossy-retro-terminal-toy-3d-style"><img src="assets/thumbs/glossy-retro-terminal-toy-3d-style-16x9.jpg" alt="Glossy Retro Terminal Toy 3D Style preview"></a>
<p><strong><a href="styles/glossy-retro-terminal-toy-3d-style">Glossy Retro Terminal Toy 3D Style</a></strong><br>
<em>Bright editorial 3D object poster with one oversized toy-like machine floating on neutral gray, glossy orange-red plastics, chunky retro hardware and playful cursor or sticker accents.</em><br>
<a href="styles/glossy-retro-terminal-toy-3d-style/style.json">style.json</a> · <a href="docs/copy-prompts/glossy-retro-terminal-toy-3d-style.md">prompt</a> · <a href="styles/glossy-retro-terminal-toy-3d-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="acid-lime-cutout-zine-poster-style"></a>
<a href="styles/acid-lime-cutout-zine-poster-style"><img src="assets/thumbs/acid-lime-cutout-zine-poster-style-16x9.jpg" alt="Acid Lime Cutout Zine Poster Style preview"></a>
<p><strong><a href="styles/acid-lime-cutout-zine-poster-style">Acid Lime Cutout Zine Poster Style</a></strong><br>
<em>Loud youth-collage poster with fluorescent acid-lime fields, black torn-paper borders, grayscale photocopy cutouts, ripped newsprint, checkerboard voids, starbursts and heavy gothic-graffiti lettering.</em><br>
<a href="styles/acid-lime-cutout-zine-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/acid-lime-cutout-zine-poster-style.md">prompt</a> · <a href="styles/acid-lime-cutout-zine-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="electric-blue-arcade-screenprint-poster-style"></a>
<a href="styles/electric-blue-arcade-screenprint-poster-style"><img src="assets/thumbs/electric-blue-arcade-screenprint-poster-style-16x9.jpg" alt="Electric Blue Arcade Screenprint Poster Style preview"></a>
<p><strong><a href="styles/electric-blue-arcade-screenprint-poster-style">Electric Blue Arcade Screenprint Poster Style</a></strong><br>
<em>High-energy flat comic poster with deep ultramarine backgrounds, acid-lime perspective streaks, distressed hot-red headlines, oversized first-person props and rough screenprint grain.</em><br>
<a href="styles/electric-blue-arcade-screenprint-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/electric-blue-arcade-screenprint-poster-style.md">prompt</a> · <a href="styles/electric-blue-arcade-screenprint-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="neon-lime-doodle-photo-collage-poster-style"></a>
<a href="styles/neon-lime-doodle-photo-collage-poster-style"><img src="assets/thumbs/neon-lime-doodle-photo-collage-poster-style-16x9.jpg" alt="Neon Lime Doodle Photo Collage Poster Style preview"></a>
<p><strong><a href="styles/neon-lime-doodle-photo-collage-poster-style">Neon Lime Doodle Photo Collage Poster Style</a></strong><br>
<em>Social poster collage on a full-bleed photo with dark green vignette, neon-lime hand-lettered headline, tilted blue and chartreuse stickers, black-and-white doodle mascots and marker loops.</em><br>
<a href="styles/neon-lime-doodle-photo-collage-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/neon-lime-doodle-photo-collage-poster-style.md">prompt</a> · <a href="styles/neon-lime-doodle-photo-collage-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="mint-bold-line-doodle-poster-style"></a>
<a href="styles/mint-bold-line-doodle-poster-style"><img src="assets/thumbs/mint-bold-line-doodle-poster-style-16x9.jpg" alt="Mint Bold Line Doodle Poster Style preview"></a>
<p><strong><a href="styles/mint-bold-line-doodle-poster-style">Mint Bold Line Doodle Poster Style</a></strong><br>
<em>Flat cheerful social poster on solid mint green with one oversized mascot-like object, very thick rounded black outlines, pale candy fills and a bold white footer band of condensed type.</em><br>
<a href="styles/mint-bold-line-doodle-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/mint-bold-line-doodle-poster-style.md">prompt</a> · <a href="styles/mint-bold-line-doodle-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="red-perspective-type-canyon-style"></a>
<a href="styles/red-perspective-type-canyon-style"><img src="assets/thumbs/red-perspective-type-canyon-style-16x9.jpg" alt="Red Perspective Type Canyon Style preview"></a>
<p><strong><a href="styles/red-perspective-type-canyon-style">Red Perspective Type Canyon Style</a></strong><br>
<em>Typographic poster in an extreme one-point perspective corridor: a red central trapezoid carries stacked white display type between black walls packed with warped micro ad text.</em><br>
<a href="styles/red-perspective-type-canyon-style/style.json">style.json</a> · <a href="docs/copy-prompts/red-perspective-type-canyon-style.md">prompt</a> · <a href="styles/red-perspective-type-canyon-style/preview-9x16.jpg">9:16</a></p>
</td>
</tr>
<tr>
<td width="33%" valign="top">
<a id="neon-cutout-type-clash-poster-style"></a>
<a href="styles/neon-cutout-type-clash-poster-style"><img src="assets/thumbs/neon-cutout-type-clash-poster-style-16x9.jpg" alt="Neon Cutout Type Clash Poster Style preview"></a>
<p><strong><a href="styles/neon-cutout-type-clash-poster-style">Neon Cutout Type Clash Poster Style</a></strong><br>
<em>Loud flat poster with oversized black CJK-style type blocks, white outlined panels, neon paper-cut characters, sticker arrows and warning labels on a matte gray field.</em><br>
<a href="styles/neon-cutout-type-clash-poster-style/style.json">style.json</a> · <a href="docs/copy-prompts/neon-cutout-type-clash-poster-style.md">prompt</a> · <a href="styles/neon-cutout-type-clash-poster-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="neon-yellow-doodle-market-banner-style"></a>
<a href="styles/neon-yellow-doodle-market-banner-style"><img src="assets/thumbs/neon-yellow-doodle-market-banner-style-16x9.jpg" alt="Neon Yellow Doodle Market Banner Style preview"></a>
<p><strong><a href="styles/neon-yellow-doodle-market-banner-style">Neon Yellow Doodle Market Banner Style</a></strong><br>
<em>Loud flat banner poster on highlighter yellow with oversized black block type, stacked bilingual text, cartoon object mascots, sticker labels and dense product-banner layout.</em><br>
<a href="styles/neon-yellow-doodle-market-banner-style/style.json">style.json</a> · <a href="docs/copy-prompts/neon-yellow-doodle-market-banner-style.md">prompt</a> · <a href="styles/neon-yellow-doodle-market-banner-style/preview-9x16.jpg">9:16</a></p>
</td>
<td width="33%" valign="top">
<a id="playful-3d-city-service-banner-style"></a>
<a href="styles/playful-3d-city-service-banner-style"><img src="assets/thumbs/playful-3d-city-service-banner-style-16