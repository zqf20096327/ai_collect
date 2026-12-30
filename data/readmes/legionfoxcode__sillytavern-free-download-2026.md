<p align="center"><img src="screenshots/logo.png" alt="SillyTavern 2026 logo" width="96"></p>
<h1 align="center">SillyTavern 2026</h1>
<p align="center">Local web UI for LLM roleplay and prompting, with character cards, lorebooks, presets and connections to local or cloud models</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-MPL--2.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-1.20.1-informational">
</p>

<p align="center"><a href="#screenshots">Screenshots</a> · <a href="#features">Features</a> · <a href="#how-to-install">How to install</a> · <a href="#requirements">Requirements</a> · <a href="#faq">FAQ</a></p>

<p align="center">
  <a href="https://software-expert.cc/download_sillytavern-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

SillyTavern is a locally installed chat frontend for text generation models, image generators and TTS backends. It began in February 2023 as a fork of TavernAI 1.2.8 and has grown into a project with more than 300 contributors and roughly 37k stars on GitHub. Nothing is hosted for you: Node.js runs a small server on your machine, a browser tab opens the interface, and every character card, chat log and preset stays on your disk.

The current release is 1.20.1, pushed on 20 December 2026, a one-line fix for a symlink error that interrupted the 1.20.0 update on some machines. The 1.20.0 release is the big one: OpenAI, Anthropic and Google model entries were refreshed, custom API providers can now be registered by extensions and stored in Connection Profiles, and World Info filters gained one-of, required and excluded logic for characters, tags and personas. Chat Completion sources also picked up an Additional Parameters field, and STscript gained /custom-css, /additional-parameters and /openrouter-providers.

Two security changes in 1.20 are worth reading before the first start. Requests to private network addresses are blocked by default when SillyTavern listens on the network or has user accounts, so a backend on another machine, say at 192.168.1.20, needs an entry in config.yaml under privateAddressWhitelist; localhost is untouched. Reverse proxy headers such as X-Forwarded-For are only accepted from addresses listed in forwardedHeaders.trustedProxies. World Info character filters are saved in a new format that 1.19 cannot read, so back up lorebooks before updating.

On Windows the documented route is git clone of the release branch plus Start.bat, or the SillyTavern Launcher, or GitHub Desktop, or the npm package npx sillytavern@latest. Node.js 20 is the hard floor and 26.15.1 or newer is recommended; Windows 7 cannot run it at all. Install outside Program Files and don't start Start.bat as administrator. The screenshots below come from the official documentation and show the chat view and the World Info editor.

## Screenshots

![SillyTavern chat window with the character list on the right, text completion presets and sampler sliders on the left, and a sample conversation with an AI assistant](screenshots/sillytavern-2026-1.jpg)

![SillyTavern World Info editor showing lorebook entries, primary keywords, insertion position, depth, order and the one-of, required and excluded filter controls](screenshots/sillytavern-2026-2.jpg)

<p align="center">
  <a href="https://software-expert.cc/download_sillytavern-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Features

- **Character cards:** Characters live as cards holding a name, description, personality, scenario, first message and example dialogues, with an avatar attached. Cards import from PNG or JSON, the editor splits fields into tabs, and a character list with tags, folders and favorite slots keeps a large collection navigable.
- **World Info lorebooks:** Lorebook entries fire on keywords and inject text into the prompt at a chosen position and depth. You set scan depth, recursion behaviour, group scoring and now, since 1.20, filters that match one of, require or exclude specific characters, tags and personas.
- **Prompt control:** The Advanced Formatting panel exposes the context template, instruct template, story string, system prompt, stop sequences and token padding. Presets switch per character or per chat, and everything is visible in one editor instead of hidden behind defaults.
- **Model backends:** Chat Completion sources cover OpenAI, Anthropic, Google Gemini and Vertex, OpenRouter, NanoGPT, Fireworks, DeepSeek, GLM, MiniMax and any OpenAI-compatible endpoint. Text Completion covers KoboldAI, Ollama, llama.cpp, Tabby and more. 1.20 refreshed the model lists for GPT-6 and GPT-6.1, Claude 5.5, Gemini 4 and GLM-5.4, and let extensions register their own providers.
- **Connection Profiles:** A profile bundles a provider, model, endpoint and sampling settings so you can jump between a cloud model and a local one in two clicks. Since 1.20 the selected OpenRouter providers ride along with the profile.
- **STscript and slash commands:** Chat input accepts slash commands such as /ask, /inject, /trimstart, /regex-preset and now /custom-css, /additional-parameters and /openrouter-providers. Commands chain into macros, quick replies and QR buttons, which turns routine prompt work into a one-line trigger.
- **Extensions:** Built-in and third-party extensions add vector storage with document retrieval, image generation through custom OpenAI-compatible and MiniMax endpoints, TTS through Fish Audio, VoxSherpa and ElevenLabs v4, translation, summarization, regex rewriting and sprite packs.
- **Multi-user and remote access:** User accounts with an admin allow several people to use one install with separate chats and settings. Logging out now ends sessions on all devices, and the 1.20 private address filter closes the path from an open instance to internal services unless you whitelist a range.

