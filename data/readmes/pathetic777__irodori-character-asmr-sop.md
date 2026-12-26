# Irodori-TTS Character 3D Binaural ASMR Production SOP (`irodori-character-asmr-sop`)

> 一套可直接喂给任意 AI 编程 Agent（Claude Code / Cursor / Codex / Antigravity）的 **Irodori-TTS 长篇角色 3D 双耳 ASMR / 广播剧工业级生产全流程指南（SOP）**。

An open-source **Agent Skill & 7-Stage Engineering SOP** for synthesizing long-form (30–120+ min), character-faithful Japanese 3D binaural ASMR and drama audio using **Irodori-TTS** (`Irodori-TTS-v4-Large` & `Irodori-TTS-v5-Small` + `Semantic-DACVAE-Japanese-32dim`).

Instead of feeding raw prompts and hoping the voice won't drift, clamp, truncate at 29.2s, or hallucinate robotic cries, this guide codifies every lesson learned from full multi-speaker and solo-character productions into an actionable checklist that any AI agent can execute directly.

---

## Core Highlights (7-Stage Pipeline)

1. **Character Lore & Seiyuu Resonance Profiling**: Lock down canonical history, first/second-person pronouns, sentence endings, and chest-voice frequency ranges (`150–500 Hz`) before touching any audio.
2. **10-Clip Lossless Curation & 2-Stage Anchor Architecture**: Curate ~10 BGM-free dry clips across diverse moods, synthesize clean 1st-gen emotional anchors (`T2_breath`, `muffled`, `T3_passion`, `T4_climax`, `T5a_after`), and pair `[2 originals + 1 anchor]`—plus **anti-clamping open-throat captions & spectral chest-resonance gates (`150–500 Hz`)** for mid-low female voices.
3. **Real Acoustic Throughput & Galgame Pacing**: Calibrate script budgets to real TTS speeds (`~100–110 chars/min` multi-speaker vs. `~185–190 chars/min` tight solo Galgame pacing), format classic broken fragments + glottal-punctuated vowel cries (`あっ、ああっ、あぁぁっ……！`), and ban awkward literal groans (`おほ` / `齁`).
4. **Plan B — Decoupled Asynchronous Multi-Model Workflow**: Never fight safety refusals on sensitive drama scripts. Offload raw Japanese drafting asynchronously to a permissive creative model or human author, then hand the draft back to Gemini (or your main coding agent) for CP932 scrubbing, continuity auditing, DSP mixing, and ear QA.
5. **Emotional Continuity & 45-Emoji Whitelist QA**: Enforce smooth `🌬️` trembling recovery transitions after every climax (no instant Tier 4 → Tier 0 snap-backs), stick strictly to the official 45 Irodori-TTS emojis, and run automated pre-synthesis Python QA gates.
6. **Procedural Foley & Discrete-Stereo 3D Mastering**: Stage procedural body-contact / piston Foley (`50 → 160 BPM`) with 3D depth attenuation (`0.55×` center bed during side-chair narration), turf rustle, heartbeat fade-outs, KU100 dynamic panning, streaming 48kHz WAV output, **`-joint_stereo 0` discrete-stereo 320kbps MP3** export, and uncropped `1:1` blurred-pad cover muxing.
7. **Field-Tested Irodori-TTS Engineering Notes**:
   - ***Kuchikomori* (口ごもり / Mouth-Full Oral Acting)**: Zero synthetic licking BGM—achieve authentic wet muffled intimacy purely through phonetic consonant slurring (`わはし`, `あんぁた`, `のろ`, `ごくっ`), `🤐`/`👅`/`🥤` tags, and close-mic `proximity 0.97–0.99`.
   - **Avoiding the ~29.2s Inference Cutoff & Short-Line Drift**: Smart same-route adjacent chunking (`max 36–48` pure JP chars, `<= 2` quotes for high arousal).
   - **Cache Hygiene & Ear Audit**: Clean shifted `aeXX_*.wav` caches after script edits, and inspect resampled 16kHz slices by ear before delivery.

---

## Quick Start for AI Agents

Give your AI agent [`SKILL.md`](./SKILL.md) directly, or drop this folder into your agent's skills directory (for example `.agents/skills/irodori-character-asmr-sop/` or `~/.claude/skills/irodori-character-asmr-sop/`):

- Ask your agent: *"Follow `SKILL.md` to research character X, curate references, run Plan B / script QA, and synthesize a 3D binaural ASMR using Irodori-TTS."*
- To deploy **Irodori-TTS v5-Small** alongside v4 and synthesize with v5 dual-tag syntax (`[...]` + 7 scoped `<...>` tags), ask your agent: *"Follow `IRODORI_V5_SKILL.md` to set up isolated v5-Small, migrate/validate tags, and batch-synthesize 48kHz voice tracks."*
- To package any finished audio file with uncropped cover artwork and pure-language burned-in subtitles, ask your agent: *"Follow `SUBTITLE_VIDEO_SKILL.md` to export SRT/LRC, embed the uncropped cover into MP3, render the translucent-pill subtitled MP4, and cut a <10 MB Discord preview clip."*

---

## Repository Contents

- [`SKILL.md`](./SKILL.md) — Complete 7-stage Agent Skill SOP for `Irodori-TTS-v4-Large` (YAML frontmatter + 45 official emoji whitelist + practical Irodori-TTS & *kuchikomori* engineering guide).
- [`IRODORI_V5_SKILL.md`](./IRODORI_V5_SKILL.md) — Standalone English Agent Skill for `Irodori-TTS-v5-Small` isolated coexistence, Windows `TorchCodec` fix, v4-to-v5 dual-tag migration (`[...]` + 7 closed `<...>` tags), CFG guidance tuning, and 60s 48kHz batch synthesis.
- [`SUBTITLE_VIDEO_SKILL.md`](./SUBTITLE_VIDEO_SKILL.md) — Companion English Agent Skill for adding uncropped cover artwork, pixel-width-wrapped pure-language SRT/LRC, Taiwanese-ASMR-style translucent dark-glass burned-in MP4 (Pillow + FFmpeg `rawvideo` pipe), and `< 10 MB` Discord preview clips.
- [`README.md`](./README.md) — Project overview and quick start guide.
