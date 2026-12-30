# Magi 2 ComfyUI — Custom Nodes

[![Powered by MuAPI](https://img.shields.io/badge/Powered%20by-MuAPI-6366f1?style=flat-square)](https://muapi.ai)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> Magi 2 is live on [MuAPI](https://muapi.ai/magi-2): 540p, 720p or 1080p video with generated audio, 4-30 second clips. Price per second at 540p / 720p / 1080p: $0.03 / $0.06 / $0.08. [Magi 2 Spicy](https://muapi.ai/magi-spicy): $0.0375 / $0.075 / $0.10.

ComfyUI custom nodes for the **Magi 2 API** via [MuAPI](https://muapi.ai/magi-2): text-to-video, image-to-video and reference-to-video with no GPU. Get a key at [muapi.ai/access-keys](https://muapi.ai/access-keys).

## Nodes

| Node | Endpoint |
| --- | --- |
| 🔑 Magi 2 API Key | — |
| 🌱 Magi 2 Text-to-Video | `magi-2-text-to-video` |
| 🌱 Magi 2 Image-to-Video | `magi-2-image-to-video` |
| 🌱 Magi 2 Reference-to-Video | `magi-2-reference-to-video` |
| 🌶️ Magi 2 Spicy Text-to-Video | `magi-2-spicy-text-to-video` |
| 🌶️ Magi 2 Spicy Image-to-Video | `magi-2-spicy-image-to-video` |
| 🌶️ Magi 2 Spicy Reference-to-Video | `magi-2-spicy-reference-to-video` |
| 🌱 Magi 2 Save Video | — |

Endpoint IDs can be overridden with `MAGI2_T2V_ENDPOINT`, `MAGI2_I2V_ENDPOINT` and `MAGI2_REF_ENDPOINT` (spicy: `MAGI2_SPICY_T2V_ENDPOINT`, `MAGI2_SPICY_I2V_ENDPOINT`, `MAGI2_SPICY_REF_ENDPOINT`). Pick the size with the `resolution` input (default 1080p).

Spicy nodes use relaxed moderation. Sexual content involving minors is never allowed, and neither is sexual content depicting a real person without their consent.

## Installation

```bash
cd ComfyUI/custom_nodes
git clone https://github.com/Anil-matcha/magi-2-comfyui.git
pip install -r magi-2-comfyui/requirements.txt
```

Restart ComfyUI and load `Magi2_T2V_Example.json` via **File → Load**.

## API key

Use the **🔑 Magi 2 API Key** node, set `MUAPI_API_KEY`, or configure the MuAPI CLI (`~/.muapi/config.json`).

## Requirements

Python 3.8+, `requests`, `Pillow`, `numpy`, `opencv-python`. ComfyUI supplies PyTorch.

## Related projects

- [Magi 2 on MuAPI](https://muapi.ai/magi-2) — API page
- [Magi-Spicy-API](https://github.com/Anil-matcha/Magi-Spicy-API) — Magi 2 Spicy examples
- [Magi-2-API](https://github.com/Anil-matcha/Magi-2-API) — API guide with cURL, Python and JavaScript
- [magi-2-mcp](https://github.com/Anil-matcha/magi-2-mcp) — MCP server
- [magi-2-comfyui](https://github.com/Anil-matcha/magi-2-comfyui) — ComfyUI nodes
- [n8n-nodes-magi2](https://github.com/Anil-matcha/n8n-nodes-magi2) — n8n node
- [Magi 2.5 on MuAPI](https://muapi.ai/magi-2.5) — newer model, with [Magi-2.5-API](https://github.com/Anil-matcha/Magi-2.5-API)
- [MuAPI video generation guide](https://muapi.ai/docs/video-generation) — shared async workflow
- [MuAPI API keys](https://muapi.ai/access-keys) — create a key
- [awesome-ai-video-models](https://github.com/Anil-matcha/awesome-ai-video-models) — video model hub

<sub>Keywords: Magi 2 ComfyUI, Magi 2 API, Magi 2 custom nodes, Magi 2 workflow.</sub>

> ⚠️ Output must comply with MuAPI's and the underlying provider's terms and applicable law.

## License

MIT. See [LICENSE](LICENSE).