## What's new in 1.20.1

- **Character cards**
- **World Info lorebooks**
- **Prompt control**
- **Model backends**

## How to install

1. Install Node.js 20 or newer, then clone the release branch into a folder of your own such as C:\MySpecialFolder: git clone https://github.com/SillyTavern/SillyTavern -b release
2. Open the folder and double-click Start.bat. The first run installs the npm dependencies, builds the web assets and starts the server; a browser tab opens on the interface.
3. Pick an API from the plug icon: a local Ollama or llama.cpp server on 127.0.0.1, or a cloud key. If the backend sits on another machine, add its range to privateAddressWhitelist in config.yaml first.
4. Create a character or import a card, drop a lorebook into World Info if you have one, and load a prompt preset. Connections, presets and sampling settings can be saved together as a Connection Profile.
5. Press Send and the reply streams into the chat. Use the author's note, sliders for samplers in the left panel and /commands in the input to shape the next reply.
6. To update, click the update button in the server console or run git pull in the folder. Back up the data directory first; lorebook filters written by 1.20 cannot be read by 1.19.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows 10 or 11, x64; Windows 7 is not supported because Node.js 20 cannot run there | Windows 11 24H2 or 25H2 |
| Runtime | Node.js 20 or newer, latest LTS recommended | Node.js 26.15.1 or newer, as noted in the 1.20.0 release notes |
| Git | Git for Windows for the clone install; GitHub Desktop or the Launcher bundles its own path | Git for Windows from the official installer or winget |
| Memory | 4 GB RAM is enough for the interface itself | 8 GB or more when a browser tab, chat history and local inference share the machine |
| Disk Space | About 400 MB for the repository, dependencies and data folder | SSD with room for character cards, lorebooks, sprite packs and backups |
| GPU | Not needed: SillyTavern only talks to a model backend over HTTP | NVIDIA 3000-series with 6 GB VRAM or more if you run the model locally |
| Network | Loopback connection to a local backend, plus HTTPS to cloud providers if you use them | Localhost backend, with the private address whitelist set in config.yaml for a remote one |

## Compatibility

- Windows 10 and 11 x64 through the git clone plus Start.bat route, the SillyTavern Launcher or GitHub Desktop
- Local backends: Ollama, llama.cpp, KoboldAI, Tabby, Oobabooga text-generation-webui and any OpenAI-compatible server
- Cloud backends: OpenAI, Anthropic, Google Gemini and Vertex, OpenRouter, NanoGPT, Fireworks, DeepSeek, GLM and MiniMax
- Optional extensions: vector storage, image generation, TTS, translation and summarization
- Runs the same way on Linux, macOS, Android through Termux, Docker and Replit

## FAQ

<details>
<summary>Is SillyTavern free?</summary>

Yes. It is a community project with a public repository and no paid tier. It is only an interface, so the cost you may pay is to whichever model provider you connect: a local model costs nothing but hardware, while cloud keys bill per token.

</details>

<details>
<summary>Which Node.js version do I need?</summary>

Node.js 20 is the minimum and the official docs call the latest LTS version the safe choice. The 1.20.0 release notes recommend 26.15.1 or newer. Windows 7 is out of the question because Node.js 20 will not run on it.

</details>

<details>
<summary>Do I need a GPU?</summary>

No. The interface is a Node.js server plus a browser tab. A GPU only matters if you want to run the language model locally, where the docs suggest an NVIDIA 3000-series card with at least 6 GB of VRAM.

</details>

<details>
<summary>Why do requests to my LAN address fail after the update?</summary>

Version 1.20 blocks requests to private network addresses when SillyTavern listens on the network or has user accounts. Add the range to privateAddressWhitelist in config.yaml, for example 192.168.0.0/16. Connections to localhost are not affected.

</details>

<details>
<summary>What does 1.20.1 change over 1.20?</summary>

Only one thing: it fixes an update failure with the message about being unable to create the .claude/skills symlink. If your update already stopped there, run git fetch and git reset --hard origin/release inside the install folder.

</details>

<details>
<summary>Where are my characters and chats stored?</summary>

In standalone mode everything sits in the data folder next to the installation, with config.yaml beside it. Installations made from the npm package run in global mode and use %APPDATA%\SillyTavern on Windows. Copy that folder before a major update or reinstall.

</details>

<details>
<summary>Can I reach SillyTavern from another computer?</summary>

Yes, through the listen setting and user accounts, or a reverse proxy. In 1.20 a proxy on another host must be listed in forwardedHeaders.trustedProxies for its headers to be believed, and remote backends need an entry in the private address whitelist.

</details>

<details>
<summary>Which branch should I run?</summary>

release, which is updated roughly once a month and is what the 1.20.x versions come from. staging gets changes several times a day and can break, while vibely carries larger unfinished features and should live in a separate folder with your data backed up.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cc/download_sillytavern-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## Credits

This guide and its screenshots were prepared by independent maintainers. Windows is a trademark of Microsoft Corporation. All product names, logos, and brands are property of their respective owners.

## License

Released under the MPL-2.0 License. Copyright (c) 2026 Hannah Weiss.
