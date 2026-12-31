<div align="center">
  <img src="assets/miao-animated.svg" alt="Miao" width="136">
  <h1>Miao</h1>
  <p><b>AI writing and editing for Obsidian</b></p>
  <p>English | <a href="README.zh-CN.md">中文</a> · <a href="#install-obsidian-edition">Install</a> · <a href="#current-host--roadmap">Roadmap</a> · <a href="docs/guide.en.md">Guide</a> · <a href="docs/guide.en.md#data-and-permissions">Data &amp; Permissions</a> · <a href="https://github.com/gofenix/miao/issues/new/choose">Feedback</a></p>
  <p><a href="https://community.obsidian.md/plugins/miao"><b>Install Miao from Obsidian Community Plugins</b></a></p>
</div>

Miao is an open-source Obsidian plugin for writing Markdown with Claude Code, Codex, Pi, Antigravity, and OpenCode.

Select a sentence and ask `@Claude` or `@Codex` for feedback in the margin. Type `/ai` to rewrite a passage in place, or open vault chat to find related notes and edit several files together.

Keep writing while an agent edits the same note. If your edits conflict, Miao keeps your text and saves the agent’s version as a draft. Miao uses your existing CLI login and model settings, with no separate account or proxy.

<img src="assets/co-writing.en.png" width="1040" alt="Codex suggests a gesture for a farewell scene in a comment beside the highlighted sentence in The Last Ferry.">

[Watch the comment workflow in Obsidian](docs/promo/media/en.gif)

**Language support.** Starting with 0.1.3, Miao follows Obsidian’s language. Chinese locales use Simplified Chinese, and all other locales use English.

## Features

- **Inline co-writing** — Type `/ai` (or open from the command palette) to continue from your cursor or rewrite a selection in place.
- **Margin comments** — Select a passage and `@Claude`, `@Codex`, or another teammate to discuss and edit right beside the text. Multiple agents can join the same thread with their own sessions, or save a note just for yourself.
- **Simultaneous editing** — Keep editing while an agent writes. Changes apply directly to your note; if you both touch the same passage, a three-way merge keeps your text and saves the agent's edit as a draft so you can iterate in place.
- **Authorship & undo** — Each paragraph shows who last edited it (you or an agent). Hover recent edits to inspect the run, ask for adjustments, or undo.
- **Vault chat** — Click the cat icon to search older notes, gather context, or edit multiple files in one conversation.
- **Follow-ups** — The cat icon quietly indicates new replies or items needing attention. You can also ask an agent to keep an eye on a note over the next few days and report back if something changes.

## Supported Agents

Miao runs locally installed CLI agents using your existing login and model configuration:

- **Pi** (`pi`)
- **Claude Code** (`claude`)
- **Codex** (`codex`)
- **Antigravity** (`agy acp`)
- **OpenCode** (`opencode acp`)

## Current Host & Roadmap

- **Available now — Obsidian Desktop (0.1.12)** — All features above for Obsidian Desktop 1.8.7+.
- **Next — Standalone Desktop App** — Open any local Markdown folder directly (compatible with existing Obsidian vaults, zero migration), built on the same host-agnostic core (`src/core`) and agent runtime (`src/runtime`).

## Install (Obsidian Edition)

Requires Obsidian Desktop 1.8.7+ and at least one supported CLI working in your terminal.

> [!IMPORTANT]
> Miao runs the AI CLIs signed in on your machine. **Full Access** is enabled by default, allowing agents to run commands or read/write files outside your vault. You can turn it off at the bottom of Miao's settings. Consider trying it in a test vault first — see [Data & Permissions](docs/guide.en.md#data-and-permissions).

### Community plugins (recommended)

1. In Obsidian, open **Settings → Community plugins → Browse** and search for **Miao** (or visit [Miao on Obsidian Community](https://community.obsidian.md/plugins/miao)).
2. Click **Install**, then **Enable**.
3. Open **Settings → Miao** to check your detected CLI agents (or set a custom CLI path).

<details>
<summary>Manual install</summary>

1. Download the three files from the latest [GitHub Release](https://github.com/gofenix/miao/releases) (or extract them from the repository archive).
2. Create a `miao` folder inside your vault's `.obsidian/plugins/` directory and copy them in. Upgrading from the old `miao-obsidian` ID? See the [migration guide](docs/guide.en.md#upgrading-from-miao-obsidian).

   ```text
   miao/
   ├── manifest.json
   ├── main.js
   └── styles.css
   ```

3. Restart Obsidian, enable **Miao** under **Settings → Community plugins**, then open **Settings → Miao** to check detected CLIs.

</details>

## Privacy, Network & Local Access

- **Network use & accounts** — Miao itself makes no direct external network requests and collects no telemetry or analytics. It invokes your locally installed AI CLI (`Pi`, `Claude Code`, `Codex`, `Antigravity`, or `OpenCode`), which sends prompts and referenced note context to the model provider you configured using your own account or API credentials.
- **Files outside the vault** — In addition to commands or files an agent may access while **Full Access** is enabled (configurable at the bottom of Settings), Miao extracts its bundled helper scripts (`miao-history.cjs`, `miao-history-pi.js`) to `~/.config/miao/helpers/` and uses temporary directories in your OS temp folder for diffing, undo, and turn-scoped MCP tool IPC.

## Development

Requires Node.js 20+.

```sh
npm ci
npm run typecheck
npm run build
npm test
npm run preview
```

Open `preview/dist/index.html` after `npm run preview` to explore the standalone CodeMirror 6 workspace prototype with mock agents. See [Guide](docs/guide.en.md#development) for full verification details.

## Acknowledgments

Inspired by [T3 Code](https://github.com/pingdotgg/t3code) — its idea of driving the AI CLIs already signed in on your machine and collaborating across multiple agents in one workspace directly shaped Miao.

## License

[MIT](LICENSE)
