<div align="center">
  <img src="./apps/extension/public/icon/128.png" width="84" height="84" alt="Limid logo" />
  <h1>Limid</h1>
  <p><strong>Translate, look up, and rewrite text where you read — with your own AI provider.</strong></p>
  <p>
    <a href="https://github.com/limkim0530/limid/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/limkim0530/limid/ci.yml?style=flat-square&amp;label=CI" alt="CI" /></a>
    <a href="https://chromewebstore.google.com/detail/cfjamomfbjcjaajibieibjllpaifkmoj"><img src="https://img.shields.io/chrome-web-store/v/cfjamomfbjcjaajibieibjllpaifkmoj?style=flat-square&amp;label=Chrome%20Web%20Store&amp;color=2563eb" alt="Chrome Web Store" /></a>
    <a href="https://microsoftedge.microsoft.com/addons/detail/gejdpbcaekeoenmbepfclfbcaojelijo"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fmicrosoftedge.microsoft.com%2Faddons%2Fgetproductdetailsbycrxid%2Fgejdpbcaekeoenmbepfclfbcaojelijo&amp;query=%24.version&amp;prefix=v&amp;style=flat-square&amp;label=Edge%20Add-ons&amp;color=2563eb" alt="Microsoft Edge Add-ons" /></a>
    <img src="https://img.shields.io/badge/BYOK-Local--first-0ea5e9?style=flat-square" alt="BYOK · Local-first" />
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License: MIT" /></a>
  </p>
  <p>
    <strong>English</strong> · <a href="./README.zh-CN.md">简体中文</a>
  </p>
  <p>
    <a href="#features">Features</a> ·
    <a href="#screenshots">Screenshots</a> ·
    <a href="#providers">Providers</a> ·
    <a href="#install">Install</a> ·
    <a href="#shortcuts">Shortcuts</a> ·
    <a href="#privacy--security">Privacy</a> ·
    <a href="#development">Development</a>
  </p>
  <br />
  <img src="./assets/screenshots/en/01-selection-translation.png" width="880" alt="Limid selection translation card beside highlighted text on a web page" />
</div>

<br />

Limid is an open-source browser extension for translating, looking up, and rewriting selected text directly on the page you are reading. Its name comes from *limpid* and *lucid*.

- **Bring Your Own Key (BYOK).** No accounts, no subscriptions, and no developer proxy server. Requests go straight from your browser to the AI provider or local model you configure.
- **Local-first and transparent.** Settings, history, and saved words stay in your browser. Optional backups and WebDAV sync always encrypt API keys with your own passphrase.
- **Lightweight by design.** Strict bundle budgets keep the page script under `25 KiB` gzip. Markdown, math, code highlighting, and on-device OCR load only when needed.
- **Built to blend in.** English and Simplified Chinese UI, light and dark modes, custom dual-color themes (accent + background tint), and per-site rules.

## Screenshots

<table>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/screenshots/en/02-dictionary-and-context.png" alt="Dictionary entry and contextual word lookup side by side" /><br />
      <strong>Dictionary &amp; contextual word lookup</strong><br />
      Structured entries for single words, or look up a word using its surrounding sentence.
    </td>
    <td align="center" width="50%">
      <img src="./assets/screenshots/en/03-image-and-area-ocr.png" alt="Area capture overlay translating text on a poster" /><br />
      <strong>Capture &amp; translate text in images</strong><br />
      Drag over posters, slides, or PDFs — recognize on-device or with a vision model.
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="./assets/screenshots/en/04-vocabulary-highlights.png" alt="Vocabulary highlights on an article alongside the side panel vocabulary list" /><br />
      <strong>Vocabulary book &amp; webpage highlights</strong><br />
      Highlight saved words while reading, review anytime, and export to CSV or Anki.
    </td>
    <td align="center" width="50%">
      <img src="./assets/screenshots/en/05-custom-themes-and-workspace.png" alt="Custom dual-color theme picker in Settings beside the matching dark side panel" /><br />
      <strong>Custom dual-color themes &amp; side panel</strong><br />
      Tune accent and background colors for light or dark mode across Settings and the side panel.
    </td>
  </tr>
</table>

## Features

### Selection Translation & Side Panel
- Select text on any web page to open a floating card right beside it, with pin, resize, and remembered placement.
- Send longer passages to the side panel workbench to read, edit, and compare side by side.
- Replace selected text directly inside `<input>` and `<textarea>` fields with the result.
- Render streamed responses with Markdown, syntax-highlighted code blocks, and KaTeX math loaded on demand.

### Built-in & Custom Actions
- Ready-to-use actions: **Translate**, **Polish**, **Summarize**, **Analyze**, **Big Bang** (sentence breakdown), and **Make Sentences**.
- Add your own actions with custom prompts and choose a default action or model per site.

### Dictionary & Contextual Lookup
- Single words automatically open as structured dictionary entries with phonetics, meanings, examples, and etymology.
- Look up any word inside a sentence using its surrounding context (webpage context is previewed before sending; optional hover and automatic lookup are also available).
- Read originals, results, and examples aloud using device voices first, falling back to an online voice service only when no device voice fits.

### Image & Area Text Recognition (OCR)
- Right-click an image or press `Alt+Shift+O` to drag a selection box over posters, slides, diagrams, or screenshots.
- Run recognition completely **on-device** (Tesseract LSTM for English and Simplified Chinese — sends nothing) or send the cropped area to your configured vision model.

### Vocabulary, Review & History
- Save words from lookups, review them inside the side panel, highlight saved words directly on web pages, and generate short reading passages from your vocabulary list.
- Export vocabulary to **CSV** or **Anki**.
- Keep searchable translation history locally (`1,000` entries by default, configurable up to `5,000`, or turn it off completely).

