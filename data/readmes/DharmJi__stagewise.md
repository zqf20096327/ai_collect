# Stagewise - AI Presentation Context Engine

Stagewise is a local web application for presentation-aware audience Q&A. It
extracts uploaded session material, builds a searchable knowledge base, answers
audience questions with source references, detects repeated confusion patterns,
and generates post-session assets from the actual stored session.

## Problems Stagewise Solves

Presenters, meetup hosts, and speakers frequently encounter friction with audience engagement, Q&A management, and post-session follow-up. Stagewise solves these challenges:

- **Unheard Audience Questions & Time Limits**: In traditional presentations, only a handful of attendees get to ask questions due to strict time constraints or hesitation to speak up publicly. Stagewise provides a frictionless, zero-install mobile web interface via QR code so everyone can submit questions in real time.
- **Generic AI Hallucinations vs. Grounded Answers**: Standard AI chatbots often hallucinate or give generic answers that contradict the speaker's specific talk. Stagewise parses the presenter's actual slides and materials (`.pptx`, `.pdf`, `.docx`, `.md`), strictly grounding every answer in the uploaded content and citing specific slide numbers or document sections.
- **Presenter Blind Spots in Real Time**: Speakers often have no immediate insight into which topics are causing confusion until it is too late. Stagewise analyzes question velocity, topic clusters, and knowledge gaps live, surfacing real-time copilot suggestions (e.g., recommend a demo, clarify a misconception).
- **Time-Consuming Post-Session Synthesis**: Compiling FAQs, writing attendee follow-up emails, creating executive summaries, and drafting social posts typically takes hours after an event. Stagewise automatically generates these post-session assets directly from the actual questions asked and slides referenced.
- **Venue Wi-Fi and Networking Headaches**: Venue networks often block device-to-device traffic or require complex setup. Stagewise integrates one-click trycloudflare tunneling directly into the dashboard, enabling instant external access without manual networking or port forwarding.

## Screenshots

### Presenter Command Center & Audience QR
![Presenter Overview Dashboard](docs/screenshots/overview-dashboard.jpg)

### Live Q&A with Grounded Slide References
![Live Q&A Console](docs/screenshots/live-qa.jpg)

### Post-Session Asset Synthesis
![Post-Session Assets](docs/screenshots/session-assets.png)

### Settings & BYOK OpenAI Configuration
![Session Settings](docs/screenshots/settings.png)

## Local Self-Hosting vs. Hosted Cloud (Coming Soon)

Stagewise is open source so developers and technical presenters can run it locally for free on their own machines.

**Don't want to deal with manual setup, Python dependencies, or running tunnels from your laptop?**
A **hosted online version** (subscription & per-event plans) is coming soon:

- **Zero installation:** Run everything directly from your browser.
- **Reliable public links:** Persistent room URLs instead of temporary `trycloudflare` tunnels.
- **Bring Your Own Key (BYOK):** Keep full control over your OpenAI API key and usage.

