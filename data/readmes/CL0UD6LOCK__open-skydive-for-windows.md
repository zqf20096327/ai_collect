<div align="center">

<img src="docs/icon.png" alt="" width="64">

# OpenSkydive for Windows

**Type or speak a task. Watch a second cursor work across your Windows apps.**<br>
Pause to change the plan or press **Esc** to take over.<br>
<sub>An independent, open-source Computer Use agent inspired by Skydive.</sub>

### [↓ Download for Windows 11 x64 · MSI](https://github.com/CL0UD6LOCK/open-skydive-for-windows/releases/latest/download/OpenSkydive-Setup-x64.msi)

[简体中文](README.zh-CN.md) · [Quick start](#install-and-try-it) · [API setup](#connect-a-model) · [Releases](https://github.com/CL0UD6LOCK/open-skydive-for-windows/releases) · [MIT](LICENSE)

<img src="docs/aim-trainer.gif" width="100%" alt="A second cursor follows targets in Aim Trainer.">

**“Finish Aim Trainer on this page.”**<br>
**30 targets · 223 ms per target**<br>
The model identifies the target. OpenSkydive tracks and clicks locally without a model call per click.

</div>

## See it in action

| Wait for the signal | Recover from a wrong turn |
| --- | --- |
| [![Reaction test with a pause between rounds](docs/reaction-time.gif)](docs/reaction-time.gif) | [![Slow Roads gameplay with the recorded keys highlighted](docs/road-recovery.gif)](docs/road-recovery.gif) |
| **Reaction Time** · **148 ms average over 5 rounds**. Click on green, continue between rounds and stop at the final score. | **Slow Roads** · On grass, the agent brakes, presses R to reset and accelerates again. |

<sub>Aim Trainer and Reaction Time on Human Benchmark, recorded in Edge. The cursor is enlarged and interpolated between logged clicks. Clips are cropped and retimed. Scores come from the site.</sub>

| Play two cards, leave the turn open | Carry a result across apps |
| --- | --- |
| [![Drag Strike to the rightmost enemy, then play Defend](docs/spire-turn.gif)](docs/spire-turn.gif) | [![Calculate, write the result in Notepad and recall it in chat](docs/handoff.gif)](docs/handoff.gif) |
| **Slay the Spire 2** · The hand shifts after Strike. The agent finds Defend and gains 5 Block. | **Calculator → Notepad** · Round √30 to **5.477**, write it down, then ask “What was that number?” |

<details>
<summary><b>Six more demos</b> · Chrome, Excel, targeting and steering</summary>

| Follow a moving tab in Chrome | Rank seven teams in Excel |
| --- | --- |
| [![A tab moves from sixth to fifth on a local test page](docs/browser.gif)](docs/browser.gif) | [![Create and verify a sorted workbook in desktop Excel](docs/spreadsheet.gif)](docs/spreadsheet.gif) |
| **Calculator · Click 48 × 25** | **Slay the Spire 2 · Target the lowest HP** |
| [![Magnified pointer in Calculator](docs/cursor.gif)](docs/cursor.gif) | [![Aim Twin Strike at the enemy with 8 HP](docs/spire-target.gif)](docs/spire-target.gif) |
| **Test window · Avoid a barrier** | **Test window · Center a 3D object** |
| [![Steer around the wall with arrow keys](docs/tracking.gif)](docs/tracking.gif) | [![Adjust a 3D viewport with short key presses](docs/viewport.gif)](docs/viewport.gif) |

The tab demo uses a local page. Excel uses desktop automation.

</details>

<sub>Edited recordings and screenshot replays include input overlays. Click a thumbnail to enlarge.</sub>

## Install and try it

1. Check the unsigned MSI’s SHA-256 against the [release notes](https://github.com/CL0UD6LOCK/open-skydive-for-windows/releases/latest). Install and launch from Start.
2. In **… → ⚙**, [connect a model](#connect-a-model). Set menus, replies and speech under **Language → English / 简体中文**.
3. Try “Start a plain text draft with a three-item packing list.” Then say “Add a fourth item.” You can name an app, refer to the current page or let OpenSkydive pick a local tool.

| Shortcut | Action |
| --- | --- |
| Ctrl + Alt + Space | Show the bar or pause to add instructions |
| Enter / Shift + Enter | Send / new line |
| Ctrl + M / Ctrl + H | Dictation / chat history |
| Esc | Stop without undoing earlier actions |

Dictation requires a matching Windows speech pack and microphone access.

## Connect a model

**Already set a key in Windows?** Restart the app. OpenSkydive checks saved settings first, then `OPENSKYDIVE_BASE_URL`, `DEEPSEEK_API_KEY` and `OPENAI_API_KEY`.

| Provider | Windows environment variable | Default model · override |
| --- | --- | --- |
| [DeepSeek](https://platform.deepseek.com/api_keys) | `DEEPSEEK_API_KEY` | `deepseek-flash` · `DEEPSEEK_MODEL` |
| [OpenAI](https://platform.openai.com/api-keys) | `OPENAI_API_KEY` | `gpt-4.1-mini` · `OPENAI_MODEL` |
| OpenAI-compatible | `OPENSKYDIVE_BASE_URL` + `OPENSKYDIVE_API_KEY` | `OPENSKYDIVE_MODEL` |

- **DeepSeek** automatically adjusts reasoning for each step. Simple actions stay fast. Complex plans, unfamiliar screens and retries can take longer and use more tokens. The selected model stays the same.
- For **manual setup**, select a provider and enter the model ID and key. For remote gateways include the HTTPS base URL without `/chat/completions`.
- For **local models**, start [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/), then select **Find local models**. Choose a JSON-capable chat model.
- **Test connection** checks JSON and may incur charges. Vision requires `image_url`. **Save locally** encrypts credentials for your Windows account.

## Privacy and control

**Automatic vision is on by default.** Your provider may receive target-window images, instructions, recent chat, enabled memories and control labels. To resolve requests like “scroll down here”, it can also receive the current and previous target process names. Turn off **Use screenshots when controls are insufficient** for text-only models. Control metadata still goes to the provider.

Foreground actions can send messages or edit files without another prompt. Some games need **Use primary mouse for drags and canvas marks**.

In a workflow, “this page” refers to the window you started from. When you ask to save a screenshot in a new Word document, OpenSkydive captures the visible page and writes a DOCX to `%USERPROFILE%\Documents\OpenSkydive`.

You can also ask it to draw on a blank canvas and send the result while another task keeps running. OpenSkydive checks the new strokes against the original canvas, shows a cropped preview, and prepares a temporary PNG for the named recipient. The receiving app must support pasting files.

## Updates and source

**Auto-update** checks GitHub at launch and every six hours, verifies SHA-256 and installs on exit. Disable it in Settings.

Build on Windows with PowerShell 7 and the .NET 10 SDK.

```powershell
dotnet build src/OpenSkydive -c Debug -o artifacts/dev
./packaging/build-msi.ps1
```

[Tests and publishing](packaging/README.md) · [Detailed guide in Chinese](docs/guide.zh-CN.md)

[MIT License](LICENSE) · Unaffiliated with Skydive.
