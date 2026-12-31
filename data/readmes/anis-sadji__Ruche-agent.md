<p align="center">
  <img src="./assets/ruche-agent-logo.png" alt="Ruche Agent" width="420" />
</p>

<p align="center">
  <strong>Autonomous, local-first multi-agent desktop assistant</strong><br />
  <a href="./README.md">English</a> · <a href="./README.fr.md">Français</a>
</p>

---

## About

**Ruche Agent** is an autonomous, local-first multi-agent desktop assistant designed for privacy and control. When used with a local AI model, **nothing leaves your PC**: no mandatory cloud, no telemetry, everything stays on your machine. The goal is to bring the capabilities of paid cloud agents directly to your desktop.

It works with:
- **Cloud APIs**: Anthropic (Claude), OpenAI, Google Gemini, Groq, DeepSeek, Mistral, OpenRouter, Together, xAI, Fireworks, Perplexity, Cerebras, Moonshot, MiniMax, GLM, NVIDIA, Qwen, or any OpenAI-compatible endpoint.
- **Local servers**: Ollama, LM Studio, vLLM, etc.
- **Embedded local AI**: `.gguf` models loaded straight into Node.js via `node-llama-cpp`, with no external server required.

> **This is just the beginning.** Everything you see here is the result of one month of work during my free time. The project will keep growing, and I am **open to collaborations** (fixes, improvements, tests, new agents, ideas) under the non-commercial license.

---

## Engine optimization and task loop

The orchestration engine is built to stay frugal on tokens and reliable even on compact models (such as Gemma 31B): plugging in a stronger model naturally gives even better results.

- **Compact tool declarations** for models without native tool-calling (~1,090 tokens instead of ~6,700 tokens for the same toolset).
- **On-demand loading**: instead of dumping 100+ tool schemas into every prompt, tool groups and MCP servers are only revealed when needed.
- **Local semantic filtering (top-K)** using `Xenova/bge-m3` (ONNX, multilingual FR/EN, 100% local) to inject only the relevant tools, skills, and memories.
- **Automatic context condensation** so long sessions stay responsive without hitting context limits.
- **To-do list driven execution loop**: for multi-step tasks, the agent maintains a live checklist via `update_todo_list` (pending, in progress, completed), works through each item one by one while verifying its actions, and shares that same checklist with its sub-agents so progress stays synchronized until the task is complete.

---

## Communicate by drawing (a first)

Alongside text, attached files, and optional voice dictation, Ruche Agent ships with a **built-in vector drawing pad right inside the chat composer**.

You can sketch ideas, circle elements, draw wireframes, or map out a workflow by hand using:
- Pencil, eraser, line, rectangle, ellipse, and arrow tools
- Color palette, adjustable stroke width, zoom, and pan
- Scalable SVG export attached directly to your message as an image

It's a first for a desktop agentic assistant: when words aren't enough, just draw what you want.

---

## The 16 specialized agents

Most agents run in the **background** inside their own isolated loop and send only the final result back to the main conversation.

### How the main agent picks and talks to the other agents

Each specialized agent has its own clear role. The main agent simply picks the one that matches your request (or chains several in order when a task spans multiple areas).

To delegate, it sends the instructions, the current task list, and the exact paths of any files already created or found. The sub-agent works in its own separate context and sends back only the final result to the main chat.

There are 16 agents today, and you can add many more without hurting performance: each new agent keeps its own tools isolated, so it never slows down or crowds the main agent.

### Tested in real usage

| Agent | Tool | What it does |
| --- | --- | --- |
| **Office** | `call_office_agent` | Read, create, edit, and format Excel (formulas, charts, conditional formatting, sheets), Word (`.docx`), PowerPoint (`.pptx`), and PDF files. *(Heavily tested on Excel, PDF, and document reading.)* |
| **Ruche Code** | `call_ruche_code_agent` | Read, write, and edit code, search (`glob`, `grep`), and run commands locally or inside a disposable read-only Docker sandbox. |
| **Desktop** | `call_desktop_agent` | Native Windows control: launch/close apps, list and inspect windows, click, type text, send hotkeys, and take screenshots. |
| **Emailing & Calendar** | `call_emailing_agent` | Read and send emails via Gmail and Outlook (OAuth2), create calendar events, generate `.ics` files, and find shared meeting times. |
| **Visuals** | `call_visuals_agent` | Local PNG chart (`create_chart`) and icon infographic (`create_infographic`) generation with no paid image API. |

Core tools (`list_directory`, `read_file`, `write_file`, `execute_command`, `open_application`, `take_screenshot`, `web_search`, `search_images`, `update_todo_list`, `ask_clarifying_question`, and dynamic MCP loading for Excel and Filesystem) were also tested in real usage.

