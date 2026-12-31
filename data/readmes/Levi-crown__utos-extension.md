<p align="center"><img src="assets/logo.svg" width="72" alt="Utos logo: a robot head shaped like the letter U, with a mouse pointer as one eye"></p>

<h1 align="center">Utos</h1>

<p align="center">
  <b>A side panel for Chrome, Edge and other Chromium browsers that lets your AI see, click and type in the page you have open.</b><br>
  <sub>Use the Google or ChatGPT account you already have with Gemini or GPT models, an API key, or a model on your own computer. Free for personal use.</sub>
</p>

<p align="center">
  <a href="#install"><img src="https://img.shields.io/badge/Install-Windows_%7C_macOS_%7C_Linux-1d4ed8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Install on Windows, macOS or Linux"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm_Strict-2a2e35?style=for-the-badge" alt="PolyForm Strict license"></a>
</p>

> [!NOTE]
> Utos is a beta. The Google account has been tested in Chromium on local demo pages, and also in Microsoft Edge and on Wikipedia, YouTube and two practice websites. API keys and local models have been tested only against a stand-in server, not with real providers. The ChatGPT sign-in was built from OpenAI's documentation and tested only against a stand-in server. Codex and other everyday websites have not been tested yet.

<p align="center"><img src="assets/tour/hero.webp" width="100%" alt="In a new tab, the user asks Utos to open Wikipedia, search for Mayon and tell how tall it is. Utos opens the site, types the search and answers 2,463 meters."></p>

## Take the tour

<table>
  <tr>
    <td align="center"><img src="assets/tour/form.webp" width="410" alt="On a practice order form, Gemini fills in the name, size, toppings and time, and Utos asks before it clicks Submit order"></td>
    <td align="center"><img src="assets/tour/book.webp" width="410" alt="On a practice bookstore, Gemini opens the Travel books and names the cheapest one"></td>
  </tr>
  <tr>
    <td align="center"><sub>Fills out a form, then asks before it submits</sub></td>
    <td align="center"><sub>Clicks through a shop and compares prices</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="assets/tour/fil.webp" width="410" alt="In Microsoft Edge, a request typed in Filipino, and Gemini sums up a Wikipedia page in Filipino"></td>
    <td align="center"><img src="assets/tour/mode.webp" width="410" alt="The panel asks when Utos should ask first, with the choices Ask first and Auto"></td>
  </tr>
  <tr>
    <td align="center"><sub>Answers in the language you type, here in Edge</sub></td>
    <td align="center"><sub>You choose when it asks you</sub></td>
  </tr>
</table>

<p align="center"><sub>Real recordings with Gemini on public websites, in a new browser profile. Waiting time is shortened, the usage label is hidden, and the technical details on the page after the order are left out. Wikipedia text and pictures: <a href="https://en.wikipedia.org/wiki/Mayon">Mayon</a> and <a href="https://en.wikipedia.org/wiki/Jeepney">Jeepney</a>, CC BY-SA.</sub></p>

## About

*Utos* is Filipino for "command". Open a page, tell your AI what to do, and it does the clicking while you watch.

Most open source browser agents need an API key, which is billed separately from a Google AI or ChatGPT subscription. With Utos you can use the subscription. ChatGPT works through OpenAI's own [Sign in with ChatGPT](https://developers.openai.com/siwc), and the Gemini and Claude models of a Google account through Google's official app. Each has its own sign-in, and Utos never sees your password. If you prefer an API key or a local model, you can use that too.

## What it can do

### In the page

- Reads text, links, buttons and fields, including inside iframes, and searches long pages.
- Sees the page: every step comes with a picture of its visible part, so the AI can check its own work, read pictures and charts, and click by position. A page that is slow to draw may skip one.
- Uses real mouse and keyboard input: click, double click, drag, hover, type, scroll and special keys such as Escape and Tab. A blue pointer shows where the AI is working.
- Shows a blue frame and **Utos is working** on the page while the AI uses it, with a Stop button right there.
- Marks the tabs it works in with a blue **Utos** group in the tab strip while the panel is open. Pinned tabs and tabs in your own groups stay where they are.
- Picks from dropdowns, opens addresses, goes back and waits for slow pages.
- Opens its own tabs, switches between them and closes them. It cannot see your other tabs.
- Puts a file you attached into an upload field of the page.
- Reads the page's console and its requests, to find out why a page does not work.

