# LyricForge AI

Upload a song to get its lyrics and details, or write a new one: speech recognition, agentic drafting,
hybrid RAG over your own notes, CNN mood analysis, prosody tools, chords and MIDI export.

**Designed and Developed by NIKHIL CHARY SRIRAMOJU** · https://github.com/Nikhil-creat

## Two ways to run it
| | Cloudflare (free plan) | Docker (a computer) |
|---|---|---|
| Server | One Worker (`worker/`) | FastAPI + LangGraph (`backend/`) |
| Speech to text | Workers AI Whisper | Groq Whisper (needs `GROQ_API_KEY`) |
| Text models | Workers AI, with failover | Groq / Gemini, auto-discovered |
| Retrieval | D1: FTS5 + bge-m3 embeddings | SQLite: BM25 + hashed vectors + theme graph |
| Image analysis | ResNet-50 labels + colour mood | PyTorch CNN worker with Grad-CAM |
| Co-writing | Durable Objects | WebSocket + Redis |

**Deploy from an Android phone:** follow [docs/DEPLOY.md](docs/DEPLOY.md).
**Neural networks, data flow and schemas:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Song Lab
Browse or drop a song (up to 25 MB, 10 minutes).
- **On your device:** duration, ID3 tags and cover (MP3), spectrogram, tempo, key, energy, loudness, mood estimate.
- **Lyrics:** timed lines from Whisper, editable, with rhyme colours and syllable counts.
- **Extras:** structure guess, AI theme and imagery summary, MusicBrainz lookup, send to the lyric canvas,
  export TXT / LRC / SRT / JSON report.

Use songs you wrote or have permission to transcribe. Sung words are often misheard, so review them.

## New in v6
| Feature | What it does | Needs |
|---|---|---|
| Vocal pitch tuner | Live note, octave and cents from the microphone, analysed on the device | Microphone permission |
| Word meanings | Dictionary meanings in the rhyme finder | Free Dictionary API, English |
| Share buttons | Send a lyrics link to WhatsApp, Telegram or X | Nothing |
| Live GitHub projects | Six recently updated repositories on the Creator page | GitHub public API (limited requests per hour per visitor address) |
| Human check | Cloudflare Turnstile before AI requests; off until two secrets are set, and skipped when `STUDIO_TOKEN` is used | `TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET` |
| Deploy from GitHub | Manual `deploy` workflow with readable logs | `CLOUDFLARE_API_TOKEN`, `CLOUDFLARE_ACCOUNT_ID` |
| Version check | `/health` and `/ready` report the running version | Nothing |

Fixed: the assistant panel appeared below the page footer instead of floating over the page.

## New in v5
| Feature | What it does | Needs |
|---|---|---|
| Voice recording | Record up to 3 minutes in Song Lab, then analyse and transcribe it | Microphone permission |
| Lyric video | Vertical or landscape karaoke video made in the browser, in real time | A browser with MediaRecorder (Chrome recommended) |
| AI voice | Reads up to 300 English characters of a section (Deepgram Aura-1) | Cloudflare only; about 409 neurons for a full 300-character request |
| Rhyme finder | Rhymes, near rhymes, synonyms and related words | Datamuse API, English only |
| Share links | Lyrics compressed into the URL fragment and opened on `/share`; nothing stored | A modern browser |
| Telugu interface | Menu, page headings, introductions and home buttons; tool controls stay in English | Nothing |
| Home | Draggable 3D carousel, scroll reveal and progress bar (where the browser supports scroll animations) | Nothing |

## New in v4
| Area | What changed |
|---|---|
| Pages | `/`, `/song-lab`, `/studio`, `/mood-lab`, `/neural`, `/vault`, `/guide`, `/about`, `/privacy` and a custom 404, with breadcrumbs and internal links. Old `/#...` links redirect. |
| SEO | Unique title, description and H1 per page, canonical URLs, sitemap, robots.txt, llms.txt, favicons, share images, JSON-LD (WebSite, SoftwareApplication, Person, ProfilePage, BreadcrumbList, FAQPage). Absolute URLs need the site address in `frontend/src/lib/site.json`. No LocalBusiness data, because this is not a local business. |
| Interface | Canvas 3D waveform and CSS 3D cards with no 3D library; reduced-motion support |
| Performance | Per-page code splitting, light video player loaded after the page, no browser source maps |
| AI | Site assistant and lyric coach with release ideas (Cloudflare only) |
| Checks | `npm run check:site` inspects the built site |

## New in v3
| Feature | What it does | Cloudflare | Docker |
|---|---|---|---|
| Live stage | Full-screen karaoke with word highlighting and an audio-reactive visualizer | Yes | Yes |
| Translate and Roman script | Line-by-line translation; on-device romanisation for Hindi, Telugu and Korean | Yes | Yes (needs LLM key) |
| AI cover art | Image from the song's theme and imagery (FLUX.1 schnell) | Yes | No |
| Song library | Saves lyrics and analysis in the browser; audio is not kept | Yes | Yes |
| Command menu | Ctrl/Cmd + K or the Command button; studio token setting | Yes | Yes |
| Installable app | Add to home screen; the app shell opens offline | Yes | No (needs HTTPS) |
| Usage meter | Today's audio minutes, covers and requests; optional daily audio cap | Yes | No |

Word highlighting uses the speech model's word times when it returns them and the text is unedited;
otherwise timing is spread across each line by word length. Offline, AI features do not work.