Want early access when the hosted platform goes live? **[Join the waitlist](https://tally.so/r/vXA0K8)** or **Watch/Star this repository** for launch updates.

## How to Setup Application Locally

### Prerequisites

Stagewise is lightweight and uses native Node.js and Python standard library modules with zero npm package bloat. It requires:

1. **Node.js**: v20 or newer (`node -v`)
2. **Python**: Python 3.10 or newer (`python --version` or `python3 --version`)
   - Standard library handles `.pptx` and `.docx` extraction and QR generation.
   - For `.pdf` slide extraction, install the lightweight `pypdf` package (`pip install pypdf`).
3. **Cloudflare Tunnel (`cloudflared`)** *(Optional for localhost-only testing, required for live audience access)*:
   - Used by the dashboard to generate public `trycloudflare.com` mobile audience links without manual port forwarding.

### Windows

1. **Install Prerequisites**:
   Open PowerShell and install the required runtimes using `winget`:

   ```powershell
   # Install Node.js LTS, Python 3.12, and Cloudflare Tunnel
   winget install OpenJS.NodeJS.LTS
   winget install Python.Python.3.12
   winget install Cloudflare.cloudflared
   ```

   > [!TIP]
   > If installing Python manually from [python.org](https://www.python.org/downloads/), check the box **"Add python.exe to PATH"** during setup.
   >
2. **Install PDF Extraction Support**:

   ```powershell
   pip install pypdf
   ```
3. **Clone and Run**:

   ```powershell
   git clone https://github.com/DharmJi/stagewise.git
   cd stagewise
   npm test    # Verify all local tests pass
   npm start   # Starts server on http://127.0.0.1:4173
   ```

---

### macOS

1. **Install Prerequisites** (using [Homebrew](https://brew.sh/)):

   ```bash
   # Install Node.js, Python 3, and Cloudflare Tunnel
   brew install node python cloudflared
   ```
2. **Install PDF Extraction Support**:

   ```bash
   pip3 install pypdf
   ```
3. **Clone and Run**:

   ```bash
   git clone https://github.com/DharmJi/stagewise.git
   cd stagewise
   npm test    # Verify all local tests pass
   npm start   # Starts server on http://127.0.0.1:4173
   ```

---

### Linux (Ubuntu / Debian / Fedora)

1. **Install Prerequisites**:

   - **Ubuntu / Debian**:
     ```bash
     # 1. Update package list and install Python 3 & pip
     sudo apt-get update
     sudo apt-get install -y curl git python3 python3-pip python3-pypdf

     # 2. Install Node.js 20.x LTS
     curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
     sudo apt-get install -y nodejs

     # 3. Install cloudflared (Cloudflare Tunnel)
     curl -fsSL https://pkg.cloudflare.com/cloudflare-main.gpg | sudo tee /usr/share/keyrings/cloudflare-main.gpg >/dev/null
     echo 'deb [signed-by=/usr/share/keyrings/cloudflare-main.gpg] https://pkg.cloudflare.com/cloudflared any main' | sudo tee /etc/apt/sources.list.d/cloudflared.list
     sudo apt-get update && sudo apt-get install -y cloudflared
     ```
   - **Fedora / RHEL**:
     ```bash
     sudo dnf install -y nodejs python3 python3-pip
     pip3 install pypdf
     ```
2. **Clone and Run**:

   ```bash
   git clone https://github.com/DharmJi/stagewise.git
   cd stagewise
   npm test    # Verify all local tests pass
   npm start   # Starts server on http://127.0.0.1:4173
   ```

---

## Run and Verification

```powershell
npm start
```

Open `http://127.0.0.1:4173` in your browser.

### Optional Environment Configurations

- `PORT`: Set a custom port (default is `4173`):
  ```bash
  PORT=8080 npm start
  ```
- `STAGEWISE_PYTHON`: Explicitly specify a custom Python binary path if not in your default system PATH:
  ```bash
  STAGEWISE_PYTHON=/path/to/custom/python npm start
  ```
- `OPENAI_API_KEY`: Set a fallback OpenAI key via environment variable (or configure directly in the dashboard Settings UI).

## Presenter And Audience Flow

- **Presenter dashboard**:
  ```text
  http://127.0.0.1:4173
  ```
- **Audience question page**:
  ```text
  http://127.0.0.1:4173/audience
  ```

The presenter overview includes an Audience Access card with a live QR code, a copyable audience link, an Open page button, and integrated tunnel controls. Audience members enter their name and question, then submit. Submitted questions are stored by the backend and appear in real time in the presenter's Live Q&A stream, analytics, copilot recommendations, and post-session assets.

## Live Meetup Setup with Integrated trycloudflare

You no longer need to manage tunnels manually in a separate terminal. Cloudflare Quick Tunnel (`trycloudflare.com`) is integrated directly into the presenter dashboard:

1. **Start Stagewise**:

   ```powershell
   npm start
   ```
2. **Open Dashboard**:
   Open `http://127.0.0.1:4173` in your browser.
3. **Start trycloudflare Tunnel from the Dashboard**:
   In the **Audience Access** card, click **⚡ Auto Tunnel**.

   - Stagewise launches `cloudflared` automatically in the background.
   - It captures the assigned `https://...trycloudflare.com` tunnel URL.
   - The audience URL updates to `https://...trycloudflare.com/audience`.
   - The Audience Access QR code regenerates automatically for attendees to scan on their phones.
4. **Present and Receive Questions**:
   Project or display the QR code. Attendees scan it to reach the mobile-friendly `/audience` page and submit questions without installing any app.
5. **Stop Tunnel**:
   When your session ends, click **■ Stop Tunnel** directly on the dashboard.

> [!NOTE]
> **Built-in Security**: External traffic coming through the `trycloudflare.com` tunnel is filtered by the server. External users can only reach the audience submission view (`/audience`) and question submission endpoints; the presenter dashboard, file uploads, and settings remain accessible exclusively on `localhost`.

### Manual Tunnel Fallback

If you prefer to run the tunnel manually in a separate terminal:

```powershell
cloudflared tunnel --url http://127.0.0.1:4173
```

Copy the generated `https://...trycloudflare.com/audience` URL into the Audience Access field on the dashboard.

## Test

```powershell
npm test
```

## What Works Locally

- Upload and extract `.pptx`, `.pdf`, `.docx`, `.txt`, `.md`, and `.markdown`.
- One-click trycloudflare Quick Tunnel management directly from the dashboard.
- Audience-facing mobile question submission page with dynamic QR code generation.
- Host-level security filtering restricting external tunnel traffic to audience routes.
- Persist source files, extracted chunks, questions, answers, approvals, and generated assets in `data/store.json`.
- Search uploaded context and answer questions from retrieved material.
- Show source cards for slides, PDF pages, or document sections used in answers.
- Compute engagement, topic heatmaps, knowledge gaps, copilot suggestions, and question velocity from real audience questions.
- Generate executive summary, detailed report, FAQ, follow-up email, LinkedIn post, and blog draft from the current session state.

## Optional OpenAI

The app works without cloud credentials using the local grounded answer engine.
To use OpenAI for the final answer wording, open **Settings** in the presenter
dashboard, paste your API key, and choose or type a model name. You can change
the key/model anytime without restarting the app.

The saved key is stored locally in `data/store.json` and is masked in browser
API responses. Use **Clear key** in Settings to return to the local grounded
engine.

Only the retrieved presentation excerpts are sent to the model; the UI still
shows the local source references used for grounding.

## Data

Runtime data is intentionally ignored by Git:

- `data/store.json`
- `data/uploads/`
