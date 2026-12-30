<p align="center">
  <img alt="Antseed Studio" src="public/favicon.svg" width="96">
</p>

<h1 align="center">Antseed Studio</h1>

<p align="center">
  <strong>MAKE AND EDIT IMAGES AND VIDEO. PAY PER SECOND. NO SUBSCRIPTION.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-early-black?style=for-the-badge" alt="Early status">
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-GPL--3.0-black.svg?style=for-the-badge" alt="GPL-3.0 License"></a>
  <img src="https://img.shields.io/badge/React-19-black?style=for-the-badge" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-black?style=for-the-badge" alt="TypeScript">
  <img src="https://img.shields.io/badge/PRs-welcome-black?style=for-the-badge" alt="PRs Welcome">
</p>

**Antseed Studio** is an AI image and video studio that runs on the Antseed peer-to-peer
network. Connect a wallet and generate in the browser, paying each seller directly in USDC on
Base. No account, no subscription, and no server of ours in between.

Its editing room works on parts of a video: open a video, pick a
few seconds on the timeline, choose an edit (relight, swap person, change
location, move camera and so on) and it lands as a strip over that range.

<p align="center">
  <a href="#run-it">Getting Started</a> ·
  <a href="#check-it">Checks</a> ·
  <a href="#assets">Assets</a> ·
  <a href="ROADMAP.md">Roadmap</a> ·
  <a href="#project-docs">Project Docs</a>
</p>

## Product Preview

<p align="center">
  <img alt="Antseed Studio: the home page" src="docs/preview/home.jpg" width="800">
</p>

<p align="center">
  <img alt="Antseed Studio: the editing room" src="docs/preview/studio.jpg" width="800">
</p>

<p align="center"><em>Taken from the browser tests, so the sellers and prices shown are the tests' made-up ones.</em></p>

**Status: early, and wired to the real network.** Eight edit tools (prompt,
relight, change location, move camera, change angle, upscale, extend, swap
person) and the Image and Video pages buy from real sellers, paid in USDC on
Base. What has been proven with real money, what has only been checked by
tests and what is missing is in [STATUS.md](docs/STATUS.md). What comes next is in
[ROADMAP.md](ROADMAP.md).

- Without a wallet, the room opens on a sample project: the Antseed trailer with
  seven placeholder edits (`src/studio/demoProject.ts`). Nobody made or paid for
  those. Its files are in `public/demo/`, cut from the original with ffmpeg.
