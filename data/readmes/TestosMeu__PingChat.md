<p align="center">
  <b>English</b> &nbsp;|&nbsp; <a href="README_ZH.md">简体中文</a>
</p>

<p align="center">
  <img src="public/icon.svg" width="76" alt="PingChat Logo" />
</p>

<h1 align="center">PingChat</h1>

<h3 align="center">💬 A LIVING PHONE &amp; WORLD FOR YOUR LOCAL AI CHARACTERS 💬</h3>

<p align="center">
  A standalone, mobile-first <b>WeChat-style RP messenger + In-Person World</b> for local LLMs.<br />
  Give your characters a phone, private DMs, chaotic group chats, autonomous 24/7 lives, neural voice notes, and a physical room to walk into — running <b>100% locally on your PC and phone over Wi-Fi</b>.
</p>

<p align="center">
  <a href="https://github.com/TestosMeu/PingChat/stargazers"><img alt="GitHub Stars" src="https://img.shields.io/github/stars/TestosMeu/PingChat?style=for-the-badge&logo=github&color=07C160" /></a>
  <a href="https://github.com/TestosMeu/PingChat/blob/main/LICENSE"><img alt="License MIT" src="https://img.shields.io/badge/License-MIT%20Open%20Source-2f6fbd?style=for-the-badge" /></a>
  <img alt="100% Local" src="https://img.shields.io/badge/100%25%20Local-Zero%20Cloud-1f2937?style=for-the-badge" />
  <img alt="Mobile PWA" src="https://img.shields.io/badge/PC%20%2B%20Mobile-Live%20Wi--Fi%20Sync-6e40c9?style=for-the-badge" />
</p>

<p align="center">
  <img alt="Backends" src="https://img.shields.io/badge/KoboldCpp%20%7C%20Ollama%20%7C%20LM%20Studio%20%7C%20OpenAI--Compat-supported-243b60?style=flat-square" />
  <img alt="Cards" src="https://img.shields.io/badge/SillyTavern%20V2%20%2F%20V3%20PNG%20%26%20JSON-compatible-07C160?style=flat-square" />
</p>

<p align="center">
  <a href="#quick-start"><b>Quick Start</b></a> &nbsp;·&nbsp;
  <a href="#explore-pingchat"><b>Explore Features</b></a> &nbsp;·&nbsp;
  <a href="#opening-on-your-phone-same-wi-fi"><b>Mobile Setup</b></a> &nbsp;·&nbsp;
  <a href="#frequently-asked-questions"><b>FAQ</b></a> &nbsp;·&nbsp;
  <a href="https://github.com/TestosMeu/PingChat/issues"><b>Feedback &amp; Issues</b></a>
</p>

<p align="center">
  <a href="#quick-start">
    <img alt="Get PingChat" src="https://img.shields.io/badge/RUN%20PINGCHAT%20LOCALLY-Clone%20%26%20Start%20in%2060%20Seconds-07C160?style=for-the-badge&logo=github&logoColor=white" />
  </a>
</p>

<p align="center">
  <sub><b>100% Free &amp; Open Source (MIT).</b> No accounts, no subscriptions, no cloud tracking — your cards and chats never leave your machine.</sub>
</p>

---

## One character, one living world

Most local LLM frontends trap every character inside a single isolated wall-of-text window. **PingChat** turns your SillyTavern character cards into real contacts on a living phone:

- **Strict per-character knowledge isolation:** Tell Character A a secret in their private DM, then open a group with A &amp; B — Character A remembers the secret and acts on it, while Character B has zero idea what you're talking about.
- **Characters text *each other* privately (Spy Mode):** Characters can DM another character behind your back (`Char A ↔ Char B`) while you observe in read-only mode.
- **Phone ↔ Real World Bridge:** Call a character into your **Office** (or any custom room) for face-to-face `*action*` RP — they carry over everything they just texted you, and can even pull out their phone mid-scene to message a group.
- **Simultaneous PC ↔ Phone Sync:** Chat on your desktop and phone at the same time over local Wi-Fi with real-time Server-Sent Events (SSE) and conflict-safe syncing.

