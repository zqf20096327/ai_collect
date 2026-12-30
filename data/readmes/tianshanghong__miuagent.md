# miuAgent — Run DeepSeek Harness Online in Your Browser

English | [简体中文](./README.zh-CN.md)

[miuAgent](https://miuagent.com/) is a **zero-install**, **browser-local** workspace that runs the full DeepSeek Harness (`dsh`) agent runtime **online** inside a dedicated Web Worker. No account, no Node.js install, and no remote workspace server are required. Start immediately with the built-in daily free allowance, then switch to your own DeepSeek API key (BYOK) whenever you need more capacity.

https://github.com/user-attachments/assets/1dbd8b2b-9aa7-46ff-b69f-f230f76bb269

- **Overview & Guide:** [miuAgent — Run DeepSeek Harness Online](https://miuagent.com/) · [DeepSeek Harness 网页版（中文）](https://miuagent.com/zh)
- **Direct Workspace:** [Launch DeepSeek Harness Online (`miuagent.com/app`) →](https://miuagent.com/app)
- **Run a GitHub Skill:** [How GitHub Skills work](#run-any-github-skill-in-one-click) · [Try invoice-pdf-extractor →](https://miuagent.com/app?skill=tianshanghong/miuagent/main/skills/invoice-pdf-extractor)
- **26s Live Demo (YouTube mirror):** [Watch on YouTube (`youtu.be/i_ubWpl35JY`) →](https://youtu.be/i_ubWpl35JY)
- **Companion Extension:** [Install from Chrome Web Store](https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea) · [Manual .zip](https://miuagent.com/downloads/miuagent-companion-v0.1.1.zip)
- **Source & License:** [GitHub (`tianshanghong/miuagent`)](https://github.com/tianshanghong/miuagent) · MIT

<details>
<summary>Static workspace screenshot</summary>

[![miuAgent — DeepSeek Harness online browser workspace](./public/workspace-preview.png)](https://miuagent.com/app)

</details>

> miuAgent is an independent open-source project. Not affiliated with DeepSeek.

## Why miuAgent

- **Open a URL and start working:** there is no installer, no account, and no separate backend process for the agent runtime. Use the built-in daily free allowance or connect your own DeepSeek API key.
- **Your workspace stays on your device:** OPFS stores sessions, workspaces, and settings locally, while Local backup exports and restores portable `.tar.gz` archives when you move between browsers or devices.
- **Full shell and terminal in the browser:** a lazy Worker runs `just-bash` with heredocs, loops, and Unix tools, while the right-sidebar interactive terminal shares the same workspace with persistent cwd, environment, history, and completion.
- **Offline Python for data and documents:** double-sandboxed Pyodide provides scientific, data, and document packages such as numpy, pandas, matplotlib, scipy, scikit-learn, PyMuPDF, openpyxl, python-docx, python-pptx, and reportlab, plus seven lazily loaded SIL OFL CJK TTF fonts for Chinese, Japanese, and Korean PDF and chart output without network access.
- **Browser-native PDF rendering:** `document_render` renders multi-page and CJK PDFs through same-origin PDF.js behind virtual `pdfinfo` and `pdftoppm` commands, with no CDN and no native Poppler binary.
- **One-click GitHub Skills and remote MCP:** load a standard plain-text `SKILL.md` bundle from GitHub with a review card and prefilled session, and connect Streamable HTTP MCP servers with no auth, Bearer tokens, or browser-native OAuth 2.1 + PKCE directly or through the optional companion extension.

## Browser-Local vs Local CLI vs Cloud VM

| Capability | miuAgent (Browser-Local) | `npx @deepseek-ai/dsh web` (Local Node.js) | Cloud VM / VPS |
| --- | --- | --- | --- |
| Setup | Open URL: zero install, zero login | Requires Node.js and a terminal | Provision server, SSH, reverse proxy |
| Storage & Privacy | Local browser OPFS (device-only) | Local disk | Remote provider disk |
| API Key Isolation | Private IndexedDB vault, sentinel-only VFS | Local config files on disk | Stored on remote server |
| Bash & Terminal | Full Bash shell (just-bash) + right-sidebar interactive terminal | Native OS shell | Remote SSH shell |
| Python | Double-sandboxed offline Python (Pyodide) | Native OS Python | Remote container or OS |
| PDF Rendering | Browser-native PDF.js via `pdfinfo` / `pdftoppm` (multi-page, CJK) | Native Poppler | Remote Poppler / tools |
| GitHub Skills | One-click GitHub `SKILL.md` runner with review card | Manual download and setup | Requires custom tooling |
| Local Folder Mount (`/dsh/local`) | Desktop Chromium via File System Access API | Native filesystem | Requires sync or mount |
| Remote MCP | Streamable HTTP (no auth, Bearer, OAuth 2.1 + PKCE) direct, or MV3 bridge for no-CORS servers | Native HTTP / stdio | Remote HTTP / stdio |

## Run Any GitHub Skill in One Click

Paste a GitHub Skill path or URL into `/app?skill=...` to load a plain-text `SKILL.md` bundle directly from GitHub. miuAgent shows a full safety review card before writing anything, then installs the files into `/dsh/home/skills/<name>/` and prefills a new local session for execution.

| Skill | What it does | Live Demo |
| --- | --- | --- |
| `invoice-pdf-extractor` | Generate a sample invoice PDF and extract key invoice fields offline with Python | [Try invoice-pdf-extractor →](https://miuagent.com/app?skill=tianshanghong/miuagent/main/skills/invoice-pdf-extractor) |
| `csv-reconcile` | Reconcile a bank CSV export against a ledger CSV with clear match and mismatch summaries | [Try csv-reconcile →](https://miuagent.com/app?skill=tianshanghong/miuagent/main/skills/csv-reconcile) |
| `workspace-organizer` | Scan a workspace and print a read-only organization plan grouped by file type | [Try workspace-organizer →](https://miuagent.com/app?skill=tianshanghong/miuagent/main/skills/workspace-organizer) |

[![Run in miuAgent](./public/badge-run-skill.svg)](https://miuagent.com/app?skill=tianshanghong/miuagent/main/skills/invoice-pdf-extractor)

Copy this Markdown badge into any skill repository:

```markdown
[![Run in miuAgent](https://miuagent.com/badge-run-skill.svg)](https://miuagent.com/app?skill=owner/repo/main/skills/my-skill)
```

## Privacy, Sandbox & API Key Isolation

miuAgent keeps user data in browser storage and credentials in a separate private vault, so the agent-visible filesystem never contains real secrets.

- **Private IndexedDB Key Vault & Sentinels:** BYOK DeepSeek API keys and remote MCP secrets live in a dedicated private IndexedDB vault. The virtual filesystem credentials file contains only sentinel values, so agent file tools, shell commands, search, and Python cannot read real key bytes.
- **Origin-Bound MCP & SSRF = 0:** each MCP credential is pinned to its configured server origin. The gateway only proxies DeepSeek-native endpoints and never fetches arbitrary third-party URLs on the user's behalf.
- **Double-Sandboxed Offline Python:** Pyodide runs in a WASM worker inside a strict `sandbox="allow-scripts"` iframe with path grants, quotas, and no network access. Core packages include `numpy`, `pandas`, `matplotlib`, `scipy`, `scikit-learn`, `PyMuPDF`, `openpyxl`, `python-docx`, `python-pptx`, and `reportlab`; all packages are served same-origin with SHA-256 verification. Seven SIL OFL 1.1 CJK TTF fonts (`NotoSansSC`, `NotoSerifSC`, `LXGWWenKaiLite`, `NotoSansJP`, `NotoSansKR`) are lazily loaded on demand under `/usr/share/fonts/cjk/` for `reportlab`, `fpdf2`, `Pillow`, and `matplotlib`.

  <details><summary>Included offline Python packages</summary>

  numpy, pandas, matplotlib, scipy, scikit-learn, statsmodels, sympy, seaborn, networkx, pyarrow, PyMuPDF/fitz, reportlab, fpdf2, python-calamine, pydantic, Pillow, pypdf, openpyxl, xlrd, XlsxWriter, python-docx, python-pptx, lxml, beautifulsoup4, PyYAML, Jinja2, python-dateutil, pytz, tzdata, sqlite3, lzma, regex, orjson, tqdm, msgpack, charset-normalizer, tabulate, markdown, and their pinned dependencies.

  </details>
- **Stateless Zero-Logging Gateway & Secret-Free Backups:** the optional gateway forwards model traffic without logging prompts, bodies, or API keys. Local backup export and restore excludes API keys, MCP secrets, platform config, and mounted `/dsh/local` folders.

**25s Key Vault Isolation Proof** ([YouTube mirror](https://youtu.be/6p6nefIu_SQ)): bash only sees `__DSH_VAULT_MANAGED__`, Python is blocked from `.credentials.yaml`, and `.tar.gz` exports strip all secrets.

https://github.com/user-attachments/assets/d214e360-f2ed-4b1a-8522-682384f8b4a9

## Browser Support & Boundaries

- **Desktop Chromium (Chrome, Edge, Arc, Brave):** full experience, including native local folder mounts (`/dsh/local` via `showDirectoryPicker()`) and the optional companion extension.
- **Safari / iOS / iPadOS (WebKit) and Firefox:** sessions, OPFS workspaces, Worker shell, offline Python sandbox, remote MCP (CORS or extension where supported), and `.tar.gz` backup transfer. Mobile browsers use the built-in OPFS workspace and file attachments instead of `/dsh/local`.
- **Not available in the browser runtime:** stdio MCP servers, native desktop processes, LibreOffice-backed Office conversion or recalculation, interactive full-screen TUI programs (`vim`, `vi`, `nano`, `less`, `more`, `top`, `htop`), and the bare Python REPL in the line-oriented terminal.
- **Responsive usage:** on phones and tablets, use the built-in OPFS workspace, the attachment upload button, and Local backup `.tar.gz` export/import instead of mounting a desktop folder.

## Companion Extension for No-CORS MCP Servers

Most remote MCP servers with proper CORS headers—including OAuth 2.1 + PKCE servers using the browser callback tab—connect directly without an extension. Install the optional **miuAgent Companion MCP Bridge** (MV3, no extra permissions, source-available) only when a remote MCP server blocks browser CORS requests (including OAuth servers that block CORS) or runs on localhost / an intranet without CORS headers.

<a href="https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea"><img src="./public/chrome-web-store-badge.png" alt="Available in the Chrome Web Store" width="206" height="58" /></a>

- **Chrome Web Store (recommended):** https://chromewebstore.google.com/detail/miuagent-companion-mcp-br/ohhndoojkohppcbicnhpbdapkpcdagea
- **Manual / offline download (.zip):** https://miuagent.com/downloads/miuagent-companion-v0.1.1.zip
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

To raise the skill-discovery quota in production from GitHub's anonymous 60 req/hr to 5,000 req/hr plus Cloudflare edge cache, optionally set a zero-write public read-only GitHub token once: `npx wrangler secret put GITHUB_TOKEN --config wrangler.prod.jsonc` (a Fine-grained PAT limited to Public Repositories read-only, or a 0-scope Classic PAT). Without it the gateway runs anonymously; never write any real token into `wrangler.jsonc`, `wrangler.prod.jsonc`, or repository files.

## Project Structure

The repository is intentionally small and keeps the browser runtime, landing pages, companion extension, and deployment entry points together:

```text
src/                 Gateway + Worker host + browser bridge sources
packages/            Local miuAgent branding plugin
extension/           Companion MV3 extension source
public/              Landing pages, shared CSS, fonts, preview, crawler files
scripts/             VFS image and production extension packaging
skills/              Built-in plain-text SKILL.md examples
tests/               Vitest unit tests and Playwright end-to-end tests
```

## Development & Testing

```bash
npm test
npm run test:e2e
npx tsc --noEmit
```

`npm test` runs **15 Vitest files / 366 unit tests** (gateway, PDF renderer, OPFS, persistence, shell/just-bash/zlib, browser terminal/xterm loader, Pyodide sandbox, MCP bridge, branding, Skill Runner, and runtime polyfills). `npm run test:e2e` runs **24 Playwright browser scenarios** against a local mock upstream, covering the Browser Skill Runner flow for single skills and GitHub Skill collections (same-origin `/_skill/tree` discovery mocks, raw data-plane mocks, collection review and sequential batch install, native VFS skill injection, overwrite, errors, ephemeral mode), browser-native OAuth 2.1 + PKCE MCP authorization and refresh, right-sidebar terminal, full Bash shell, offline Python package loading, and real multi-page `document_render` PDF rendering.

Before opening a pull request, run all three checks above. The end-to-end suite uses an isolated browser profile, exercises real OPFS persistence, checks the landing pages and redirects, verifies offline package loading with zero external requests, exercises PDF.js lazy loading and broken-PDF handling, verifies backup export/restore plus the companion extension bridge, and drives the Browser Skill Runner with zero browser `api.github.com` requests.

## FAQ

### Do I need an account or login? Where is my data stored?

No account or login is required. Sessions, workspaces, and settings persist locally in browser OPFS on your device, and you can export or restore them anytime from Settings → General → Data management (Local backup).

### Can the agent, shell, or Python read my DeepSeek API key?

No. API keys live in a private IndexedDB vault physically separated from the VFS and OPFS. Agent tools, shell commands, search, and Python only see sentinel values, never the real key bytes.

### Is it safe to run a third-party `SKILL.md` from GitHub?

miuAgent fetches only plain-text files, validates paths, file count, size, UTF-8 text, and frontmatter, and shows a complete review card before installing anything into `/dsh/home/skills/<name>/`. A `?skill=` link to a folder can also review and install a collection of skills one by one after you select them. Skills are instructions rather than native code, and any Python or shell commands they suggest run inside the same browser sandbox; still review the skill source before installing.

### Is miuAgent affiliated with DeepSeek?

No. miuAgent is an independent open-source web deployment powered by DeepSeek Harness under the MIT License. It is not affiliated with, endorsed by, or operated by DeepSeek.

## License & Credits

Contributions, bug reports, and documentation improvements are welcome through GitHub issues and pull requests. For security-sensitive reports, avoid posting live API keys or private workspace contents in public issues.

miuAgent is released under the **MIT License** (see [`LICENSE`](./LICENSE)).

Built on and grateful to: **DeepSeek Harness** (MIT License), **Newsreader** and **Inter** (SIL Open Font License), **Pyodide**, and **SQLite WASM**.
