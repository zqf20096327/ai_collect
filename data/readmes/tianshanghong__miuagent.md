# miuAgent — Run DeepSeek Harness Online in Your Browser

English | [简体中文](./README.zh-CN.md)

miuAgent is a **zero-install**, **browser-local** workspace that runs the full DeepSeek Harness (`dsh`) agent runtime **online** inside a dedicated Web Worker — no account, no Node.js install, and no remote workspace server. Try it immediately with the built-in daily free allowance (no sign-up or API key required), then switch to your own DeepSeek API key (BYOK) anytime for heavier use.

https://github.com/user-attachments/assets/1dbd8b2b-9aa7-46ff-b69f-f230f76bb269

- **Live Workspace:** [Launch DeepSeek Harness Online (`miuagent.com/app`) →](https://miuagent.com/app)
- **26s Live Demo (YouTube mirror):** [Watch on YouTube (`youtu.be/i_ubWpl35JY`) →](https://youtu.be/i_ubWpl35JY)
- **Overview:** [miuAgent — Run DeepSeek Harness Online](https://miuagent.com/) · [DeepSeek Harness 网页版（中文）](https://miuagent.com/zh)
- **Companion Extension:** [Install from Chrome Web Store](https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea) · [Manual .zip](https://miuagent.com/downloads/miuagent-companion-v0.1.0.zip)
- **Source & License:** [GitHub (`tianshanghong/miuagent`)](https://github.com/tianshanghong/miuagent) · MIT

<details>
<summary>Static workspace screenshot</summary>

[![miuAgent — DeepSeek Harness online browser workspace](./public/workspace-preview.png)](https://miuagent.com/app)

</details>

> miuAgent is an independent open-source project. Not affiliated with DeepSeek.

## Why miuAgent

miuAgent removes the installation and hosting friction of a local agent runtime without giving up local file access or credential isolation:

- **Open a URL and start working:** no installer, no account, and no separate backend process for the agent runtime.
- **Your workspace stays on your device:** OPFS holds sessions, workspaces, and settings; backups are explicit `.tar.gz` archives.
- **Real tools in the browser:** a Worker shell, a double-sandboxed Python 3.13 runtime with 32 pinned offline wheels loaded on demand, image reading, and browser-managed MCP connections.
- **Full browser Bash shell (V2.6):** a dedicated lazy-loaded shell-child Worker bundles `just-bash` 3.6.5 with heredocs, conditionals/loops/case, arrays/functions, and Unix tooling (`awk`, `jq`, `sed`, `find`, `xargs`, `gzip`, `stat`), backed by a streaming fflate `node:zlib` shim, binary-safe 8-primitive Landlock filesystem RPC, and the preserved double-sandboxed `python3`/`python` path.
- **Right-sidebar interactive terminal (V2.7):** the upstream terminal UI is enabled with lazily loaded headless xterm, providing a line-oriented bash-compatible interactive shell (`Ctrl` + `` ` `` in supported web shortcuts) over the same VFS, OPFS, `python3` Pyodide bridge, and `/dsh/local` mounts, with persistent cwd/env, history, tab completion, paste, honest TUI/REPL boundary notices, and the same credentials/platform-config write guards.
- **Browser-native PDF rendering (V2.5):** `document_render` visually renders multi-page and CJK PDFs through same-origin, lazily loaded PDF.js behind virtual `pdfinfo` / `pdftoppm` commands — no CDN, no native Poppler binary, and zero first-screen PDF.js bytes.
- **Portable between browsers and devices:** sessions and files can move through Local backup export/restore when you switch browsers or machines.

| Capability | miuAgent (Browser-Local) | `npx @deepseek-ai/dsh web` (Local Node.js) | Cloud VM / VPS |
| --- | --- | --- | --- |
| Setup | Open URL — zero install, zero login | Requires Node.js and terminal | Provision server, SSH, reverse proxy |
| Storage & Privacy | Local browser OPFS (device-only) | Local disk | Remote provider disk |
| API Key Isolation | Private IndexedDB vault, sentinel-only VFS | Local config files on disk | Stored on remote server |
| Python & Shell | Double-sandboxed Pyodide 3.13 + Worker shell | Native OS Python & shell | Remote container/OS |
| Local Folder Mount (`/dsh/local`) | Desktop Chromium via File System Access API | Native filesystem | Requires sync/mount |
| Remote MCP | Streamable HTTP direct, or MV3 bridge for no-CORS servers | Native HTTP / stdio | Remote HTTP / stdio |

## Privacy & Security Model

miuAgent keeps trust boundaries explicit: browser storage is the source of truth for user data, while credentials are handled by a separate browser storage mechanism and never enter the agent-visible filesystem.

- **Private IndexedDB Key Vault & sentinels:** BYOK DeepSeek API keys and remote MCP secrets live in a dedicated private IndexedDB vault. The virtual filesystem credentials document contains only sentinel values, so agent file tools, shell commands, search, and Python cannot read real key bytes.
- **Origin-bound MCP & SSRF = 0:** Each MCP credential is pinned to the configured server origin. The gateway only proxies DeepSeek-native endpoints and never fetches arbitrary third-party URLs on the user's behalf.
- **Double-sandboxed Python 3.13:** Pyodide runs in a WASM worker nested inside a strict `sandbox="allow-scripts"` iframe with Landlock-style path grants, file/size quotas, and no network access. 32 pinned official wheels (numpy, pandas, matplotlib, Pillow, pypdf, openpyxl, xlrd, XlsxWriter, python-docx, python-pptx, lxml, beautifulsoup4, PyYAML, Jinja2, python-dateutil, pytz, tzdata, sqlite3, lzma, tabulate, markdown, and dependencies) are served same-origin with SHA-256 verification and loaded only when a Python AST import preflight needs them; pure stdlib runs fetch zero wheels.
- **Stateless zero-logging gateway & safe backups:** The gateway forwards model traffic without logging prompts, bodies, or API keys. Local backup export/restore in Settings → General → Data management excludes API keys, MCP secrets, platform config, and mounted `/dsh/local` folders.

**25s Key Vault Isolation Proof** ([YouTube mirror](https://youtu.be/6p6nefIu_SQ)) — bash only sees `__DSH_VAULT_MANAGED__`, Python is blocked from `.credentials.yaml`, and `.tar.gz` exports strip all secrets:

https://github.com/user-attachments/assets/d214e360-f2ed-4b1a-8522-682384f8b4a9

The optional gateway proxy exists only to forward model requests and apply quota limits for anonymous usage. It does not store sessions, workspace files, or prompts, and it can be self-hosted with your own credentials or replaced by direct BYOK usage.

## Browser Support & Boundaries

- **Runtime model:** the dsh plugin tree runs in a dedicated browser Host Worker, while shell commands boot an isolated lazy shell-child Worker; browser storage APIs provide persistence instead of a Node.js filesystem.
- **Desktop Chromium (Chrome, Edge, Arc, Brave):** full experience including native local folder mounts (`/dsh/local` via `showDirectoryPicker()`) and the optional companion extension.
- **Safari / iOS / iPadOS (WebKit) and Firefox:** sessions, OPFS workspaces, Worker shell, Python 3.13 sandbox, remote MCP (CORS or extension where supported), and `.tar.gz` backup transfer. Mobile browsers use the built-in OPFS workspace and file attachments instead of `/dsh/local`.
- **Not available in the browser runtime:** stdio MCP servers, native desktop processes, LibreOffice-backed Office conversion/recalculation (`document_convert` / `document_recalculate`), native binary desktop tools such as LibreOffice, interactive full-screen TUI programs (`vim`, `vi`, `nano`, `less`, `more`, `top`, `htop`), and the bare Python REPL in the line-oriented terminal. PDF `document_render` is available through the browser-native Poppler-compatible bridge (lazy PDF.js worker, CJK cmaps, standard fonts, all same-origin).
- **Responsive usage:** on phones and tablets, use the built-in OPFS workspace, the attachment upload button, and Local backup `.tar.gz` export/import instead of mounting a desktop folder.

## Companion Extension (Optional)

Most remote MCP servers that send proper CORS headers work directly with no extension. Install the optional **miuAgent Companion MCP Bridge** (MV3, no extra permissions, source-available) only when a remote MCP server blocks browser CORS requests or runs on localhost / an intranet without CORS headers.

<a href="https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea"><img src="./public/chrome-web-store-badge.png" alt="Available in the Chrome Web Store" width="206" height="58" /></a>

- **Chrome Web Store (recommended):** https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea
- **Manual / offline download (.zip):** https://miuagent.com/downloads/miuagent-companion-v0.1.0.zip
- **Source review:** [`extension/`](./extension)
- **Production packaging:** `npm run pack:extension -- --origin=https://<your-domain>`

The packaged extension swaps the development loopback allowlist for one explicit HTTPS origin, strips cookies, blocks redirects, and refuses non-HTTP(S) schemes. Never publish a universal `http://*/*` or `https://*/*` content-script allowlist.

The download ZIP is built from the same seven runtime files as `dist/extension-prod/` and carries a production `manifest.json` whose content-script matches and `ALLOWED_APP_ORIGINS` both point at a single HTTPS origin.

## Quick Start & Self-Hosting

### Run locally with the mock upstream

```bash
npm install
npm run pack:vfs
npm run pack:extension
npm run build
UPSTREAM_MODE=mock npm run dev
```

Open http://localhost:8787/ for the landing page and http://localhost:8787/app for the workspace. The mock upstream needs no API key and drives real tool calls (for example, `write hello.txt ...`).

The five steps above run the whole local product loop: VFS image packing, production extension ZIP generation, landing pages and app shell build, and the Node gateway with static asset serving.

### Connect to the real DeepSeek API

```bash
UPSTREAM_MODE=deepseek \
DEEPSEEK_API_KEY=sk-... \
QUOTA_HMAC_SECRET="$(openssl rand -hex 32)" \
npm start
```

Those three variables are the minimum required configuration. Optional concurrency, budget, and rate-limit settings are documented directly in [`src/gateway/app.ts`](./src/gateway/app.ts).

Usage data does not need a database for the browser-local product: workspaces live in the user's browser, and self-hosted deployments may layer their own analytics or access controls at the reverse proxy.

### Deploy to Cloudflare Workers

```bash
cp wrangler.jsonc wrangler.prod.jsonc
# Edit wrangler.prod.jsonc with your custom domain and quota settings
npx wrangler login
npx wrangler secret put DEEPSEEK_API_KEY
npx wrangler secret put QUOTA_HMAC_SECRET
npm run deploy:cf:prod
```

[`wrangler.jsonc`](./wrangler.jsonc) is a safe public template with placeholder domains and conservative quota defaults. For a real deployment, copy it to `wrangler.prod.jsonc` (ignored by git), fill in your own domains and quota values, and run `npm run deploy:cf:prod`; alternatively edit `wrangler.jsonc` directly and run `npm run deploy:cf`. Both scripts pack the VFS image, build the production extension ZIP, build the landing pages and app shell, and deploy with Wrangler.

## Project Structure

The repository is intentionally small and keeps the browser runtime, landing pages, companion extension, and deployment entry points together:

```text
src/                 Gateway + Worker host + browser bridge sources
packages/            Local miuAgent branding plugin
extension/           Companion MV3 extension source
public/              Landing pages, shared CSS, fonts, preview, crawler files
scripts/             VFS image and production extension packaging
tests/               Vitest unit tests and Playwright end-to-end tests
```

## Development & Testing

```bash
npm test
npm run test:e2e
npx tsc --noEmit
```

`npm test` runs **14 Vitest files / 232 unit tests** (gateway, PDF renderer, OPFS, persistence, shell/just-bash/zlib, browser terminal/xterm loader, Pyodide sandbox, MCP bridge, branding, and runtime polyfills). `npm run test:e2e` runs **20 Playwright browser scenarios** against a local mock upstream, including the V2.7 right-sidebar terminal flow, V2.6 full Bash shell, and V2.5's 32-wheel offline on-demand Python loading and real multi-page `document_render` PDF flow.

Before opening a pull request, run all three checks above. The end-to-end suite uses an isolated browser profile, exercises real OPFS persistence, checks the landing pages and redirects, verifies offline wheel loading with zero external requests, exercises PDF.js lazy loading and broken-PDF handling, and verifies backup export/restore plus the companion extension bridge.

## License & Credits

Contributions, bug reports, and documentation improvements are welcome through GitHub issues and pull requests. For security-sensitive reports, avoid posting live API keys or private workspace contents in public issues.

miuAgent is released under the **MIT License** (see [`LICENSE`](./LICENSE)).

Built on and grateful to: **DeepSeek Harness** (MIT License), **Newsreader** and **Inter** (SIL Open Font License), **Pyodide**, and **SQLite WASM**.
