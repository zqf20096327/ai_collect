<div align="center">

# 🎬 OpenFang Auto Clip — Visual Workflow Media Editor

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://B3D-Makers.github.io/openfang-auto-clip/)

[![system](https://img.shields.io/badge/SYSTEM-WINDOWS_10_%7C_11-e11d48?style=flat-square&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-2.8K-f43f5e?style=flat-square&labelColor=0d1117)]() [![ps-core](https://img.shields.io/badge/PS--CORE-SCRIPT-be123c?style=flat-square&labelColor=0d1117)]() [![channel](https://img.shields.io/badge/CHANNEL-RELEASED-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

OpenFang Auto Clip turns raw footage a visual storytelling you can actually see and steer, mapping every cut, transition, and overlay onto a canvas of workflow blocks. Each stage is designed to be modded and extended, so you can reshape the flow to match your own creative rhythm rather than fighting a fixed template. Built hands-on editors, it keeps the whole process transparent—every decision visible, every asset traceable, every output ready to drop your next project.

## ✅ Before You Start

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

**Storyboard-to-Shortcut ** — Drop in a form source and watch the tool slice, reframe, and caption vertical clips on a local timeline. Every stage leaves a readable artifact, so you can see the shape of the edit before the first frame renders.

- **Frame Your Look, Not Just Your Cuts** — Pick from preset visual templates each platform, or dial in color, pace, and motion yourself. Effects stack like layers in a design file — reorder, mute, and preview each one without leaving the workspace.

- **Local-First, Studio-Grade** — Your footage and API keys stay on your drive. Run fully offline most stages, with providers you choose voice and transcription when you want extra polish.

- **One Workspace, Many Outputs** — A single local dashboard tracks tasks, history, and stats. Launch a job, watch it progress, then export clips tailored to each channel’s aspect ratio and rhythm.

- **Speech In, Captions Out** — Swap between local and cloud models transcription and voiceover. Formats translate cleanly across platforms, so a clip that starts as a transcript becomes a subtitled, narrated short without manual stitching.

- **Publish Without the Tab Dance** — Connect your destinations once and let the deliver finished clips directly to your channels, timed to your workflow instead of your calendar.

- **Expressive Effects, Honest Results** — Apply vintage, monochrome, blur, flip, or speed treatments as composable modifiers. Each effect previews clearly and is easy to undo, so experimentation never costs you a project.

- **Built to Be Extended** — The is plain Python and FFmpeg under the hood. Add your own filters, swap providers, or wire in a custom stage without fighting a black box.

- **Reproducible by Design** — Synthetic demos and benchmark scripts let you verify behavior before touching your own media, so every feature has a visible, repeatable proof point.

## How It Works

OpenFang Auto Clip thinks in stages, not buttons. Each pass through the hands your footage to a different specialist, and every handoff stays on your machine — the only thing leaving your desk is a finished clip.

**1. Ingest.** Point the tool at a source and it pulls the media down locally, keeping the original stream intact. A dry-run pass lets you preview the whole route before a single byte is written to disk.

**2. Listen.** Speech gets transcribed time-anchored text, so the understands not just what was said but exactly when. Swap between whisper-class engines depending on whether you want raw speed or studio-grade accuracy — offline local models included.

**3. Read the rhythm.** The transcript becomes a map: pauses, topic shifts, emphatic beats. The engine scores candidate moments and drafts a shot plan — an ordered trail of where a clip should begin, where it should cut, and what visual treatment carries it.

**4. Shape the frame.** Chosen moments are reframed vertical delivery: subject-aware cropping, safe-zone padding captions, and a stack of color, speed, and transform treatments you can layer like lenses.

**5. Dress the edit.** Captions burn in, voiceover notes get synthesized through your chosen engine, and template presets snap the whole composition a familiar silhouette.

**6. Deliver.** Rendered clips land in a timestamped folder alongside a review sheet — a bilingual rubric that grades pacing, clarity, and structure so you can accept, tweak, or re-roll with evidence rather than vibes.

**7. Loop.** Every run writes to a local ledger. Usage stats, task history, and old renders are yours to inspect, export, or sweep away on a schedule you set.

The whole arc is scriptable end to end, or drivable from a local control panel if you'd rather watch the stages light up. No accounts, no uploads, no per-minute meter — just a workshop where footage goes in and a reel of candidates comes out, with every dial exposed the tinkerers.

## Workflow

OpenFang Auto Clip is built as a **linear, inspectable ** — each stage hands a concrete artifact to the next, so you can watch the transformation happen frame by frame and step in at any point.

### 🎞️ Stage 1 — Source Capture
Point the tool at your footage and it pulls the raw stream a local workspace. Every run gets its own **timestamped project folder** so nothing overwrites anything else. Prefer to bring your own file? Drop it in and skip straight ahead.

### 🧠 Stage 2 — Transcript & Timing
The audio is transcribed a timed transcript — the backbone of everything that follows. Word-level anchors become the map where cuts *should* land, rather than guessing at fixed intervals. You can swap in a transcript you already have and the will pick up from there.

### ✂️ Stage 3 — Shot Planning
Transcript anchors combine with visual cues to draft a **shot plan**: candidate clip windows, each with an in/out point, a confidence note, and a short rationale. This is your storyboard on paper — editable before a single frame moves.

### 🎨 Stage 4 — Visual Remix
The chosen windows flow through the local rendering path: reframing to vertical, color tuning, speed gestures, and stylized effects. Presets give you a head start; custom filter chains let you push it further. Preview renders are cheap, so iterate freely.

### 📦 Stage 5 — Package & Review
Each finished clip lands in an organized output bundle alongside its metadata, thumbnails, and a short review sheet. A bilingual review report summarizes what the decided and why — a built-in second pair of eyes before anything leaves your machine.

### 🗂️ Stage 6 — Archive & Reuse
Every task is logged locally with its settings and artifacts, so a past run becomes a template the next one. Re-run a configuration, compare two outputs side by side, or branch a new project from an old one.

### 🖥️ Two Ways to Drive It
- **Command line** — scriptable, repeatable, and perfect batching.
- **Local web console** — launch tasks, watch progress, and browse finished bundles without touching a terminal.

> The whole loop is designed to feel like a **darkroom, not a black box**: you see the negative, you make the print, you keep the negatives forever.

## Visual Gallery

**From raw footage to publish-ready clips — see the in motion.**

The gallery below walks the OpenFang Auto Clip workflow end to end, from a single source file to a tidy folder of finished 9:16 clips. Every frame is generated locally, every step is reproducible, and nothing leaves your machine.

-

### 🎞️ Stage 1 — Source Intake

Drop in a form and OpenFang registers it as a job. The intake panel shows duration, resolution, audio track status, and a thumbnail contact sheet so you can eyeball the material before a single frame is cut.

> *Visual: a horizontal filmstrip of twelve thumbnails, each stamped with a timecode, sitting above a metadata card.*

-

### 🧭 Stage 2 — Transcript & Shot Plan

With a transcript attached, the builds an anchored shot plan: spoken segments mapped to visual beats, each tagged with an asset request and a voiceover note. The plan renders as a timeline of color-coded blocks — dialogue in blue, b-roll requests in amber, review flags in coral.

> *Visual: a stacked timeline with labeled lanes, hovering tooltips showing transcript excerpts and suggested cut points.*

-

### ✂️ Stage 3 — Clip Generation

The cutter slices on your chosen strategy and reframes to vertical. Each output clip appears as a card with its in/out points, crop path overlay, and a live preview scrubber. Batch a whole reel in one pass and watch the cards populate in sequence.

> *Visual: a grid of nine clip cards, each with a mini preview, a duration badge, and a small waveform ribbon.*

-

### 🎨 Stage 4 — Style & Effects

Apply a preset —, reels, or a saved custom look — then layer adjustments: color lift, speed ramp, or a stylized filter. The effect stack is visible and reorderable, so you always know exactly what is being applied and in what order.

> *Visual: a before/after split of the same frame, with a side panel listing the active effect chain as draggable chips.*

-

### 📦 Stage 5 — Output & Review

Finished clips land in a timestamped output folder alongside a review report: clip inventory, duration summary, and a per-clip rubric quick human sign-off. The report opens as a clean two-column sheet, ready to hand to an editor or archive with the batch.

> *Visual: a file tree on the left, a rendered report panel on the right with checkmarks and rating bars.*

-

### 🖥️ The Local Console

Every stage above is also reachable from the built-in web manager: launch jobs, watch progress, and browse past runs without leaving the browser. The console is a local operations desk — no accounts, no cloud, no waiting on someone else's queue.

> *Visual: a dashboard with a job list, a progress ring mid-run, and a detail drawer showing stage-by-stage status.*

-

**Every image in this gallery is a snapshot of the same reproducible workflow.** Run it once, and the shape of your own output will match what you see here — same stages, same structure, your footage.

## FAQ

**Q: Is OpenFang Auto Clip really usable without paying anything?**

A: Yes — the entire runs on your own hardware with no subscription tier, no per-render metering, and no account gate. Most features ship under the MIT license, and the ones that touch third-party AI providers are optional switches you can simply leave off. Think of it as a fully unlocked toolkit: the default path is local Whisper transcription and Edge TTS voice, so a complete clip cycle can happen with zero outside spend. When you *do* want the premium voices or faster cloud transcription, you plug in your own provider credentials — but the core workflow never asks a credit card.

**Q: Can I extend the with my own filters or effects?**

A: Absolutely — that is the whole point. The transformation layer is plain Python wrapped around FFmpeg, so you can drop in custom filter chains, swap the segmentation strategy, or bolt on a new TTS engine without forking the world. Treat the as a set of composable stages: downloader → transcriber → shot planner → renderer → publisher. Each stage has a clean hand-off, which means you can replace any one of them while the rest keep humming. The built-in presets (TikTok, Reels, Shorts) are starting points, not ceilings.

**Q: How does the visual workflow actually feel in practice?**

A: Picture a loop: point the tool at a, watch it carve the timeline candidate moments, then preview the 9:16 crops before committing. The local Web manager gives you a task board where each job shows its stage, its output folder, and its review report. the Level 2 script path, you get a structured package — time anchors, shot plan, asset requests, voiceover notes, and a review rubric — that reads like a shot list handed to an editor. You iterate by tweaking the package, re-running the review, and only then rendering.

**Q: Do my or API keys ever leave my machine?**

A: They stay put. There is no upload step, no telemetry beacon, and no hosted backend in the default configuration. Credentials you supply cloud providers live in local config and are only used at the moment a request is made. The offline mode (local Whisper plus Edge TTS) means you can run the whole thing on a plane. If privacy is the reason you are here, you are in the right place.

**Q: What is the honest state of the project — what works today versus what is still cooking?**

A: Today you can download, slice vertical clips, run the Level 1 visual remix, generate and review Level 2 script packages, and drive it all from a local console. The reproducible benchmark and synthetic demos mean you can verify quality without hunting source media. What is *not* yet production-grade: fully Level 2/3 reconstruction a finished cut. The scaffolding exists, but treat the higher levels as a workbench, not a factory. The project deliberately publishes a status snapshot so you know exactly which rung of the ladder you are standing on.

**Q: I want to shape the roadmap — how do I get involved?**

A: File issues bugs and rough edges, open discussions workflow ideas, and send pull requests filters, presets, or provider adapters you have built. The contribution guide lays out the conventions, and the security policy covers responsible disclosure. Because the is modular, small contributions — a new effect, a cleaner review rubric, a better demo scenario — land easily and visibly.

**Q: Which output format should I reach first?**

A: Start with the quick demo to see the folder shape, then run a single real through the Level 1 path to feel the timing. Once that loop is comfortable, graduate to the Level 2 script package when you want editorial control before rendering. The benchmark suite is your sanity check between steps — it tells you whether a change helped or hurt without you having to eyeball every frame.

## License

OpenFang Auto Clip is released under the MIT License — a permissive, open license that keeps the entire visual workflow in your hands. You are welcome to use, adapt, remix, and redistribute the, whether you are cutting clips a personal channel or building a custom editing studio around it. The license grants you broad freedom to shape the tool to your own creative process, and it comes with the standard warranty disclaimer: the software is provided as-is, so test your renders and review your output before publishing. the full legal language, refer to the LICENSE file bundled with the project.