### Implemented but not yet thoroughly tested

These 11 agents are implemented in the codebase but have not been extensively tested in real-world scenarios yet:

| Agent | Tool | What it does |
| --- | --- | --- |
| **Web (Browser)** | `call_web_agent` | Automated Chromium browser control via Playwright in the background: clicks, forms, tabs, scrolling, JS execution, screenshots, PDF export. |
| **Scraping** | `call_scraping_agent` | Web extraction in **invisible / headless mode** (no visible browser window on screen): single page, URL batches, structured extraction, deep crawl, screenshots, and PDF export. |
| **Deep Research** | `call_deep_research_agent` | Multi-source web research with full page reading and synthesis. |
| **Database** | `call_database_agent` | Real SQL connections to SQLite, PostgreSQL, MySQL, and SQL Server (simultaneous multi-connections and schema exploration). |
| **File Analysis** | `call_file_analysis_agent` | Statistics, aggregations, and filtering on CSV, Excel, JSON, SQLite, XML, HTML, SAS, and Stata files. |
| **File Organizer** | `call_file_organizer_agent` | Local folder scanning and automated sorting. |
| **Knowledge Base (RAG)** | `call_knowledge_base_agent` | Local indexing and semantic search across your own folders and documents. |
| **Security** | `call_security_agent` | Local static code audit, secret detection, and vulnerable dependency scanning. |
| **SEO** | `call_seo_agent` | On-page SEO audit, technical checks, AI visibility checks, and page comparisons. |
| **Pricing** | `call_pricing_agent` | Product lookup, single or bulk price comparison, deal finding, and price history tracking. |
| **Social / Messaging** | `call_social_agent` | Login, read, and send messages on Telegram and Discord. |

---

## Installation: light vs full (~5 GB)

**Requirements**: Node.js 20+ (22+ or 24+ recommended) and Git.  
The full setup with embedded local AI, embeddings, Whisper voice dictation, and Chromium uses **around 5 GB** on disk. Two options are provided depending on what you need.

### Option 1: Light install (recommended for cloud APIs or Ollama / LM Studio)

Skips the heavy embedded AI packages (`node-llama-cpp`, `@xenova/transformers`, `@huggingface/transformers`). Installs quickly and falls back gracefully without errors when local embeddings aren't present.

- **Windows (double-click)**: `install-light.bat`
- **PowerShell**:
  ```powershell
  cd backend-node; npm run install:light; cd ..\frontend-svelte; npm install; cd ..
  ```
- **Bash (macOS / Linux)**:
  ```bash
  (cd backend-node && npm run install:light) && (cd frontend-svelte && npm install)
  ```

### Option 2: Full / global install (~5 GB)

Installs everything, including the embedded GGUF engine (`node-llama-cpp`), local embeddings (`@xenova/transformers`), local Whisper voice dictation (`@huggingface/transformers`), and Playwright Chromium.

- **Windows (double-click)**: `install-full.bat`
- **PowerShell**:
  ```powershell
  cd backend-node; npm install --include=optional; npx playwright install chromium; cd ..\frontend-svelte; npm install; cd ..
  ```
- **Bash (macOS / Linux)**:
  ```bash
  (cd backend-node && npm install --include=optional && npx playwright install chromium) && (cd frontend-svelte && npm install)
  ```

Notes for 100% local mode:
- **Local embeddings** (`Xenova/bge-m3`, ~560 MB): downloaded automatically into `backend-node/embedding/` on first startup in full mode.
- **GGUF LLM models**: not included in Git. Place your `.gguf` files in `backend-node/models/` and select the `local` provider in the UI, or use **Ollama**.
- **Optional security binaries** (for `call_security_agent`): `gitleaks`, `osv-scanner`, `bandit`, and `uv` / `uvx` can be placed on your `PATH` or inside `backend-node/vendor/`.

### Python packages (light and full install)

Some agents run Python scripts. They need Python 3, available as `python` on your `PATH`, plus the packages below. The install scripts do not add them, so install only the ones you use:

| For | Command |
|---|---|
| Office (Word, Excel, PowerPoint) | `pip install openpyxl python-docx docxtpl python-pptx formulas reportlab` |
| File analysis | `pip install pandas lxml openpyxl xlrd pyxlsb odfpy` |
| Scraping, SEO, pricing, deep research | `pip install crawl4ai beautifulsoup4`, then `crawl4ai-setup` (installs its browser) |
| OCR of scanned PDFs | `pip install pymupdf` |
| Social (Telegram) | `pip install telethon` |
| Desktop control (Windows only) | `pip install pywinauto` |

