<div align="center">

# Unspent Studio

Turn the Colab compute units in your Google AI plan into captioned vertical videos.

[![CI](https://github.com/upoulin/unspent-studio/actions/workflows/ci.yml/badge.svg)](https://github.com/upoulin/unspent-studio/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
[![Python 3.12+](https://img.shields.io/badge/python-3.12%2B-3776ab)](pyproject.toml)

[Quick start](#quick-start) · [Usage](#usage) · [Cost](#cost) · [Examples](examples/README.md) · [Documentation](#documentation)

<a href="examples/README.md"><img src="docs/media/shorts.webp" width="100%" alt="Four shorts made with the studio: a stone giant waking up, a descent into the deep sea, an anime train at night and a lighthouse in a storm"></a>

</div>

Unspent Studio turns a topic into a 1080x1920 short with a voice-over, original pictures and clips, and word-by-word captions. The voice and the editing run on your computer. The pictures and clips are rendered on a temporary Google Colab GPU, paid for with the 200 compute units a month that come with Google AI Pro.

## Features

- Five looks: cinematic, anime, first-person, horror and product
- Scripts from the chatbot you already use, with no API key
- Local narration with 18 voices in 6 languages, and local voice cloning
- Background music and two caption styles
- A cost estimate and a unit limit to approve before any GPU starts
- Interrupted renders resume where they stopped, and a changed scene is the only one rendered again
- A web interface, a command line and an MCP server for AI assistants

## Quick start

```bash
git clone https://github.com/upoulin/unspent-studio.git
cd unspent-studio
./start.sh
```

The first start installs what is missing, asks you to sign in to Google, and opens the studio in your browser.

To try it without an account, answer no to the sign-in: the whole studio works with placeholder pictures and spends nothing.

**Requirements**

- Linux or macOS. Windows is not supported directly; [WSL2](https://learn.microsoft.com/windows/wsl/install) may work, but has not been tested.
- For real videos, a paid Google plan with Colab compute units, such as [Google AI Pro](https://support.google.com/googleone/answer/14534406). The free tier of Colab is not supported.
  Google AI Plus includes 50 units a month, but the studio has not been tested with it.

## Usage

### In the browser

![The storyboard editor, with a keyframe waiting for approval](docs/media/storyboard.jpg)

1. Enter a topic. The studio writes a request to send to Gemini, ChatGPT or Claude.
2. Paste the answer back to fill the storyboard, and edit anything you like.
3. Record the voice, then render the pictures and approve the ones you want to keep.
4. Render the clips and export the MP4.

### With an AI assistant

Open this folder in Claude Code, accept the `unspent-studio` MCP server, and ask:

> Make a 30 second video about why tide pools are worth a second look.

The assistant writes the script and tells you the cost. Once you agree, the video is made in the background, even if you close the assistant. In this mode the pictures are approved for you, unless you ask to choose them.

For real videos, connect Google with `./start.sh` first. Codex, Cursor, VS Code and servers are covered in [the MCP guide](docs/mcp.md).

### From the command line

```bash
uv run unspent --help
```

## Cost

| | Clips on an L4 | Clips on an A100 |
|---|---|---|
| One 30-second short | 1.1 to 1.6 units | 3.0 to 3.6 units |
| 200 units (Google AI Pro, one month) | 125 to 180 shorts | 55 to 65 shorts |

These are estimates based on [speeds measured on real sessions](docs/colab.md#cost), without second takes. Very short videos cost more per second, because each session starts by preparing the GPU.

The A100 gives sharper clips and is the default. Colab often has none available, and the studio then uses an L4 at a lower resolution.

## How it works

```mermaid
flowchart LR
  A[Topic] --> B[Storyboard] --> C[Voice-over] --> D[Pictures]
  D --> E{You approve} --> F[Clips] --> G[Captioned MP4]
  D -. Colab GPU .- F
```

The GPU is stopped after each batch, and the studio checks that it is gone. If your computer goes offline, the GPU releases itself after a few minutes. It also stops at the unit limit you approved.

The connection to Colab is a private SSH tunnel, with no public URL. The studio has no account of its own and no telemetry. See [the architecture](docs/architecture.md) for the details.

## Models

| Step | Models | Runs on |
|---|---|---|
| Pictures | Qwen-Image 2512, FLUX.2 klein 4B | Colab |
| Clips | Wan 2.2 I2V 14B, LTX-2.5 | Colab |
| Voice | Kokoro | Your computer |
| Voice cloning | Qwen3-TTS | Your computer |

Each model has its own license. Read [the license notes](docs/licenses.md) before commercial use, especially for LTX-2.5.

## Limitations

- Colab does not guarantee that a GPU is available.
- Each session downloads 16 to 40 GB of models to the Colab machine, which uses some units. Rendering all scenes together is cheaper.
- LTX-2.5 and voice cloning are covered by automated tests, but have not been used in a real render yet.
- Narration is available in English, Spanish, French, Hindi, Italian and Portuguese.
- The studio does not publish videos.

## Documentation

- [Examples](examples/README.md), with every prompt and seed
- [Colab setup and costs](docs/colab.md)
- [MCP guide](docs/mcp.md)
- [Architecture](docs/architecture.md)
- [Project format](docs/project-format.md)
- [Troubleshooting](docs/troubleshooting.md)
- [Contributing](CONTRIBUTING.md)

## License

[MIT](LICENSE). This project is not affiliated with Google.
