# Home Assistant Voice on RK3576 and RK3588

Use Home Assistant Assist with local speech recognition, speech synthesis and wake-word detection. Each ARM64 speech package contains a Wyoming server and one model for one board. The first pull downloads the weights. Speech runs offline after that.

## Run with Compose

Save [compose.yaml](compose.yaml) in an empty directory on a Linux ARM64 board with the Rockchip NPU driver and Docker Compose. Only this file is needed when the images are available locally or from GHCR. There is no .env file, source checkout or model download step on the board.

1. Choose the board by editing the image tags in compose.yaml. The defaults use RK3576. For RK3588 change the `stt` and `tts` tag suffixes to `-rk3588` and the `llm` tag to `rk3588-w8a8`. The wake image works on both.
2. Select an STT tag and a TTS tag below. Set `STT_LANGUAGE` to match your Assist pipeline.
3. Start the services you need. The speech and LLM containers use privileged device access. Keep the unauthenticated ports on a trusted network.

```sh
docker compose up -d stt tts wake       # speech only
docker compose up -d                    # include the local LLM
docker compose --profile homeassistant up -d  # also run Home Assistant on port 8123
```

After changing a tag, run `docker compose up -d stt tts wake` again. To update published images, use `docker compose pull stt tts wake` first. Run `docker compose logs -f stt tts wake` for diagnostics. Use `docker compose --profile homeassistant down` to stop the stack.

If upgrading from the old docker-compose.yml, stop its services before switching to the new names. Move any custom wake files from `wake-models/` into `wake/custom/`. The optional Home Assistant config still uses `homeassistant/config/`.

## Model packages

Each package is named for a task and a model family. The tag selects the variant and board. For reproducible deployments append the release version to a speech tag, for example `base-rk3576-v2.1.0` or `en-us-amy-medium-rk3576-v2.1.0`. Tags without a version track the latest published build.

**Upgrading from v2.0.0** — replace both speech image lines with the new paths in [compose.yaml](compose.yaml). The old STT and TTS packages have been retired. Keep your existing service settings and volumes. Run `docker compose pull stt tts && docker compose up -d stt tts`.

Use the prefix `ghcr.io/hanzo-huang/rk-home-assistant-voice/` before each package below.

| Package | Variant | RK3576 tag | RK3588 tag |
| --- | --- | --- | --- |
| `stt/whisper` | Base | `base-rk3576` | `base-rk3588` |
| `stt/sensevoice` | Small | `small-rk3576` | `small-rk3588` |
| `tts/piper` | Amy, US English | `en-us-amy-medium-rk3576` | `en-us-amy-medium-rk3588` |
| `tts/piper` | Huayan, Mandarin | `zh-cn-huayan-medium-rk3576` | `zh-cn-huayan-medium-rk3588` |
| `tts/piper` | Alan, British English | `en-gb-alan-medium-rk3576` | — |
| `tts/piper` | Davefx, Spanish | `es-es-davefx-medium-rk3576` | — |
| `tts/piper` | Siwis, French | `fr-fr-siwis-medium-rk3576` | — |

For Mandarin on RK3588, change the following fields in the existing services.

```yaml
  stt:
    image: ghcr.io/hanzo-huang/rk-home-assistant-voice/stt/sensevoice:small-rk3588
    environment:
      STT_LANGUAGE: zh
  tts:
    image: ghcr.io/hanzo-huang/rk-home-assistant-voice/tts/piper:zh-cn-huayan-medium-rk3588
```

Whisper accepts 99 language prompts, including English, Mandarin, Spanish and French. SenseVoice supports `en`, `zh`, `yue`, `ja`, `ko` and `auto`. Supported Wyoming requests such as `fr-FR` override the default language. TTS caches 16 short responses in memory. Set `TTS_CACHE_SIZE` to 0 to disable it.

**MMS is local only.** Spanish and French MMS models are marked build-only and noncommercial (CC BY-NC 4.0). Once installed, set the entire TTS image to `local/tts/mms:es-es-rk3576` or `local/tts/mms:fr-fr-rk3576`. Use `rk3588` for the other board. Avoid pulling these tags from a registry.

## Where the weights live

| Service | Source | Location at runtime |
| --- | --- | --- |
| [STT configs](stt/models) | [Whisper](https://huggingface.co/HanzoHuang/Whisper-RKNN2), [SenseVoice](https://huggingface.co/HanzoHuang/SenseVoice-RKNN2) | /app/model in the STT image |
| [TTS configs](tts/models) | [Piper](https://huggingface.co/HanzoHuang/Piper-RKNN2), [MMS](https://huggingface.co/HanzoHuang/MMS-TTS-RKNN2) | /app/model in the TTS image |
| [Wake words](wake/README.md) | Pinned rhasspy/wyoming-openwakeword ARM64 image | Bundled TFLite models and optional /custom directory |

Select Okay Nabu, Hey Jarvis, Alexa, Hey Mycroft or Hey Rhasspy in Assist. The [wake guide](wake/README.md) lists filenames, settings and custom model instructions.

Maintainers can [build packages from Hugging Face](runtime/README.md). Each TOML file pins the repository, revision, board paths, SHA256 checksums and publication setting.

## Configure Home Assistant

### 1. Add the Wyoming services

In Home Assistant:

1. Open **Settings -> Devices & services**.
2. Select **Add integration**.
3. Search for **Wyoming Protocol**.
4. Add each service below, using the board IP address as the host.

| Service | Host | Port |
| --- | --- | ---: |
| Whisper or SenseVoice STT | board IP | `10300` |
| Piper or MMS TTS | board IP | `10200` |
| openWakeWord | board IP | `10400` |

### 2. Create an Assist pipeline

In Home Assistant:

1. Open **Settings -> Voice assistants**.
2. Create a new Assist pipeline, or edit an existing one.
3. Select the Wyoming speech recognition service for speech-to-text.
4. Select the Wyoming speech synthesis service for text-to-speech.
5. Select the Wyoming openWakeWord service for wake-word detection.

At this point, Home Assistant can use the local speech services.

### 3. Install HACS if needed

If HACS is already installed in Home Assistant, skip this step.

If you are running Home Assistant from this compose stack, install HACS inside the Home Assistant container:

```bash
sudo docker compose exec homeassistant bash -c "wget -O - https://get.hacs.xyz | bash -"
sudo docker compose restart homeassistant
```

For other Home Assistant installation types, follow the [HACS download guide](https://www.hacs.xyz/docs/use/download/download/).

After Home Assistant restarts, open **Settings -> Devices & services -> Add integration**, search for **HACS**, and complete its setup.

### 4. Add the local LLM

To use the local LLM as the conversation agent, add the Local LLM integration through HACS:

[![Open Local LLM in HACS](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?category=Integration&repository=home-llm&owner=acon96)

Source repository: [acon96/home-llm](https://github.com/acon96/home-llm)

Configure it with:

```text
Backend: OpenAI Compatible Conversations API
API hostname: BOARD_IP
API port: 8001
API path: /v1
API key: sk-local
Model name: rkllm-model
```

The API key is only a placeholder for the local server.

Select the new conversation agent in the Assist pipeline.
