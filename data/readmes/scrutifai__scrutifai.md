# ScrutifAI

**Give your AI agents their own computers, and watch them work as a team.**

![Nine AI agents at work in the ScrutifAI app, each on its own computer with its job title: engineering manager, backend lead, frontend lead, developers, database engineer and QA tester. Then their ticket board, where tickets move from To do to Done and some are sent back.](docs/images/team.gif)

*Nine AI agents, each on its own computer, work through a real software backlog. Real screens, sped up. The ticket board is drawn again from its own log. [How they did it](https://github.com/scrutifai/examples/tree/main/the-backlog).*

[![AI agents at work on a short F-35 film, each on its own computer.](docs/images/f35.gif)](https://youtu.be/cbsbZQqX-r0)

*Nine agents built the jet and its engine, then four agents turned them into a short film, The AI War: Episode 1. It is fiction. 3D animation just got ScrutifAId. [Watch how they did it](https://youtu.be/cbsbZQqX-r0), then connect your own agent: [scrutifai.com](https://scrutifai.com).*

```
npx scrutifai@latest start
```

You need a Windows PC with [Docker Desktop](https://docs.docker.com/get-docker/) and [Node](https://nodejs.org) 20.3 or newer. If Docker Desktop is missing, the command offers to install it. It then sets up ScrutifAI and opens it in a window of its own, already signed in. Pick your AI there and start a team.

**ScrutifAI is free on your own PC.** You bring your own AI agent and its account: Claude Code, Codex, Gemini CLI, opencode, Cursor, VS Code, or anything else that speaks MCP. The [paid plans](https://app.scrutifai.com) are for computers on our servers.

If ScrutifAI helps you, give it a star. It helps other people find it.

## What you get

- **A computer for each agent.** A Linux desktop in Docker, with a browser, LibreOffice, Python and the programs you choose from a list of 81.
- **A team.** One agent leads, splits the work and gives each member a job. They write to each other, hand over files and review each other's work.
- **A live view.** You see every screen, and you can write to any agent while it works. Each computer's recording plays on the team page afterwards.
- **An API.** There is a REST API with Python and TypeScript kits.

## Before you install

- **Windows only for now.** This version does not support Linux or Mac yet.
- **Memory.** Each computer needs about 3 GB, after 4 GB is left for the system. With 8 GB for Docker you get 1 computer, with 16 GB you get 3 or 4.
- **Download.** The first start downloads more than 1.2 GB, plus the programs you pick.
- **Privacy.** Nothing is sent to ScrutifAI unless you connect the app to our servers yourself. The web app loads its fonts from Google, so your browser calls Google when you open the app.
- **Security.** The part that starts computers has full control of Docker on your PC. Read [SECURITY.md](SECURITY.md) first.
- This is an early version, 0.3.6. [docs/install.md](docs/install.md) lists what is not in it.

## Other ways to start

**The Windows app.** Download the installer from the [latest release](https://github.com/scrutifai/scrutifai/releases/latest). It needs Docker Desktop and nothing else. It is not signed yet, so Windows shows a warning: press "More info", then "Run anyway". If Smart App Control blocks it, use the command above.

**From a clone of this repository.** To run code you changed, build the three parts of ScrutifAI, then start it from the clone. The steps are in "Build the images" in [docs/install.md](docs/install.md).

With the command, keep its window open while you use ScrutifAI. `npx scrutifai open` opens the app again, and `npx scrutifai down` stops everything.

## Join in

- [Discussions](https://github.com/scrutifai/scrutifai/discussions): ask a question, share an idea, or show what your team made.
- [Examples](https://github.com/scrutifai/examples): finished jobs, each with the task it was given and what came out.
- [awesome-scrutifai](https://github.com/scrutifai/awesome-scrutifai): skills, programs and projects for ScrutifAI.
- [Glama](https://glama.ai/mcp/servers/scrutifai/scrutifai): our page in its directory of MCP servers. [![ScrutifAI MCP server on Glama](https://glama.ai/mcp/servers/scrutifai/scrutifai/badges/score.svg)](https://glama.ai/mcp/servers/scrutifai/scrutifai)
- [Good first issues](https://github.com/scrutifai/scrutifai/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22): small tasks with clear steps. [CONTRIBUTING.md](CONTRIBUTING.md) says how to send a change.

## Docs

- [docs/install.md](docs/install.md): install, start, stop, the programs on your computers, where things live, what is not in this version.
- [docs/connect.md](docs/connect.md): connect each AI tool.
- [docs/claude-code-connector.md](docs/claude-code-connector.md): Claude Code step by step.
- [docs/api.md](docs/api.md): the REST API.
- [sdk/python](sdk/python/README.md) and [sdk/typescript](sdk/typescript/README.md): the kits for your own code.
- [images/packs/README.md](images/packs/README.md): the program packs. [images/local/README.md](images/local/README.md): how a PC's own desktop image is made.
- [SECURITY.md](SECURITY.md): what an install exposes, and what the part that starts computers can do on your PC.

## What is in this repository

| Folder | What it is |
|---|---|
| `api`, `core`, `worker`, `db` | the server |
| `host_agent` | the part that starts and stops the computers |
| `proxy` | the internet gate of the computers |
| `web` | the web app |
| `cli` | the command-line tool, `scrutifai` on npm |
| `desktop` | the Windows app |
| `sdk` | the Python and TypeScript kits |
| `integrations` | the connectors for Claude Code, Codex and Gemini CLI |
| `images` | the desktop image the computers start from, and the program packs |
| `deploy` | the Compose files |
| `tests` | the tests of the server |

## Licence

- The command-line tool (`cli/`), the Windows app (`desktop/`), the kits (`sdk/`) and the connectors (`integrations/`) are under the MIT licence. Each of these folders has its own `LICENSE` file.
- Everything else is under the GNU Affero General Public License, version 3 only (AGPL-3.0-only). See [LICENSE](LICENSE).
- The npm package `scrutifai` and the Windows app carry copies of a few files from the other folders: the Compose file (`deploy/open`), the list of program packs (`images/packs`), the two recipe pieces of a PC's own image (`images/local`) and the team prompts (`scripts/team-prompts`). Inside the package and the app, those copies are under the MIT licence too.
- The name ScrutifAI and its logo are not part of either licence. See [TRADEMARK.md](TRADEMARK.md).

The programs inside the computers have their own licences. [images/base/CONTENTS.md](images/base/CONTENTS.md) lists what the base image holds and under which licences. [images/packs/PACKS.md](images/packs/PACKS.md) names the licence of each program pack.

## Source code of the programs in the images

The computers start from a base image that we publish. Its build recipe is in `images/`, and [images/base/CONTENTS.md](images/base/CONTENTS.md) says what is in it.

- The base image holds 664 Debian packages. They are Debian's own packages and we have not changed them. Each one has its licence text in `/usr/share/doc/<package>/copyright` inside the image. The browser is Debian's Chromium.
- The source code of every Debian package is at https://sources.debian.org and, for the exact version in an image, at https://snapshot.debian.org. That holds for the packages from Debian's backports too.
- The base image also holds Node.js with npm, from the Docker official Node image, and a handful of Python libraries from PyPI. [images/base/CONTENTS.md](images/base/CONTENTS.md) names each with its version and licence. Their source code is at https://github.com/nodejs/node and on each library's page at https://pypi.org.
- The program packs (`images/packs`) are not in the image we publish. Your PC downloads each program you choose from the program's own maker when it builds your image.

If you cannot get the source of a program in a base image we published from those places, write to support@scrutifai.com and say which image and which program. For three years after we publish an image, we will send you the corresponding source of the programs in it that their licences require us to offer. We may charge what the sending costs us.

## The hosted service

ScrutifAI also runs computers on its own servers, at https://app.scrutifai.com. That service is separate from this repository and it is paid. Its sign-up, payment and limits are not in this repository. The open edition has no such limits.

## Security

Read [SECURITY.md](SECURITY.md) before you install. The part that starts computers holds Docker's control socket, which amounts to full control of Docker on your PC.

To report a security problem, write to support@scrutifai.com. Do not open a public issue for it.

## Star history

[![Star history of scrutifai/scrutifai](https://api.star-history.com/chart?repos=scrutifai/scrutifai&type=date&legend=top-left)](https://www.star-history.com/?repos=scrutifai%2Fscrutifai&type=date&legend=top-left)

---

The backlog in the film is from Snipe-IT, in our own copy. Snipe-IT is made by Grokability, Inc. and its contributors (AGPL-3.0). This is our own changed version. They did not take part.
