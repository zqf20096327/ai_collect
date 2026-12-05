<p align="center">
  <img src="docs/assets/banner.png" alt="Swift Speak — hold a hotkey, speak, and your words are typed into any app on Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/AyushPandey218/swift-speak/releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/AyushPandey218/swift-speak?style=for-the-badge&color=d9b26a&labelColor=0d0c0b&label=release"></a>
  <a href="https://github.com/AyushPandey218/swift-speak/releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/AyushPandey218/swift-speak/total?style=for-the-badge&color=e8c98f&labelColor=0d0c0b&label=downloads"></a>
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%2F%2011-7ec8ff?style=for-the-badge&logo=windows&logoColor=white&labelColor=0d0c0b">
  <img alt="Whisper" src="https://img.shields.io/badge/whisper.cpp-offline-7ee0b0?style=for-the-badge&labelColor=0d0c0b">
  <img alt="Licence" src="https://img.shields.io/badge/licence-MIT-ffc861?style=for-the-badge&labelColor=0d0c0b">
</p>

<p align="center">
  <b>Talk instead of type.</b><br>
  Hold a hotkey in any app, speak, let go — and Swift Speak types what you said, transcribed on your own PC.
</p>

<p align="center">
  <a href="https://github.com/AyushPandey218/swift-speak/releases/latest"><b>⬇ Download for Windows</b></a>
  &nbsp;·&nbsp;
  <a href="#-how-it-works">How it works</a>
  &nbsp;·&nbsp;
  <a href="#-develop">Develop</a>
</p>

<table>
  <tr>
    <td width="58%" valign="middle">
      <img src="docs/assets/preview.webp" alt="Swift Speak's Control Center and Settings windows with the floating recording pill" width="100%">
    </td>
    <td width="42%" valign="middle">
      <h2>Your voice,<br>typed anywhere.</h2>
      <p>⌨️ Hold one key, in any app<br>🔒 Audio never leaves your PC<br>📦 Model and engine bundled</p>
    </td>
  </tr>
</table>

---

## ✨ Highlights

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>⌨️ Global hotkey</h3>
      Hold <b>F8</b> (or any key you choose) in any app to talk, and let go to finish. A small floating pill shows that it's listening.
    </td>
    <td width="50%" valign="top">
      <h3>🔒 Fully offline</h3>
      Speech is turned into text by <b>whisper.cpp</b> with the Whisper <code>base</code> model, running on your own CPU. No audio is uploaded anywhere.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>✍️ Types it for you</h3>
      The text is typed straight into the window you're using, with an adjustable typing delay for slower apps. Turn auto-typing off and it's copied to the clipboard instead.
    </td>
    <td valign="top">
      <h3>✨ AI Quick-Send</h3>
      Optionally press Enter after typing, so a spoken prompt goes straight into ChatGPT, Claude or a chat box.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🎙️ Your microphone, your way</h3>
      Pick the input device, test it, and adjust the gain. Recognition works in English, Hindi, Spanish, French and German.
    </td>
    <td valign="top">
      <h3>🖥️ Stays out of the way</h3>
      Place the overlay in any of nine screen positions, choose light or dark, and let it start with Windows and live in the system tray.
    </td>
  </tr>
</table>

## 🖥️ Screens

<p align="center">
  <img src="docs/assets/screen-control-center.webp" width="49%" alt="Control Center: activation key, appearance, audio engine and overlay position">
  <img src="docs/assets/screen-settings.webp" width="49%" alt="Settings: recognition language, automatic typing, typing delay and AI Quick-Send">
</p>
<p align="center">
  <img src="docs/assets/overlay.png" width="240" alt="The floating recording pill">
</p>
<p align="center"><sub>Control Center · Settings · Recording overlay</sub></p>

## 🎙️ How it works

| Step | What happens |
|---|---|
| **Listen** | Holding the global hotkey records from your chosen microphone; letting go stops the recording. |
| **Transcribe** | The recording is passed to the bundled `whisper-main.exe` with the `ggml-base` model and your language, on your own machine. |
| **Type** | The text is typed into the active window key by key, or copied to the clipboard if auto-typing is off. |
| **Send (optional)** | With AI Quick-Send on, Enter is pressed at the end. |

## 📦 Install

1. Download **`Swift.Speak_x.y.z_x64-setup.exe`** from [Releases](https://github.com/AyushPandey218/swift-speak/releases/latest) and run it.
2. Open Swift Speak, pick your microphone, and set your hotkey (F8 by default).
3. Click into any text box, hold the hotkey while you speak, then let go.

Runs on Windows 10 and 11. The installer includes the Whisper engine and model, so there's nothing else to download.

## 🛠️ Built with (all free)

| Part | Tool |
|---|---|
| App | Tauri 2 (Rust) with a React 19 + TypeScript + Vite interface |
| Speech to text | [whisper.cpp](https://github.com/ggerganov/whisper.cpp) (`whisper-main.exe`, CPU build with OpenBLAS) and the Whisper `base` model |
| Audio | `cpal` for recording, `rodio` for feedback sounds |
| Typing | `enigo` keyboard simulation |
| System | Tauri global-shortcut plugin, tray icon, start with Windows |
| Releases | GitHub Actions builds the installer; the model is stored with Git LFS |

## 👩‍💻 Develop

Needs Node.js 20+, Rust, the [Tauri prerequisites](https://v2.tauri.app/start/prerequisites/) and Git LFS (for `src-tauri/resources/ggml-base.bin`).

```bash
git lfs install
git clone https://github.com/AyushPandey218/swift-speak.git
cd swift-speak
npm install
npm run tauri dev      # run the app with hot reload
npm run tauri build    # build the Windows installer
```

<details>
<summary><b>Project layout</b></summary>

```text
src/                   React interface (dashboard and recording overlay)
src-tauri/src/         Rust: hotkey, recording, transcription, typing, settings
src-tauri/resources/   whisper.cpp engine, DLLs and the ggml-base model (LFS)
```
</details>

## 🙏 Credits

Speech recognition by [whisper.cpp](https://github.com/ggerganov/whisper.cpp) and OpenAI's Whisper model (both MIT).

## 📄 Licence

[MIT](LICENSE). Contributions and ideas are welcome — open an issue or a pull request.

<p align="center"><sub>Swift Speak · PRIVATE, OFFLINE DICTATION · built by <a href="https://github.com/AyushPandey218">Ayush Pandey</a></sub></p>
