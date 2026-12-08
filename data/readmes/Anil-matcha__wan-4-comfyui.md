# Wan 4.0 ComfyUI (Wan 4.0 API / Wan 4 API nodes; watchlist, works today on Wan 3.0)

> **Status: Wan 4.0 is an unconfirmed watchlist item.** Alibaba has not announced it (Wan 3.0, launched 2026-08-24, is the latest release), and [Muapi](https://muapi.ai) has **no Wan 4.0 endpoint**. This repo invents no Wan 4 specs. The nodes work **today** against the live **Wan 3.0** endpoints, and the model slug prefix is configurable so they can be pointed at a Wan 4 slug if and when Muapi publishes one. Track the keyword at [muapi.ai/wan-4](https://muapi.ai/wan-4); see the live model at [muapi.ai/wan-3](https://muapi.ai/wan-3).

ComfyUI custom nodes for Wan video generation through Muapi. Add one API Key node, connect it to a generation node, then connect `video_url` to Wan Save Video and `first_frame` to ComfyUI's Preview Image node.

## Related Projects

- [Wan-3.0-API](https://github.com/Anil-matcha/Wan-3.0-API): Python client for the live Wan 3.0 endpoints.
- [wan-3.0-comfyui](https://github.com/Anil-matcha/wan-3.0-comfyui): ComfyUI nodes for Wan 3.0.
- [HappyWan-API](https://github.com/Anil-matcha/HappyWan-API): HappyWan (Wan 3 + HappyHorse 1.1) client.
- [Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI): open-source studio and model hub for generative image and video.

## Model slug configuration

Endpoints are built as `<prefix>-text-to-video`, `<prefix>-image-to-video`, and `<prefix>-reference-to-video`, where `<prefix>` comes from the `WAN_MODEL` environment variable (default `wan3.0`).

```bash
export WAN_MODEL="wan3.0"   # default, live today
```

Setting `WAN_MODEL=wan-4.0` would produce `wan-4.0-text-to-video` and so on, but **that slug naming is an unverified guess** about how Muapi might name a Wan 4 model once it exists. Until then such requests will fail. Keep the default.

## Included nodes

| Node | What it does |
| --- | --- |
| Wan Video API Key | Stores one Muapi API key for the workflow. |
| Wan Text-to-Video (Wan 3.0 live, 4.0-ready) | Generates a 480p–1080p clip with synchronized audio from a text prompt. |
| Wan Image-to-Video (Wan 3.0 live, 4.0-ready) | Animates a source image (ComfyUI image or URL), optionally ending on a last frame. |
| Wan Reference-to-Video (Wan 3.0 live, 4.0-ready) | Uses reference images, videos and audio to guide a clip. |
| Wan Save Video | Downloads a generated URL to `ComfyUI/output` and returns decoded frames. |

## Installation

Copy this directory into `ComfyUI/custom_nodes/wan-4-comfyui`, then install the Python dependencies in the environment ComfyUI uses:

```bash
pip install -r ComfyUI/custom_nodes/wan-4-comfyui/requirements.txt
```

Restart ComfyUI. Load the example workflows with **File → Load**:

- `Wan4_T2V_Example.json`
- `Wan4_ImageToVideo_Example.json`
- `Wan4_ReferenceToVideo_Example.json`

## API key

Create a key at [muapi.ai/access-keys](https://muapi.ai/access-keys), paste it into the **Wan Video API Key** node, or leave the node field empty and configure one of:

```bash
export MUAPI_API_KEY="your_muapi_key"
```

or the Muapi CLI:

```bash
muapi auth configure --api-key YOUR_KEY
```

The nodes also read `~/.muapi/config.json` when it contains an `api_key` field.

## Quick workflows

### Text-to-video

1. Add **Wan Video API Key**.
2. Add **Wan Text-to-Video**.
3. Choose aspect ratio, resolution (`480p`, `720p`, `1080p`), a duration from 2 to 30 seconds, and optionally `thinking_mode`, `enable_audio` and `seed`.
4. Connect `video_url` to **Wan Save Video** and `first_frame` to **Preview Image**.

### Image-to-video

Connect **Load Image → image** on **Wan Image-to-Video**. The node uploads the ComfyUI `IMAGE` tensor and sends the URL as `image_url`. Optionally connect `last_image` (or fill `last_image_url`) so the clip ends on a target frame.

### Reference-to-video

Five image slots, three video slots and two audio slots are exposed (the API accepts up to 10 images, 5 videos and 5 audios). Image slots accept a connected `IMAGE` or a URL/path; video slots accept a URL/path or a file from `ComfyUI/input`; audio slots take a URL/path. At least one image or video is required. References are identified by array order in the prompt.

## API contract (Wan 3.0, live)

| Workflow | Endpoint (default prefix) |
| --- | --- |
| Text-to-video | `POST /api/v1/wan3.0-text-to-video` |
| Image-to-video | `POST /api/v1/wan3.0-image-to-video` |
| Reference-to-video | `POST /api/v1/wan3.0-reference-to-video` |
| Poll task | `GET /api/v1/predictions/{request_id}/result` |
| Upload local media | `POST /api/v1/upload_file` |

Fields: `prompt`, `resolution` (`480p`/`720p`/`1080p`), `aspect_ratio` (`adaptive`, `16:9`, `9:16`, `1:1`, `4:3`, `3:4`), `duration` (2–30), `thinking_mode`, `enable_audio`, `seed` (omitted when -1); image-to-video adds `image_url` and `last_image`; reference-to-video adds `images_list` (≤10), `videos_list` (≤5) and `audios_list` (≤5). These reflect the Wan 3.0 contract only. Requests use the `x-api-key` header and are asynchronous: submit, poll, return the media URL plus a decoded first frame. See [muapi.ai/wan-3](https://muapi.ai/wan-3) and [Wan 3.0 pricing](https://muapi.ai/cheapest-wan-3-api) for current details.

## Tests

```bash
python -m unittest
```

The contract tests need the PyTorch runtime bundled with ComfyUI and are skipped when `torch` is not installed.

## Requirements

Python 3.8+, `requests`, `Pillow`, `numpy`, and `opencv-python`. ComfyUI supplies PyTorch. For in-ComfyUI video playback, install [ComfyUI-VideoHelperSuite](https://github.com/Kosinkadink/ComfyUI-VideoHelperSuite).

## License

MIT
