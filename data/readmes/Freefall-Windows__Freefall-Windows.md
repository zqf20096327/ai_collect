# Freefall-Windows

**Rust** Win32 / DXGI desktop port planner for **Freefall** (`walidboulanouar/freefall`)—the open-source voice-and-screen computer-use alternative to **OpenAI Skydive** pairing a streaming planner model with a `~736 ms` fast decision loop across **OpenAI**, **Anthropic**, **Gemini**, **OpenRouter**, or local **Ollama** backends.

<p align="center">
<img width="1600" height="800" alt="images1" src="https://github.com/user-attachments/assets/9a263e46-5584-42f2-97ad-a488d8df7103" />

<img width="1600" height="900" alt="images2" src="https://github.com/user-attachments/assets/2d7bf97f-e7bd-4101-a5eb-a2c54695cb29" />

## Planner + Fast Decision Loop (Rust)

- **DXGI Frame Diff & Safety Gate (`src/screen_loop.rs`)** — ships only changed display regions to the planner model while defaulting to `Dry-run` confirmation before dispatching real `SendInput` clicks.
- **Win32 Profile (`configs/freefall_win.toml`)** — maps `Esc x2` hard stop, `Dry-run` / `Background` / `Drive` modes, and local speech capture devices cleanly.
<img width="1600" height="900" alt="images3" src="https://github.com/user-attachments/assets/f09eba7e-4c37-4266-822e-991b59be411f" />

```bash
cargo run --manifest-path Cargo.toml -- --mode dry-run --backend ollama
```

<p align="center">
<img width="1600" height="900" alt="images4" src="https://github.com/user-attachments/assets/802abf78-cc31-412a-884b-da575c645d21" />

## Dry-Run, Background & Drive Modes

- `Dry-run`: renders planned click coordinates and typed commands without altering pointer state.
- `Background`: drives actions inside the focused desktop window while keeping the cursor stationary.
- `Drive`: dispatches full pointer/keyboard events until user pointer movement or `Esc` twice halts the session.

<p align="center">
<img width="720" height="762" alt="images5" src="https://github.com/user-attachments/assets/b3ad325b-dfd0-43ae-abe7-804f65afce45" />

