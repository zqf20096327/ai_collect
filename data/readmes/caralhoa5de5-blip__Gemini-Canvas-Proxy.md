# Gemini Canvas Proxy

Free unlimited Gemini API for any OpenAI-compatible app.

## Table of contents

- [Overview](#overview)
- [Installation](#installation)
- [Usage](#usage)
- [License](#license)

## Overview

Gemini Canvas Proxy turns a free Gemini Canvas session into a local OpenAI-compatible endpoint at `http://127.0.0.1:8765/v1`. Point any OpenAI client at it and use the generated token as the API key.

Features:

- Chat completions with tool calling, multimodal input, and image generation
- Compatible with Hermes Agent, OpenClaw, Opencode, OMP, the OpenAI SDK, curl
- Bearer auth, loopback-only by default
- Private MessageChannel bridge — no WebSocket, immune to Chrome's Local Network Access restrictions

## Installation

```bash
git clone https://github.com/pranrichh/gemini-canvas-proxy.git
cd gemini-canvas-proxy
./setup.sh              # Windows: .\setup.ps1
```

1. Load the extension: `chrome://extensions` → Developer mode → Load unpacked → `extension/`. Paste the Extension ID when the setup script asks.
2. Open [gemini.google.com](https://gemini.google.com) → Canvas → "Create an HTML web app" → paste `canvas-proxy.html` into the code view → Preview.

Docker: `docker compose up -d --build`, then noVNC at `http://127.0.0.1:6080`.

## Usage

Test the endpoint:

```bash
PROXY_TOKEN="$(cat native_host/.proxy_token)"
curl http://127.0.0.1:8765/v1/chat/completions \
  -H "Authorization: Bearer $PROXY_TOKEN" \
  -H 'Content-Type: application/json' \
  -d '{"model":"gemini-3-flash-preview","messages":[{"role":"user","content":"Hello"}]}'
```

Further documentation:

- [Architecture](docs/architecture.md)
- [API](docs/api.md)
- [Configuration](docs/configuration.md)
- [Deployment](docs/deployment.md)
- [Security](docs/security.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Integrations](docs/integrations.md)

## License

[MIT](LICENSE). Using Canvas credentials outside Canvas may violate Google's Terms of Service.
