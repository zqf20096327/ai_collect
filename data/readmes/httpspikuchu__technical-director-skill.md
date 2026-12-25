# Technical Director Skill

**An AI technical director for Claude and ChatGPT that solves the technical problems in your creative software, step by step, and teaches you why each step works.**

A free, open [Agent Skill](https://agentskills.io) for photographers, filmmakers, editors, colorists, sound designers, 3D and VFX artists, motion designers, graphic designers, illustrators, game developers and anyone stuck on a render, an export, an error or a setting. Any level, any language.

[**⬇ Download the latest release**](../../releases/latest) · [Install](#installation) · [Examples](#what-it-looks-like) · [Give feedback](#feedback)

Companion of the [Creative Director Skill](https://github.com/httpspikuchu/creative-director-skill): that one helps with the idea, this one with how to make it.

---

## Why this skill

Ask an AI a technical question and you often get a confident answer with a menu that doesn't exist in your version, or a wall of generic tips. This skill turns Claude (or ChatGPT) into a **senior technical director who is also a patient teacher**:

- **Solves the problem completely**: the steps in order, with real starting values and units.
- **Explains the why of every step**, so you can solve the next problem on your own.
- **Checks your version, edition and platform**, and verifies menus, settings and specs against official documentation instead of guessing.
- **Inspects your real files** when it can run code: codec, frame rate, color tags, loudness (LUFS), image size and color profile, PDF bleed and fonts, 3D print size and watertightness.
- **Translates old tutorials** to your version (renamed menus, removed features, what replaced them).
- **Runs delivery checklists** for print, festivals, broadcast, social, podcasts, web, game builds and 3D printing.
- **Diagnoses before fixing**: least destructive fix first, one change at a time, and a backup before anything risky.
- **Remembers your setup** during the conversation so it doesn't ask twice.
- **Is honest about limits**: free vs paid features, hardware that won't cope, workarounds that cost something.

### What it won't do

- Decide your look, colors or style. That's a creative decision: yours, or the Creative Director Skill's.
- Make up menus, settings, specs or sources.
- Help bypass licenses, DRM or copy protection.

## Disciplines covered

| | | |
|---|---|---|
| Photography | Video, editing, color | Audio, podcasts, music |
| 3D (modeling, materials, rendering) | VFX and compositing | Motion graphics and 2D animation |
| Graphic design and print | Type and fonts | Illustration and comics |
| Web, apps and UI | Social media content | Game development |
| XR: VR, AR, mixed reality | Virtual production (LED volumes) | Photogrammetry, 3D scanning, splats |
| 3D printing | Show lighting (DMX) | Events and installations |
| Architectural visualization | Fashion tech | Generative AI tools |
| Hardware and gear | Anything else (built-in method) | |

Each guide includes key concepts, standard workflow, common problems and fixes, performance, delivery, and **program gotchas**: verified facts that trip people up in Blender, Houdini, Maya, Cinema 4D, Nuke, After Effects, Premiere, DaVinci Resolve, Photoshop, Lightroom, InDesign, Procreate, Figma, Unity, Unreal, Godot, TouchDesigner, QLC+ and more.

## What it looks like

**You:** *"I export my model from Blender as STL and Bambu Studio shows it tiny, like 2 mm."*

**A typical AI answer:** *"Try scaling it up in the slicer."*

**With the skill:**
> It's almost certainly units, not your model: STL stores numbers without units. Blender works in meters by default and Bambu Studio reads those numbers as millimeters, so a 20 mm part modeled at real size arrives 1000× too small.
>
> 1. **Check the real size** in Blender: N panel > Item > Dimensions. *Why: it tells you whether the model is right and only the export is wrong.*
> 2. **Export with Scale 1000**, or set Scene > Units to Unit Scale 0.001 and Millimeters and export with Scale 1 and **Scene Unit unchecked**. *Why: Scene Unit would apply the unit scale and shrink it again.*
> 3. **Check in Bambu Studio** that the size matches Dimensions.
>
> Send me the STL if you want and I'll measure it.

More examples in [`technical-director/examples.md`](technical-director/examples.md).

### Try prompts like

- *"My Cycles render has fireflies, how do I get rid of them?"*
- *"Premiere says my clips are offline after I moved the drive."*
- *"Is this PDF ready for the printer?"* (attach it)
- *"Is my podcast loud enough for Apple Podcasts?"* (attach the audio)
- *"The tutorial says Auto Smooth but my Blender doesn't have it."*
- *"How do I make a tornado in Houdini?"*
- *"How do I export vertical 4K in DaVinci Resolve free?"*
- *"What should I check before sending my short to a festival?"*

The skill replies in the language you write in.

## Installation

### Claude (claude.ai and desktop app)
1. Download `technical-director.zip` from the [latest release](../../releases/latest).
2. In **Settings > Capabilities**, make sure code execution and file creation is turned on (needed to inspect your files).
3. Go to **Customize > Skills**, upload the `.zip` and turn the skill on.

More info: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code
Copy the `technical-director/` folder into `~/.claude/skills/`.

### ChatGPT
ChatGPT supports the same Agent Skills format. See [OpenAI's skills documentation](https://learn.chatgpt.com/docs/build-skills) to add the `technical-director/` folder. If you try it in ChatGPT, please tell us how it behaves.

### Other tools
Any tool that supports the [Agent Skills](https://agentskills.io) standard can load the `technical-director/` folder.

### Use it with the Creative Director Skill
Install both. Creative questions (ideas, looks, style, critique) go to the creative one; technical questions (how to do it in your software) go to this one.

## Structure

```
technical-director/
├── SKILL.md              # Main instructions
├── examples.md           # Good and bad response examples
├── troubleshooting.md    # Diagnosis method
├── delivery-specs.md     # Delivery specs and checklists by destination
├── file-checks.md        # How to inspect the user's real files
├── versions.md           # What changed between versions (old tutorials)
├── pipeline.md           # Files, versions, backups, color management
├── learning-paths.md     # How to learn a tool or technique
├── scripts/
│   └── inspect_file.py   # Reads video, audio, images, PDF, STL/OBJ (never modifies them)
└── disciplines/          # 22 discipline guides
```

## How it was tested

Before release it went through four rounds of stress tests: more than 50 cases with the most-used programs in each field, traps (nonexistent features, piracy requests, unsafe rigging), Spanish and Catalan prompts, follow-ups, screenshots, no-web mode and real files. Independent reviewers fact-checked every answer against official documentation, and every error they found was fixed in the guides. Average score in the final rounds: about 8.5/10.

## Feedback

Software changes fast, so **your reports keep this skill accurate**.

- **[Share your experience](../../issues/new?template=feedback.yml)**: how it went.
- **[Report a wrong answer](../../issues/new?template=wrong-answer.yml)**: a menu that doesn't exist, an outdated setting, a wrong spec, a fix that broke something.
- **[Improve a discipline or program](../../issues/new?template=discipline.yml)**: if you work in a field and something is missing or not how it's really done.

If you find it useful, a ⭐ helps other creatives find it.

Want to contribute directly? Read [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[CC BY-NC 4.0](LICENSE): free to use, share and adapt with attribution, for non-commercial purposes.

Created by **Jonathan Fores** ([@httpspikuchu](https://github.com/httpspikuchu)).
