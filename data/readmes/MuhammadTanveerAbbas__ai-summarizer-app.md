<a id="top"></a>

<div align="center">

<img src="public/favicon.svg" alt="AI Summarizer logo" width="80" height="80">

<h1>AI Summarizer</h1>

<p><strong>Paste an article link and get a short, readable summary in seconds, for anyone who needs the gist of a long read fast.</strong></p>

<p>
  <img src="https://img.shields.io/badge/React-19.3.1-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 19.3.1">
  <img src="https://img.shields.io/badge/Vite-8.4.5-646CFF?style=flat-square&logo=vite&logoColor=FFD62E" alt="Vite 8.4.5">
  <img src="https://img.shields.io/badge/Tailwind_CSS-4.3.5-0F172A?style=flat-square&logo=tailwindcss&logoColor=38BDF8" alt="Tailwind CSS 4.3.5">
  <img src="https://img.shields.io/badge/Redux_Toolkit-2.16.0-764ABC?style=flat-square&logo=redux&logoColor=white" alt="Redux Toolkit 2.16.0">
  <a href="LICENSE"><img src="https://img.shields.io/github/license/MuhammadTanveerAbbas/ai-summarizer-app?style=flat-square&color=16A34A" alt="License: MIT"></a>
</p>

<p>
  <a href="https://url-ai-summarizer.vercel.app/"><img src="https://img.shields.io/badge/Live_app-C2410C?style=for-the-badge&logo=vercel&logoColor=white" alt="Live app"></a>
</p>

<a href="https://url-ai-summarizer.vercel.app/"><img src="public/og.png" alt="AI Summarizer: Turn long articles into short, clear summaries." width="100%"></a>

<p>
  <a href="#features"><img src="https://api.iconify.design/lucide/sparkles.svg?color=%23F59E0B" width="14" height="14" alt=""> Features</a> ·
  <a href="#setup"><img src="https://api.iconify.design/lucide/rocket.svg?color=%233B82F6" width="14" height="14" alt=""> Setup</a> ·
  <a href="#structure"><img src="https://api.iconify.design/lucide/folder-tree.svg?color=%2310B981" width="14" height="14" alt=""> Structure</a> ·
  <a href="#case-study"><img src="https://api.iconify.design/lucide/book-open.svg?color=%238B5CF6" width="14" height="14" alt=""> Case study</a> ·
  <a href="#learnings"><img src="https://api.iconify.design/lucide/lightbulb.svg?color=%23EC4899" width="14" height="14" alt=""> Learnings</a>
</p>

</div>

<a id="overview"></a>

## <img src="https://api.iconify.design/lucide/info.svg?color=%230EA5E9" width="22" height="22" alt=""> Overview

**Problem:** A long article takes minutes to read, and most summary tools need an API key, an account or a server.

**Solution:** AI Summarizer takes an article URL, scores its sentences by word frequency in the browser, and returns the three most important sentences in their original order.

> [!NOTE]
> Status: active development. Last verified on 2026-12-28 at version 1.0.0.

<a id="features"></a>

## <img src="https://api.iconify.design/lucide/sparkles.svg?color=%23F59E0B" width="22" height="22" alt=""> Features

| Feature | What you can do | What you get |
|---|---|---|
| <img src="https://api.iconify.design/lucide/link-2.svg?color=%233B82F6" width="14" height="14" alt=""> **Link input** | Paste any public article URL, with or without `https://` | One normalized link to summarize |
| <img src="https://api.iconify.design/lucide/file-text.svg?color=%238B5CF6" width="14" height="14" alt=""> **Extractive summary** | Submit the link and wait a few seconds | The top 3 sentences, at most 480 characters |
| <img src="https://api.iconify.design/lucide/history.svg?color=%2310B981" width="14" height="14" alt=""> **Saved history** | Summarize several articles | Every summary kept in `localStorage`, newest first, one entry per URL |
| <img src="https://api.iconify.design/lucide/copy.svg?color=%23F59E0B" width="14" height="14" alt=""> **Copy** | Copy a summary or a saved link | Text on your clipboard, with a textarea fallback on plain HTTP |
| <img src="https://api.iconify.design/lucide/globe.svg?color=%2306B6D4" width="14" height="14" alt=""> **Source icons** | Browse the history | Each site's favicon, or a globe when it cannot load |
| <img src="https://api.iconify.design/lucide/trash-2.svg?color=%23EF4444" width="14" height="14" alt=""> **Clear history** | Press Clear, then confirm | Empty history on this device |