---

## Startup and detailed usage guide

### 1. Start the app

You have two ways to launch Ruche Agent, plus a development mode:

**Option A - One-click launcher (Windows)**

Double-click **`Démarrer Ruche Agent.bat`**. It automatically creates `.env` files if missing, starts the app, waits until it is ready, and opens your browser on `http://localhost:3010`. *(The first start, and the first one after an update, can take a few minutes: the interface is compiled then.)*

**Option B - Command line (Windows, macOS, Linux)**

```bash
cd backend-node
npm run app
```

Then open **`http://localhost:3010`** in your browser.

**For development (two terminals)**

To see your changes as you edit the code, run the backend and the interface separately:

```bash
# Terminal 1 - Backend (http://localhost:3010)
cd backend-node
npm run dev
```

```bash
# Terminal 2 - Frontend (http://localhost:3011)
cd frontend-svelte
npm run dev
```

Then open **`http://localhost:3011`** in your browser. *(First backend startup can take 1 to 2 minutes for TypeScript compilation.)*

### 2. Configure your AI model (Settings > LLM)

1. Open **Settings** in the sidebar and click **LLM**.
2. Create a profile by choosing a **provider**:
   - **Cloud API**: pick Anthropic, OpenAI, Gemini, Mistral, DeepSeek, Groq, OpenRouter, etc., enter the model name, and paste your API key. The base URL is pre-filled automatically.
   - **Ollama (local)**: select `ollama`, keep `http://localhost:11434`, and enter your local model name (check with `ollama list`).
   - **Embedded GGUF (100% offline)**: select `local` and enter the full path to your `.gguf` file (e.g. `C:\...\backend-node\models\model.gguf`).
3. The first profile created becomes active automatically. You can save multiple profiles and switch between them at any time from a conversation.

### 3. Choose conversation and orchestration modes

From the conversation toolbar:
- **Modes**:
  - **Auto**: the agent freely decides when to reply directly and when to invoke tools or sub-agents.
  - **Plan**: planning and reasoning only; no tool executes and no file is modified.
  - **Modification**: aimed at concrete file changes and actions.
- **Orchestration**:
  - **Single**: one execution loop (with delegation to sub-agents).
  - **Team**: two independent executions followed by a judge pass to pick the better response *(note: uses 2x the calls and runs side-effecting actions twice)*.

### 4. Interact with the agent

- **Text & files**: attach documents and images directly to your message.
- **Vector drawing**: click the draw icon in the composer to open the sketch canvas, draw (pencil, arrows, shapes, eraser, zoom), and attach your diagram straight to the message.
- **Voice dictation**: with the full install, click the microphone button to transcribe speech locally via Whisper.
- **Live progress**: on multi-step requests, the checklist (`update_todo_list`) updates in real time, and the agent can ask interactive clarifying questions when it needs input.
- **Automatic undo**: every file edit (plain text, Word, Excel, PowerPoint, ZIP) creates an automatic checkpoint. Simply ask to "undo" (`undo_last_change`) to roll back the last change.

### 5. App settings overview

- **Appearance**: toggle between **dark** and **light** mode (saved immediately and persisted across restarts) and pick a custom accent color.
- **Language**: 15 languages available (English default).
- **Memory**: view, edit, or delete facts remembered across conversations.
- **Skills**: enable/disable bundled skills or author your own.
- **MCP**: toggle catalog MCP servers or add custom stdio/SSE servers.
- **Secrets**: store API keys and environment variables (`$env:MY_KEY`) for tools and MCP servers without pasting them into chat. A command only receives the secrets it names or explicitly requests.
- **Verification / Confirmation**: turn on confirmation mode to approve sensitive actions before they run.

---

## Setting up Gmail and Outlook (OAuth2 and tokens)

To read mail, send emails, and manage calendar events via `call_emailing_agent`, the app uses **OAuth2** (you **never** give your email password).

First, create free OAuth2 app credentials and put them in **`backend-node/.env`** (copied from `backend-node/.env.example`) or inside **Settings > Secrets**:

```env
PORT=3010
DEFAULT_OLLAMA_BASE_URL=http://localhost:11434

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

MICROSOFT_CLIENT_ID=your_microsoft_client_id
MICROSOFT_CLIENT_SECRET=your_microsoft_client_secret
```

### Gmail / Google Calendar setup

