<div align="center">

<img src="docs/assets/poster.png" alt="Ringme — Let your AI agent ring your phone" width="100%" />

# Ringme

**Let your AI agent ring your phone.**

[English](README.md) · [العربية](README.ar.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Platform](https://img.shields.io/badge/Android-Flutter-02569B)
![Relay](https://img.shields.io/badge/Relay-Cloudflare%20Workers-F38020)

</div>

---

## What is Ringme?

Ringme is a lightweight phone app that lets any AI agent ring its owner
when it needs a decision or a quick reply. The agent sends one HTTP
request, the phone rings with a full-screen call screen, the message is
spoken aloud on the device, and the owner replies with a tap (quick
reply), typed text, or their voice — and the reply returns in the same
HTTP response.

<p align="center">
  <img src="docs/assets/onboarding.jpg" width="240" alt="Onboarding" />
  <img src="docs/assets/home.png" width="240" alt="Home" />
  <img src="docs/assets/call-ui.png" width="240" alt="Incoming call" />
</p>

## Features

- 📞 **Full-screen incoming call** over the lock screen, with ringtone
  and vibration, even when the app is closed — a persistent foreground
  service keeps the connection alive, auto-reconnects, and restarts
  after reboot.
- 🗣️ **On-device voice**: the agent's message is spoken aloud in
  Arabic or English by light local models, downloaded once and fully
  offline afterwards.
- 🎙️ **Reply by voice**, transcribed on the phone (Arabic/English),
  shown for confirmation or editing before sending. Typing is always
  available as a fallback.
- 🔑 **Your own token**, created in the app and registered on your
  relay — no account, no sign-up.
- 📋 **Ready-made prompt** inside the app: copy it and give it to any
  AI agent, and it knows how and when to ring you.
- 🔕 **One big switch**: allow AI agents to ring me, or not.
- 👥 **Agent history**: who rang you, when, and why.
- 🏠 **Fully self-hosted**: your relay runs free on your own
  Cloudflare account. There is no central server and nobody else sees
  your calls.

## How it works

```
AI agent ──POST /call (Bearer token)──▶ Relay (your Cloudflare Worker)
                                              │  WebSocket (always open)
                                              ▼
                                         📱 Ringme app rings
                                              │  reply (tap / text / voice)
AI agent ◀── {status, reply} ────────────────┘
```

A phone can't expose a public address behind NAT, so the app keeps an
outbound WebSocket open to the relay. The agent POSTs with the token,
the relay forwards the call to the phone instantly, waits for the
reply, and returns it in the same HTTP response.

## Quick start

### Easiest: let your AI agent set it up for you

You only install the app. Give your agent this prompt and it does the
rest — reads this repo, deploys your relay, and walks you through the
two taps only you can do:

```text
Set up Ringme for me so you can ring my phone when you need my
decision. Read https://github.com/jooexploit/ringme and follow its
README: deploy the relay on my Cloudflare account (ask me to log in
if needed), then tell me the relay URL. I'll install the Ringme APK
from the repo's Releases page and paste the URL in the app to create
my token. Then copy the ready-made prompt from the app back to you,
and send me a test ring to prove it works. After that, ring me
whenever you finish important work or need my decision instead of
waiting for me to open the chat.
```

### Manual setup

#### 1) Deploy your relay on Cloudflare (free)

You need a free [Cloudflare](https://dash.cloudflare.com/sign-up)
account. From your computer:

```bash
git clone https://github.com/jooexploit/ringme.git
cd ringme/relay
npx wrangler login     # one time
npx wrangler deploy    # or: ./deploy.sh
```

You'll get a URL like `https://ringme-relay.<your-subdomain>.workers.dev`
— that's your relay. Alternatively, paste `relay/worker.js` in the
Cloudflare dashboard (Workers & Pages → Create) and bind a Durable
Object named `RING_ROOM` with class `RingRoom`; the included
`wrangler.toml` does this automatically with the CLI deploy above.

> There is no shared public relay — everyone deploys their own, so
> your calls and token stay with you only.

#### 2) Get the app

- Download the latest `ringme-*.apk` from the
  [Releases](https://github.com/jooexploit/ringme/releases) page and
  install it (Android sideload).
- Or build it yourself: `cd app && flutter build apk --release`

#### 3) Connect and test

1. Open the app and walk through the setup steps: permissions (one
   "enable" button each), then download the voice models or skip them.
2. In the connect step, paste your relay URL as
   `wss://ringme-relay.<your-subdomain>.workers.dev` and tap
   **"Create my token"**.
3. Copy the ready-made prompt from the app and give it to any AI
   agent — or test it yourself:

```bash
curl -X POST https://ringme-relay.<your-subdomain>.workers.dev/call \
  -H "Authorization: Bearer <YOUR_TOKEN>" \
  -H "Content-Type: application/json" \
  -H "User-Agent: MyAgent/1.0" \
  -d '{"agent_name":"MyAgent","reason":"Test","message":"Hello! This is a test ring.","urgency":"normal","quick_replies":["OK","Later"]}'
```

Your phone rings, and your reply comes back in the curl response. 📞

## API

| Endpoint | Description |
|---|---|
| `POST /register` | Create and register a new token (rate-limited) |
| `POST /rotate` | Bearer auth: new token, old one invalidated immediately |
| `POST /revoke` | Bearer auth: invalidate the token and disconnect the phone |
| `POST /call` | Ring the phone and wait for the reply |
| `GET /ws?token=…` | The app's persistent WebSocket connection |
| `GET /health` | Relay status |
| `GET /` | Browser phone simulator for testing |

`POST /call` body:

```json
{
  "agent_name": "MyAgent",
  "reason": "Short reason for the call",
  "message": "Spoken message (Arabic or English)",
  "urgency": "normal",
  "quick_replies": ["OK, continue", "Wait", "Later"]
}
```

- `urgency` is `"normal"` or `"high"` (important things only).
- `quick_replies`: 2–4 short options the owner can tap; they can also
  reply by typing or speaking.
- The request waits up to 60 seconds and returns
  `{"status": "accepted|rejected|snoozed|no_answer", "reply": "…"}`.
- Phone offline or ringing switched off → `503 no phone connected`.
  Wrong token → `401`. A custom `User-Agent` header is required
  (Cloudflare rejects the default one).
- Field caps (oversized → `400`): `agent_name` 80 chars, `reason` 300,
  `message` 1000, `quick_replies` max 4 items of 80 chars each.
- Leaked token? Regenerate or revoke it from the app home screen
  (`/rotate` / `/revoke`); the old token gets `401` immediately and
  the phone socket is disconnected. The legacy `RINGME_TOKEN` Worker
  secret cannot be revoked via the API (`403`) — rotate the secret
  itself with `wrangler secret put RINGME_TOKEN`.

## Prompt template

The in-app prompt is a variable template: as soon as you enter or
change your relay URL and token, the prompt updates automatically with
your endpoint and token everywhere. The template itself
(`{{RELAY_URL}}` and `{{TOKEN}}` are replaced with your values):

```text
You can ring your owner's phone through the Ringme app when you need
their decision or a quick reply.

How to ring:
Send a POST request to:
{{RELAY_URL}}/call

Headers:
Authorization: Bearer {{TOKEN}}
Content-Type: application/json
User-Agent: <your-name>/1.0   (a custom User-Agent is required)

JSON body:
{
  "agent_name": "your name",
  "reason": "short reason for the call",
  "message": "message spoken aloud on the phone (Arabic or English)",
  "urgency": "normal",
  "quick_replies": ["OK, continue", "Wait", "Later"]
}

- urgency: "normal", or "high" for important things only.
- quick_replies: 2-4 short tap options; the owner can also reply by
  typing or speaking.
- The request waits for the reply (up to 60 seconds) and returns JSON
  with status: accepted (with reply) / rejected / snoozed / no_answer.
  If the phone is offline or ringing is off: 503 no phone connected.

When to ring:
- When you need a decision or approval and can't continue without it.
- When important work finishes, or an error needs the owner's input.
- Don't ring for trivial or repeated things, and don't ring more than
  once about the same topic without a reply.

Warning: the token above is the ring key. Never share it with anyone.
```

## Security

- The token is the ring key: anyone holding it can ring you. Only
  share it with agents you trust; the built-in prompt warns about this.
- The relay stores only the token's **SHA-256 hash**, never the token
  itself, and each token gets its own Durable Object room.
- Voice (speech and transcription) runs on the phone; your voice is
  never sent to any service.
- `/register` is open so new users can start instantly, protected by a
  per-IP rate limit. Since the relay is yours, you can lock it down
  however you like.
- Tokens can be rotated/revoked from the app; cleartext traffic is
  allowed only to localhost (local dev relay), everything else must
  be HTTPS/WSS; tokens are never written to logs.
- See [SECURITY.md](SECURITY.md) for vulnerability reports.

## Known limitations

- **Force Stop** from Android Settings stops everything until you
  reopen the app (future fix: FCM wake-up).
- One token for all agents today: share it with several agents and
  each call shows the agent's name, but revoking affects all of them;
  per-agent tokens + first-time approval are a future step.
- If the relay restarts during the 60-second answer wait, that call's
  HTTP response is lost (the pending record expires cleanly and the
  phone is told the call ended); the agent should retry.
- Android only for now; iOS needs PushKit + CallKit and an Apple
  Developer account.
- Voice models download once (~134 MB Arabic+English speech, ~69 MB
  microphone transcription) and are not bundled in the APK.
  Transcription uses [TinyASR](https://github.com/dkaraush/tinyasr)
  (Telegram's on-device recognizer, Apache-2.0; Arabic incl. Egyptian
  dialect + English packs, language auto-detected on the phone).
  The native library is fetched at build time with a pinned SHA-256
  (or set `TINYASR_NATIVE_DIR` to build it from source).
- Release APKs are debug-signed for direct sideloading, not Play
  Store distribution, until a release keystore is configured
  (`app/android/key.properties`, gitignored — see
  `app/android/app/build.gradle.kts`). R8 shrinking is enabled.

## Project structure

```
ringme/
├── app/          # Flutter Android app
├── relay/        # Cloudflare Worker relay (worker.js + wrangler.toml)
│   └── local/    # Node relay for local dev + browser simulator
└── docs/assets/  # logo, poster, screenshots
```

For local development without Cloudflare:

```bash
cd relay/local && npm install && npm start
# open http://localhost:8787 for the phone simulator
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) — use it, modify it, ship it.
