# Paradox Skills for Muse

333 custom skills + 72 specialist agents for [Muse](https://muse.ai) (Meta's personal
AI agent), packaged plug-and-play. Every skill is rebranded under the **Paradox**
prefix (`paradox_*`).

## What's inside

- `custom-skills/` — 333 skill folders in Muse's own custom-skill format
  (`SKILL.md` + `skill.yaml`). 14 are set `include_in_prompt: true` (video
  production, Remotion, content, guard rules, agent routing, YouTube clipping,
  codebase memory); the other 319 sit in the catalog and are picked automatically
  when a task matches their description.
- `agents-library/` — 72 specialist agent definitions (reviewers, architects,
  researchers, builders) usable as subagent personas via `paradox_agent_router`.
- `DAFTAR-SKILL.md` — the full skill list.
- `README-untuk-muse.md` — install instructions written for your Muse agent.

## Install (on your own Muse)

1. Download or clone this repo and give the zip/folder to your Muse.
2. Tell your Muse: *"Baca README-untuk-muse.md dan pasang persis kayak di situ"*
   (or: "Read README-untuk-muse.md and install exactly as described there").
3. Your Muse copies `custom-skills/` into its `~/workspace/custom-skills/` and
   `agents-library/` into `~/workspace/agents-library/`, then verifies a few
   skills through its skill catalog search.

No build step, no dependencies. All files are text (`.md`/`.yaml`/`.txt`) except
one small verified Python script inside `paradox_yt_viral_clipper`
(`scripts/rank_moments.py`, stdlib only) — see the note in
`README-untuk-muse.md`.

## Highlights

- `paradox_shortform_motion_director` — end-to-end SOP for 9:16 vertical
  short-form motion-graphics video (HyperFrames/GSAP, Remotion, or Muse AI).
- `paradox_yt_viral_clipper` — find viral moments in a YouTube video from the
  Most Replayed heatmap + timestamped comments, cut 9:16 clips with ffmpeg.
- `paradox_codebase_memory` — guide for using codebase-memory-mcp to index a
  codebase into a queryable graph (binary not included; each Muse VM installs
  its own).
- `paradox_guard` — 10 guard rules for coding work (facts before edits, no
  `--no-verify`, never weaken linter configs, and more).
- `paradox_agent_router` — index of the 72 agents; name one and Muse runs it
  as a subagent (44 of them read-only).

## Attribution

Most skills in this collection originate from the ECC project
(https://github.com/affaan-m/ECC), MIT licensed — see `NOTICE.md`. The Paradox
rebrand covers skill names and packaging only; content credit stays with the
original authors.