- Exporting one joined file is not built. Each finished edit downloads on its own.
- Files stay in this browser. See [Assets](#assets).

## Run it

Needs **Node 22** (`.nvmrc` included) and **[pnpm](https://pnpm.io) 10**.

```bash
git clone https://github.com/owklama/antseed-studio.git
cd antseed-studio
pnpm install
pnpm dev
```

Open [localhost:5173](http://localhost:5173). Without a wallet the studio opens on a sample
project. For real prices and paid edits, run the local relay next to it:

```bash
pnpm relay:install   # once
pnpm relay           # leave it running; the first seller list takes a minute or two
```

## Host it yourself

The studio is a static site and a relay. There is no hosted version of ours: you run both.

```bash
VITE_RELAY_URL=https://relay.example.com pnpm build   # the relay's public address is baked into the build
RELAY_HOST=0.0.0.0 pnpm relay                         # on the relay's machine, behind an https proxy
```

- Serve `dist/` with any static host. Unknown paths (`/studio`, `/image`, `/video`, `/assets`,
  `/mcp`) must answer with `index.html`.
- Send `Content-Security-Policy: frame-ancestors 'none'` as a response header. The rest of the
  policy is written into `index.html` by the build; a page cannot set this part for itself.
- The relay finds sellers over UDP, which it starts itself, so its machine must be able to send
  UDP out and get the answers back. `https://<relay>/healthz` answers `ok`, and
  `https://<relay>/sellers` lists what it found.
- Set `RELAY_ALLOWED_ORIGINS=https://<your studio>` on the relay so that only your studio can
  open handshakes through it, and `RELAY_TRUST_PROXY=1` when it sits behind a proxy.
- For phone wallets, set `VITE_WALLETCONNECT_PROJECT_ID` at build time (a free project id from
  Reown, with your domain on its allowlist).

Nobody has run a public relay for the studio yet. See [STATUS.md](docs/STATUS.md).

## Check it

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm exec playwright install chromium   # once, before the first browser test run
pnpm test:e2e   # the app in a headless browser, against a pretend relay; costs nothing
pnpm build
```

`pnpm check:sellers` asks real sellers whether they would take the requests
this app builds, without paying: it sends one request for each model each
seller lists, from a key made for the run that holds no money. A seller that
answers "payment required" read the request and found it fit to pay for; one
that turns it down says why. It needs the relay running (`pnpm relay`). Add
`--dry` to list what would be sent, or words to narrow it
(`pnpm check:sellers seedance`). The report is written to `seller-check.json`.

Git hooks run these for you: lint and a type check before each commit, the unit tests and the
build before each push. `pnpm install` sets them up. See
[CONTRIBUTING.md](docs/CONTRIBUTING.md#git-hooks).

## Connect an agent

The studio has a local MCP server, so an agent on your machine (OpenClaw, Hermes, or any MCP
client) can list models and prices, make images and video, edit a video, and finish it:
trim, cut and join clips, add sound, captions and crossfades, change speed, crop and resize.
It pays each seller from a deposit of its own and saves the results as files in
`~/antseed-studio`.

```bash
pnpm relay:install && pnpm mcp:install   # once
pnpm mcp config                          # the lines to paste into your agent's MCP config
pnpm mcp fund 0xYourWalletAddress        # a link to the studio's MCP page, where you deposit
pnpm mcp check                           # proves the path to a real seller; pays nothing
pnpm mcp wallet                          # the agent's address, deposit and limits
```

- The agent has its own signing key, made on first run in `~/.antseed-studio/agent-key` and
  readable by you alone. It holds no money. Its deposit sits in the Antseed deposits contract,
  and only the wallet you fund it from can withdraw it.
- It spends at most 1.00 USDC a job (one tool call, however many pictures it asks for) and
  5.00 USDC a day. Its payment code signs for no more than the limit for one job in one request,
  and what it signs counts toward the day whatever the seller then answers. Change the limits in
  `~/.antseed-studio/config.json` (`{"maxPerJobUsdc": "0.50", "maxPerDayUsdc": "2"}`) or with
  `ANTSEED_MAX_JOB_USDC` and `ANTSEED_MAX_DAY_USDC`. No tool can change the limits.
- The server starts the relay itself when none is running. It runs one video at a time.
- The classic edits run in [ffmpeg](https://ffmpeg.org) on your machine: trim, cut and join
  (with a crossfade if asked), add or mute sound, save a frame as a picture, change speed or
  reverse, crop and resize, draw captions, and make a GIF. They cost nothing and need no
  deposit, and the originals are left as they are. Install ffmpeg for them
  (`brew install ffmpeg`, `winget install ffmpeg` or `sudo apt install ffmpeg`), or set
  `ANTSEED_FFMPEG` to its path.
- `pnpm mcp:typecheck` and `pnpm mcp:test` check the server. The code is in `mcp/`, and it
  builds, prices and pays for requests with the same code as the pages (`src/network/`).

The MCP page in the studio (`/mcp`) shows the setup for each agent and prompts to try.

## Assets

The Assets page lists every file a person brings in or pays for: uploads,
generations and edits, with search, filters, a large preview and the way on
to the editing room and the Image and Video pages.

Where the files are, plainly:

- They live in this browser on this device (IndexedDB), and nowhere else.
  Nothing is uploaded anywhere.
- Clearing the site's data deletes them. So can the browser, if the device
  runs low on room.
- "Save to a folder" on the page (Chrome, Edge and other Chromium browsers)
  picks a folder on disk once. Every file already in the library, and every
  upload and result after, is also written there as an ordinary file
  (`src/library/saveFolder.ts`). The studio still reads from the browser's
  copy; the folder is what survives cleared site data or another port. Files
  in the folder are never overwritten or removed by the studio. After a
  browser restart the browser may want leave to write again: the row then
  reads "Allow saving to …", and what was stored meanwhile is copied once it
  is pressed.
- In a private window, or with storage switched off, files last until the tab
  closes. The page says so when that is the case.
- Keeping files across devices (IPFS, or a host) is a later, separate step.

`src/library/` is the store: one record and its bytes per file, written
together or not at all, behind an interface with an in-memory version for
tests. `src/components/assets/` is the page.

## Project Docs

<table>
  <tr>
    <td align="center"><a href="#tab-contributing"><strong>Contributing</strong></a></td>
    <td align="center"><a href="#tab-security"><strong>Security</strong></a></td>
    <td align="center"><a href="#tab-code-of-conduct"><strong>Code of Conduct</strong></a></td>
    <td align="center"><a href="#tab-license"><strong>License</strong></a></td>
  </tr>
</table>

<a id="tab-contributing"></a>

<details open>
<summary><strong>Contributing</strong></summary>

Contributions are welcome.

- Read [CONTRIBUTING.md](docs/CONTRIBUTING.md) for setup, workflow, and PR expectations.
- Bug fixes need no issue first. For a feature or a change in behaviour, open a feature request before you build.
- Run `pnpm typecheck`, `pnpm lint`, `pnpm test`, and `pnpm build` before opening a PR.
- Use the pull request template in [.github/PULL_REQUEST_TEMPLATE.md](.github/PULL_REQUEST_TEMPLATE.md). It asks for evidence: a bug fix names a test that fails without it.
- Coding agents follow [AGENTS.md](AGENTS.md).

</details>

<a id="tab-security"></a>

<details>
<summary><strong>Security</strong></summary>

- Report vulnerabilities privately via [SECURITY.md](docs/SECURITY.md).
- Do not open public GitHub issues for exploitable security problems.
- The studio handles real money. Read the security considerations there before you fund a deposit.

</details>

<a id="tab-code-of-conduct"></a>

<details>
<summary><strong>Code of Conduct</strong></summary>

- Community expectations live in [CODE_OF_CONDUCT.md](docs/CODE_OF_CONDUCT.md).
- The project uses the Contributor Covenant.

</details>

<a id="tab-license"></a>

<details>
<summary><strong>License</strong></summary>

- Antseed Studio is released under the [GNU General Public License v3.0](LICENSE).
  Copyright (c) 2026 Dean Shaked.
- Free to use, modify, and distribute, including for commercial purposes. If you distribute it or
  a version of it, you must pass on the source under the same licence.
- It is GPL because the Antseed web SDK it bundles (`@antseed/web-sdk`) is GPL-3.0.
- **The Antseed brand assets are not covered by the licence.** The Antseed name, logo and mascot
  images (`public/brand/`, `public/favicon.svg`) and the Antseed trailer with everything cut from
  it (`public/demo/`) stay with their owner. The GPL applies to the code. If you publish
  your own version, replace them.
- **Other companies' marks stay theirs.** The model makers' logos in `src/assets/brands/` are the
  single-colour drawings of `@lobehub/icons-static-svg` (MIT licence, LobeHub), and
  `public/brand/usdc.svg` is the USDC mark. The agents' logos in `src/assets/agents/` are the
  OpenClaw, Hermes and Cursor logos, each from the source its `agents.ts` names. Each is a
  trademark of its owner and is not covered by the licence, shown only to say who makes a model,
  which currency a price is in or which agent a setup is for.

</details>
