<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/logo-dark.svg"><img src="docs/logo.svg" width="76" alt=""></picture></p>

<h1 align="center">Bento</h1>

<h3 align="center">See how the things you use every day really work.</h3>

<p align="center"><a href="https://takeitapart.app/try/"><img src="docs/media/bento.webp" width="900" alt="Six everyday things come apart into layers. A layer is ripped out of one, then slammed back in. A GitHub link is typed, and the project bursts into files that land as a city, where one click travels from roof to roof"></a></p>

<p align="center">
  <a href="https://takeitapart.app/try/"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/button-try-dark.png"><img src="docs/media/button-try.png" height="50" alt="Try it in your browser"></picture></a>
  &nbsp;
  <a href="https://github.com/lhz56/bento-releases/releases/latest/download/Bento-arm64.dmg"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/media/button-mac-dark.png"><img src="docs/media/button-mac.png" height="50" alt="Download for Mac"></picture></a>
</p>

<p align="center"><sub>Free and open source. No account, no API key.<br>Also for <a href="https://github.com/lhz56/bento-releases/releases/latest/download/Bento-x64.dmg">Intel Macs</a>, and early builds for <a href="https://takeitapart.app/#downloads">Windows and Linux</a>.</sub></p>

<br>

## Take something apart

Follow what happens inside. Pull a layer out and see what breaks. Then fix it. Every one comes from a real open-source project, with its actual code a press away.

<p align="center">
  <a href="https://takeitapart.app/try/song/"><img src="docs/media/tile-song.webp" width="32%" alt="How can a phone name a song?"></a>
  <a href="https://takeitapart.app/try/autocorrect/"><img src="docs/media/tile-autocorrect.webp" width="32%" alt="How does autocorrect know what you meant?"></a>
  <a href="https://takeitapart.app/try/map/"><img src="docs/media/tile-map.webp" width="32%" alt="How does a map answer so fast?"></a>
  <a href="https://takeitapart.app/try/face/"><img src="docs/media/tile-face.webp" width="32%" alt="How does a computer know it’s you?"></a>
  <a href="https://takeitapart.app/try/qr/"><img src="docs/media/tile-qr.webp" width="32%" alt="How does a torn QR code still work?"></a>
  <a href="https://takeitapart.app/try/next/"><img src="docs/media/tile-next.webp" width="32%" alt="How does an app pick your next show?"></a>
</p>

## Then open any app

Paste a GitHub link. Get the whole project as one picture, in plain words. Click any part to go deeper, down to the line of code.

<p align="center"><a href="https://takeitapart.app/try/?repo=shadcn-ui/taxonomy&from=readme"><img src="docs/media/blueprint.webp" width="900" alt="A project as one picture: a visitor, the pages, the building blocks, the login system, the database, Stripe and the doors, joined by lines, each in plain words"></a></p>

Already taken apart: [React](https://takeitapart.app/how/react/), [Next.js](https://takeitapart.app/how/nextjs/), [Node.js](https://takeitapart.app/how/nodejs/), [Django](https://takeitapart.app/how/django/), [Git](https://takeitapart.app/how/git/), [SQLite](https://takeitapart.app/how/sqlite/), [Redis](https://takeitapart.app/how/redis/), [curl](https://takeitapart.app/how/curl/), [Ollama](https://takeitapart.app/how/ollama/) and [the rest](https://takeitapart.app/how/).

## Ask anything, run the answer

Every answer is a lesson: code that runs, a picture that moves, and plain words beside each line. It comes with 32 tricks from places like Uber, Discord and Google.

<p align="center"><img src="docs/media/lesson.webp" width="900" alt="How Discord adds servers without chaos: the lesson runs, then plain words appear beside every line of its code"></p>

## Then prove you get it

34 puzzles, a new one picked each day. Make it work, survive the odd cases, then make it fast.

<p align="center"><img src="docs/media/puzzle.webp" width="900" alt="A puzzle is solved: one line is typed, the tests run, and all three turn green"></p>

## It uses the AI you already have

**Claude** (Pro or Max) · **ChatGPT** (Plus, Pro or Business) · **Gemini** (AI Pro, or a free API key) · **Copilot** (free with GitHub) · **your own model** (Ollama, LM Studio, or anything that speaks the OpenAI chat protocol)

Any one is enough, and taking things apart needs none. Bento runs the official tool already signed in on your computer, with its tools switched off, so the AI can only write text.

## More you can do

- **Ask from inside ChatGPT or Claude.** Add `https://mcp.takeitapart.app/mcp`, then ask how any public repo works. In Claude it’s [one click](https://claude.ai/directory/connectors/bento-code). ([Setup](https://takeitapart.app/ai/))
- **See what your coding agent changed.** A 60-second review of your own edits, in plain words, with nothing sent anywhere. ([How it works](docs/REVIEWING.md#understand-what-your-agent-changed))
- **Walk through a pull request.** [Can you spot the bug that crashed Bento?](https://takeitapart.app/try/?repo=lhz56/bento/pull/3&from=readme&challenge=1) ([More](docs/REVIEWING.md))
- **Show people how your project works.** Add an [Explore in Bento](https://takeitapart.app/badge/) badge to its README.

Everything it does: [FEATURES](docs/FEATURES.md).

## Private by design

- **Your code** runs on your computer, in a sandbox. Projects you take apart are only read, never run.
- **What leaves it:** your questions, to your own AI, and the pages you ask for.
- **The desktop app has no analytics.** The website and `/try` count visits, return visits and presses anonymously, with no cookies, personal IDs or IP addresses. [See how the counts work](https://takeitapart.app/privacy/).

## Build it yourself

```bash
git clone https://github.com/lhz56/bento && cd bento
npm install
npm run dev      # the app, with hot reload
npm test         # no check ever spends an AI plan
npm run smoke    # the real app, hidden, end to end
```

Needs Node 20+. [How it fits together](docs/ARCHITECTURE.md) · [Help out](CONTRIBUTING.md) · [Report a problem](https://github.com/lhz56/bento/issues) · [Security](SECURITY.md)

Using an AI agent? Paste `Install Bento from github.com/lhz56/bento` into Claude Code, Codex or Cursor. It follows [AGENTS.md](AGENTS.md).

<br>

<p align="center"><b>If something here made sense for the first time, <a href="https://github.com/lhz56/bento">give it a star</a>.</b><br>It helps other people find it.</p>

<p align="center"><sub>Made by <a href="https://github.com/lhz56">Lin Zaw</a> · MIT · <a href="mailto:maxzaw2017@gmail.com">maxzaw2017@gmail.com</a> · <a href="https://www.linzaw.com/">linzaw.com</a></sub></p>
