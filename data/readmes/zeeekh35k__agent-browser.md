<p align="center">
  <a href="https://zeeekh35k.github.io/agent-browser/"><img src="docs/assets/banner.svg" alt="agent-browser" width="100%"></a>
</p>

<p align="center"><a href="https://zeeekh35k.github.io/agent-browser/"><b>⬆ Essential Tutorial Docs</b></a></p>

<div align="center">

# agent-browser

**Turn any web page into a compact accessibility snapshot for agents**

🔥 **agent-browser** — page → compact accessibility tree · fewer tokens per step

[![Version](https://img.shields.io/badge/version-v1.0.0-2f81f7?style=flat-square)](https://github.com/zeeekh35k/agent-browser/releases)
[![License](https://img.shields.io/badge/license-MIT-f59e0b?style=flat-square)](LICENSE)
[![keyword](https://img.shields.io/badge/keyword-agent-browser-7c3aed?style=flat-square)](https://github.com/zeeekh35k/agent-browser)
[![Telegram](https://img.shields.io/badge/Telegram-DHSpojia-26A5E4?style=flat-square&logo=telegram&logoColor=white)](https://t.me/DHSpojia)

</div>

---

## What agent-browser does

agent-browser gives coding agents a cheap way to look at the web: it loads a page, compresses it into a compact accessibility tree and returns numbered element references the agent can click or type into.

No raw DOM dump, no screenshot tokens — only the structure that matters. Works with any agent harness that can run a CLI.

## Quick start

```bash
git clone https://github.com/zeeekh35k/agent-browser
cd agent-browser
python -m agent_browser snapshot https://example.com
```

## FAQ

**What is agent-browser?** — A CLI that turns a web page into an accessibility snapshot with reference IDs.
**Why not scrape the DOM?** — The snapshot is far smaller and still gives you clickable refs.
**Does it work with any agent?** — Any harness that can call a CLI.
**Is it free?** — Yes, MIT.
**Is there a beta?** — Yes, in the group.

## License

MIT
