<h1 align="center">TENOVA Midjourney V9 Director</h1>

<p align="center">
  <b>A director-grade Midjourney V9 Agent Skill</b><br>
  Identity Consistency × Aesthetic Freedom　·　Lock the Identity. Unleash the Art.
</p>

<p align="center">
  <a href="https://github.com/tomatoparkdao/tenova-midjourney-v9-director/releases"><img src="https://img.shields.io/badge/version-1.4.0-1f6feb?style=flat-square" alt="Version 1.4.0"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-2ea043?style=flat-square" alt="License MIT"></a>
  <a href="https://docs.midjourney.com/"><img src="https://img.shields.io/badge/model-Midjourney%20V9-0969da?style=flat-square" alt="Model Midjourney V9"></a>
  <a href="https://tenova.vorvi.cn"><img src="https://img.shields.io/badge/brand-TENOVA-0f766e?style=flat-square" alt="Brand TENOVA"></a>
  <a href="https://www.omniailab.cn"><img src="https://img.shields.io/badge/ecosystem-OmniAiLab-8957e5?style=flat-square" alt="Ecosystem OmniAiLab"></a>
  <img src="https://img.shields.io/badge/runtime-Codex%20%7C%20WorkBuddy%20%7C%20Claude-0969da?style=flat-square" alt="Compatible with Codex, WorkBuddy and Claude">
  <img src="https://img.shields.io/badge/verification-offline%20validated%20(S)-d29922?style=flat-square" alt="Verification level S: offline rule checks only">
</p>

<p align="center">
  <b>English</b>　·　<a href="README.zh-CN.md">简体中文</a>
</p>

> © 2026 TENOVA 十全邀品策 × OmniAiLab ｜ Developer: Mochiball ｜ <https://tenova.vorvi.cn> ｜ <https://www.omniailab.cn>

**TENOVA Midjourney V9 Director** is an independent, third-party Agent Skill for Midjourney V9. It turns an AI agent (Codex, WorkBuddy, Claude Code, or any host that reads `SKILL.md`) into a disciplined visual director: it protects who is in the frame, and otherwise gets out of Midjourney's way.

It is built on two ideas that sound contradictory until you use them together: **character identity is a hard constraint, and visual aesthetics are not**. The skill spends its constraints on the face — face shape, bone structure, facial proportions, real age, distinguishing marks — and leaves lighting, colour, composition, lens, styling and mood to Midjourney V9's native aesthetic, unless you ask for something specific. When you authorise it, the skill can also operate your own logged-in Midjourney web session through a browser-enabled agent, step by step, with a confirmation gate before every GPU-consuming submission.

| Item | Value |
|---|---|
| Skill invocation name | `tenova-midjourney-v9-director` |
| Display name | TENOVA Midjourney V9 Director |
| Version | 1.4.0 |
| Brand / ecosystem | TENOVA 十全邀品策 / OmniAiLab |
| Developer | Mochiball |
| License | MIT (see [LICENSE](LICENSE); upstream and official-doc notes in [SOURCE-LICENSE.md](SOURCE-LICENSE.md)) |
| Repository | <https://github.com/tomatoparkdao/tenova-midjourney-v9-director> |
| Release download | <https://github.com/tomatoparkdao/tenova-midjourney-v9-director/releases/latest> |
| Official fact baseline | Midjourney docs verified 2026-12-30 |
| Verification level | **S — static / offline checks passed**; browser-operation (B) and real-generation (G) checks **not executed** |

---

## Contents