### In the panel

- **Quick commands.** Short commands such as "open youtube", "scroll down" and "go back" run at once, without the AI. English and Filipino wording both work.
- **Pictures and files.** The + button offers photos, files, or a screenshot of the open page. You can also paste them, or drop them on the panel: pictures, PDFs, Word, Excel and PowerPoint files, and text or code. Up to 10 files and 20 MB in one request. From Office files the AI gets only the text.
- **Usage.** Beside the page title you see how much of your limit is left. Click it for the 5-hour and weekly limits of a Google plan and when they reset. With an API key it shows what the provider reports, such as requests left or credit, and the tokens used in this chat. For a ChatGPT plan it links to OpenAI's usage page.
- **History.** Earlier chats are saved in this browser, up to 100, without pictures or files. Open one to go on with it, or delete it. Deleting a chat with a Google account also deletes the copy that Google's app keeps in the Utos folder. Your AI provider may keep its own.
- **Skills.** Saved instructions. Type `/` in the message box to use one, or let the AI pick one that fits. Paste a GitHub link to add every skill in a public repository or folder at once, up to 60, or write your own. Utos keeps the version you added, reads the instructions and their text files, and never runs their scripts. Skills guide your AI, so add only from people you trust.
- **Connectors.** Connect MCP servers by web address or command, so the AI can also use your other apps. Tokens are kept the same way as API keys. A server that needs a browser sign-in can be added with the command `npx -y mcp-remote ADDRESS`.
- **Ask first or Auto.** You choose when you connect, and can switch at any time. Ask first checks with you before new websites and before buttons such as Send, Buy or Delete. Auto opens websites and sends or posts without asking, and still asks before it buys, pays, deletes or accepts terms.
- **Effort.** Low to Max, where the model supports it. Higher effort thinks longer and uses more of your quota.
- **Model.** Any model your Google plan offers in the Antigravity CLI, or any chat model your API key or local server offers.
- Changing the model or effort, or pressing Stop, keeps the conversation.
- **Settings.** Disconnect the AI, change the permission mode, or remove a website you allowed.
- Answers appear while the AI writes them.
- The panel is in English. Type your request in any language your AI understands.

These settings are for the chat in the panel, except Ask first and Auto, which also apply to Claude Code and Codex.

### Safety

- Asks first by default. Auto is off until you turn it on, and another AI app always needs your approval to use a tab.
- Does not read or fill fields it recognizes as passwords, one-time codes or card numbers, and blurs them in screenshots.
- Blocks well-known banks, e-wallets and the Google sign-in pages.
- Leaves CAPTCHAs to you. The AI cannot click the ones Utos recognizes; it asks you to do the check, then goes on. Utos does not hide from websites that it is automated, and some sites do not allow that.
- Asks before the AI uses a connected tool. For a tool that only reads, once per chat. In Auto it asks only when the tool deletes, pays or calls itself destructive.
- Limits Gemini in the panel to the Utos tools, the connectors you added, their results and the files you attach, so a page cannot make it run commands or open your files by itself. A connector can do whatever its server can, so add only servers you trust.
- Stops everything when you press **Stop**, in the panel or on the page. The browser also shows a bar while Utos controls the mouse and keyboard, and **Cancel** there stops it too.

The approval prompts, hidden fields and blocked sites rely on word lists, so some cases will get through. A screenshot includes everything else you can see on the page, embedded frames too. Watch it while it works, above all in Auto: it uses the accounts you are signed in to, and a harmful page could try to trick it. Claude Code and Codex follow their own permission settings, so do not auto-approve everything while they browse. The content of a page you use it on is sent to the AI you chose.

## Install