---

## Explore PingChat

### 1. Private DMs that feel like real texting

Import any SillyTavern `.png` or `.json` (V2/V3) card directly in your browser. Instead of dumping a 600-word literary `first_mes`, chats start clean like a real messenger — with multi-bubble live streaming, subtle typing sounds, realistic typing &amp; reading delays, a typing-aware mini-sleeper (so bots wait while you finish typing follow-up bubbles), playable **0-VRAM Neural Voice Notes** (Microsoft Edge TTS), direct photos, and custom stickers.

![Desktop DM in Dark Mode](showcase/01_desktop_dm_frieren.png)

---

### 2. Live Group Chats, Cross-Chat Secrets &amp; Bot-to-Bot Spy DMs

Put multiple characters in a group chat and watch them bounce off each other naturally with clickable `@mentions`, `@All`, quote replies, **Reply Privately (DM)** from any group message, emoji reactions with hover tooltips, and selective participation (`[[SKIP]]` when a member isn't involved).

Characters can also:
- **Side-DM you** privately from a group (`[[SEND_DM]]`)
- **DM each other privately** (`[[DM_CHAR]]`) in a read-only **Spy Mode** chat (`Char A ↔ Char B`)
- **Create new groups or add/remove members** (`[[CREATE_GROUP]]`, `[[SEND_GROUP]]`, `[[ADD_MEMBER]]`, `[[REMOVE_MEMBER]]`)
- Switch on **Lively Mode (`⚡`)** anytime for extra group banter and autonomous activity.

![Live Group Chat](showcase/02_desktop_group_chaos.png)

---

### 3. Real World (`World` tab) — Step Out of the Phone

When texting isn't enough, open the **World** tab (starting with **Office**, plus unlimited custom locations like *Cafeteria*, *Lounge*, or *Rooftop*).

- **Full face-to-face RP layout:** Clean narrative scene cards with italicized `*actions*` and spoken dialogue — no SMS bubble splitting or texting limits.
- **Manual + Automatic entry:** Call characters in/out manually, or tell them *"come to my office"* in a DM and watch them physically walk into the room (`[[VISIT: Office]]`).
- **Two-Way Memory &amp; Phone Bridge:** Characters remember recent phone chats when they walk into the Office, remember what happened in the Office after they leave, and can pull out their phone mid-scene to message a group or another contact.

---

### 4. Rolling Memory, Scoped World Info &amp; Isolated Sessions

- **Rolling Long-Term Memory:** Long conversations automatically condense older turns into dense bullet-point memories (`chatMemory`) so 24/7 chats stay coherent without blowing up your context window.
- **Scoped World Info (Lorebook):** Keyword-triggered entries with whole-word matching, per-character visibility scoping, and a 3-entry cap per turn.
- **Sessions (`Sessions` tab):** Keep completely separate casts, DMs, group chats, memories, and character moods in isolated save-slots. Inactive sessions stay completely paused until you press **Play**.

![Shared World Info Lorebook](showcase/03_desktop_worldinfo.png)

---

### 5. Real-Time PC ↔ Mobile PWA over Local Wi-Fi

Open PingChat on your phone over your home Wi-Fi and install it via **Add to Home Screen** for a fullscreen native-like experience in Dark or Light mode. State is stored locally in `data/state.json` and pushed live between PC and phone via SSE (`/api/state/events`) with optimistic concurrency (`409` conflict merge) so neither device ever overwrites the other.

<p align="center">
  <img src="showcase/04_mobile_group_light.png" width="340" alt="Mobile Group Chat Light Mode" />
</p>

---

## Supported Backends

PingChat uses the standard OpenAI-compatible `/v1/chat/completions` API and works out of the box with:

| Backend | Setup |
| :--- | :--- |
| **KoboldCpp** *(Default)* | Run KoboldCpp on `http://127.0.0.1:5001` — zero config needed (ships with a tuned `IQ2_M` preset for 8GB VRAM GPUs) |
| **Ollama / LM Studio / llama.cpp / TabbyAPI** | Set your local server URL + optional **Model Name** in **Me → KoboldCpp &amp; LAN** |
| **OpenRouter / OpenAI-Compatible APIs** | Set endpoint URL, **Model Name**, and optional **API Key** in **Me → KoboldCpp &amp; LAN** |

---

## Quick Start

### Prerequisites
- **Node.js** 18+
- A local LLM backend (**KoboldCpp**, **Ollama**, **LM Studio**, etc.) or OpenAI-compatible API

### Install &amp; Run
```bash
git clone https://github.com/TestosMeu/PingChat.git
cd PingChat
npm install
npm run dev
```

Open `http://localhost:5175` in your browser *(on Windows, you can also double-click `Iniciar_RP_Phone_UI.bat`)*.

### Opening on Your Phone (Same Wi-Fi)
1. Keep `npm run dev` running on your PC.
2. Go to **Me → KoboldCpp &amp; LAN** to copy your PC's local network URL (e.g. `http://192.168.1.XX:5175`).
3. Open that URL on your phone and optionally use **Add to Home Screen** for fullscreen PWA mode.
4. *(Windows Firewall)* If your phone cannot reach port `5175`, run once in an elevated PowerShell:
   ```powershell
   New-NetFirewallRule -DisplayName "PingChat (5175)" -Direction Inbound -Protocol TCP -LocalPort 5175 -Action Allow
   ```

---

## Frequently Asked Questions

### How do you handle context limits when group chats run 24/7?
PingChat keeps a sliding window of recent messages (default `120`) and automatically runs a rolling background summarizer that condenses older messages into structured bullet points (`chatMemory`). Each character also receives strictly isolated cross-chat context only from chats they actually belong to.

### Do characters leak DM secrets into group chats?
No. Cross-chat awareness is strictly scoped per character (`c.memberIds.includes(character.id)`). If you tell Character A something in DM, only Character A's prompt receives that memory in a group — Character B never sees it.

### Can I customize the prompts and sampler settings?
Yes — 100%. Every prompt template (DM, Group, In-Person World, Living World, Memory Summarizer, Idle) and sampler preset is fully editable inside **Me &amp; Settings**.

### Does voice chat / voice notes require extra VRAM?
No. PingChat ships with built-in **Microsoft Edge Neural TTS** (`/api/tts`) using 0 extra VRAM, with per-character voice, speed, and pitch — plus optional support for a custom Kokoro / OpenAI TTS endpoint.

### Where is my data stored?
Everything (contacts, chats, memories, stickers, sessions, settings) is stored locally in `data/state.json` on your own PC (git-ignored), with one-click JSON Backup Export/Import.

---

## Contributing &amp; Feedback

This is my first open-source project, built because I wanted characters to feel genuinely alive 24/7. If you enjoy PingChat or test it on your setup, **starring the repository** really helps others discover it!

- **Found a bug or have a feature idea?** [Open an Issue](https://github.com/TestosMeu/PingChat/issues)
- **Tested with Ollama, LM Studio, or another model?** Drop your experience in Issues!

## Star History

<p align="center">
  <a href="https://star-history.com/#TestosMeu/PingChat&Date">
    <img src="https://api.star-history.com/svg?repos=TestosMeu/PingChat&type=Date" alt="Star History Chart" />
  </a>
</p>

## Tech Stack
- **Frontend:** React 19, TypeScript 5.7, Vite 6, `lucide-react`
- **Local TTS:** `msedge-tts` (via Vite `/api/tts` middleware)
- **Live Sync &amp; Proxy:** Vite SSE (`/api/state/events`) + `/kobold` proxy (zero CORS on PC &amp; LAN)

## License
MIT — see [LICENSE](LICENSE).