### Backup, Sync & Site Rules
- Export and import backups as files, or sync manually and on a schedule through your own **WebDAV** server.
- Maintain exclude/include site lists, plus per-site overrides for language, theme, default action, and model.

### Appearance & Accessibility
- **System**, **Light**, and **Dark** themes with a dual-color theme picker (independent accent color and background tint).
- Comfortable or compact density, default or large text scaling, full keyboard navigation, and `forced-colors` high-contrast support.

## Providers

You need an API key from a provider, or a model running on your own computer.

| Protocol | Compatible services |
| --- | --- |
| **OpenAI Chat Completions** | OpenAI, Azure OpenAI, DeepSeek, Grok, OpenRouter, Alibaba Cloud Model Studio, GLM, Kimi, MiniMax, local servers such as Ollama, LM Studio, or vLLM, and any compatible endpoint |
| **OpenAI Responses** | OpenAI Responses API models (requests `store: false`) |
| **Anthropic Messages** | Anthropic Claude and compatible endpoints (including Bearer auth dialect) |
| **Google Gemini** | Google Gemini GenerateContent API |

Limid ships a packaged model capability catalog from [models.dev](https://models.dev) (refreshable on demand in Settings) and supports per-model reasoning and generation preferences.

## Install

Limid supports **Chrome 116+** and other Chromium-based browsers such as **Microsoft Edge**.

### From a store

- **Chrome** and other Chromium-based browsers: [Chrome Web Store](https://chromewebstore.google.com/detail/cfjamomfbjcjaajibieibjllpaifkmoj)
- **Microsoft Edge:** [Microsoft Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/gejdpbcaekeoenmbepfclfbcaojelijo)

### Download from Releases

1. Download the latest `limid-<version>-chrome.zip` from [Releases](https://github.com/limkim0530/limid/releases) and unzip it into a folder you will keep.
2. Open `chrome://extensions` (or `edge://extensions`) and enable **Developer mode**.
3. Click **Load unpacked** and select the extracted folder.

To build locally instead, see [Development](#development).

## Quick Start

1. After installation, a consent page opens explaining what data is sent and to whom. Nothing leaves your browser until you click **Agree and start**.
2. Open **Settings → Providers**, add a provider, enter its API key, and pick a model.
3. Reload any open web page, select some text, and click the button that appears.

## Shortcuts

| Default shortcut | Action |
| --- | --- |
| `Alt+Shift+T` | Translate the selected text |
| `Alt+Shift+S` | Open or close the side panel |
| `Alt+Shift+O` | Capture a page region to recognize and translate text |
| `Ctrl+Enter` / `Cmd+Enter` | Run the current task inside the side panel workbench |

Browser-level shortcuts can be customized at `chrome://extensions/shortcuts`.

## Privacy & Security

Limid has no server of its own, no account system, and no analytics or tracking. Web page URLs and titles are never attached to provider requests.

| Data | Where it goes |
| --- | --- |
| Selected text, lookup context, or vision-OCR crops | Directly to the AI provider you configure, only when you invoke an action (or when you opt into auto/hover lookup) |
| On-device OCR | Processed locally — nothing is sent |
| Read-aloud text | Uses device voices first; sent to an online voice service only when no device voice fits |
| Backups & WebDAV sync | Stored in your file or your own WebDAV server; API keys are always encrypted with your passphrase |
| Model catalog refresh | Download request to `models.dev` with none of your data |

API keys and the WebDAV password are kept in browser extension storage (unencrypted locally, inaccessible to web pages). See [PRIVACY.md](./PRIVACY.md) for the complete data flow and [SECURITY.md](./SECURITY.md) to report vulnerabilities privately.

## Development

Requires **Node.js** `22.22.2+`, `24.15+`, or `26+`, and **pnpm** `12+`.

```sh
pnpm install      # Install dependencies
pnpm dev          # Launch a browser with hot reload
pnpm build        # Build to apps/extension/.output/chrome-mv3
pnpm verify       # Typecheck, lint, script tests, timing checks, unit tests, boundaries, build & bundle budgets
pnpm test:e2e     # Build test bundle and run Playwright E2E tests (run `pnpm exec playwright install chromium` once first)
```

<details>
  <summary>Project architecture &amp; bundle budgets</summary>

  <br />

  | Path | Responsibility |
  | --- | --- |
  | `packages/contracts` | Shared messages, stored schemas (`zod/mini`), and leaf types |
  | `packages/core` | Pure business rules and prompts (no browser or React dependencies) |
  | `packages/model-capabilities` | Per-model capabilities and packaged model catalog |
  | `packages/provider-clients` | Streaming clients for all four API protocols |
  | `apps/extension` | WXT extension: service worker, lightweight content script, on-demand card UI, side panel, settings, and OCR overlay |

  `pnpm check:bundle` enforces these size budgets on every build:

  | Entry | Limit |
  | --- | --- |
  | Service worker | `56 KiB` gzip |
  | Content script on every page | `25 KiB` gzip |
  | Quick card (first load) | `125 KiB` gzip |
  | Side panel (first load) | `200 KiB` gzip |
  | Area selection overlay | `90 KiB` gzip |
  | Total JS (uncompressed) | `2.2 MiB` raw |
</details>

## Contributing

Bug reports and feature ideas are welcome in [Issues](https://github.com/limkim0530/limid/issues). Please read [CONTRIBUTING.md](./CONTRIBUTING.md) before opening a pull request, see [CHANGELOG.md](./CHANGELOG.md) for release notes, and report security issues [in private](./SECURITY.md).

## License

[MIT](./LICENSE). Third-party library and data licenses bundled in the extension are listed in `THIRD-PARTY-NOTICES.txt` inside the release package.

## Community

You are welcome to report problems and make suggestions on [LINUX DO](https://linux.do).
