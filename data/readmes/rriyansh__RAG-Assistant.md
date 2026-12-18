# Reso Agent: PDF Question Answering With Citations

<img src="docs/brand/project-icon.svg" width="88" height="88" alt="Reso Agent project icon">


Reso Agent is a retrieval-augmented generation (RAG) workspace for asking questions about PDFs and opening the source page behind an answer. It pairs a Next.js interface with a Python FastAPI backend, Chroma search, optional local Ollama embeddings, and separately configured chat and tool-enabled modes.

More developer tools by [Reyansh Dixit](https://github.com/rriyansh).

## Download & Installation

Choose a build from [GitHub Releases](https://github.com/rriyansh/RAG-Assistant/releases/latest). The desktop app includes Python and the local API. Configure your own model provider or local Ollama separately.

| Platform | Installer | Archive |
| --- | --- | --- |
| Mac · Apple Silicon (M1/M2/M3/M4 or later) | [DMG](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-mac-arm64.dmg) | [ZIP](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-mac-arm64.zip) |
| Mac · Intel (64-bit) | [DMG](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-mac-intel-x64.dmg) | [ZIP](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-mac-intel-x64.zip) |
| Windows · x64 | [Setup](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-win-x64-setup.exe) | [Portable ZIP](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-win-x64-portable.zip) |
| Windows 11 · ARM64 | [Setup](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-win-arm64-setup.exe) | [Portable ZIP](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/ResoAgent-win-arm64-portable.zip) |

**macOS first launch** (Big Sur 11 deployment target, use the latest available Safari update)

1. Verify the download against [SHA256SUMS](https://github.com/rriyansh/RAG-Assistant/releases/latest/download/SHA256SUMS). Open the DMG or extract the ZIP and drag **Reso Agent** to Applications.
2. Right-click **Reso Agent** and choose **Open**. These builds lack Apple notarization. If blocked, use **System Settings → Privacy & Security → Open Anyway** only if you trust the build. On Big Sur use **System Preferences → Security & Privacy → General**.

**Windows** — Run Setup or extract the entire ZIP and open **ResoAgent.exe**. Windows may warn about the unsigned publisher. ARM64 uses a native window and Windows 11 x64 emulation for the bundled Python service. Both formats store user data outside the installation directory.

**Maintainers** — Push a new semantic version tag such as `v2.1.1` or bump `desktop/VERSION` on main. The desktop workflow packages all four targets, tests the bundled service and checks the uploaded files before publishing.

![Reso Agent preview with the workspace logo on a soft black and lavender gradient](frontend/public/reso-preview.jpg)

Reso Agent pairs a Next.js chat workspace with a Python API. Use **Chat** to talk to your chosen model, or switch to **Agent** when a task needs a tool. For example, you can ask for a summary of an indexed PDF, open the cited page to check the answer, then ask the agent to prepare a GitHub change.

## Retrieval workflow

![Reso Agent architecture: PDF input, Chroma index, retrieved evidence, and source-linked chat](docs/architecture.svg)

The diagram is an architecture illustration. The image above is the project's branding artwork; the [portfolio case study](https://iamreyansh.online/projects/resoagent) offers a project walkthrough.

```mermaid
flowchart LR
  A["PDF text and page metadata"] --> B["Chunk and embed"]
  B --> C["Chroma index"]
  Q["Document question"] --> D["Retrieve relevant chunks"]
  C --> D
  D --> E["Configured answer model"]
  E --> F["Answer and source references in Next.js"]
```

1. **Prepare:** index a small PDF you can share with your configured model providers. Keep page metadata so you can verify retrieval afterwards.
2. **Ask:** use a question whose answer is known and check the returned references against the original pages.
3. **Verify:** test a question the sample does not cover. Treat the reply as unverified if the cited excerpts do not answer it. If you use a hosted provider, check its data handling before indexing documents or sending excerpts.

[CI workflow](.github/workflows/ci.yml) runs backend tests and checks the frontend build. The project walkthrough is not evidence that a hosted model or company deployment is configured for your instance.

## First-run check: follow one answer back to its source

Before indexing a real document collection, try one short text-based PDF that contains an easy-to-find sentence. Ask for that sentence in the document workspace, then open its citation and compare the answer to the original page. Next, ask a question the PDF does not answer. Treat a missing citation or an answer unsupported by the PDF as a failed check, not as permission to act on it.

Keep the startup and model checks separate. The [local launcher](scripts/run-local.sh) waits for the API at `http://127.0.0.1:8000/health` and the frontend at `http://127.0.0.1:3000/`; that confirms both processes respond, not that a model is connected or citations work. If the launcher reports a busy port, stop the process already using it before retrying. If the UI opens but answering fails, check the selected model connection and the document's indexed state.

## What can you use Reso Agent for?

- **Ask questions across multiple PDFs with source citations.** Index policy manuals, documentation or reference material. Ask a natural-language question and check the cited page before relying on the answer.
- **Set up a RAG workspace for a team.** The separate company-mode deployment checks workspace membership before looking up shared source material. See the [company RAG setup guide](docs/company-mode.md); the personal/demo API is not for company documents.
- **Run document embeddings locally with Ollama.** With the Ollama embedding provider configured, indexing and retrieval use the same local embedding model. The separate chat provider can still be hosted, so local embeddings alone do not make every model request local.
- **Connect MCP tools to a chat workspace.** Configure remote MCP servers under Settings to discover tools in Agent mode. Tool execution remains subject to Reso’s consent step.

Looking for **how to search your PDFs and cite a page**? Start with [document ingestion and example questions](#ask-questions-about-your-documents).

## Quickstart & Run Commands

```bash
git clone https://github.com/rriyansh/RAG-Assistant.git && cd RAG-Assistant
[ -f .env ] || cp .env.example .env
# Keep provider credentials unset to smoke-test the UI and API without model calls.
docker compose up --build api frontend
```

Requires Docker Engine/Desktop with Compose. Open [http://localhost:3000](http://localhost:3000), which matches the default browser origin allowed by Compose. In a second terminal, run:

```bash
curl --fail --silent --show-error http://127.0.0.1:8000/health
```

The API health check does not call a model. Run `docker compose ps` to check the API before trying a provider. If you changed `PORT`, use that port in the health URL. Stop the attached stack with Ctrl+C. For native development (Python 3.11 and Node.js 22), see [Run locally](#run-locally), which includes a one-command loopback-only launcher. Provider credentials or local Ollama models are required only for the corresponding inference features, not startup.

### Local Ollama + Supabase sign-in

Use Docker Desktop with Compose and install [Ollama](https://ollama.com/download) on the same computer. Start the Ollama app (or run `ollama serve` in a separate terminal), then run:

```bash
ollama pull llama3.2
ollama pull nomic-embed-text
git clone https://github.com/rriyansh/RAG-Assistant.git
cd RAG-Assistant
[ -f .env ] || cp .env.example .env
```

Set these lines in the root `.env` (replace the Supabase placeholders, or leave both blank to continue anonymously):

```dotenv
LLM_PROVIDER=ollama
OLLAMA_BASE_URL=http://host.docker.internal:11434/v1
OLLAMA_MODEL=llama3.2
EMBEDDING_PROVIDER=ollama
EMBEDDING_MODEL_OLLAMA=nomic-embed-text
NEXT_PUBLIC_SUPABASE_URL=https://<project-ref>.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<publishable-or-legacy-anon-key>
```

In Supabase, set the Site URL to `http://localhost:3000` and add `http://localhost:3000/auth/callback/` to Redirect URLs. Enable at least one provider under Authentication → Providers and register its Supabase callback with that provider. Keep OAuth client secrets in Supabase; never put a secret or service-role key in a `NEXT_PUBLIC_*` setting. See [Google and GitHub OAuth setup](#google-login-optional) below.

After this one-time setup, one command starts both the API and the web UI:

```bash
docker compose up --build api frontend
```

Open `http://localhost:3000` exactly (OAuth treats `127.0.0.1` as a different origin). In another terminal, run `curl --fail --silent --show-error http://localhost:8000/health` to check the API without calling a model. Finish onboarding and send a Chat message to test Ollama; use a model documented to support tool calling before testing Agent mode. Supabase handles optional web sign-in; it does not run models or enable Company mode. When changing a `NEXT_PUBLIC_*` setting, rebuild the frontend with the same Compose command.

The Docker address above is correct for an Ollama process on a Docker Desktop host. If running the API natively instead, use `http://localhost:11434/v1`. On native Linux Docker, host Ollama must listen on an address reachable from the Docker bridge; don't expose it publicly. If the UI loads but inference fails, verify that Ollama is running and both models appear in `ollama list`. Keep this local-mode stack on your trusted computer; browser OAuth does not secure the local API for public access.

## Run locally

Use Python 3.11 and Node.js 22, matching the main CI workflow. From a terminal on macOS or Linux:

```bash
git clone https://github.com/rriyansh/RAG-Assistant.git
cd RAG-Assistant
[ -f .env ] || cp .env.example .env
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
npm --prefix frontend ci
```

On Windows, create the environment with `py -3.11 -m venv .venv` and activate it in PowerShell with `.\.venv\Scripts\Activate.ps1`.

The example environment selects Groq. For hosted NVIDIA chat, set both `LLM_PROVIDER=nvidia` and `NVIDIA_API_KEY` in the root `.env`. For Kilo Gateway, set `LLM_PROVIDER=kilo` and `KILO_API_KEY`, or select **Kilo Gateway** under **Settings → API Keys** for Chat or Agent mode. The default Kilo model uses its free tier; live availability and rate limits are controlled by Kilo.

Remote MCP servers can be connected from **Settings → Connectors & Tools → MCP servers**. Discovered MCP tools are registered for Agent mode and continue to use Reso's explicit consent step before execution.

Start the API and frontend together on macOS or Linux, from the repository root:

```bash
./scripts/run-local.sh
```

Wait until it prints the workspace link. Both services listen on loopback only; this
command never starts a tunnel or publishes a backend URL. It uses ports **8000**
and **3000**, and Ctrl+C stops both services. If this browser has a saved
remote backend, set **Settings → Backend Connection** to
`http://127.0.0.1:8000` before testing locally. The mobile/tunnel workflow is
separate; see the [mobile deployment guide](docs/mobile-deployment.md).

On Windows, use separate terminals: start `python -m uvicorn src.api.main:app
--host 127.0.0.1 --port 8000` in the activated virtual environment, then run
`npm --prefix frontend run dev -- --hostname 127.0.0.1` from the repo root.

Open the [workspace](http://localhost:3000) and complete onboarding. Loading the UI does not prove model access: configure and verify a provider before sending a message. If the frontend cannot connect, first check [API health](http://localhost:8000/health), then confirm the backend address under **Settings → Backend Connection**. The [interactive API docs](http://localhost:8000/docs) describe the API routes.

In a populated chat, focus the conversation with Tab to scroll older messages using the keyboard. **Latest** jumps back to the newest messages and keeps focus in the transcript.

**Docker alternative.** After configuring `.env`, run `docker compose up --build api frontend`. The web app uses port 3000 and the API uses port 8000. Compose mounts the host's `data/` directory into the API container so its files survive container replacement.

## Connect your model

In **Settings → API Keys**, select **Chat** or **Agent**, choose your provider,
paste its key, and use **Verify & Activate**. A successful test runs a small
request against the selected model before making it active for that mode.
The key is stored by the backend, not the Workshop. Connect both modes if you
want different providers for Chat and Agent.

If verification fails, check the provider message: an invalid key, unavailable
model, provider rate limit, and an unreachable Reso backend require different
fixes. Run the web app and API from the same revision, confirm backend health at
`/health`, and select the correct backend under **Backend Connection**. Do not
paste keys into Chat or send them to anyone for troubleshooting.

## Private Workshop

Open **Workshop** for an editable design prototype. Make a sketch, adjust the
fonts, colours, and layout, and export the source and project files. Drafts stay
in this tab unless you export them. [Workshop and privacy guide](docs/private-workshop.md).

## Company RAG workspace

Deploy a dedicated company API and open **Company workspace** to sign in, create
a workspace, add documents, manage team access, and ask questions with sources.
For production configuration and the boundaries of this implementation, see the
[company deployment guide](docs/company-mode.md). The personal/demo API is not
for company data.

## Working with Reso

| Task | Where to go | What happens |
| --- | --- | --- |
| Choose an identity | Onboarding or Settings → Profile | Pick a user portrait, name your assistant, and choose an agent mascot or upload an image. |
| Set up a model | Settings → API Keys and Model | Configure Chat and Agent separately. Recognizable key prefixes select a provider automatically, and you can select a provider yourself. |
| Connect an app | Settings → Connectors | Search the directory and choose **Connect**. Connected services appear first with controls to disconnect or use them in Agent mode. |
| Review agent work | Agent conversation | Follow tool activity, inspect proposed GitHub changes, and respond to approval prompts for actions that require consent. |
| Keep a response | Actions under an assistant message | Copy text, export a response, or download code extracted from fenced code blocks. |

The connector directory includes **35 entries across five categories**, including two built-in knowledge tools. Each entry describes the operations it exposes. For example, Vercel lists recent deployments, Linear reads assigned issues, and GitHub supports repository search, file reads, issues, and commits. A provider key enables model inference. Each external connector uses separate credentials for its service.

## Ask questions about your documents

1. Put your PDFs in `data/pdfs/`. You can also list source URLs in `data/urls.txt`.
2. Choose an embedding provider in `.env`. The default is Ollama with `nomic-embed-text`. With Ollama running locally, download the model using `ollama pull nomic-embed-text`. Alternatively, set `EMBEDDING_PROVIDER=openai` and supply `OPENAI_API_KEY`.
3. From the activated Python environment, run `python scripts/ingest.py`. The script reads the sources, splits their text into overlapping chunks, computes embeddings, and rebuilds the configured Chroma collection. Keep all sources you want indexed in the input set before rerunning it.
4. In Agent mode, try **“Search my PDFs for the cancellation policy and cite the relevant pages.”** Use the document names and page references to check the result.

Use the same embedding provider and model for indexing and retrieval. If the API runs in Docker and Ollama runs on the host, set `OLLAMA_BASE_URL` to an address reachable **from the container**.

### Read citations from the streaming API

`POST /ask/stream` responds with newline-delimited JSON (`application/x-ndjson`). Each `token` event carries answer text; the `done` event carries `citations` and `source_type`. A retrieved PDF citation is an object: `doc_name` is the filename, `page_number` is the page, `text` is the matched excerpt, and `chunk_id` and `score` identify and rank that passage. Use the document and page fields to link to the source instead of parsing the generated prose. Treat `done` as the end of the answer; a proxy can leave the connection open after the event. A disconnect before `done` or an `error` event is not a completed answer.

## Technology stack

![Next.js](https://img.shields.io/badge/Next.js-141417?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232a?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-0f172a?logo=tailwindcss&logoColor=38BDF8)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-007E70?logo=fastapi&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-086DD7?logo=docker&logoColor=white)

| Layer | Implementation |
| --- | --- |
| Web workspace | Next.js App Router, React, TypeScript, Tailwind CSS, and Lucide icons |
| HTTP API | Python, FastAPI, Pydantic, and Uvicorn |
| Document search | pypdf extraction, configurable chunking, OpenAI or Ollama embeddings, and persistent Chroma storage |
| Agent tools | Python tool registry, service-specific connector handlers, and GitHub change review |
| Model access | Hosted NVIDIA, user-configured providers, Ollama, and custom OpenAI-compatible endpoints |
| Deployment | Separate API and frontend containers, with shared application data persisted on the backend |

## Capacitor mobile builds

The mobile app wraps the static frontend and needs a trusted, reachable HTTPS
FastAPI backend. Enter it in **Settings → Backend Connection**.

The **Verify mobile builds** workflow builds an Android debug APK and an iOS
Simulator app as Actions artifacts. It does not publish to a store or sign a
physical iPhone build. See the [mobile build and installation guide](docs/mobile-deployment.md)
for backend setup, local builds, and Apple signing.

## Configuration and source guide

| Setting | Where to set it | Purpose |
| --- | --- | --- |
| `LLM_PROVIDER`, `NVIDIA_API_KEY`, `NVIDIA_MODEL` | Backend environment | Select the hosted inference provider and model. Keep the operator's key server-side. |
| `EMBEDDING_PROVIDER`, `CHROMA_PERSIST_DIR` | Backend and ingestion environment | Choose the embedding service and local index location. |
| `RAG_BACKEND_URL` | Frontend server environment | Point Next.js API requests at the FastAPI service when deploying separately. |
| `SITE_URL` | Frontend server environment | Set the public origin used in sharing metadata, robots.txt, and sitemap.xml when a canonical deployment URL is needed. |
| `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Frontend build environment | Enable Supabase Auth / Google Login. Leave blank to keep anonymous/local mode. |
| `CAPGO_TOKEN` | GitHub Actions secret only | Publish Capgo OTA bundles. OTA is gracefully skipped when unset. |

See the [configuration template](.env.example) for model, retrieval, and chunking settings. The [web workspace](frontend/), [API routes](src/api/), [agent tools](src/agent/), and [ingestion script](scripts/ingest.py) are the main entry points for development. Run `npm --prefix frontend run build` to check the production frontend build.

## Authentication & onboarding flow

Reso Agent works without an account. On first launch the onboarding modal asks for a name, default workspace mode (Chat or Agent), and an optional LLM provider key. Users can skip the key and still use the configured hosted provider (for example the operator's NVIDIA NIM tier).

### Google Login (optional)
When `NEXT_PUBLIC_SUPABASE_URL` and `NEXT_PUBLIC_SUPABASE_ANON_KEY` are set, a **Sign in with Google** button appears as an early onboarding step. Signing in:
- Creates a Supabase session in the browser. This web callback does not implement the native Capacitor OAuth return flow.
- Links the local profile to the authenticated user id (`supabaseUserId`) without replacing the name/mode/provider setup.
- Keeps anonymous/local mode fully available for users who skip auth.

### GitHub Login (optional)
When the same Supabase variables are set, a **Sign in with GitHub** button also appears alongside Google. It works identically, authenticating through GitHub via Supabase OAuth.

To enable either (or both):
1. Create a Supabase project and set `NEXT_PUBLIC_SUPABASE_URL` to its URL and `NEXT_PUBLIC_SUPABASE_ANON_KEY` to its publishable (or legacy anon) key in the frontend build environment. Use the root ignored `.env` for Docker Compose. Never use a secret or service-role key.
2. In the OAuth provider console, register the **Supabase callback** shown under Authentication → Providers, typically `https://<project-ref>.supabase.co/auth/v1/callback`. Enable the provider in Supabase and enter its OAuth client ID and secret there, not in this application's environment.
3. In Supabase Authentication → URL Configuration, set the Site URL to your frontend origin. Add the exact **app callback** (e.g. `https://your-app.com/auth/callback/`) to Redirect URLs. For local development, also add `http://localhost:3000/auth/callback/` if needed. Company email confirmation separately uses `/company/`; see [company mode](docs/company-mode.md).
4. Rebuild/redeploy the frontend so the values are embedded in the static bundle.

### Logout
Settings → Account & Security → **Sign out** clears the Supabase session, removes local conversation history, resets the profile, and re-opens onboarding so the user can sign in again or continue anonymously. No keys or tokens are stored in the client bundle or git.

## Production and authentication setup

### Build and deploy
- Frontend: Next.js static export (`output: "export"`) to `frontend/out`. Host on Vercel, Cloudflare Pages/Workers, or any static host.
- Backend: FastAPI (`src.api.main:app`) behind Uvicorn, on port `PORT` (default `8000`). Persists Chroma indexes and settings under `CHROMA_PERSIST_DIR` (`data/`).
- Mobile: Capacitor wraps the static web bundle for Android/iOS.

### Secrets never committed
Provider API keys (`OPENAI_API_KEY`, `GROQ_API_KEY`, `NVIDIA_API_KEY`, etc.) and `GH_GIST_TOKEN` must be set as runtime environment variables or GitHub/CI secrets. `.env` is ignored by git; only `.env.example` (placeholders only) is committed.

## Contributing and verification

From the repository root, run the core checks used by [CI](.github/workflows/ci.yml):

```sh
python -m pip install -r requirements-dev.txt
python -m pytest tests/
python -m ruff check src tests scripts
npm --prefix frontend ci
npm --prefix frontend run lint
npm --prefix frontend run build
```

CI also type-checks selected backend entry points and builds the API container. The [mobile build workflow](.github/workflows/build-mobile.yml) and [company rollout checks](.github/workflows/studio-rollout.yml) are separate. None of these checks verifies your live providers, mobile signing, or a company deployment.

## License

Released under the [MIT License](LICENSE).

## Atmospheric workspace and mobile builds

Run these commands from the repository root. Use Node 22 and npm. The Android command requires JDK 21, Android SDK platform 35 and build tools 35.0.0. The iOS command requires macOS, Xcode with the iOS Simulator and CocoaPods.

- Android debug APK: `bash frontend/scripts/native.sh android`. Output is `frontend/android/app/build/outputs/apk/debug/app-debug.apk`.
- iOS simulator: `bash frontend/scripts/native.sh ios`. Output is `frontend/ios-simulator-build/Build/Products/Debug-iphonesimulator/App.app`. For a device IPA, open `frontend/ios/App/App.xcworkspace`, select your signing team and device destination, then Archive and Distribute App.

Set `NEXT_PUBLIC_RAG_API_URL` in the shell before building or in GitHub Actions repository variables. Use the public HTTPS FastAPI base URL without /api or credentials. For local mobile testing use Tailscale Serve over HTTPS to forward to port 8000. Without a bundled URL, select Settings → Backend Connection. The web development default is http://127.0.0.1:8000. Keep your web origin, https://localhost and capacitor://localhost in CORS_ALLOWED_ORIGINS. Redeploy FastAPI with the web client.

Chat processes up to ten documents per tab. The backend extracts text without saving files. Chat ranks passages by query terms locally and includes up to five in each model request. Remove documents from Explore workspaces to stop including them in new questions. New threads share Chat documents. Recent threads and excerpts are held in memory until reload. Agent keeps its separate tool approval flow.