<a id="setup"></a>

## <img src="https://api.iconify.design/lucide/rocket.svg?color=%233B82F6" width="22" height="22" alt=""> Setup

**You need:** Node 20.19+ or 22.12+ (required by Vite 8), pnpm (the lockfile is pnpm), and no service account.

```bash
git clone https://github.com/MuhammadTanveerAbbas/ai-summarizer-app.git
cd ai-summarizer-app
pnpm install
```

No environment variables are needed. Articles are read with the free [Jina reader](https://r.jina.ai/), which takes no key, and the summarizer runs in the browser. `.env.example` documents this.

> [!WARNING]
> There is no secret to configure. Never commit a `.env.local` or any key to this repository.

Start the app:

```bash
pnpm dev
```

Open http://localhost:5173. You should see the AI Summarizer page with the article URL field.

<details>
<summary><strong>All commands</strong></summary>

| Command | What it does |
|---|---|
| `pnpm dev` | Starts local development |
| `pnpm build` | Creates the production build in `dist/` |
| `pnpm preview` | Serves the production build locally |
| `pnpm lint` | ESLint over `src`, zero warnings allowed |
| `pnpm test` | Unit tests for `summarize.js` and `url.js` with `node:test` |

</details>

<details>
<summary><strong>Troubleshooting</strong></summary>

| Problem | Cause | Fix |
|---|---|---|
| "The free reader is busy right now. Wait a moment and try again." | r.jina.ai answered 429, its free rate limit | Wait a minute, then submit again |
| "The reader could not open that link (404). Try another article." | The reader could not fetch the page | Check the link opens in a browser, then use a public article URL |
| "Could not reach the reader. Check your connection and try again." | The request failed before any response | Check the network, or an extension blocking r.jina.ai |
| "No readable text came back for this link. Try another article." | The page had no prose the summarizer could score | Try an article with real text, not a video or app page |

</details>

<a id="usage"></a>

## <img src="https://api.iconify.design/lucide/mouse-pointer-click.svg?color=%236366F1" width="22" height="22" alt=""> Usage

1. Paste an article URL into the field and press **Summarize**.
2. Read the summary in the panel, then press **Copy summary** or **Open article**.
3. Pick any row under **Recent** to reopen an old summary, or **Clear** to empty the history.

<a id="architecture"></a>

## <img src="https://api.iconify.design/lucide/network.svg?color=%2306B6D4" width="22" height="22" alt=""> Architecture

```mermaid
flowchart LR
    U["User"] --> A["React app (Vite)"]
    A --> Q["RTK Query getSummary"]
    Q --> R["Jina reader r.jina.ai"]
    Q --> S["Summarizer in the browser"]
    A --> L[("localStorage")]
```

| Area | Tool and version | Role |
|---|---|---|
| Framework | React 19.3.1 | Builds the single page UI |
| Build | Vite 8.4.5 | Dev server and production bundle |
| Language | JavaScript (ES modules) | App, hooks and helpers |
| State | Redux Toolkit 2.16.0 with RTK Query, react-redux 9.3.2 | Runs `getSummary` as a custom `queryFn` |
| Styling | Tailwind CSS 4.3.5 | Design tokens in `@theme` and component classes |
| Icons | lucide-react 1.95.0 | Interface icons |
| Service | Jina reader (`r.jina.ai`) | Fetches the article text. Without it the app cannot read any link |

**Security:** everything runs in the browser. There are no secrets, no accounts and no server of our own. Only the article URL is sent to r.jina.ai, and history stays in `localStorage` on the device.

<a id="structure"></a>

## <img src="https://api.iconify.design/lucide/folder-tree.svg?color=%2310B981" width="22" height="22" alt=""> Structure

```text
ai-summarizer-app/
    public/
        apple-touch-icon.png      180px icon for iOS home screens
        browserconfig.xml         Windows tile config
        favicon.ico               classic favicon
        favicon.svg               brand mark as SVG
        icon-192.png              PWA icon, 192px
        icon-512.png              PWA icon, 512px
        icon-maskable-512.png     maskable PWA icon
        llms.txt                  short guide for LLM agents
        mstile-150x150.png        Windows tile
        og.png                    1200x630 social card and README hero
        robots.txt                crawler rules and sitemap pointer
        safari-pinned-tab.svg     pinned tab mask icon
        sitemap.xml               list of public pages
        site.webmanifest          PWA manifest
        404.html                  not found page, served with a 404 status
    scripts/
        summarize.test.mjs        unit tests for summarize.js and url.js
    src/
        components/
            About.jsx             about section with highlights and contact links
            Demo.jsx              form, panel and history state
            Footer.jsx            brand, social links and credit
            GithubIcon.jsx        GitHub mark SVG
            Header.jsx            logo and GitHub link
            Hero.jsx              h1 and one-line pitch
            HistoryList.jsx       saved summaries with copy and clear
            Mark.jsx              brand mark SVG
            SiteIcon.jsx          site favicon with a globe fallback
            SummarizeForm.jsx     URL field and submit button
            SummaryPanel.jsx      idle, loading, error and success states
        hooks/
            useHistory.js         localStorage history
        lib/
            clipboard.js          copy with a textarea fallback
            reader.js             Jina reader fetch and response parsing
            summarize.js          extractive sentence scoring
            url.js                URL normalization, site names, favicons
        services/
            article.js            RTK Query getSummary with a custom queryFn
            store.js              Redux store
        App.css                   Tailwind import, @theme tokens and component classes
        App.jsx                   page shell
        main.jsx                  entry, React root and Redux provider
    .env.example                  no keys needed, explains the reader
    .eslintrc.cjs                 ESLint config
    .gitignore                    ignores node_modules, dist and env files
    index.html                    meta tags, icons, JSON-LD and the app mount
    LICENSE                       MIT
    package.json                  scripts and dependencies
    pnpm-lock.yaml                exact dependency versions
    pnpm-workspace.yaml           pnpm settings, allows the esbuild postinstall
    postcss.config.js             Tailwind 4 PostCSS plugin
    vite.config.js                Vite with the React plugin
```

### <img src="https://api.iconify.design/lucide/file-code.svg?color=%230EA5E9" width="18" height="18" alt=""> Key files

| File | What it does | Why it exists | How it connects |
|---|---|---|---|
| `index.html` | Holds the title, meta tags, icons, JSON-LD and `<div id="root">` | One static entry for the whole SPA | Vite serves it, `src/main.jsx` mounts into it |
| `src/main.jsx` | Creates the React root and wraps the app in the Redux provider | Wires React and Redux once | Imports `App.jsx` and `services/store.js` |
| `src/App.jsx` | Lays out Header, Hero, Demo, About and Footer | Keeps the page shell small | Imports the five layout components |
| `src/components/About.jsx` | Two-column editorial overview with highlight cards and links | Explains how the tool works and links to author/issues | Rendered below `Demo` in `App.jsx` |
| `src/components/Demo.jsx` | Holds the URL, result and copy state, calls `getSummary` | The interactive core | Uses `article.js`, `useHistory.js`, `url.js`, `clipboard.js` |
| `src/services/article.js` | Defines `getSummary` as an RTK Query `queryFn` | Loading and error states for free | Calls `reader.js` and `summarize.js` |
| `src/lib/reader.js` | Fetches `r.jina.ai/<url>` and splits title and body | CORS-free article reading | Used by `article.js` |
| `src/lib/summarize.js` | Strips markdown, filters sentences, scores by word frequency | Local summary with no API | Used by `article.js` |
| `src/lib/url.js` | Normalizes input, derives site names and favicon URLs | Clean labels in the form and history | Used by `Demo.jsx`, `article.js`, `HistoryList.jsx`, `SummaryPanel.jsx` |
| `src/hooks/useHistory.js` | Reads and writes the `articles` key in `localStorage` | History without a backend | Used by `Demo.jsx` |
| `src/components/SummaryPanel.jsx` | Shows idle, loading, error and success states | One place for the live region | Receives the `result` object from `Demo.jsx` |
| `src/App.css` | Tailwind import, `@theme` tokens and the component classes | One place for the whole design system | Every component's `className` uses its classes |

<a id="tech-stack"></a>

## <img src="https://api.iconify.design/lucide/layers.svg?color=%238B5CF6" width="22" height="22" alt=""> Tech stack

| Tool | Role |
|---|---|
| <img src="https://api.iconify.design/logos/react.svg" width="18" height="18" alt=""> **React 19.3.1** | Interface and state bindings |
| <img src="https://api.iconify.design/logos/vitejs.svg" width="18" height="18" alt=""> **Vite 8.4.5** | Dev server and build |
| <img src="https://api.iconify.design/logos/redux.svg" width="18" height="18" alt=""> **Redux Toolkit 2.16.0** | `getSummary` query via RTK Query |
| <img src="https://api.iconify.design/logos/tailwindcss-icon.svg" width="18" height="18" alt=""> **Tailwind CSS 4.3.5** | Styling |
| <img src="https://api.iconify.design/simple-icons/lucide.svg?color=%23F56565" width="18" height="18" alt=""> **Lucide React 1.95.0** | Interface icons |
| <img src="https://api.iconify.design/logos/javascript.svg" width="18" height="18" alt=""> **JavaScript** | App, hooks and helpers |
| <img src="https://api.iconify.design/logos/pnpm.svg" width="18" height="18" alt=""> **pnpm** | Package manager, pinned by `pnpm-lock.yaml` |
| <img src="https://api.iconify.design/logos/eslint.svg" width="18" height="18" alt=""> **ESLint 8.38.0** | Lint with zero warnings allowed |

<a id="how-it-works"></a>

## <img src="https://api.iconify.design/lucide/workflow.svg?color=%2314B8A6" width="22" height="22" alt=""> How it works

1. **Submit:** `Demo.jsx` normalizes the pasted URL with `normalizeUrl` in `src/lib/url.js` and starts the lazy `getSummary` query. A bad link shows a message under the field instead.
2. **Read:** `readArticle` in `src/lib/reader.js` fetches `https://r.jina.ai/<url>` and `parseReaderResponse` splits out the page title and markdown body. A 429 rate limit gets its own retry message.
3. **Summarize:** `summarizeText` in `src/lib/summarize.js` strips markdown, drops short, huge or non-prose sentences, scores the rest by word frequency and picks the top 3 in original order, capped at 480 characters.
4. **Show and save:** `SummaryPanel.jsx` renders the summary, and `useHistory.js` stores it in `localStorage` under `articles`, replacing any older entry for the same URL.
5. **Reopen:** clicking a history row restores its summary and URL without a new request, and copying uses the Clipboard API with a textarea fallback.

<a id="case-study"></a>

## <img src="https://api.iconify.design/lucide/book-open.svg?color=%238B5CF6" width="22" height="22" alt=""> Case study

**Context:** A personal project by Muhammad Tanveer Abbas: a free tool that shortens long articles for anyone who wants the gist first.

**Problem:** Fetching arbitrary pages from the browser runs into CORS, and a generated summary usually needs a paid AI API and a backend to hide its key.

**Constraints:** No API key, no backend, static hosting, and a small bundle on a low-power machine.

**Approach:** The app reads pages through the free Jina reader, summarizes them with a dependency-free extractive scorer that runs in the browser, and keeps history in `localStorage`.

| Decision | Chosen | Alternative | Reason | Cost of this choice |
|---|---|---|---|---|
| Where to summarize | Extractively, in the browser (`src/lib/summarize.js`) | A hosted LLM API | No key, no cost, and the article text never leaves the browser | Summaries are less fluent than generated ones |
| How to read pages | Jina reader (`r.jina.ai`) | Fetching the page directly | No CORS problems and no HTML parser to maintain | Depends on a free external service and its rate limits |
| How to run the request | RTK Query custom `queryFn` (`src/services/article.js`) | Plain `fetch` in the component | Standard loading, error and success states | Pulls Redux into a small app |
| Where to keep history | `localStorage` (`src/hooks/useHistory.js`) | A database or account | Nothing to log in to, nothing to run | History stays on one device |

**Outcome:** What now works: paste a URL, get a summary, copy it, reopen it later. No metrics were measured, so none are claimed.

<a id="learnings"></a>

## <img src="https://api.iconify.design/lucide/lightbulb.svg?color=%23EAB308" width="22" height="22" alt=""> Learnings

| Challenge | What I learned | What I would change |
|---|---|---|
| Older Safari lacks regex lookbehind | `splitSentences` uses a replace and split instead | Add a test for the sentence splitter |
| iOS zooms in on inputs under 16px | The input stays 16px on phones (`App.css`) | Nothing, the fix is one line |
| The Clipboard API needs HTTPS | `clipboard.js` falls back to a hidden textarea | Drop the fallback when everything is HTTPS |
| Navigation menus pollute extracted text | `looksLikeProse` rejects link lists before ranking | Tune the stopword list with more real articles |
| No test framework in the repo | `node:test` ships with Node, so tests need no dependency at all | Cover `reader.js` parsing and `useHistory` next |

<a id="deployment"></a>

## <img src="https://api.iconify.design/lucide/cloud-upload.svg?color=%232563EB" width="22" height="22" alt=""> Deployment

The live app runs on Vercel at https://url-ai-summarizer.vercel.app/. Import the repository, keep the Vite preset (build `pnpm build`, output `dist`), and set no environment variables.

```bash
pnpm build
```

Then check:

1. [ ] Pasting a real article URL shows a summary.
2. [ ] `/og.png`, `/robots.txt`, `/sitemap.xml` and `/llms.txt` load on the live domain.
3. [ ] History survives a reload.
4. [ ] An unknown path shows the 404 page with a 404 status.

<a id="limitations"></a>

## <img src="https://api.iconify.design/lucide/triangle-alert.svg?color=%23EF4444" width="22" height="22" alt=""> Limitations

1. Reading depends on the free Jina reader. When it is rate limited, the app can only show a retry message.
2. Summaries are extractive, so quality depends on the article's own sentences.
3. History lives in `localStorage` on one device, with no sync and no export.
4. No offline mode, since the reader needs the network.

<a id="contributing"></a>

## <img src="https://api.iconify.design/lucide/git-pull-request.svg?color=%2322C55E" width="22" height="22" alt=""> Contributing

Make one focused change per pull request and run `pnpm lint` and `pnpm build` first.

<a id="license"></a>

## <img src="https://api.iconify.design/lucide/scale.svg?color=%2364748B" width="22" height="22" alt=""> License

Released under the MIT license. See [LICENSE](LICENSE).

<a id="community"></a>

## <img src="https://api.iconify.design/lucide/users.svg?color=%23EC4899" width="22" height="22" alt=""> Community

<p align="left">
  <a href="https://github.com/MuhammadTanveerAbbas/ai-summarizer-app"><img src="https://api.iconify.design/lucide/star.svg?color=%23F59E0B" width="14" height="14" alt=""> Star the repo</a> ·
  <a href="https://github.com/MuhammadTanveerAbbas/ai-summarizer-app/issues"><img src="https://api.iconify.design/lucide/message-circle.svg?color=%233B82F6" width="14" height="14" alt=""> Feature requests</a> ·
  <a href="https://github.com/MuhammadTanveerAbbas/ai-summarizer-app/releases"><img src="https://api.iconify.design/lucide/rocket.svg?color=%238B5CF6" width="14" height="14" alt=""> Releases</a> ·
  <a href="https://muhammadtanveerabbas.vercel.app"><img src="https://api.iconify.design/lucide/globe.svg?color=%2306B6D4" width="14" height="14" alt=""> Website</a> ·
  <a href="https://tanveer-resume.netlify.app"><img src="https://api.iconify.design/lucide/file-text.svg?color=%2310B981" width="14" height="14" alt=""> Resume</a> ·
  <a href="https://github.com/muhammadtanveerabbas"><img src="https://api.iconify.design/logos/github-icon.svg" width="14" height="14" alt=""> GitHub</a> ·
  <a href="https://x.com/m_tanveerabbas"><img src="https://api.iconify.design/simple-icons/x.svg?color=%23000000" width="14" height="14" alt=""> X</a> ·
  <a href="https://linkedin.com/in/muhammadtanveerabbas"><img src="https://api.iconify.design/logos/linkedin-icon.svg" width="14" height="14" alt=""> LinkedIn</a> ·
  <a href="https://github.com/MuhammadTanveerAbbas/ai-summarizer-app/pulls"><img src="https://api.iconify.design/lucide/code.svg?color=%23EC4899" width="14" height="14" alt=""> Contribute</a>

</p>
