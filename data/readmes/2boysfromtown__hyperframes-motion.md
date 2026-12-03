<p align="center"><img src="media/cover.png" alt="hyperframes-motion — After Effects-style motion graphics in HTML + GSAP" width="100%"></p>

# hyperframes-motion: After Effects-style motion graphics and kinetic typography in plain HTML + GSAP

**hyperframes-motion is an open-source Claude Code skill and template pack for After Effects-style motion graphics in plain HTML and GSAP: drop-in CSS camera moves and film looks, ten kinetic-typography helpers and four ready-to-edit 1080x1920 video templates, with no After Effects and no build step.** Open a template, change the text and colours, and record the page to MP4.

[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE) ![HTML + GSAP](https://img.shields.io/badge/HTML%20%2B-GSAP-88CE02) ![9:16](https://img.shields.io/badge/output-1080x1920-black) ![Claude Code skill](https://img.shields.io/badge/Claude%20Code-skill-8A2BE2)

## What's inside

| | |
|---|---|
| **`skills/hyperframes-motion/css/motion-effects.css`** | 3D camera moves (dolly, pan, tilt, orbit), motion blur, light leak, lens flare, chromatic aberration, film grain, vignette, and iris / wipe / morph / glitch transitions — all as plain CSS classes. |
| **`skills/hyperframes-motion/js/text-animations.js`** | Ten kinetic-typography helpers: split-by-character, split-by-word, typewriter, scramble-decode, mask wipe, wave, text-on-path, count-up, animated gradient, staggered reveal. |
| **`skills/hyperframes-motion/templates/`** | Four self-contained HTML videos: `cinematic-product`, `kinetic-typo`, `brand-story`, `social-ad`. Open one, change the text and colours, done. |

## Install in 30 seconds

Everything is standalone HTML — no build step. GSAP loads from a CDN in each template.

```bash
git clone https://github.com/2boysfromtown/hyperframes-motion.git
cd hyperframes-motion
```

Open any file in `skills/hyperframes-motion/templates/` in your browser to preview it. To make your own, copy a template, then change the headline, the product icon and the brand colour:

```html
<h1 class="brand-logo">YOUR BRAND</h1>
<span class="product-icon">🎒</span>
```

```css
.tagline { color: #ff0080; }   /* your brand colour */
```

Each template is a real 1080×1920 web page, so you can record it to MP4 with any HTML-to-video method — a headless-Chrome screen capture, a screen recorder, or your own renderer.

### Use it from Claude Code

```bash
npx skills add 2boysfromtown/hyperframes-motion --global --agent claude-code
```

Or as a Claude Code plugin:

```bash
claude plugin marketplace add 2boysfromtown/hyperframes-motion
claude plugin install 2bft-hyperframes-motion@2bft
```

Then ask: *"Make a cinematic 9:16 product-reveal video for this headline and logo."* The skill (see [SKILL.md](SKILL.md)) tells Claude which template to copy and which effects to apply.

## The text-animation helpers

Pass a **CSS selector** to any helper:

```javascript
splitTextChars('.headline', { stagger: 0.05, duration: 0.8, ease: 'back.out(1.7)' });
typewriter('.subtitle',    { speed: 0.05 });
scrambleText('.code',      { duration: 1.5 });
maskReveal('.title',       { direction: 'left', duration: 1 });
countUp('.big-number',     { suffix: '+' });
```

If GSAP has not loaded, the helpers now leave your text readable instead of hiding it.

## How it compares

| | hyperframes-motion | Adobe After Effects | Remotion (React video framework) |
|---|---|---|---|
| Output | A web page you record to MP4 | MP4 or any export from the app | MP4 rendered by the framework |
| Skills needed | HTML, CSS, a little JavaScript (or ask Claude) | The After Effects interface | React and TypeScript |
| Install | None: GSAP loads from a CDN | Paid desktop app | Node project with a build |
| Cost | Free (MIT) | Subscription | Free for small teams; see its license for companies |
| 3D camera, glitch, light leak, kinetic text | Included as CSS classes and helpers | Yes, far more options | Build them in React |
| Frame-accurate video export built in | No: you record the page yourself | Yes | Yes |
| Visual timeline editor | No | Yes | Preview studio |

*As of Nov 2026. Pick After Effects or Remotion when you need a full pipeline or exact frame export; pick this when you want a fast, hackable starting point that Claude can edit in plain HTML.*

## FAQ

**How do I make After Effects-style motion graphics without After Effects?**
Copy one of the four templates, change the headline, colours and icon, and open it in Chromium. The look comes from `motion-effects.css` (camera moves, motion blur, light leak, lens flare, chromatic aberration, grain, vignette, transitions) and GSAP timelines in each template.

**How do I turn an HTML page into an MP4?**
Each template is a real 1080x1920 page, so record it with any HTML-to-video method: a headless-Chrome frame capture, a screen recorder, or your own renderer. This repo does not include a renderer. The templates also set `window.__timelines` for HeyGen's HyperFrames; we have not re-tested them against a current HyperFrames release.

**Is this affiliated with HeyGen's HyperFrames?**
No. It is an independent set of effects and templates by 2BFT. The name comes from the HyperFrames framework these templates were first written to register with.

**Does it need a build step or an install?**
No. GSAP 3 loads from a CDN in each template, so you need internet the first time (vendor GSAP yourself for fully offline use).

**What kinetic typography effects are included?**
Ten helpers in `text-animations.js`: split by character or word, typewriter, scramble-decode, mask wipe, wave, text on a path, count-up, animated gradient and staggered reveal. If GSAP has not loaded, they leave your text readable.

**Can I use it commercially?**
The code and templates here are MIT licensed. GSAP has its own license, so check it for your use.

**How do I use it from Claude Code?**
`npx skills add 2boysfromtown/hyperframes-motion --global --agent claude-code`, then ask: "make a cinematic 9:16 product-reveal video for this headline and logo".

## Limits

- There is no renderer and no demo video in this repo yet: you preview in a browser and record it yourself.
- The templates were written for 1080x1920 (9:16) and are not responsive to other sizes.
- Not re-tested against a current HyperFrames release (see the FAQ).

## Requirements

- A modern browser (Chromium recommended for recording).
- [GSAP](https://gsap.com) 3.x — already pulled from jsDelivr in every template; no install needed.
- To export to MP4: any HTML-to-video tool you like.

## Credits

- Animation engine: [GSAP](https://gsap.com) by Webflow (free core).
- Built for our own video pipeline at 2BFT and opened up for other creators.

## More from 2BFT

Free, open-source tools from the same two boys, all built and tested on our own PC:

- [2bft-video-editor](https://github.com/2boysfromtown/2bft-video-editor): Claude Code video editing skills with face-tracked 9:16 auto reframe, captions, sound and QC
- [claude-cuts](https://github.com/2boysfromtown/claude-cuts): the original, smaller video-editing pack: pacing, jump cuts, comedy timing, sound, Shorts
- [code-drawn-anime](https://github.com/2boysfromtown/code-drawn-anime): anime Reels drawn 100% in code, with Tamil, Hindi and English voices
- [local-ai-video-studio](https://github.com/2boysfromtown/local-ai-video-studio): AI video ads on your own NVIDIA GPU: Codex stills, WAN 2.2 motion, code lip-sync
- [indic-voice-clone](https://github.com/2boysfromtown/indic-voice-clone): clone your own voice in Tamil, Hindi and English, offline
- [photo-to-tamil-ad](https://github.com/2boysfromtown/photo-to-tamil-ad): one product photo in, a finished Tamil video ad out
- [claude-never-forgets](https://github.com/2boysfromtown/claude-never-forgets): give Claude Code a searchable memory of all your past chats
- [thinking-radio-skill](https://github.com/2boysfromtown/thinking-radio-skill): make 1930s rubber-hose cartoon episodes with Claude Code
- [2bft-playbook](https://github.com/2boysfromtown/2bft-playbook): how two founders make a living with AI from a small town
- [ai-animated-short-film-maker-claude-code-skill-consistent-characters-wan-codex](https://github.com/2boysfromtown/ai-animated-short-film-maker-claude-code-skill-consistent-characters-wan-codex): make an animated short film with consistent characters (Codex frames, WAN 2.2 video on your GPU, voices, mix)
- [anime-amv-maker-claude-code-skill-beat-synced-edits-drawn-in-code-no-ai-images](https://github.com/2boysfromtown/anime-amv-maker-claude-code-skill-beat-synced-edits-drawn-in-code-no-ai-images): beat-synced anime-style edits (AMV) drawn in code, no AI images
- [markerless-mocap-metahuman-unreal-engine-5-webcam-video-to-3d-body-animation](https://github.com/2boysfromtown/markerless-mocap-metahuman-unreal-engine-5-webcam-video-to-3d-body-animation): webcam video to 3D body animation in Unreal Engine 5, no mocap suit
- [karaoke-video-maker-ai-vocal-remover-word-synced-lyrics-claude-code-offline](https://github.com/2boysfromtown/karaoke-video-maker-ai-vocal-remover-word-synced-lyrics-claude-code-offline): karaoke videos with an AI vocal remover and word-synced lyrics, offline

Course, workshops and the full project files: [2bft.in](https://2bft.in).

---

Built by **[2BFT, Two Boys From Town](https://2bft.in)** — a free AI school from Vaniyambadi, Tamil Nadu. Follow [@navaratan.ai](https://instagram.com/navaratan.ai).
