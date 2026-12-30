# Orcah Studio: Local Video Knowledge Base

**Orcah Studio** (formerly **Edit Mind**) is a local video knowledge base. It indexes your videos, including transcription, frame analysis, and multi-model embedding, then lets you search videos or individual scenes with natural language.

**Orcah Studio comes in two separate versions:**

- **Orcah Studio for macOS** is **production-ready**. It is a native Swift Mac app with DaVinci Resolve, Final Cut Pro, and Adobe Premiere Pro plugins. Get it at [orcah.app](https://orcah.app).
- **Orcah Studio Docker version** is **not production-ready yet**. It is free, open source, and self-hosted, and it is what this repository contains.

> **Development status (Docker version only):** The Docker version is in **active development**. Expect incomplete features and occasional bugs. Contributors are welcome to help it reach **v1.0**. The code, setup steps, and issues in this repository are about the Docker version, not the macOS app.
> 
The macOS app grew out of this open-source project. See the [full comparison of the Docker version and the macOS app](https://orcah.app/vs/docker-version).

### Support this project

Sales of the macOS app help fund the development of this open-source version and keep it alive. The Docker version stays free to use under its open-source license.

The best way to support the project is to share the macOS app, [orcah.app](https://orcah.app), with people who would benefit from it.


---

[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![ChromaDB](https://img.shields.io/badge/VectorDB-ChromaDB-purple.svg)](https://www.trychroma.com/)
[![Docker](https://img.shields.io/badge/Containerized-Docker-blue.svg)](https://www.docker.com/)
[![Featured on Syntax.fm](https://img.shields.io/badge/Featured%20on-Syntax.fm-f39c12.svg)](https://www.youtube.com/watch?v=9O0lQBEPL2U&t=2483s)

> **Note on the name:** Orcah Studio was previously called Edit Mind. The repository, package names, and some historical material still use the former name while the rename is rolled out.

## Sponsors of this project 

[![brycedev](https://img.shields.io/badge/Sponosor-brycedev-blue?logo=github)](https://github.com/brycedev)
[![alittlebitweird](https://img.shields.io/badge/Sponosor-alittlebitweird-blue?logo=github)](https://github.com/alittlebitweird)
[![mgerasolo](https://img.shields.io/badge/Sponosor-mgerasolo-blue?logo=github)](https://github.com/mgerasolo)

## Showcase Video

[![Orcah Studio Demo](https://img.youtube.com/vi/YrVaJ33qmtg/maxresdefault.jpg)](https://www.youtube.com/watch?v=YrVaJ33qmtg)<br>
*Click to watch a walkthrough of Orcah Studio's core features.*

---

## Why the Docker version?

- Search videos by spoken words, objects, faces, etc...
- Runs fully **locally**, respecting privacy.
- Works on **any computer or server with Docker installed**.
- Uses AI for rich metadata extraction and semantic search.

## Docker version features

*   **Video Indexing and Processing:** A background service watches for new video files and queues them for AI-powered analysis.
*   **AI-Powered Video Analysis:** Extracts metadata like face recognition, transcription, object & text detection, scene analysis, and more.
*   **Vector-Based Semantic Search:** Powerful natural language search capabilities on video content using ChromaDB.
---


### Core Technologies

| Area | Technology |
| :---------------- | :------------------------------------------------ |
| **Monorepo**      | [pnpm workspaces](https://pnpm.io/workspaces)   |
| **Containerization** | [Docker](https://www.docker.com/), [Docker Compose](https://docs.docker.com/compose/) |
| **Web Service**      | [React Router V7](https://reactrouter.com/), [TypeScript](https://www.typescriptlang.org/), [Vite](https://vitejs.dev/) |
| **Background Jobs Service** | [Node.js](https://nodejs.org/), [Express.js](https://expressjs.com/), [BullMQ](https://bullmq.io/) |
| **ML Sevice**       | [Python](https://www.python.org/), [PyAV](https://github.com/PyAV-Org/PyAV), [PyTorch](https://pytorch.org/), OpenAI Whisper, Google Gemini or Ollama (Used for NLP) |
| **Vector Database** | [ChromaDB](https://www.trychroma.com/)           |
| **Relational DB** | [PostgreSQL](https://www.postgresql.org/) (via [Prisma ORM](https://www.prisma.io/)) |

---

## Getting Started

The self-hosted Orcah Studio edition uses Docker Compose to run everything in containers.

### Prerequisites

*   [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed and running.
*   That's it! Everything else runs in containers.

### Quick install (recommended)

With Docker Desktop open, paste this command into Terminal (macOS/Linux) or Git Bash/WSL (Windows):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/IliasHad/orcah-studio/main/install.sh)
```

The installer asks where your videos are stored and whether to use local Ollama, Gemini, or skip AI setup for now. It creates the required configuration, then starts Orcah Studio. Your library remains on your computer; the installer only gives Docker access to the folder you choose.

Prefer to configure every setting by hand? Follow the manual setup steps below.

### 1. Project Setup
```bash
mkdir orcah-studio
cd orcah-studio
```

### 2. Configure Docker File Sharing

**Important:** Before proceeding, configure Docker to access your media folder.

**macOS/Windows:**
1. Open Docker Desktop
2. Go to **Settings** → **Resources** → **File Sharing**
3. Add the path where your videos are stored (e.g., `/Users/yourusername/Videos`)
4. Click **Apply & Restart**

**Linux:** File sharing is typically enabled by default.

### 3. Configure Environment Variables

The self-hosted edition uses a **two-file environment configuration**:

- **`.env`** - Your personal configuration (required)
- **`.env.system`** - System defaults (required)

#### Step 3.1: Create Your Personal Configuration

Copy the example file and customize it:

```bash
curl -L https://raw.githubusercontent.com/IliasHad/orcah-studio/refs/heads/main/.env.example -o .env
curl -L https://raw.githubusercontent.com/IliasHad/orcah-studio/refs/heads/main/.env.system.example -o .env.system
curl -L https://raw.githubusercontent.com/IliasHad/orcah-studio/refs/heads/main/docker-compose.yml -o docker-compose.yml
 ```

If you have NVIDIA GPU, use `docker-compose.cuda.yml` file instead

```bash
curl -L https://raw.githubusercontent.com/IliasHad/orcah-studio/refs/heads/main/docker-compose.cuda.yml -o docker-compose.yml
 ```

**Edit the `.env` file and configure these critical settings:**
```ini
# 1. SET YOUR VIDEO FOLDER PATH (REQUIRED)
# Must match the path you added to Docker File Sharing
HOST_MEDIA_PATH="/Users/yourusername/Videos"

# 2. CHOOSE AI MODEL (Pick one option)
# Option A: Use Ollama (more private, requires model download)
USE_OLLAMA_MODEL="true"
OLLAMA_HOST="http://172.17.0.1"
OLLAMA_PORT="11434"
OLLAMA_MODEL="qwen2.5:7b-instruct"

# Please make sure to run ollama server first using this command 

# OLLAMA_HOST=0.0.0.0:11434 ollama serve
# and pull the ollama model first 
# ollama pull qwen2.5:7b-instruct

# Option B: Use Gemini API (requires API key)
USE_GEMINI="true"
GEMINI_API_KEY="your-gemini-api-key-from-google-ai-studio"

# Option C: Skip AI setup for now (AI-powered features remain unavailable)
USE_OLLAMA_MODEL="false"
USE_GEMINI="false"

# 3. GENERATE SECURITY KEYS (REQUIRED)
# Generate with: openssl rand -base64 32
ENCRYPTION_KEY="your-random-32-char-base64-key"
# Generate with: openssl rand -hex 32
SESSION_SECRET="your-random-session-secret"
```

**Quick Key Generation:**
```bash
# Generate ENCRYPTION_KEY
openssl rand -base64 32

# Generate SESSION_SECRET
openssl rand -hex 32
```


### 4. Start the Services

Start all services with a single command:

```bash
docker compose up
```


### 5. Access the Applications

Once all services are running (look for "ready" messages in logs):

* **Web App:** [http://localhost:3745](http://localhost:3745)

If you're using Safari, use [http://127.0.0.1:3745](http://127.0.0.1:3745)

### 6. Add Your First Videos

1. Navigate to the web app at `http://localhost:3745`
2. Create an account
3. Navigate to the web app at `http://localhost:3745/app/settings`
4. Click **"Add Folder"**
3. Select a folder from your `HOST_MEDIA_PATH` location
4. Navigate to the folder details page and click on `Rescan`
4. The background job service will automatically start processing your videos and will start watching for new video file events 

### Special Thanks

A huge thank you to the `r/selfhosted` community on Reddit for their amazing support, valuable feedback, and encouragement.

Original discussion:
https://www.reddit.com/r/selfhosted/comments/1ogis3j/i_built_a_selfhosted_alternative_to_googles_video/


## Contributing

We welcome contributions of all kinds! Please read `CONTRIBUTING.md` for details on our code of conduct and the process for submitting pull requests.

## Development Setup

Follow the steps below if you want to extend the app functionality or fix bugs.

### 1. Clone the Repository
```bash
git clone https://github.com/IliasHad/orcah-studio
cd orcah-studio
```

### 2. Setup dev environment
```bash
cp .env.system.example docker/.env.system
cp .env.example docker/.env.dev
```

### 3. Start docker container in dev mode
```bash
pnpm install
cd docker 
docker-compose -f docker-compose.dev.yml up --build
```

## Community Presentations and Videos

[![Orcah Studio (formerly Edit Mind) at Syntax.fm](https://img.youtube.com/vi/9O0lQBEPL2U/maxresdefault.jpg)](https://www.youtube.com/watch?v=9O0lQBEPL2U&t=2483s)<br>
*Watch Orcah Studio, then known as Edit Mind, featured at Syntax.fm (starts at 41:21)*

---

[![Orcah Studio (formerly Edit Mind) at Twelve Labs](https://img.youtube.com/vi/k_aesDa3sFw/maxresdefault.jpg)](https://www.youtube.com/watch?v=k_aesDa3sFw&t=1272s)<br>

*Watch Orcah Studio, then known as Edit Mind, presented at Twelve Labs (starts at 21:12)*


---
## License

This project is licensed under the AGPL-3.0 License - see the `LICENSE.md` file for details.

### Common questions

**Is Orcah Studio production-ready?**

The macOS app is production-ready. The Docker version in this repository is still in active development and is not production-ready yet.

**Is Orcah Studio free and open source?**

The Docker version is free and open source under AGPL-3.0. The macOS app is a paid app: you pay once, with no subscription.
