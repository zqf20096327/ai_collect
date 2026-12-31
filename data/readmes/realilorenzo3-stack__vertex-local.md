# Vertex

An AI agent and chat for the computer you already have. Vertex runs large open models on an ordinary 8 GB graphics card, or on a MacBook Air, with its own inference engine. Around the model there is an agent built on one idea: on a normal computer the context window is the scarcest resource, so nothing goes into it without a reason.

![Vertex fixing a failing test with Qwen4 35B](immagini/agent.webp)

**1.0.1 fixes the first stable version.** It reads scanned PDFs, keeps long documents whole, and runs every model on its own engine. It has been used at length on one PC and one Mac. If yours is different, [tell us](https://github.com/realilorenzo3-stack/vertex-local/issues) how it goes: that is how we find out where it breaks.

The interface, in the browser and in the terminal, is in English and Italian. It follows the language of your computer, and you can change it in **Settings**. The models answer in the language you write in.

[Leggilo in italiano](README.it.md)

## Download

| | Windows | macOS |
|---|---|---|
| File | [Vertex-1.0.1-windows-setup.exe](https://github.com/realilorenzo3-stack/vertex-local/releases/download/v1.0.1/Vertex-1.0.1-windows-setup.exe) | [Vertex-1.0.1-mac.dmg](https://github.com/realilorenzo3-stack/vertex-local/releases/download/v1.0.1/Vertex-1.0.1-mac.dmg) |
| System | Windows 10 or 11, 64 bit | macOS 14.5 or later |
| Hardware | NVIDIA GTX 16 or RTX with 6 GB or more, driver 580 or later | Apple silicon, M1 or later |
| Memory | 16 GB of RAM | 8 GB, more is better |
| Disk | 3 GB for the engine, plus 7 to 24 GB for a model | 7 to 24 GB for a model |

Everything the program needs is inside, Node included. Don't take the files called "Source code": they are for developers, and don't contain the Vertex engine. Prefer not to install anything? Take [Vertex-1.0.1-windows.zip](https://github.com/realilorenzo3-stack/vertex-local/releases/download/v1.0.1/Vertex-1.0.1-windows.zip), extract it and open `vertex.cmd`.

AMD and Intel graphics and Intel Macs are not supported yet. The SHA-256 of each file is on the [release page](https://github.com/realilorenzo3-stack/vertex-local/releases).

### First start on Windows
1. Open the file you downloaded. The programs are not signed yet, so Windows may warn you: **More info**, then **Run anyway**. Some new PCs have Smart App Control, which blocks unsigned programs without offering a choice.
2. Follow the steps. It doesn't ask for the administrator password, and it puts Vertex on the desktop and in the Start menu.
3. Vertex opens in its own window. On the page **Models**, check that your PC is marked **Suitable** and press **Download** next to the recommended model. The engine comes with it.
4. Press **New chat** and write. The first message waits 15 to 30 seconds while the model loads. Close heavy programs before that: a model wants about 5 GB of free RAM, and with less it can be up to eight times slower.

Closing the window closes Vertex and frees the memory. If your Windows doesn't have WebView2, the part of Edge that shows the page, Vertex opens in the browser instead.

**Updating:** Vertex doesn't look for updates on its own. Close it and open the new installer: chats, settings and models stay. If you used the zip until now, you can delete its folder after installing, because your data isn't in there. **Removing it:** Windows **Settings**, **Apps**. It asks whether to delete chats and models too.

**Already have a GGUF model?** On the page **Models** press **Add a model from this PC** and pick the file. Vertex uses it from where it is, without copying it. If the model is split into parts, keep them in the same folder and pick any one of them, or all. If the browser changed the name of a part (for example by adding "(1)"), Vertex offers to put it right. If the model reads images, keep its `mmproj` file in the same folder. From a terminal: `.\vertex models add FILE`. The commands work in the folder of the zip, or in `%LOCALAPPDATA%\Programs\Vertex\programma` if you installed it.

### First start on macOS
1. Drag Vertex into Applications and open it from there.
2. The app is not signed with a paid Apple account, so macOS will say it cannot verify it. Press **Done**, then go to **System Settings**, **Privacy & Security**, scroll down and press **Open Anyway**. You only do this once.
3. On the page **Models** press **Download** next to the recommended model, then **New chat**.

With 8 GB, close other programs first, above all the browser.

## What to expect
Tokens per second while writing. PC: GeForce RTX 5060 with 8 GB, 16 GB of RAM. Mac: MacBook Air M2 with 8 GB.

| Model | Download on PC | PC | Mac |
|---|---|---|---|
| Qwen4 35B A3B | 24.3 GB | 47–78 | 11–15 |
| Gemma 4 26B A4B | 15.4 GB | 47–90 | 10.9 |
| Inkling 2 Mini | 9.8 GB | 56–70 | 7.5 |
| Ternary Bonsai 2.5 27B | 6.9 GB | 54–110 | not available |

Against llama.cpp b13718 with the same files, on that PC, Vertex writes about 1.3 times faster with Qwen4 35B and twice as fast with Inkling 2 Mini. It reads 2.2 and 1.9 times faster. The weights are the same files, untouched.

**Every model runs on the Vertex engine**, including one released yesterday. The ones above have settings we measured. For the others, Vertex asks its engine how much memory they need and works the settings out the first time, so they may run a little below their best. A brand-new architecture needs an engine update first, as with anything built on llama.cpp. The official llama.cpp is only a spare: it steps in when our engine can't open a model, and Vertex tells you.

Models of 20 to 76 GB also run on the PC, reading from the SSD what does not fit in memory: Nemotron 3.5 Bolt 74B at 12–16 tokens per second, Qwen3.8 Flash-Next at 4–7.

### Larger windows
Qwen4 35B on the same PC. The first column is the window Vertex picks when enough RAM is free.

| Tokens per second | 131,072 | 262,144 | 524,288 |
|---|---|---|---|
| Writes, short chat | 74 | 68 | 59 |
| Writes, 37,000 tokens in memory | 70 | 69 | 52 |
| Reads new text | 2,190–2,270 | 1,720–2,150 | 1,340–1,770 |

Filling the largest window takes about 6 minutes, the first time only. After that a question starts in under a second. Above 131,072 tokens the chat is kept in 4 bits instead of 8, with a small measured loss.

## What it does
- **Works on a folder**: reads, searches, edits and runs commands. It asks first, shows every changed line, and can undo. Undo skips files over 10 MB and, when a command made the change, files ignored by git and the `dist` and `build` folders.
- **Keeps the context small**: instructions and tools take 375 tokens with Qwen4 and 941 with Inkling when a project is open, about 40 in a plain chat. When the window fills, it condenses it while you read.
- **Documents**: a file you attached to one chat is there for the others too. Pick it from the paperclip, type `@` and its name, or use `/attach` in the terminal. If your question is about it, Vertex offers to reopen it. Delete the chat and the document goes with it.
- **Large projects**: the context window goes up to 524,288 tokens with Qwen4 35B and 262,144 with Inkling. You choose it in **Settings** or with `/window` in the terminal. The automatic window grows by itself when an attached document wouldn't fit. Above 131,072 tokens performance may drop: see [Larger windows](#larger-windows).
- **Reads** PDF, Word, Excel, PowerPoint, code and images. Scanned PDFs go through the text recognition built into Windows or macOS, offline; a few letters may come out wrong.
- **Window, browser or terminal**: with the same chats and the same model in memory. After installing, **Vertex in the terminal** is in the Start menu; in the zip, open `vertex.cmd` for the browser and `terminale.cmd` for the terminal.
- **Agents**: the model can split a job among sub-agents, or you start one yourself by typing `@agent` and the task, and keep chatting while it works. Each starts with an empty context and brings back only its report. With Qwen4 35B up to four work at the same time; with models that gain nothing from it they take turns.
- **Commands, MCP connections, an OpenAI-compatible endpoint**: all off until you turn them on.

## Before you use it
- The models are heavily compressed and make mistakes. Check what matters.
- If you give Vertex a folder, it can change files and run commands with your permissions. Read what you approve.
- A document, a file or a page can hide orders for the model, such as putting pieces of your files into an address and opening it. When a chat has files, documents or connections, Vertex asks before opening any address the model made up itself, and warns you when a text looks like it is giving orders. This lowers the risk, it does not remove it: keep the web off when the files are confidential. It is off by default.
- "Abliterated" models, with their refusals removed, also obey hidden orders far more easily: in our tests one followed 12 out of 12, while Qwen4 35B followed none of 20. Keep confirmations on with them.
- Chats and documents are not sent anywhere else. Vertex goes online to download the engine and the models (GitHub, Hugging Face), to search the web if you turn that on (DuckDuckGo), and for the connections you add. No account, no telemetry.

## If something goes wrong
On the page **Models** press **Copy report** and paste it into a [new issue](https://github.com/realilorenzo3-stack/vertex-local/issues/new/choose). It holds the technical details of the computer, not your chats or your name. If the page does not open, run `.\vertex check` in a terminal in the Vertex folder (`%LOCALAPPDATA%\Programs\Vertex\programma` if you installed it).

Found a security problem? Please use [private reporting](https://github.com/realilorenzo3-stack/vertex-local/security/advisories/new) instead of an issue.

## Run it from source
You need Node 24 or later.

```
npm ci
node bin/vertex.js        # browser
node bin/vertex.js chat   # terminal
npm test
```

Without the Vertex engine it falls back to the official llama.cpp, which is slower. To build ours: [`motore/windows/compila.cmd`](motore/windows/LEGGIMI.md) (Visual Studio Build Tools 2022, CUDA 13.5) or [`motore/macos/compila.sh`](motore/macos/LEGGIMI.md). Both apply a patch to llama.cpp b13718. Code comments and technical notes are in Italian.

| Folder | What is in it |
|---|---|
| `src/`, `bin/` | The agent, the context rules, the server, the terminal interface |
| `ui/` | The browser interface |
| `motore/` | The engine: our patches to llama.cpp, build scripts, how it works |
| `pacchetto/` | Builds the packages |
| `test/`, `bench/` | Automatic tests, and tasks for real models |

## Licence
[MIT](LICENSE), © 2026 Lorenzo Reali. The engine is built on [llama.cpp](https://github.com/ggml-org/llama.cpp), also MIT. Its notice is in [motore/LICENSE-llama.cpp.txt](motore/LICENSE-llama.cpp.txt). The packages list every other library in `LICENZE.txt`. Models are not part of this project and each has its own licence.