Run one command. It downloads Utos to a `Utos` folder in your home folder, sets up the helper for your browsers, and gets [Node.js](https://nodejs.org) for Utos if you do not have version 20 or newer. It needs no administrator rights.

**Windows** (PowerShell)

```powershell
irm https://raw.githubusercontent.com/Levi-crown/utos-extension/main/install.ps1 | iex
```

**macOS and Linux** (Terminal)

```sh
curl -fsSL https://raw.githubusercontent.com/Levi-crown/utos-extension/main/install.sh | sh
```

Then do the one step that browsers do not let a script do:

1. Open the extensions page of your browser, such as `chrome://extensions` or `edge://extensions`.
2. Turn on **Developer mode**.
3. Click **Load unpacked** and choose the `extension` folder that the command shows.

Open the panel with the Utos icon or `Alt+Shift+U`. To update, run the same command again and press reload on Utos on the extensions page.

| System | Works? |
| :--- | :--- |
| Windows 10 and 11 | Yes, tested |
| Linux | The install command and the helper were tested on Ubuntu, but not yet with a browser. A browser installed as a snap or Flatpak may not be able to start the helper |
| macOS | Not tested yet |

| Browser | Works? |
| :--- | :--- |
| Chrome, Edge, Chromium | Yes, tested |
| Brave, Vivaldi, Opera and other browsers based on Chromium 125 or newer | Should work. The installer sets them up, but they have not been tested yet |
| Firefox, Safari | No. They do not have the [debugger API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Chrome_incompatibilities) that Utos needs for real clicks and typing |

In a browser without side panels, Utos opens in a small window of its own.


The browser warns that Utos can access the page debugger. It needs that for screenshots and for real mouse and keyboard input.

To uninstall, run `~\Utos\install.ps1 -Uninstall` on Windows or `sh ~/Utos/install.sh --uninstall` on macOS and Linux. Then remove Utos on the extensions page and delete the `Utos` folder.

## Connect your AI

The first time you open the panel, it asks which AI to use and when it should ask you before acting. Nothing runs before you choose, and you can change both later with the settings button.

| Choice | What you need | Where you type |
| :--- | :--- | :--- |
| ChatGPT account | Nothing to install. **Continue with ChatGPT** opens OpenAI's sign-in page, where you can also use Google. Requests use your ChatGPT plan, if OpenAI allows it for your account | The Utos panel |
| Gemini account | The [Antigravity CLI](https://antigravity.google). The panel shows which Google account is signed in, or opens Google's sign-in page. Copy the code from that page and paste it in the panel | The Utos panel |
| API key | A key from OpenAI, Google Gemini, Anthropic, OpenRouter, xAI, DeepSeek, Mistral, Qwen, Kimi, GLM, MiniMax, Cohere, Groq, Cerebras, Together, Fireworks, Hugging Face, NVIDIA, Chutes, DeepInfra, Nebius, Novita, Ollama Cloud, Poe, SambaNova, Vercel AI Gateway or another OpenAI-compatible service. With uncensored models: OpenUncensored, Venice, Abliteration.ai, Arli AI, Featherless, Infermatic and NanoGPT | The Utos panel |
| On this computer | [Ollama](https://ollama.com), [LM Studio](https://lmstudio.ai) or another OpenAI-compatible server | The Utos panel |
| MCP mode | Claude Code, Codex or another AI app that supports MCP, with the plan you have there. Paste the command or the settings that the panel shows once | That app. The panel has no chat |

### MCP mode

In MCP mode another AI app does the thinking, and Utos only controls the browser for it. You type in that app, so the panel shows no chat, only which app is connected, the approvals and a stop button. The sign-in screen shows a connected app by itself. If no AI is chosen yet, the first request from that app starts MCP mode with **Ask first**.

There is no Claude sign-in, because Anthropic [does not let other apps](https://code.claude.com/docs/en/legal-and-compliance) use a Claude Pro or Max plan for their own chat. Use an Anthropic API key in the panel, or your Claude plan through MCP mode.

Each account keeps its own sign-in, so you can switch with **Change AI** in the settings without signing in again.

You choose the model, uncensored ones included. A model without tool calling can still use the page: Utos then gives it the tools as text. Small models make more mistakes, and the approvals and blocked sites stay the same for every model. PDFs and pictures need a model that can open them.

For a Google account, attached files and pictures of the pages it works on are kept on your computer so Google's app can open them. Utos deletes the pictures and files older than a day the next time it starts.

For the panel chat, Utos starts the Antigravity CLI with its own settings folder, so your other MCP servers and plugins are not loaded there.

The panel shows the commands for Claude Code and Codex with your folder already filled in. Keep the panel open while the AI works.

Google's own app handles the Google sign-in, so Utos never sees your password. The access that ChatGPT gives Utos is kept the same way as an API key and goes only to OpenAI; **Disconnect** ends it. An API key is kept outside the browser and sent only to the provider you chose, which may charge you for use. Windows encrypts it for your user account, a Mac encrypts it with a key from the Keychain, and on Linux it is a file that only your user can read. None of this protects it from a program that already runs as you. **Disconnect** deletes the key; it does not sign you out of Google's app.

## How it works

<p align="center"><img src="assets/how-it-works.svg" width="100%" alt="Animation: a request travels from the Utos panel through the helper to your AI and back, then to your tab"></p>

1. You type a request in the panel. The helper on your computer passes it to the AI you chose.
2. The AI picks the next action, such as a click.
3. Utos asks you first if it is a new website or a button like Send. In Auto it asks less.
4. Utos clicks or types in your tab.
5. The AI gets a picture of the page and goes on until the task is done.

With Claude Code or Codex you type in that app instead. It reaches the page through the MCP server in `host/mcp.mjs`.

| Path | What is in it |
| :--- | :--- |
| `extension/` | The side panel and the code that reads and clicks the page |
| `host/` | The local helper, the MCP server and the lock on Gemini's other tools |

The code in this repository is a protected build: names are changed, text is hidden and decoy code is added, so it is not meant to be read. The original source is private. The developer credit is part of the build, and Utos stops if the credit is changed or removed.

## Built with

<p>
  <a href="https://developer.mozilla.org/docs/Web/JavaScript"><img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript"></a>
  <a href="https://developer.mozilla.org/docs/Web/HTML"><img src="https://img.shields.io/badge/HTML-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML"></a>
  <a href="https://developer.mozilla.org/docs/Web/CSS"><img src="https://img.shields.io/badge/CSS-663399?style=for-the-badge&logo=css&logoColor=white" alt="CSS"></a>
  <a href="https://learn.microsoft.com/powershell/"><img src="https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge" alt="PowerShell"></a>
  <a href="https://nodejs.org"><img src="https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white" alt="Node.js"></a>
  <a href="https://developer.chrome.com/docs/extensions"><img src="https://img.shields.io/badge/Chrome_Manifest_V3-4285F4?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Chrome Manifest V3"></a>
  <a href="https://modelcontextprotocol.io"><img src="https://img.shields.io/badge/MCP-000000?style=for-the-badge&logo=modelcontextprotocol&logoColor=white" alt="Model Context Protocol"></a>
  <a href="https://playwright.dev"><img src="https://img.shields.io/badge/Playwright-2EAD33?style=for-the-badge" alt="Playwright"></a>
</p>

The extension and helper are JavaScript and need no npm packages. PowerShell and shell scripts install it, and Playwright runs the browser tests.

## Contact

Found a bug, or want something added? Message me on Telegram.

<a href="https://t.me/levicrown"><img src="https://img.shields.io/badge/Telegram-@levicrown-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Message @levicrown on Telegram"></a>

## Support

Utos is free and has no ads. If it helps you, you can buy me a coffee.

<a href="https://buymeacoffee.com/LevNotFound"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" height="44" alt="Buy me a coffee"></a>

## Credits

Developer: [Levi-crown](https://github.com/Levi-crown)

## License

Utos is not open source. The [PolyForm Strict License 1.0.0](LICENSE) lets you use Utos for free for noncommercial purposes, but not change it, share copies of it or sell it. For anything else, message me on Telegram first. Versions up to 5.1.0 were released under the MIT License.

Utos is an independent project and is not made or endorsed by Google, Anthropic or OpenAI.

<br>

<p align="center">
  <sub>Made in the Philippines by <a href="https://github.com/Levi-crown">Levi Crown</a></sub>
</p>