## Verification status
| Part | Status when packaged |
|---|---|
| Worker routes including human check, voice, assistant and coach, pitch detection, share links, SEO scripts, site checker, audio analysis, D1 SQL on Node SQLite, room logic | `npm test`: 39 passed, with stand-ins for Workers AI, D1, sockets and Turnstile |
| Python phonetics, music theory, MIDI, RAG, security, router, agents (sequential), CNN fallbacks | `pytest`: 15 passed, 2 files skipped (FastAPI and torch not installed) |
| Pages and the 404 on desktop and phone widths, tuner (test tone), meanings, share buttons, GitHub list and its fallback, human check dialog, and the earlier flows | Chromium, real Worker code with a **mock** AI model and **mocked** outside services, on a **local esbuild preview that imitates Next.js** |
| `next build`, full TypeScript check, `wrangler deploy`, the GitHub deploy workflow, real Turnstile, real AI models, live outside services, real phones, Safari and Firefox, Docker | **Not run.** Watch the GitHub Actions and Cloudflare logs |

The Cloudflare build skips type errors so a type warning cannot block a deploy; CI runs `npm run typecheck`.

## Quickstart (Docker, on a computer)
```bash
cp .env.example .env          # set POSTGRES_PASSWORD; add GROQ_API_KEY / GEMINI_API_KEY if you have them
docker compose up --build
```
Studio: http://localhost:3000 · API docs: http://localhost:8000/docs

## Without Docker
```bash
cd backend && python -m venv .venv && . .venv/bin/activate && pip install -r requirements.txt
uvicorn app.main:app --reload                       # terminal 1
cd frontend && npm install && npm run dev           # terminal 2
cd cnn_worker && pip install torch torchaudio && pip install -r requirements.txt && uvicorn app.main:app --port 8100   # optional
```

## Verify each subsystem
| Check | How |
|---|---|
| Health | `curl localhost:8000/ready` shows `engine: langgraph` and the mode |
| Models | `curl localhost:8000/api/models` (add `-H "X-Studio-Token: ..."` if set) |
| Agents | Click Generate, approve the Song Bible, watch the trace |
| RAG | Index a note, search it, generate and open "Sources used" |
| CNN | Upload an image: heatmap appears and a notice says whether weights are trained |
| Collab | Join the same room name in two tabs |
| Metrics | `curl localhost:8000/metrics` |
| Tests | `make test` |

## API
`GET /health /ready /metrics` · `POST /api/songs/stream` (SSE) · `POST /api/songs/{id}/approve` (SSE) ·
`GET /api/models`, `POST /api/models/refresh` · `POST /api/rewrite` · `POST /api/phonetics/analyze` ·
`GET /api/phonetics/rhyme` · `POST /api/vault/documents|search`, `DELETE /api/vault/documents/{source}`,
`GET /api/vault/graph` · `POST /api/cnn/image|audio` · `POST /api/export/midi` · `WS /ws/rooms/{room}` ·
`POST /api/transcribe` · `POST /api/song/insights` · `POST /api/song/translate` ·
`POST /api/art` and `GET /api/usage`, `POST /api/voice`, `POST /api/human` (Cloudflare only)

The Worker serves a subset: no `/metrics`, phonetics routes, model refresh, vault graph or audio CNN.

## Training the CNNs
```bash
cd cnn_worker
python train.py image labels.csv weights/visual.pt      # CSV: path,valence,arousal
python train.py audio labels.csv weights/audio.pt
```
Use data you are licensed to use. Training covers valence/arousal only: image aesthetic tags and the audio
`cnn_energy` head stay untrained until you add labels for them. Audio tempo is estimated only by the fallback.

## Security and deployment
- Set `APP_ENV=production` and a long `STUDIO_TOKEN`; the API refuses to start in production without one.
- Ports bind to 127.0.0.1. Put a TLS reverse proxy (Caddy, Nginx) in front, cap request body size there,
  set `CORS_ORIGINS` and `NEXT_PUBLIC_API_URL`, then rebuild the frontend.
- Behind a proxy, add `--proxy-headers --forwarded-allow-ips=<proxy ip>` to uvicorn so rate limits see real clients.
- One shared token means one shared vault: this is a single-user or trusted-team app, with no accounts.
- Static frontend export: `STATIC_EXPORT=1 npm run build` produces `frontend/out/`; host the backend separately.
- The prompt-injection and copying filters are pattern based and can be bypassed.

## Where this differs from the full specification
- Retrieval uses SQLite with hashed vectors and a coverage reranker, not Qdrant/Chroma or a cross-encoder.
- Semantic cache is in-process (line rewrites only), not Redis. There is no separate prompt-compression step.
- Streaming is per agent step and metrics, not per token.
- State uses Zustand only (no TanStack Query). Panels reflow responsively but are not dockable.
- Co-writing is last-write-wins, not a CRDT.
- PDF export uses the browser's print dialog; the vault accepts .txt, .md and .json, not PDF.
- Rhyme highlighting covers end rhymes; internal rhymes and per-line stress display are not in the UI.
- Transliteration exists in the backend (`/api/phonetics/analyze`) but has no side-by-side UI yet.
- Audio is analysed in the browser (Song Lab). The Docker audio CNN (`/api/cnn/audio`) still works as an API
  but the interface no longer calls it.
- The Cloudflare version has no theme graph and no Grad-CAM, and revises drafts at most once.
- Lyrics come from speech recognition of the mixed track; there is no vocal separation step.
- Live camera capture is not included.
- The background video is a third-party Mux stream; confirm you may use it, or replace the URL in `Hero.tsx`.
