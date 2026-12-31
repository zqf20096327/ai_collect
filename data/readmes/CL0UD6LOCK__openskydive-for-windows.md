<div align="center">

<img src="docs/icon.png" alt="" width="64">

# OpenSkydive for Windows

**Type or speak a task. Watch a second cursor work across your Windows apps.**<br>
Pause to change the plan or press **Esc** to take over.<br>
<sub>An independent, open-source Computer Use agent inspired by Skydive.</sub>

### [↓ Download for Windows 11 x64 · MSI](https://github.com/CL0UD6LOCK/openskydive-for-windows/releases/latest/download/OpenSkydive-Setup-x64.msi)

[简体中文](README.zh-CN.md) · [Quick start](#install-and-try-it) · [API setup](#connect-a-model) · [Releases](https://github.com/CL0UD6LOCK/openskydive-for-windows/releases) · [MIT](LICENSE)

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

If update checks stopped working after the repository rename, install the [latest MSI](https://github.com/CL0UD6LOCK/openskydive-for-windows/releases/latest) manually once the update fix ships.

1. Check the unsigned MSI’s SHA-256 against the [release notes](https://github.com/CL0UD6LOCK/openskydive-for-windows/releases/latest). Install and launch from Start.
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

**Already set a key in Windows?** Restart the app. OpenSkydive checks saved settings first, then `OPENSKYDIVE_BASE_URL`, `DEEPSEEK_API_KEY` and `OPENAI_API_KEY`, then the remaining provider keys in table order.

| Provider | Windows environment variable | Default model · override |
| --- | --- | --- |
| [DeepSeek](https://platform.deepseek.com/api_keys) | `DEEPSEEK_API_KEY` | `deepseek-flash` · `DEEPSEEK_MODEL` |
| [OpenAI](https://platform.openai.com/api-keys) | `OPENAI_API_KEY` | `gpt-4.1-mini` · `OPENAI_MODEL` |
| Claude · Anthropic | `ANTHROPIC_API_KEY` | `claude-sonnet-4-6` · `ANTHROPIC_MODEL` |
| Gemini · Google | `GEMINI_API_KEY` | `gemini-3.8-flash` · `GEMINI_MODEL` |
| Qwen · CN | `DASHSCOPE_API_KEY` | `qwen3-vl-plus` · `DASHSCOPE_MODEL` |
| Qwen · Singapore | `DASHSCOPE_INTL_API_KEY` | `qwen3-vl-plus` · `DASHSCOPE_INTL_MODEL` |
| Kimi · CN | `MOONSHOT_API_KEY` | `kimi-k3.1-pro` · `MOONSHOT_MODEL` |
| Kimi · Global | `MOONSHOT_INTL_API_KEY` | `kimi-k3.1-pro` · `MOONSHOT_INTL_MODEL` |
| GLM · BigModel CN | `ZHIPUAI_API_KEY` | `glm-5v-turbo` · `ZHIPUAI_MODEL` |
| GLM · Z.AI | `ZAI_API_KEY` | `glm-4.6v` · `ZAI_MODEL` |
| Doubao · Volcengine | `ARK_API_KEY` | Model or endpoint ID · `ARK_MODEL` |
| Grok · xAI | `XAI_API_KEY` | `grok-4.3` · `XAI_MODEL` |
| Mistral | `MISTRAL_API_KEY` | `mistral-small-latest` · `MISTRAL_MODEL` |
| Groq | `GROQ_API_KEY` | `qwen/qwen3.8-27b` · `GROQ_MODEL` |
| SiliconFlow · CN | `SILICONFLOW_API_KEY` | `Qwen/Qwen3-VL-32B-Instruct` · `SILICONFLOW_MODEL` |
| OpenRouter | `OPENROUTER_API_KEY` | `openai/gpt-4.1-mini` · `OPENROUTER_MODEL` |
| OpenAI-compatible | `OPENSKYDIVE_BASE_URL` + `OPENSKYDIVE_API_KEY` | `OPENSKYDIVE_MODEL` |

- **DeepSeek** automatically adjusts reasoning for each step. Simple actions stay fast. Complex plans, unfamiliar screens and retries can take longer and use more tokens. The selected model stays the same.
- For **manual setup**, select a provider and enter the model ID and key. For remote gateways include the HTTPS base URL without `/chat/completions`.
- For **local models**, start [Ollama](https://ollama.com/) or [LM Studio](https://lmstudio.ai/), then select **Find local models**. Choose a JSON-capable chat model.
- **Vision models**. Pick a multimodal model available to your account. Use **Test connection** for JSON and **Test vision** for image input. Both may incur charges. The second check sends a random color chart without capturing your screen. Enable **Auto vision** for desktop tasks. The model must understand text and pictures and return JSON. Passing this check does not establish pointing accuracy.
- Claude uses native Messages. Other presets use Chat Completions. For a self-hosted VLM choose the compatible provider, enter its base URL (usually ending in `/v1`) and model ID. Omit `/chat/completions`.
- Match Qwen and Kimi keys to the correct region. Manually selecting Gemini also supports `GOOGLE_API_KEY`. Model suggestions are editable and availability varies by account and region. **Save locally** encrypts the selected profile for your Windows account.

## Privacy and control

After a task error, the app replaces one local report at `%LOCALAPPDATA%\OpenSkydive.Win\last-failure.json`. It contains the version, timing, progress counters, exception type and internal method names. It excludes prompts, chat content, images and file paths. The app never uploads this report.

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
