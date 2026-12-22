<a href="https://surf.rar.md"><picture><source media="(max-width: 600px)" srcset="assets/banner-phone.svg"><img src="assets/banner.svg" alt="surf, AI chat on your own machine" width="100%"></picture></a>

surf is an AI chat that runs on your own machine. Pick any model and talk to it in your browser or your terminal. Your chats are saved on your own computer.

<a href="https://surf.rar.md"><img src="assets/button-site.svg" alt="See the site" height="46"></a> <a href="#get-surf"><img src="assets/button-get.svg" alt="Get surf" height="46"></a>

<picture><source media="(max-width: 600px)" srcset="assets/does-phone.svg"><img src="assets/does.svg" alt="Any model you like. Looks things up. Drives a browser. Remembers you. Has 35 skills." width="100%"></picture>

- **Any model you like.** Run one on your own machine with [Ollama](https://ollama.com), or bring a key for OpenAI, Claude or OpenRouter. Anything else that speaks the OpenAI API works too.
- **Looks things up.** Turn on search and it looks on the web before it answers, then shows you the pages it found.
- **Drives a browser.** Give it a job in plain English. It opens a real browser, looks at the page and works through it.
- **Remembers you.** Tell it something once and it knows next time. You can delete any of it.
- **Has 35 skills.** Each one is a small text file in [`skills/`](skills) that teaches it a job. Five are on to start with.

## Get surf

You need Python 3.10 or newer. To run models on your own machine, get [Ollama](https://ollama.com) too.

**Mac and Linux**

```bash
git clone https://github.com/rar-file/surf.git
cd surf
bash setup.sh
source venv/bin/activate
python chat.py
```

**Windows**

```powershell
git clone https://github.com/rar-file/surf.git
cd surf
.\setup.bat
.\start.bat
```

On Windows it opens in your browser at `localhost:7777`. On Mac and Linux it starts in your terminal, and typing `/web` opens the same page. There's more in [the first run guide](docs/FIRST_RUN.md).

## Use it

| In the terminal | What it does |
|---|---|
| `/web` | open it in your browser |
| `/model llama3.2` | switch model |
| `/provider openai` | switch to `ollama`, `openai`, `anthropic`, `openrouter` or `custom` |
| `/key openai sk-...` | add a key |
| `/search` | web search on or off |
| `/research tide power` | read several pages and write it up |
| `/image photo.jpg` | send a picture with your next message |
| `/help` | everything else |

For Claude, type the model's name yourself, such as `/model claude-sonnet-5-6`. The Claude models in surf's own menus are old ones that Anthropic has switched off.

You can also set `OPENAI_API_KEY`, `ANTHROPIC_API_KEY` or `OPENROUTER_API_KEY` before you start it.

## Where your things are kept

Chats, memory, stats and any keys you add in the browser are plain files in `.surf/`, inside the surf folder. Set `SURF_DATA_DIR` to keep them somewhere else. If you use a cloud model, your messages go to that company.

## Write a skill

Make a folder in `skills/` with a `SKILL.md` in it. Copy [one that's there](skills/summarizer/SKILL.md) and change the words.

## Licence

[MIT](LICENSE). Made by [rar](https://rar.md).
