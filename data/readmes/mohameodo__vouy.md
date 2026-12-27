<div align="center">

<a href="https://vo.uy"><img src="docs/images/readme/meadow.webp" alt="Vouy, a navy furry character, waving in a flower meadow in place of the O in its own name" width="100%"></a>

<br><br>

<a href="https://vo.uy/download"><img src="docs/images/readme/download.png" alt="Download Vouy" height="52"></a>

<br>

[English](README.md) · [Español](docs/readme/README.es.md) · [Français](docs/readme/README.fr.md) · [Deutsch](docs/readme/README.de.md) · [日本語](docs/readme/README.ja.md) · [中文](docs/readme/README.zh.md) · [العربية](docs/readme/README.ar.md) · [Português](docs/readme/README.pt.md) · [한국어](docs/readme/README.ko.md)

</div>

<br>

**Vouy is a desktop app that does real work for you.** Open a folder, say what you want, and watch it happen. You see every step, and one click undoes the changes to your files.

## What do you need done?

<table>
<tr>
<td width="50%" valign="top"><img src="docs/images/readme/tile-site.webp" alt="Build a website" width="100%"><br>Describe it in a sentence. Watch it open in the browser beside your chat.</td>
<td width="50%" valign="top"><img src="docs/images/readme/tile-tidy.webp" alt="Tidy the mess" width="100%"><br>Point it at a folder. It can rename, sort and find what you lost.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/readme/tile-bug.webp" alt="Fix the bug" width="100%"><br>Paste the error. Vouy looks for the cause and shows you every change.</td>
<td width="50%" valign="top"><img src="docs/images/readme/tile-report.webp" alt="Write the report" width="100%"><br>Turn rough notes into a clean document, a sheet or slides.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/readme/tile-talk.webp" alt="Just talk" width="100%"><br>Say what you need out loud and keep your hands free.</td>
<td width="50%" valign="top"><img src="docs/images/readme/tile-morning.webp" alt="Every morning at seven" width="100%"><br>Pick a time. The job runs even when the app is closed.</td>
</tr>
<tr>
<td width="50%" valign="top"><img src="docs/images/readme/tile-text.webp" alt="Text it from anywhere" width="100%"><br>Message it on Telegram, iMessage or email and your computer gets to work.</td>
<td width="50%" valign="top"><img src="docs/images/readme/tile-crew.webp" alt="Bring the whole crew" width="100%"><br>Six helpers share the big jobs and check each other's work.</td>
</tr>
</table>

## This is the app

<img src="docs/images/readme-home.webp" alt="The Vouy home screen, asking what we can make better" width="100%">

- **Everything opens beside the chat.** Sheets, documents, whiteboards, designs, 3D models and a browser. They are your real files.
- **Undo any turn.** Your files go back to how they were, even in folders without Git. Git commits and ignored files are left alone.
- **You decide what needs a yes.** Vouy shows exactly what will run before it asks.
- **It stays yours.** Files, history and keys live on your computer. A model only gets what it needs for the task.

## Use the AI you like

<a href="https://vo.uy"><img src="docs/images/readme/ai.webp" alt="Vouy surrounded by the logos of the AI services it works with" width="100%"></a>

Sign in with an account you already have, paste a key, or run a model on your own computer. There are 60 to pick from, and you can [add your own](docs/custom-providers.md).

## Get Vouy

Get the installer for **macOS, Windows or Linux** from [vo.uy/download](https://vo.uy/download) or [GitHub Releases](https://github.com/mohameodo/vouy/releases/latest).

Only want the terminal version?

```bash
# macOS and Linux
curl -fsSL https://vo.uy/install | sh
```

```powershell
# Windows
irm https://vo.uy/install.ps1 | iex
```

<details>
<summary><b>Use it from the terminal</b></summary>

<br>

```bash
vouy                                  # start a session
vouy ask "Check the mobile layout"    # ask for one thing
vouy doctor --all                     # check your setup
vouy pr --create                      # open a pull request
```

The [guide](VOUY_GUIDE.md) covers every feature and command.

</details>

<details>
<summary><b>Keyboard shortcuts</b></summary>

<br>

| Keys | What it does |
| --- | --- |
| `Cmd` `N` | Start a new task |
| `Cmd` `K` | Search your tasks |
| `Cmd` `Shift` `P` | Open the command list |
| `Cmd` `J` | Show or hide the side panel |
| `Cmd` `.` | Stop the task |
| `Cmd` `/` | See every shortcut |

On Windows and Linux, use `Ctrl` in place of `Cmd`.

</details>

<details>
<summary><b>Build it yourself</b></summary>

<br>

You need Zig 0.17.1, stable Rust and Bun.

| System | Command | You get |
| --- | --- | --- |
| macOS | `bun run build:mac` | `Vouy.app` and `.dmg` |
| Windows | `bun run build:windows` | `Vouy.exe` and `VouySetup.exe` |
| Linux | `bun run build:linux` | `.AppImage` |

Run the tests with `zig build test-vouy --summary all` and `cargo test --manifest-path app/Cargo.toml`.

More: [Architecture](docs/architecture.md) · [Remote engine](docs/remote-engine.md) · [Desktop notes](app/README.md)

</details>

<br>

<div align="center">

<a href="https://vo.uy"><img src="docs/images/readme/end.webp" alt="The whole Vouy crew sitting on top of the word VOUY" width="100%"></a>

<br><br>

[Website](https://vo.uy) · [Guide](VOUY_GUIDE.md) · [Changelog](CHANGELOG.md) · [Report a problem](https://github.com/mohameodo/vouy/issues/new/choose) · [Contribute](CONTRIBUTING.md) · [Sponsor](https://vo.uy/sponsors)

Made by Woozlit. Open source under the [AGPL-3.0 license](LICENSE).

[Terms](https://vo.uy/terms) · [Privacy](https://vo.uy/privacy) · [Licenses](https://vo.uy/licenses) · [support@vo.uy](mailto:support@vo.uy)

</div>
