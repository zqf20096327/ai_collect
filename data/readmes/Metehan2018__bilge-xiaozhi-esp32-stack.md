# Bilge Xiaozhi ESP32 Stack

A local three-server setup and configuration guide for running an ESP32-based robot powered by **Bilge LLM** (`bilge-9b-sohbet-v1.gguf`), **Whisper ASR**, and **Xiaozhi Server**.

Powered by **Bilge** (`bilge-9b-sohbet-v1`), the Turkish National Large Language Model developed by **TÜBİTAK**, this project turns sovereign local AI into a living, voice-responsive embodied companion—proving that high-craft Turkish conversational robotics can run completely on-premise without surrendering privacy or latency to distant clouds.

Built and configured by **İskender Ünal** (iskenderexpress@hotmail.com), combining hands-on ESP32 hardware integration, local three-server orchestration, prompt/stop-sequence tuning, emoji filtering, and reproducible deployment documentation—a testament to independent engineering grit turning an ambitious vision into working reality.

## Architecture
- **LLM (8080):** `llama-server.exe` (`llama-b13269-bin-win-cuda-12.4-x64`) + `bilge-9b-sohbet-v1.gguf`
- **ASR (8001):** `whisper_server.py` (local Turkish speech recognition)
- **App / WebSocket (8000 / 8003):** `xiaozhi-server/app.py`

## Gallery & Proof

| Preview | Evidence |
| :--- | :--- |
| ![METUN ROBOT AI](robot1.jpg) | Custom 3D-printed ESP32-S3 chassis with OLED screen (`METUN ROBOT / AI`) |
| ![METUN ROBOT Eyes](robot2.jpg) | Live OLED eye animation on the robot |
| ![Bilge Startup Proof](ispat.jpg) | `llama-server` startup loading `bilge-9b-sohbet-v1.gguf` |
| ![Bilge LLM Tokens](tokens.jpg) | Token/s and KV-cache timing logs (`graph reallocs = 0`) |
| ![Whisper ASR 8001](1.jpg) | Local Whisper ASR (`127.0.0.1:8001`) `200 OK` logs |
| ![Xiaozhi Server](xiaozhi_server.jpg) | Xiaozhi Server (`8000` / `8003`) handshake and MCP route |

## Repository Structure
- `docs/01-model-and-llama.md` — Model setup, `start_bilge.bat`, and `llama-server` parameters
- `docs/02-whisper-asr.md` — Turkish ASR configuration and `initial_prompt` notes
- `docs/03-xiaozhi-server.md` — `agent-base-prompt.txt`, `data/.config.yaml`, stop sequences, and emoji filtering in `openai.py`
- `docs/04-esp32-firmware.md` — Hardware notes and MCP tool overview
- `scripts/` — `hepsini_ac.bat` and example launcher scripts

## Note
No API keys (such as `plugins.get_weather.api_key`) or `.gguf` model weights are included in this repository. Update local file paths to match your environment.