1. Open [Google Cloud Console](https://console.cloud.google.com/) and create a new project.
2. Go to **APIs & Services > Library** and enable **Gmail API** and **Google Calendar API**.
3. Under **OAuth consent screen**:
   - Choose **External**, fill in the required fields (app name, your email).
   - While in **Testing** mode, add your own Gmail address under **Test users**.
4. Under **Credentials > Create credentials > OAuth client ID**:
   - Application type: **Web application**.
   - **Authorized redirect URIs**: add exactly:
     ```text
     http://localhost:3010/api/auth/google/callback
     ```
5. Copy the **Client ID** and **Client Secret** into `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` (restart the backend after editing `.env`).

**Scopes requested automatically**:
- `https://mail.google.com/` (IMAP & SMTP access via OAuth2)
- `https://www.googleapis.com/auth/calendar.events` (creating calendar events)
- `https://www.googleapis.com/auth/calendar.freebusy` (availability lookups only)
- `https://www.googleapis.com/auth/userinfo.email` (detecting your email address)

### Outlook / Microsoft 365 setup

1. Open [Microsoft Entra / Azure](https://entra.microsoft.com/) (or [Azure Portal](https://portal.azure.com/)).
2. Go to **App registrations > New registration**.
   - Name: e.g. `Ruche Agent`.
   - Supported account types: **Accounts in any organizational directory and personal Microsoft accounts** (work/school + personal Outlook/Hotmail).
   - **Redirect URI**: platform **Web**, exact URL:
     ```text
     http://localhost:3010/api/auth/microsoft/callback
     ```
3. Copy the **Application (client) ID** into `MICROSOFT_CLIENT_ID`.
4. Under **Certificates & secrets > New client secret**, create a secret and copy its **Value** (not its ID) into `MICROSOFT_CLIENT_SECRET`.
5. Under **API permissions > Add a permission**, add these **delegated** permissions:
   - `SMTP.Send` (Outlook / Exchange Online: `https://outlook.office.com/SMTP.Send`)
   - `IMAP.AccessAsUser.All` (Outlook / Exchange Online)
   - `Mail.Read` (Microsoft Graph, used for reading Outlook emails)
   - `Calendars.ReadWrite` (Microsoft Graph, for events and free/busy scheduling)
   - `offline_access`, `openid`, `profile`, `email`

### How the sending and reading tokens are obtained

Once your credentials are configured and the backend is running:
1. Ask the agent to read/send an email, or open the login URL in your browser:
   - Gmail: `http://localhost:3010/api/auth/google/login`
   - Outlook: `http://localhost:3010/api/auth/microsoft/login`
2. Sign in on the official Google or Microsoft consent window and approve the permissions.
3. The backend automatically retrieves and stores these tokens locally in your SQLite `secrets` table:
   - **Google**: `GOOGLE_OAUTH_TOKEN`, `GOOGLE_REFRESH_TOKEN`, `GOOGLE_EMAIL_USER`
   - **Microsoft**: `MICROSOFT_OAUTH_TOKEN` (SMTP), `MICROSOFT_REFRESH_TOKEN`, `MICROSOFT_TOKEN_EXPIRES_AT`, `MICROSOFT_GRAPH_ACCESS_TOKEN` (mail reading & calendar), `MICROSOFT_GRAPH_TOKEN_EXPIRES_AT`, `MICROSOFT_EMAIL_USER`
4. Tokens are **refreshed automatically** before expiring. If revoked, the agent will prompt you to reconnect.

> **Note**: Outlook sending uses SMTP OAuth2 (`smtp-mail.outlook.com:587`) while Outlook reading uses **Microsoft Graph** (avoiding long-standing Exchange IMAP issues). Gmail uses IMAP/SMTP OAuth2 (`imap.gmail.com:993` / `smtp.gmail.com:465`).

---

## Privacy and security

- **100% local storage**: the SQLite database (conversations, settings, memory, and secrets) lives solely on your computer in `~/.ruche-agent/app.db`. Secrets and API keys are encrypted (AES-256-GCM); the key, `secrets.key`, is protected by your Windows session (DPAPI), or by file permissions on macOS/Linux. Keep both files together if you back them up.
- **Offline mode**: with Ollama or an embedded `.gguf` model, no inference traffic ever leaves your PC.
- **Built-in guardrails**: automatic undo checkpoints before edits (`undo_last_change`), optional read-only Docker sandbox for risky commands, `GET /api/secrets` and `GET /api/settings/profiles` never return stored secret values (metadata only), runtime secret redaction in emitted events (`secret-scrub.ts`), least-privilege MCP secret injection (`buildEnvForServer`), local-only API/WebSocket binding (`network-guard.ts`), automated security unit tests (`npm test` in `backend-node` + GitHub Actions CI), and an optional global confirmation mode in Settings.
- **Prompt-injection defense (`prompt-injection.ts`)**: external content returned by documents, emails, web pages, scraping, messaging, search, and MCP tools has invisible/spoofed characters stripped (zero-width, bidi overrides, Unicode tags, fake role delimiters) and is isolated inside `<UNTRUSTED_DATA>` blocks before reaching the model. Heuristic pattern detection (English and French) flags suspicious instructions and automatically escalates high-impact actions (shell commands, file writes, outbound emails/messages, desktop control, DB queries, MCP calls, secret changes) to manual user confirmation, even when global confirmation mode is off. *(Defense-in-depth layer: heuristic detection lowers risk but cannot guarantee blocking every novel phrasing.)*

---

## Repository layout

```text
├── assets/                   # Colored Ruche Agent logo (README)
├── backend-node/             # Node.js / TypeScript / Express / SQLite backend
│   ├── agent/                # Orchestration engine, condensation, MCP, local LLM, embeddings
│   │   └── subagents/        # The 16 specialized sub-agents
│   ├── auth/                 # OAuth2 flows (Google / Microsoft)
│   ├── conversations/        # Conversation manager & WebSocket
│   ├── mcp/                  # MCP catalog & client
│   ├── memory/               # Persistent local memory
│   ├── secrets/              # Local secrets vault
│   ├── settings/             # Persistent settings (theme, language, LLM profiles)
│   ├── skills/               # User skills routes
│   └── voice/                # Local voice dictation (optional Whisper)
├── frontend-svelte/          # Svelte 5 + Tailwind CSS + i18n (15 languages)
├── skills/                   # Bundled skills (knowledge & best practices)
├── install-light.bat         # Light install (API / Ollama)
├── install-full.bat          # Full install (~5 GB, local AI + Playwright)
└── Démarrer Ruche Agent.bat  # Windows launcher
```

---

## Credits and acknowledgements

This project builds on many open-source tools, models, and inspirations:

- **Core inspirations and foundations**: [OpenHands](https://github.com/All-Hands-AI/OpenHands) (UI foundation, bundled skills, and translation files), [Hermes Agent](https://github.com/NousResearch/Hermes-Agent) (inspiration for context compression and persistent memory).
- **Frontend**: [Svelte 5](https://svelte.dev/), [SvelteKit](https://kit.svelte.dev/), [Tailwind CSS](https://tailwindcss.com/), [Vite](https://vitejs.dev/), `svelte-i18n`, `marked`, `DOMPurify`, [Mermaid](https://mermaid.js.org/).
- **Backend & data**: [Node.js](https://nodejs.org/), [TypeScript](https://www.typescriptlang.org/), [Express](https://expressjs.com/), `better-sqlite3`, `ws`, `axios`, `knex`, `pg`, `mysql2`, `mssql`, `dotenv`, `multer`, `open`.
- **Local AI & models**: [`node-llama-cpp`](https://github.com/withcatai/node-llama-cpp), [Transformers.js](https://huggingface.co/docs/transformers.js) (`@xenova/transformers` and `@huggingface/transformers`), `BAAI/bge-m3`, Whisper, Gemma (Google), [Ollama](https://ollama.com/).
- **Tool protocol**: [Model Context Protocol SDK](https://modelcontextprotocol.io/) (`@modelcontextprotocol/sdk`) and Astral's `uv` / `uvx`.
- **Office, documents, OCR & visuals**: `exceljs`, `docx`, `pdfkit`, `pdf-parse`, `officeparser`, `mammoth`, `vba-extractor`, `adm-zip`, `archiver`, `node-unrar-js`, [Tesseract.js](https://tesseract.projectnaptha.com/), `sharp`, `@resvg/resvg-js`, [Lucide](https://lucide.dev/) (`lucide-static`).
- **Web, scraping & automation**: [Playwright](https://playwright.dev/), `cheerio`, Crawl4AI.
- **Email & OAuth**: `googleapis`, `@azure/msal-node`, `nodemailer`, `imapflow`, `mailparser`.
- **Security**: `eslint`, `eslint-plugin-security`, [gitleaks](https://github.com/gitleaks/gitleaks), [osv-scanner](https://github.com/google/osv-scanner), [bandit](https://github.com/PyCQA/bandit).

---

## License

Released under the **PolyForm Noncommercial License 1.0.0** (see [`LICENSE`](./LICENSE)).

- Allowed: view, use, modify, fork, and share this project freely for **non-commercial purposes** (personal, learning, research, hobby).
- Prohibited: any **commercial use** without prior written permission.
- Third-party dependencies, some skills, and translation files remain under their original licenses (MIT, Apache-2.0, etc.).