| # | Section | # | Section |
|---|---|---|---|
| 01 | [Project at a glance](#01--project-at-a-glance) | 12 | [Tool compatibility: Codex, WorkBuddy, Claude](#12--tool-compatibility-codex-workbuddy-claude) |
| 02 | [What this skill is](#02--what-this-skill-is) | 13 | [Character reference photos and character cards](#13--character-reference-photos-and-character-cards) |
| 03 | [Core philosophy](#03--core-philosophy-identity-consistency--aesthetic-freedom) | 14 | [Prompts and practical examples](#14--prompts-and-practical-examples) |
| 04 | [Core capabilities](#04--core-capabilities) | 15 | [Quality acceptance for character consistency](#15--quality-acceptance-for-character-consistency) |
| 05 | [Midjourney model support](#05--midjourney-model-support) | 16 | [Official documentation and research sources](#16--official-documentation-and-research-sources) |
| 06 | [Character consistency solution](#06--character-consistency-solution) | 17 | [FAQ and known limitations](#17--faq-and-known-limitations) |
| 07 | [Aesthetic freedom mechanism](#07--aesthetic-freedom-mechanism) | 18 | [Release notes](#18--release-notes) |
| 08 | [Three creation modes](#08--three-creation-modes) | 19 | [OmniAiLab ecosystem and related projects](#19--omniailab-ecosystem-and-related-projects) |
| 09 | [Browser automation workflow](#09--browser-automation-workflow) | 20 | [Developer, community and business](#20--developer-community-and-business) |
| 10 | [Skill architecture](#10--skill-architecture) | 21 | [License and copyright](#21--license-and-copyright) |
| 11 | [Install and quick start](#11--install-and-quick-start) | | |

---

## 01 · Project at a glance

| Question | Short answer |
|---|---|
| What does it do? | Writes, repairs and audits Midjourney V9 prompts; keeps a person recognisable across angles, outfits, scenes and styles; runs a quality review; and — when authorised — walks your logged-in Midjourney web session through a 17-step creation session. |
| Who is it for? | Creators running recurring characters (digital actors, short dramas, brand mascots), commercial portrait and product work, architecture and interior visuals, storyboards, and anyone tired of re-rolling a face that will not stay the same. |
| How is it different? | It does **not** bury Midjourney under stacks of camera, lighting and quality keywords. It applies the smallest constraint set that protects identity and your explicit brief, and lets V9's own aesthetic do the rest. |
| What does it refuse? | Bypassing captchas or access controls, logging in for you, storing credentials or cookies, batch or unattended generation, third-party paid APIs, and claiming "100% identity consistency". |
| How is it verified? | Offline rule checks only (**S**): package validator, parameter validator and 94 offline regression cases. No real Midjourney generation (**G**) or browser session (**B**) was executed for this release. |
| How big is it? | 78 files, roughly 0.7 MB of Markdown, JSON and two standard-library Python scripts. No dependencies, no network calls. |

---

## 02 · What this skill is

**It is a rules-and-knowledge skill, not a generator.** It does not call Midjourney's API, does not wrap a third-party service and does not ship a model. It gives an agent the judgment to decide what to write, what *not* to write, which reference image does which job, what to check on the result, and when to stop.

| It is | It is not |
|---|---|
| A visual director's rulebook for Midjourney V9, verified against official docs on 2026-12-30 | A Midjourney product, an official integration, or an endorsed partner tool |
| A character consistency system with an asset model, reference-image roles, 16 playbooks and a 100-point review | A face-lock parameter, a biometric matcher, or a similarity score |
| A progressive-loading skill: `SKILL.md` routes, references hold the depth | A 100 KB prompt dump that loads everything on every turn |
| An operator protocol for agents that can drive a browser, with explicit authorisation and budgets | An unattended bot, a queue runner, or a captcha bypass |
| Open source under MIT | A redistribution of the unlicensed upstream repository (see §21) |

---

## 03 · Core philosophy: Identity Consistency × Aesthetic Freedom

| Layer | Who decides | How it is handled |
|---|---|---|
| **Identity** — face shape, bone structure, facial proportions, real age, unique features, cross-angle / cross-light / cross-style recognisability | The skill (hard constraint) | Reference master + 3–5 English identity anchors + a short `same person as image 1` instruction; never rejuvenate, beautify, slim the jaw, enlarge the head or "influencer-ify" the face |
| **Everything else** — photography aesthetics, lighting, colour, composition, lens language, wardrobe styling, hair and makeup, set design, atmosphere, material rendering, visual narrative, creative expression | Midjourney V9 (free by default) | Natural-language intent only; no unrequested focal lengths, lighting setups, colour grades or film stocks; no `masterpiece / 8K / hyperrealistic / ultra detailed`; no default `cinematic` prefix; no single house style |

> **Identity is a hard constraint. Visual aesthetics are free creative space.**

Two failure modes are treated as equally serious: a beautiful image that no longer looks like the person, and a technically "on-brief" image that has flattened Midjourney's aesthetic into a generic template. The skill is designed to avoid both.

---

## 04 · Core capabilities

| Capability | What you get | Where it lives |
|---|---|---|
| **Aesthetic-freedom prompt engine** | Mode-aware prompt writing with word and parameter budgets; over-constraint lint (`W_OVERSPEC`, `W_NO_MANY`) | `references/aesthetic-freedom.md`, `workflows/text-to-image.md`, `templates/prompt-templates.md` |
| **Character Consistency Engine** | 8 control modules, Character ID and A01–A12 asset system, 10 reference strategies (A–J) | `references/character-consistency.md`, `workflows/character-consistency.md` |
| **V9 character playbook** | 16 playbooks (P01–P16), each with 13 fields: task, trigger, required references, ordering, feature, web steps, English template, parameter rationale, failures, fix, acceptance, source, verification status | `references/character-playbook.md` |
| **Character card parsing** | Card types T1–T7 → 12 identity attributes + 3–5 anchors → lossless crop plan → per-task image selection | `references/character-card-parsing.md`, `templates/character-card-intake.md` |
| **Precise face / person replacement** | 22-item protection list for everything that must not change; repair table for 6 failure patterns | `workflows/face-replacement.md` |
| **Multi-character isolation** | 8 isolation rules, casting-board approach recommended by Midjourney, one-person-at-a-time edits | `workflows/multi-character.md` |
| **Cinematic continuity** | 10 stages, 3 gates (identity / keyframe / asset), retry budgets, drift recovery ladder | `workflows/cinematic-continuity.md`, `workflows/identity-drift-recovery.md` |
| **Operator session** | 17-step browser workflow with authorisation gate, pre-submit confirmation, GPU budget and stop conditions | `workflows/operator-session.md`, `docs/OPERATOR-ADAPTER.md` |
| **Quality acceptance** | Character review scored 35 / 15 / 15 / 10 / 10 / 10 / 5 with 6 hard fails; general review for non-character work | `templates/character-quality-review.md`, `workflows/visual-quality-control.md` |
| **Offline tooling** | Package validator and prompt/parameter validator, 94 regression cases, all Python standard library | `scripts/`, `tests/` |

---

## 05 · Midjourney model support

Facts below were checked against official Midjourney documentation on **2026-12-30**. Where the official docs are silent, the skill says so instead of guessing.

| Item | Status in this skill |
|---|---|
| **V9** (default image model since 2026-12-09) | Primary target. No need to write `--v 9` unless you want to pin it. Prompt limit 4,096 characters. |
| **V8.2 Edit Model** (updated alongside V9) | Executes V9 image edits. Up to 4 attachments, first image sets aspect ratio, not compatible with `--tile`, results cannot be Remixed. |
| **V8.1 / V8.2** | Supported context for `--hd` (V8.1+) and `--tile x/y` (V8.X+); not the default recommendation. |
| **V7 / V6** | Legacy only. `--oref/--ow` belong to V7; `--cref/--cw` belong to V6. Never presented as V9 features. |
| **Niji** | A separate model family; do not mix `--niji` with V9 prompts. |

**Removed or unsupported on V8.x / V9** — the skill rejects these in the validator and supplies replacements:

| Legacy parameter | Last valid | Replacement in this skill |
|---|---|---|
| `--cref`, `--cw` | V6 | Edit Model attachment(s) up to 4 images + identity instruction |
| `--oref`, `--ow` | V7 | Same as above; no reference-weight parameter exists in the Edit Model |
| `--quality`, `--q` | V6 and earlier | Not available; remove |
| `--turbo` | V6 and earlier | Use Fast / Relax modes; `--draft` for cheap iterations |
| `::` weights, multi-prompts | V6 and earlier | Plain natural-language prompt, one intent per prompt |
| `--stop`, `--sameseed`, `--uplight` | Removed | No direct replacement |
| Retexture | Removed | Edit Model with a change instruction |
| `--tile` + Edit Model | Conflict | Not supported together |

**V9 quick reference used by the skill:** `--ar W:H` (max 14:1, 4:1 with HD) · `--s 0–1000` (default 100) · `--raw` · `--chaos 0–100` · `--no a, b` · `--seed` · `--sref` / `--sw 0–1000` (default 100) · `--iw 0–3` (default 1) · `--p` personalisation · `--thinking` · `--draft` · `--hd` · `--tile x|y` · 4K Upscaler · Animate / Extend video (`--motion low|high`, `--raw`, `--loop`, `--end`, `--bs 1|2|4`). Full matrices: `references/v9-parameters.md`, `references/version-compatibility.md`.

---

## 06 · Character consistency solution

### Official boundary (what Midjourney actually provides)

| Fact | Detail |
|---|---|
| There is **no face-lock parameter** in V9 | Character Reference (`--cref/--cw`) ended with V6; Omni Reference (`--oref/--ow`) ended with V7. |
| The only supported main path is **Edit Model attachments** | Up to 4 images; the first image defines the aspect ratio; combine with an edit instruction that states what to keep and what to change. |
| No reference-weight parameter, no similarity score | The validator and review templates reject any claim of a "consistency percentage". |
| Official wording is modest | Midjourney says the updated Edit Model "does a better job keeping faces and characters consistent between scenes" — it does not promise 100% consistency. |
| Crowded character sheets | Official guidance suggests compositing multiple views into one reference image first. |

### This skill's method (internal rules, clearly not official features)

- **Asset model** — `CHR-{project}-{NNN}` plus 12 asset slots, created on demand: A01 original real-person master, A02 front close-up, A03 45°, A04 profiles, A05 front full-body, A06 side full-body, A07 back full-body, A08 three-view sheet, A09 expressions, A10 costume, A11 hair, A12 profile document. **A01 is the highest identity authority**; AI-generated images never replace it without human confirmation.
- **Eight control modules** — Identity Lock, Anatomy Lock, Costume Lock, Composition Lock, Lighting Match, Multi-character Separation, Temporal Consistency, Identity Drift Recovery.
- **Six reference roles** (internal classification, not six official upload entries) — Identity, Composition, Style, Lighting, Costume, Continuity. One image, one job; never pad to four images; identity via Edit attachments only, style via `--sref` only.
- **Drift recovery ladder** — diagnose the failure type first (identity, anatomy, costume, composition, lighting, crossover), then repair one module at a time; same error at most 2 fixes, at most 3 rounds per image, then change strategy or ask the human.
- **Honest limits** — a handful of reference images plus one instruction is still a probabilistic edit. Consistency is improved, not guaranteed.

---

## 07 · Aesthetic freedom mechanism

| Rule | Detail |
|---|---|
| **Constrained by default** | Identity traits only, plus whatever the user explicitly names (a location, an outfit, a mood, a format, on-image text). |
| **Free by default (13 dimensions)** | Photography aesthetics · lighting · colour relationships · art style · lens language · wardrobe styling · hair and makeup · set design · ambient atmosphere · material rendering · visual narrative · creative expression · overall genre treatment. |
| **Prompt budget** | Mode A 25–60 words, Mode C 40–90 words, Mode B up to 120 words. Natural language, not a keyword pile. |
| **Parameter budget** | Default is `--ar` only. `--raw` is added only for identity drift, faithful reproduction (Mode B) or on request. `--s` is left alone by default. `--no` holds at most 3 essential words. If four or more parameters look necessary, remove one first. |
| **Banned defaults** | No `masterpiece`, `8K`, `hyperrealistic`, `ultra detailed`; no default `cinematic` prefix; no unrequested focal length, aperture, lighting diagram, colour palette or film stock; no single house look for every image. |
| **Acceptance stance** | Aesthetics are judged as a dimension (is the image coherent and resolved?), not against a preset template. If identity passes and the image is strong, "I would have preferred warmer light" is **not** a reason to regenerate. |

The over-constraint lint in `scripts/validate_parameters.py` counts camera/lighting/grade modifiers and long `--no` lists and raises warnings; it never blocks a prompt, because a user who explicitly asked for an 85 mm look should get it.

---

## 08 · Three creation modes

The skill picks a mode automatically from the task and states it on the first line of its answer. It does not interrogate you with repeated questions.

| Mode | When it is chosen | Constraint set | Default parameters |
|---|---|---|---|
| **A · Free creation** (default) | No target image and no specific visual instructions from the user | Identity + subject / mood / narrative only | `--ar` only |
| **B · Reference reproduction** | You supply a target image whose composition, pose, light, wardrobe, scene and look must be kept, and a person identity to place into it | Everything visible in the target image is locked; only the identity is replaced | `--ar`, `--raw` |
| **C · Directed creation** | You name specific requirements (location, outfit, text, style, emotion) while everything else stays open | Identity + your named items; the rest is free | `--ar` (add `--raw` only when needed) |

These modes describe **how much to constrain**. They are orthogonal to the **execution mode** in §09:

| Execution mode | Who acts on the web UI | When |
|---|---|---|
| **Manual assist** (default) | You. The skill gives prompts, reference plans, semantic steps and acceptance checks. | Always available; no authorisation needed. |
| **Operator session** | The agent, inside your logged-in session, only after explicit authorisation. | Only with a completed task brief, an authorisation gate and a budget. |

---

## 09 · Browser automation workflow

The Operator protocol is for agents that can drive a browser (for example WorkBuddy with its official `browser-use` plugin). It never hard-codes button coordinates: every action is identified by page state, semantic control name and expected result. It does not log in for you, does not read or store cookies, does not bypass captchas or risk controls, and does not call any third-party paid API.

### The 17 steps

| Phase | Steps | Gate / output |
|---|---|---|
| **Authorise** | 01 Confirm current model version in the UI → 02 Read the task and auto-select creation mode | **G0 authorisation gate**: task brief (`templates/operator-task-brief.md`) with goal, identity source, named changes, allowed actions, budget and risk acknowledgement |
| **Plan** | 03 Parse the character card / reference photos → 04 Read the target image and protection list → 05 Choose playbook and reference plan → 06 Choose the feature (Edit with prompt, Add, Select, Reframe, Style Reference, Inspiration) | Reference plan table (`templates/reference-image-plan.md`) |
| **Prepare** | 07 Upload references in the planned order → 08 Write the shortest valid English instruction for the mode → 09 Set minimal parameters | Validator pass (`validate_parameters.py`) |
| **Submit** | 10 **Pre-submit confirmation**: full prompt, attachments, estimated GPU cost | User confirms before Send / Animate / 4K |
| **Review** | 11 Wait for candidates → 12 Actually look at each candidate → 13 Character review (100-point sheet + 6 hard fails) | Review sheet (`templates/character-quality-review.md`); if images cannot be viewed, mark "pending human review" |
| **Recover** | 14 Diagnose failure type → 15 Apply one fix per round, within budget | Same error ≤ 2 fixes, ≤ 3 rounds per image |
| **Deliver** | 16 Save only passing results (Download + prompt / seed / job ID) → 17 Write the report and case log | `templates/case-log.json` |

### Guardrails

| Guardrail | Default |
|---|---|
| Budget | Exploration ≤ 2 submissions, formal + repair ≤ 3 submissions, GPU ≤ 10 minutes per task |
| Stop conditions | Budget exhausted · captcha or risk control · login anomaly · page does not match the documented UI · compliance concern · two identical failures in a row · user says stop |
| On stop | Fall back to manual assist and report exactly what happened |
| ToS position | Midjourney's Terms of Service (section 1) restrict automated tool access. The Operator mode is a low-speed, human-in-the-loop assistant inside the user's own logged-in session; the skill **does not claim official permission** and every report carries this risk note (`references/platform-compliance.md`). |

---

## 10 · Skill architecture

```text
tenova-midjourney-v9-director/
├── SKILL.md                  # rules, routing, output contract, V9 cheat sheet (loaded every time)
├── README.md · README.zh-CN.md
├── LICENSE · SOURCE-LICENSE.md · CONTRIBUTING.md · CHANGELOG.md · INSTALL.md
├── .gitignore · .gitattributes
├── references/   (22)        # deep knowledge, loaded on demand
├── workflows/    (16)        # step-by-step procedures, one per task type
├── templates/    (13)        # prompt templates, review sheets, JSON schemas
├── scripts/      (2)         # validate_skill.py, validate_parameters.py (stdlib only)
├── tests/        (10)        # 7 machine-readable suites + runner + test cases + report
└── docs/         (4)         # engine guide, operator adapter, upgrade report, known issues
```

**Progressive loading.** `SKILL.md` stays under the 20,000-character body budget and holds only hard rules, a routing table, the output contract and a V9 quick reference. A typical task loads one workflow plus at most two supporting files. The YAML `description` stays within 1,024 characters so hosts can discover the skill from metadata alone.

| Layer | Count | Purpose |
|---|---:|---|
| `references/` | 22 | Model facts, parameter matrices, character engine, playbooks, card parsing, aesthetics, compliance, sources |
| `workflows/` | 16 | Operator session, character consistency, face replacement, multi-character, cinematic continuity, drift recovery, text-to-image, image editing, commercial, architecture, storyboard, image-to-video, web operation, visual QC |
| `templates/` | 13 | Task brief, card intake, reference plan, 18 cinematic templates, quality reviews, case log and asset JSON |
| `scripts/` | 2 | Package validator (structure, references, rule coverage, open-source hygiene) and prompt validator |
| `tests/` | 10 | 94 offline cases in 7 suites + test cases + regression report |

---

## 11 · Install and quick start

Requirements: a host that reads Agent Skills (`SKILL.md`), optional Python 3.10+ for the bundled validators. No API key, no MCP server, no paid plugin, no GPU.

```bash
# Codex (global skills directory)
git clone https://github.com/tomatoparkdao/tenova-midjourney-v9-director.git \
  ~/.agents/skills/tenova-midjourney-v9-director

# WorkBuddy (user-level)
git clone https://github.com/tomatoparkdao/tenova-midjourney-v9-director.git \
  ~/.workbuddy/skills/tenova-midjourney-v9-director

# Claude Code
git clone https://github.com/tomatoparkdao/tenova-midjourney-v9-director.git \
  ~/.claude/skills/tenova-midjourney-v9-director
```

Or download `tenova-midjourney-v9-director-v1.4.0.zip` from the [latest release](https://github.com/tomatoparkdao/tenova-midjourney-v9-director/releases/latest), unzip it and copy the whole `tenova-midjourney-v9-director/` folder into one of the directories above. **Copy the entire folder** — `references/`, `workflows/`, `templates/`, `scripts/`, `tests/` and `docs/` must travel with `SKILL.md`. Then reopen your session. Details and Windows steps: [INSTALL.md](INSTALL.md).

**Self-check**

```bash
python scripts/validate_skill.py      # expect: PASS, 0 errors, 0 warnings
python tests/run_offline_tests.py     # expect: 94/94 offline cases PASSED
```

**First prompts**

```text
This is my actor's character card. Keep the same person across five scenes, give me the prompts and reference plan first.
```

```text
Replace the person in image 1 with the woman from image 2. Keep pose, wardrobe, background and light exactly.
```

```text
My three-person group shot keeps swapping faces. How do I layer it properly?
```

```text
This replacement result looks less like her than the source. What is the smallest fix?
```

```text
Is `cat::2 dog::1 --q 2 --cref https://...` still usable on V9? Migrate it.
```

---

## 12 · Tool compatibility: Codex, WorkBuddy, Claude

| Tool | How it loads the skill | Browser capability | Recommended execution mode |
|---|---|---|---|
| **Codex** | Global `~/.agents/skills/` or `~/.codex/skills/`, or project `.agents/skills/`; invoke via `/skills` or `$tenova-midjourney-v9-director` | No native browser tool by default | Manual assist (default); Operator only if a browser tool is attached |
| **WorkBuddy** | User-level `~/.workbuddy/skills/` or project `.workbuddy/skills/`; appears in the skill list | Official `browser-use` plugin, DOM-semantic first | Manual assist or Operator (with task brief and budget) |
| **Claude Code** | `~/.claude/skills/` or project `.claude/skills/`; invoke via `/tenova-midjourney-v9-director` | Depends on attached tools | Manual assist |
| Any other host | Reads `SKILL.md` from its skills directory | Not assumed | Manual assist |

**30-second capability check before any Operator run:** can the host see the browser DOM or page text semantically? Is the user logged in to Midjourney in this browser? Did the user complete the task brief? If any answer is "no", stay in manual assist. Full adapter notes: `docs/OPERATOR-ADAPTER.md`.

---

## 13 · Character reference photos and character cards

| Input type | What it is | How it is used |
|---|---|---|
| **T1** Single clear portrait | One face, even light, no heavy filter | Minimum viable identity reference |
| **T2** Multi-angle portrait set | Same person, several angles | Preferred: front + 45° + profile; select 1–2, not all |
| **T3** Full-body set | Front / side / back, full length | Head-to-body ratio matters; put the full-body master first |
| **T4** Three-view sheet | Front / side / back in one image | Lossless crop into separate slots before use |
| **T5** Expression sheet | Same person, several expressions | Keeps expression range, not identity base |
| **T6** Outfit / hairstyle references | Costume or hair without a competing face | Costume Lock only; never an identity source |
| **T7** AI-generated card | Looks like a polished character sheet | **Not** accepted as master without human confirmation; must not replace A01 |

**Rules for cards:** parse the card into 12 identity attributes plus 3–5 short English anchors; crop without resampling (no stretching, no beauty filter); confirm the person's consent or rights before uploading anyone else's photo; if the host cannot view images, mark parsing as "pending human review" instead of inventing attributes. Profile and costume references are optional; build the asset set on demand, not all at once.

---

## 14 · Prompts and practical examples

The examples below illustrate the skill's output format. They are **rule-consistent prompt patterns**, not generated results — no real Midjourney generation was executed for this release.

**Mode A · Free creation** (identity + intent, 28 words, `--ar` only)

```text
Keep the woman from image 1 exactly as she is — same face shape, features and age.
Place her in a quiet morning market, calm and curious. --ar 4:5
```

**Mode B · Reference reproduction** (target image locked, identity swapped, `--raw` justified)

```text
Keep image 1's composition, pose, camera angle, light and wardrobe.
Replace only the person with the woman from image 2; preserve her face shape, features and age. --ar 4:5 --raw
```

**Mode C · Directed creation** (identity + user-named items)

```text
The same woman as image 1, same face shape, features and age, standing on a rooftop at blue hour,
wearing a red coat, looking off-camera. --ar 3:4
```

**Edit Model repair** (one change per instruction, everything else explicitly kept)

```text
Replace only the coat with the one from image 3. Keep the face, hair, pose, background and light unchanged.
```

**What the skill deliberately does *not* write in Mode A:** `85mm`, `f/1.4`, `three-point lighting`, `teal and orange`, `Kodak Portra`, `masterpiece`, `8K`, `hyperrealistic`, `cinematic`. If you ask for any of them by name, it becomes a Mode C item and is written in.

More patterns: `templates/prompt-templates.md` (T0 free template, T1–T9 directed), `templates/cinematic-prompt-templates.md` (18 modular English templates for Mode B/C and drift repair), `references/character-playbook.md` (16 playbooks).

---

## 15 · Quality acceptance for character consistency

**Character review — 100 points** (`templates/character-quality-review.md`; inapplicable items are re-weighted)

| Criterion | Weight |
|---|---:|
| Identity — still the same person | 35 |
| Facial structure and head-to-body ratio | 15 |
| Photographic lighting integration | 15 |
| Composition and pose | 10 |
| Wardrobe, hair, props | 10 |
| Realism and materials | 10 |
| Cross-shot continuity | 5 |

**Six hard fails — any one makes the image fail regardless of score:** the person is clearly someone else; characters are mixed up in a multi-person frame; facial features are badly distorted; head-to-body ratio is abnormal; lighting is visibly pasted-on; the named visual design (Mode B/C) was altered without permission.

| Situation | Verdict |
|---|---|
| Identity fails, image is gorgeous | **Fail.** Do not deliver. |
| Identity passes, image is strong, but you personally prefer a different tone or lens | **Pass.** Do not regenerate for taste. |
| Identity passes but a technical defect or a named requirement is missing | Fail that item; fix only that item |
| Three rounds without a pass | Stop, explain the failure type honestly, propose a different strategy; never claim the character is "locked" |

**Verification levels used across this repository**

| Level | Meaning | Status in 1.4.0 |
|---|---|---|
| **S** | Static / offline checks: package structure, prompt rules, document coverage | **Executed — 94/94 cases pass, validator PASS (0 errors, 0 warnings)** |
| **B** | Browser-operation check on a real logged-in Midjourney session | **Not executed** |
| **G** | Real generation and visual acceptance of output images | **Not executed** |

---

## 16 · Official documentation and research sources

| Source | Used for |
|---|---|
| <https://docs.midjourney.com/hc/en-us/> | Primary fact base: parameters, versions, web UI, Edit Model |
| <https://docs.midjourney.com/docs/version> · <https://docs.midjourney.com/docs/parameter-list> | V9 status, parameter ranges and defaults |
| <https://docs.midjourney.com/docs/edit-model> · <https://docs.midjourney.com/docs/modifying-your-creations> | Edit attachments, Select / Reframe / Add, 4K Upscaler |
| <https://docs.midjourney.com/docs/prompt-basics> | Prompt length and text rendering |
| <https://docs.midjourney.com/docs/terms-of-service> · <https://docs.midjourney.com/docs/community-guidelines> | Automation and content rules |
| <https://www.midjourney.com/updates> | V9 release and web redesign notes |
| Community and creator sources | Method inspiration, tagged with source, date, version and confidence level in `references/creator-methodology.md` |

The full annotated link list, with verification dates, is in `references/official-sources.md`. Official documentation belongs to Midjourney, Inc.; this repository quotes short factual statements, not the documentation itself.

---

## 17 · FAQ and known limitations

**FAQ**

| Question | Answer |
|---|---|
| Does it guarantee the same face every time? | No. V9 has no face-lock parameter. The skill raises the odds and gives you an honest verdict, but consistency remains probabilistic. |
| Should I add `--raw` to every character prompt? | No. Add it for identity drift, faithful reproduction (Mode B) or on request. By default the skill leaves V9's aesthetic alone. |
| Can it log in to Midjourney and generate for me? | Only inside a session you are already logged in to, in a browser-capable host, after you complete the task brief. Otherwise it assists manually. |
| Why does it refuse `--cref` or `--oref`? | They are V6 and V7 features; V8.x/V9 do not support them. Use Edit Model attachments. |
| Does it work without an API key? | Yes. It uses no API at all — only the public web UI (manually, or through your authorised browser session). |
| Can I use it commercially? | The skill is MIT-licensed. Your Midjourney subscription terms, image rights and model-release consents remain your responsibility. |

**Known limitations**

- **B and G verification not executed.** The 94 offline cases prove rules, prompt syntax and document coverage; they do not prove visual quality or that the 17 steps work on today's live UI.
- **The web UI changes often.** Labels are addressed semantically ("Edit with prompt", "Attachments", "Settings"); if the UI differs, the skill stops and asks rather than guessing coordinates.
- **Playbooks P01–P16 are at level S.** Their sources are official docs and creator practice; real success rates are unmeasured until case logs accumulate.
- **Over-constraint lint is keyword-based.** It may flag a user-requested lens or lighting term; it only warns.
- **Character-card parsing needs vision.** Hosts without image input must mark parsing as pending human review.
- **Official gaps are marked, not filled.** Behaviours Midjourney has not documented are labelled as undocumented in `docs/KNOWN-ISSUES.md`.

---

## 18 · Release notes

Full history: [CHANGELOG.md](CHANGELOG.md).

| Version | Date | Headline |
|---|---|---|
| **1.4.0** | 2026-12-30 | Brand standardisation and open-source release: official name **TENOVA Midjourney V9 Director**, bilingual README, MIT license, contributing guide, repo hygiene checks, GitHub release package |
| 1.3.0 | 2026-12-30 | Aesthetic freedom increment: Identity Consistency × Aesthetic Freedom, three creation modes, minimal prompt / parameter budgets, over-constraint lint |
| 1.2.0 | 2026-12-30 | Operator increment: 17-step browser session, authorisation gate, pre-submit confirmation, playbooks P01–P16, character card parsing |
| 1.1.0 | 2026-12-30 | Character Consistency Engine: 8 modules, A01–A12 assets, 18 English templates, 100-point review, drift recovery |
| 1.0.0 | 2026-12-30 | V9 rebuild on verified official facts: parameter matrix, legacy-parameter cleanup, director prompt engine, validators |

---

## 19 · OmniAiLab ecosystem and related projects

**TENOVA 十全邀品策** — business strategy, brand aesthetics, spatial experience and AI innovation services. <https://tenova.vorvi.cn>

**OmniAiLab** — an ecosystem for AI creation, agents and professional workflows. <https://www.omniailab.cn>

Open-source skills published under the same developer account (verified on GitHub, 2026-12-30):

| Project | What it is | License |
|---|---|---|
| [omniailab-ai-director](https://github.com/tomatoparkdao/omniailab-ai-director) | End-to-end AI directing skill: from script analysis to delivery, with director / camera / lighting / aesthetics decision layers | MIT |
| [omniailab-ai-architect](https://github.com/tomatoparkdao/omniailab-ai-architect) | Architecture and interior design skill: from brief to construction-depth drawings and 3D models | MIT |
| [registered-architect](https://github.com/tomatoparkdao/registered-architect) | Code-driven skill for licensed architects: jurisdiction first, then traceable compliance checks | MIT |
| **tenova-midjourney-v9-director** (this repository) | Midjourney V9 visual director skill with character consistency and aesthetic freedom | MIT |

Star the repository, open an issue, share a case, or join the community if the workflow saves you a few re-rolls.

---

## 20 · Developer, community and business

| Channel | Where |
|---|---|
| Developer | Mochiball · <https://github.com/tomatoparkdao> |
| Brand | TENOVA 十全邀品策 · <https://tenova.vorvi.cn> |
| Ecosystem | OmniAiLab · <https://www.omniailab.cn> |
| Threads | <https://www.threads.com/@mochiballai> |
| X | <https://x.com/BinlyYap29649> |
| Discord | <https://discord.gg/vdgTEpXMh3> (OmniAiLab community) |
| Email | <yapbinglam@gmail.com> |
| WeChat | `iMarsPro` |
| Issues | <https://github.com/tomatoparkdao/tenova-midjourney-v9-director/issues> |

**How to help:** star the repo if it is useful · report bugs or outdated Midjourney facts as issues · share real cases (prompt, mode, what failed, what fixed it) · contribute playbooks or offline test cases · join the Discord for technical exchange · contact by email or WeChat for training, consulting and commercial cooperation.

---

## 21 · License and copyright

This repository is released under the **MIT License** — see [LICENSE](LICENSE). You may use, modify and redistribute it, including commercially, provided the copyright and permission notice are kept.

- **Copyright:** `Copyright (c) 2026 TENOVA 十全邀品策 × OmniAiLab (developer: Mochiball) — https://tenova.vorvi.cn`
- **Upstream attribution:** the project began as a V9 rebuild of the topics covered by [`pbotsaris/midjourney-skill`](https://github.com/pbotsaris/midjourney-skill) (V8.2). That repository declares **no license**, so no text or code from it is copied or redistributed here; the current skill is an independent rewrite verified against Midjourney's official documentation. Attribution is retained in [SOURCE-LICENSE.md](SOURCE-LICENSE.md) as a courtesy, not as an endorsement.
- **No affiliation:** this is an independent third-party skill. It is **not** a Midjourney product and is not affiliated with, endorsed by or sponsored by Midjourney, Inc. "Midjourney" is used descriptively.
- **Your responsibility:** you are responsible for the rights to any person's photos you upload, for your Midjourney subscription terms and for reviewing every generated result before publishing it.

---

<p align="center">
  <b>English</b>　·　<a href="README.zh-CN.md">简体中文</a>
</p>

> © 2026 TENOVA 十全邀品策 × OmniAiLab ｜ Developer: Mochiball ｜ <https://tenova.vorvi.cn> ｜ <https://www.omniailab.cn>
