<p align="center">
  <img src="assets/logo.png" alt="UNO AI Agent logo" width="360">
</p>

# UNO AI Agent

Vision-based UNO agent with a real-time runtime, a simulated game engine, evaluation tooling, and a Pygame-based human-vs-AI mode.

## Status

Alpha / experimental release.

The repository is under active development. Core workflows exist and are runnable, but the vision runtime and UI interaction layer are still environment-sensitive.

## Overview

This project combines:

- A real-time vision runtime that reads the game from screen pixels and interacts through mouse input
- A Python UNO engine used for simulation, evaluation, and interactive play
- A neural agent with RL and SL policy heads
- Training and checkpoint management built around Modal

The codebase includes both perception-driven gameplay and engine-based modes for development and testing.

The current live vision runtime was developed and tuned around the CrazyGames UNO Online client:
[UNO Online on CrazyGames](https://www.crazygames.com/game/uno-online)

## Key features

- Vision-based runtime for live gameplay with temporal belief tracking
- Simulated UNO environment for AI-vs-AI play and evaluation
- Human-vs-AI Pygame mode with optional OpenRouter-powered Marzooq dialogue
- Evaluation script for large batch runs and result plots
- Remote training workflow with checkpoint upload and resume support via Modal

## Modes

### Vision Agent

Runs the screen-based runtime defined in [`run_agent_v2.py`](/D:/Scripts/AI/UNO_Agent/run_agent_v2.py).

This mode should currently be treated as target-specific rather than universal across all UNO clients. The present vision and UI interaction logic were built around the CrazyGames UNO Online layout and behavior.

```bash
python run_agent_v2.py --overlay
```

Useful flags:

```bash
python run_agent_v2.py --checkpoint checkpoint.pt --policy rl --monitor-index 1 --overlay
python run_agent_v2.py --dry-run
```

### AI vs AI

Runs the engine-based Pygame demo in [`ai_vs_ai.py`](/D:/Scripts/AI/UNO_Agent/ai_vs_ai.py).

```bash
python ai_vs_ai.py --checkpoint checkpoint.pt --policy rl --opponent ai
```

### Human vs AI (Marzooq)

Runs the interactive Pygame mode in [`play_vs_marzooq.py`](/D:/Scripts/AI/UNO_Agent/play_vs_marzooq.py).

```bash
python play_vs_marzooq.py
```

OpenRouter dialogue is optional. Without `OPENROUTER_API_KEY`, the mode still runs but dialogue is disabled.

Marzooq's full dialogue prompt is loaded from [`prompts/marzooq_prompt.txt`](/D:/Scripts/AI/UNO_Agent/prompts/marzooq_prompt.txt). The file contains both `SYSTEM PROMPT:` and `USER PROMPT:` sections, so you can change the character rules and the per-turn prompt template without editing Python code. The user prompt template supports placeholders such as `{event}`, `{ai_cards}`, `{human_cards}`, `{last_move}`, `{current_color}`, `{mood}`, and `{recent_text}`.

## Demo

The following demo assets are referenced from the current `assets/` folder:

![Vision Agent Demo](assets/demo_vision_agent.gif)
![AI vs AI Demo](assets/demo_ai_vs_ai.gif)
![Human vs AI Demo](assets/demo_human_vs_ai.gif)

## Quick Start

```bash
pip install -r requirements.txt
python run_agent_v2.py --overlay
```

Required runtime assets already referenced by the code:

- `checkpoint.pt`
- `runs/detect/train/weights/best.pt`
- `vision/models/card_recognizer_v2_best.pt`

## Setup and environment

### Python dependencies

Install the project dependencies with:

```bash
pip install -r requirements.txt
```

### Optional environment variables

`.env` support is present through `python-dotenv`. The only variable clearly required for an optional feature is OpenRouter dialogue in Marzooq mode:

```env
OPENROUTER_API_KEY=sk-...
```

You can also use the variables read by [`play_vs_marzooq.py`](/D:/Scripts/AI/UNO_Agent/play_vs_marzooq.py), such as `OPENROUTER_MODEL`, `OPENROUTER_APP_NAME`, and `OPENROUTER_TIMEOUT_SEC`, if you want to customize dialogue behavior.

Dialogue wording and prompt structure are configured in [`prompts/marzooq_prompt.txt`](/D:/Scripts/AI/UNO_Agent/prompts/marzooq_prompt.txt), including both the system message and the per-turn user prompt template.

### Calibration and layout assumptions

The vision runtime includes visual heuristics for controls such as draw, color selection, and UNO. Hand interaction can also use calibration data when available.

Manual calibration is optional, not guaranteed unnecessary:

```bash
python calibrate_positions.py
```

This writes `positions_config.json`, which the runtime will load if present. If it is absent, the runtime still starts and falls back to its default hand-layout logic.

## Evaluation

Use [`eval_agent.py`](/D:/Scripts/AI/UNO_Agent/eval_agent.py) to run engine-based evaluation and generate plots.

Examples:

```bash
python eval_agent.py --games 1000 --checkpoint checkpoint.pt --out eval_results.png
python eval_agent.py --games 1000 --both --checkpoint checkpoint.pt
```

## Training

Training is implemented in [`train_modal.py`](/D:/Scripts/AI/UNO_Agent/train_modal.py) and depends on Modal.

Upload a local checkpoint to the Modal volume:

```bash
modal run train_modal.py::upload_checkpoint
```

Start training:

```bash
modal run train_modal.py
```

The training script stores checkpoints and logs in the `uno-checkpoints` Modal volume and supports warm-starting from a checkpoint path.

## Project structure

```text
ai/          Agent, networks, and replay buffers
game/        UNO engine, cards, actions, and encoded state
training/    Self-play and training helpers
vision/      Vision datasets, assets, and model files
prompts/     Dialogue prompt files
assets/      Marzooq UI assets and placeholder demo paths

run_agent_v2.py       Vision runtime
ai_vs_ai.py           Engine-based AI-vs-AI Pygame mode
play_vs_marzooq.py    Human-vs-AI Pygame mode
eval_agent.py         Batch evaluation and plotting
train_modal.py        Modal training entrypoint
calibrate_positions.py Optional hand calibration tool
```

## Current limitations

- The vision runtime is alpha software and can still enter unstable recovery paths.
- Screen layout, resolution, window placement, and emulator/client differences can affect interaction reliability.
- Vision-based clicks and post-action verification are still sensitive to transient UI changes.
- The live runtime is more environment-dependent than the engine-based modes.
- The current vision stack was tuned for CrazyGames UNO Online and should not be assumed to work unchanged on every UNO website or client.

## License

This repository is distributed under the custom non-commercial license in [`LICENSE`](/D:/Scripts/AI/UNO_Agent/LICENSE).

The current license permits personal, academic, and educational use, but does not permit commercial use.
@DoctorX
