<p align="center">
  <img src="assets/banner.png" alt="zvera — native Windows Rust selection translator with liquid glass overlay" width="100%" />
</p>

# zvera

Native Windows selection translator, WinRT OCR capture, and in-place rewriter in pure Rust — no WebView, zero focus steal, standalone WGSL liquid glass overlay, instant 58k-word offline EN↔ZH dictionary, zero-API-key fallback, and native SAPI speech.

- **Instant offline dictionary**: 58,150 ECDICT entries (IPA, POS senses, lemma redirects, word forms) embedded in 1.45 MB
- **Zero-key & local/cloud LLMs**: Free GTX fallback out of the box, streaming OpenAI-compatible APIs, Ollama, `llama-server`, and custom HTTP JSON
- **UIA-first & PDF reflow**: Reads selections without polluting clipboard history and automatically joins wrapped/hyphenated lines
- **Live OCR & native TTS**: Persistent WinRT OCR with frame-hash gating (`0%` idle GPU) and in-process COM `ISpVoice` speech

| Hotkey | Action |
| --- | --- |
| `Alt+Q` | Translate selection |
| `Alt+D` | Direct input bar |
| `Alt+Shift+Q` | Deep translation |
| `Alt+E` | Rewrite selection in place |
| `Alt+W` | Screen OCR + translate |
| `Alt+Shift+W` | Pinned live-region OCR lens |
| `Esc` | Dismiss |

## Build

```powershell
cargo build --release
.\target\release\zvera.exe --check-config .\config.example.toml
```

[Config](config.example.toml) · [Allo](https://allo.joshpuckett.me/) · [ECDICT](https://github.com/skywind3000/ECDICT) ([license](assets/ECDICT-LICENSE.txt)) · [MIT](LICENSE)
