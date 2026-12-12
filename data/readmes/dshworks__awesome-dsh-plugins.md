<!-- Rendered by scripts/render.mjs from data/plugins.json. Do not edit by hand: edit the data or the template, then run `npm run render`. -->

# awesome-dsh-plugins

[![powered by dsh](https://img.shields.io/badge/powered__by-dsh-4D6BFE?logo=deepseek)](https://github.com/deepseek-ai/deepseek-harness)
[![license: MIT](https://img.shields.io/badge/license-MIT-green)](LICENSE)
[![browse the reef](https://img.shields.io/badge/browse-the_reef-ff7a59)](https://dsh.works/awesome-dsh-plugins/)

A spam-filtered, open-data registry of [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) (`dsh`) plugins, bundles, and skills — 44,890 entries from 27,042 authors across 17 functional areas, every one carrying the file its install path was proven in and the dsh version it was checked against.

**[Browse the reef](https://dsh.works/awesome-dsh-plugins/)** — the same registry as a filterable, sortable gallery.

Most awesome lists are prose. This one is data: [`data/plugins.json`](data/plugins.json) is the source of truth, this README is rendered from it. Build on the JSON directly:

```sh
curl -s https://dsh.works/awesome-dsh-plugins/plugins.json                 # every entry
curl -s https://dsh.works/awesome-dsh-plugins/stats.json                   # just the counts, ~150 bytes
```

Each entry carries two orthogonal dimensions: `category` is the form factor (bundle, plugin, skill, theme, tool — what dsh docs call things) and `tags` is the functional area (what it actually does). `stars` is the linked repo's GitHub count (refreshed by `scripts/stars.mjs`, display signal only), and `featured` marks a hand-curated editor's pick.

## Use this registry in dsh's Discover tab

dsh 0.2.1 and later can browse a plugin market from one JSON index at a URL you add. The feature is experimental. This registry publishes an index built by `scripts/market.mjs` from every entry with a verified `npm` name whose published versions declare `dsh.bundle`; git-only entries are not in it yet.

1. Open **Plugins**, select **More** beside **Experimental plugins**, and switch on **Custom plugin markets**.
2. Select the **Discover** tab that appears, choose **Add index source**, and enter:

```
https://dsh.works/awesome-dsh-plugins/market/index.json
```

Use that address exactly: dsh refuses redirects, and the `dshworks.github.io` address redirects to it. **Install** opens a confirmation first, and dsh runs its own compatibility checks before anything is installed.

## Why a filtered registry

DeepSeek delegates the ecosystem to the community. There is no first-party marketplace yet ([announced 2026-11-05](https://dsh.works/notes/deepseek-counts-35000-plugins), not shipped); discovery happens on the [`dsh-plugin`](https://github.com/topics/dsh-plugin) GitHub topic. On launch day that topic held 431 repositories. As of 2026-12-12 it holds 38,482, template spam and topic-riders included. A raw topic feed is not a registry; the filter is the value this repo adds.

How much filtering that is, measured on 2026-12-12: **45,243** repositories carry a dsh discovery topic and **44,099** of them — 97% — have been opened, read, and decided. 6,620 were rejected, **4,174** of those for having no install path at any depth: no `dsh` manifest in `package.json`, no dsh dependency, no `SKILL.md`. They carry the topic and nothing else. Every rejection is published with its reason and a recheck date in [`data/rejected.json`](data/rejected.json).

That is the number worth comparing. A topic count says how many people typed a tag. **44,099 of 45,243** says how many repositories somebody actually opened.

On 2026-08-20 that percentage fell, and it fell because the denominator got honest. Until then "carries a dsh discovery topic" quietly meant "carries one of the five `dsh-*` topics we sweep", so every author who spelled the project out instead of abbreviating it was invisible to us while we published a coverage figure that read as though they were not there. Measured that day, in repositories carrying none of the original five: `topic:deepseek-harness` held 892, `topic:dsh` 163, `topic:deepseek-harness-plugin` 3 — **1,058 repositories, about 13% of the real universe, that a 99% claim had silently excluded.** All of them are swept now. The percentage a wider net produces is lower and means more; a coverage number you can raise by narrowing what you count is not a coverage number.

Search is still not the whole ecosystem. A plugin whose author tagged nothing, published nothing to npm, and used no conventional layout is unreachable by any query — `yjh051108/dsh-routing-suite` had 6,415 stars and zero topics the day it was seeded. [`data/seeds.json`](data/seeds.json) is the hand-fed lane for those, and it grants nothing: a seed queues at the back like every other find and still has to prove an install path. If that is your repo, open an issue.

If you prefer a curated prose list, [AdamPlatin123/awesome-dsh-plugins](https://github.com/AdamPlatin123/awesome-dsh-plugins) does that well, with daily compatibility tracking. This repo is the machine-readable complement, not a replacement.

## Why "verified against" is a schema field

dsh is a developer preview and the team promises compatibility-breaking changes. Example: the `.dsh-plugin` manifest format was deleted on 2026-08-09 with no migration path, silently stranding every tutorial written against it. A compatibility claim without a version and a date rots, so the schema records both (`verifiedAgainst`, `lastVerified`) and stale entries get re-checked or flagged.

A version and a date still only say *when* somebody looked. `evidence` says *where*, as `path#key`:

```
"evidence": "package.json#dsh.bundle"
"evidence": "packages/theme/package.json#dependencies.@deepseek-ai/dsh-base"
"evidence": "skills/reviewer/SKILL.md#frontmatter"
```

Open the file and check. `scripts/validate.mjs` refuses a `verified` row that cannot cite one, so the status cannot quietly become decoration — which it had, on 2,751 rows, before this field existed.

### And why `npm` is checked the same way

`npm` is the only field in an entry that is an *instruction*: dsh.works renders it as `dsh plugin --profile web add <name>`, this README links it, and the spam gate accepts "a published npm package" as an install path. A reader can run it. So it gets the same treatment as `evidence`, and on 2026-08-21 it turned out not to have had it.

Of 582 names on that morning, **298 named a package registry.npmjs.org has never served** — every one written on 2026-08-14, by a pass that read `name` out of the repo's own `package.json`. That is the name an author *would* publish under, not evidence they did. On the site those 298 also *replaced* the git-install security warning with the sentence "Published to npm as", so the wrong ones were quieter than the missing ones.

Fixing that surfaced the worse half. The names that did resolve had been checked against npm's catalogue and not against ownership: `dsh-tool-git` resolves, so the field stayed — it resolves to `lxj808624/dsh-tool-git`, and it was sitting on `Huasfan/dsh-tool-git`. **26 pairs of entries claimed the same package as each other**, and in 25 of them the wrong claimant was the 2026-08-14 row. Following one installed a different author's code under the name of the repo you were reading about, which is a worse outcome than a 404.

A name is kept now only when the published package's own `repository.url` names the repo back, or — for the packages that state no repository at all — when the repo's `package.json` declares that exact name, so two independent files agree. `npm run npm-check` re-asks in both directions on a schedule; a name that stops resolving is parked in [`data/unpublished.json`](data/unpublished.json) with the reason, a parked name that starts resolving is restored, and a name that merely times out changes nothing. Re-adding a parked name by hand fails `validate`.

The same pass answered the opposite question. Reading every entry's manifest and asking npm about the name it declares **adopted 1,741 packages the registry had found but never claimed** — and refused 1,462 more whose name belongs to someone else, which is a third of everything it looked at.

## Contents

- [Editor's picks](#editors-picks)
- [Plugins by area](#plugins-by-area)
  - [Web UI](#web-ui)
  - [Terminals & desktop](#terminals-desktop)
  - [Tools & capabilities](#tools-capabilities)
  - [Vision](#vision)
  - [Agents & orchestration](#agents-orchestration)
  - [Memory & sessions](#memory-sessions)
  - [Models & providers](#models-providers)
  - [Interop & migration](#interop-migration)
  - [Channels & remote](#channels-remote)
  - [Notifications](#notifications)
  - [Usage & cost](#usage-cost)
  - [Observability & evidence](#observability-evidence)
  - [Safety & approvals](#safety-approvals)
  - [Plugin managers & stores](#plugin-managers-stores)
  - [Developer tools](#developer-tools)
  - [Knowledge & research](#knowledge-research)
  - [Fun](#fun)
- [Bundles](#bundles)
- [Skills](#skills)
- [Themes](#themes)
- [Tools](#tools)
- [Add your plugin](#add-your-plugin)

## Editor's picks

Hand-curated, sparing, and revisited as the ecosystem moves; the ⭐ mark in the tables below means the same thing. Stars are the linked repo's count, which for monorepo entries is the whole repo, not the plugin.

- **[dsh-web-ui](https://github.com/zhu1090093659/dsh-web)** — DeepSeek Harness Web GUI 插件全家桶。皮肤、宠物与社区插件索引已拆分为独立仓库（dsh-skins / dsh-pet / dsh-community-plugins），本仓通过 npm 包内置它们。 <sub>10792 ★ · ui</sub>
- **[dsh-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar)** — Full sidebar workbench with file rendering/editing, terminal, Git, and subagents; third-party extensions can register new tabs <sub>5465 ★ · ui</sub>
- **[modlens](https://github.com/liustack/modlens)** — Vision plugin for text-only models: image understanding bridged into the harness via a dsh.bundle patch layer, shipping a modlens skill alongside <sub>5166 ★ · vision</sub>
- **[dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon)** — Local-first three-tier memory for dsh: runtime memory, searchable documents, and supervised memory spaces. <sub>1248 ★ · memory</sub>
- **[dsh-browser](https://github.com/omdsh-dev/dsh-browser)** — Chrome sidebar plugin that lets dsh operate the browser directly, without vision. <sub>1216 ★ · capabilities</sub>
- **[whale-girl](https://github.com/vlln/whale-girl)** — Desktop-pet companion for the web GUI (QQ-pet style): draggable, feedable, levels up with session activity; migrated from the removed .dsh-plugin format to dsh.bundle <sub>423 ★ · fun</sub>
- **[dsh-turn-rewind](https://github.com/Anionex/dsh-turn-rewind)** — Rewind conversation and workspace state to a previous turn, backed by a persistent change ledger <sub>161 ★ · memory</sub>
- **[dsh-usage-stats](https://github.com/lanlandeli/dsh-usage-stats)** — Beautiful token analytics for DeepSeek Harness — trends, activity heatmaps, model breakdowns, and data exports. <sub>12 ★ · usage</sub>

## Plugins by area

43212 Cordis plugins activated through patch rows in a bundle or profile, grouped by what they do. Data updated 2026-12-12.

Each area shows its 25 most-starred entries and links to the complete list in [`lists/`](lists). GitHub stops rendering a markdown file partway through once it passes about half a megabyte — silently, mid-row — so the full tables live in files small enough to survive that. Nothing is dropped: [`data/plugins.json`](data/plugins.json) and the [gallery](https://dsh.works/awesome-dsh-plugins/) always hold everything.

### Web UI

Panels, composer upgrades, navigation, layout, mobile.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| next-ai-draw-io | 37511 | [DayuanJiang/next-ai-draw-io](https://github.com/DayuanJiang/next-ai-draw-io/tree/HEAD/packages/dsh-plugin) · [npm](https://www.npmjs.com/package/@next-ai-drawio/dsh) | draw.io diagrams in DeepSeek Harness: the AI draws on a live canvas in the sidebar that you can also edit by hand, with versions and undo | 0.2.1-rc.5 (2026-11-02) |
| dsh-web-ui ⭐ | 10792 | [zhu1090093659/dsh-web](https://github.com/zhu1090093659/dsh-web) | DeepSeek Harness Web GUI 插件全家桶。皮肤、宠物与社区插件索引已拆分为独立仓库（dsh-skins / dsh-pet / dsh-community-plugins），本仓通过 npm 包内置它们。 | 0.2.1-rc.5 (2026-11-03) |
| answer-me-with-html | 6931 | [QingYunA/answer-me-with-html](https://github.com/QingYunA/answer-me-with-html) | Answer hard questions with a one-page HTML: the model writes a short Markdown draft; the bundled CLI handles templates, SVG auto-layout and an STE controlled-writing check. | 0.2.0-rc.2 (2026-10-17) |
| dsh-better-sidebar ⭐ | 5465 | [omdsh-dev/DSH-better-sidebar](https://github.com/omdsh-dev/DSH-better-sidebar) · [npm](https://www.npmjs.com/package/dsh-better-sidebar) | Full sidebar workbench with file rendering/editing, terminal, Git, and subagents; third-party extensions can register new tabs | 0.1.0-rc.8 (2026-08-20) |
| CloudBase-AI-Toolkit | 1178 | [TencentCloudBase/CloudBase-AI-Toolkit](https://github.com/TencentCloudBase/CloudBase-AI-Toolkit/tree/HEAD/dsh-plugin) · [npm](https://www.npmjs.com/package/@cloudbase/dsh-plugin) | CloudBase backend for DeepSeek Harness — full-stack apps from chat, DB/Storage/Auth panel, one-click deploy | 0.1.1-rc.2 (2026-09-18) |
| superdesign-skill | 1136 | [superdesigndev/superdesign-skill](https://github.com/superdesigndev/superdesign-skill) | Design or redesign frontend UI and marketing graphics on the Superdesign infinite canvas — the Superdesign skill, packaged as a DeepSeek Harness bundle. | 0.1.0-rc.8 (2026-08-20) |
| dsh-genui | 1135 | [omdsh-dev/dsh-genui](https://github.com/omdsh-dev/dsh-genui) · [npm](https://www.npmjs.com/package/@changfenhuang/dsh-genui) | Renders interactive UI components inline in assistant replies via the dsh-ui fence: layout, charts, plots, forms, quizzes, mermaid, 3D scenes, and an action event loop back to the model. | 0.1.0-rc.8 (2026-08-20) |
| dsh-claude-style | 829 | [Nwflower/dsh-claude-style](https://github.com/Nwflower/dsh-claude-style) · [npm](https://www.npmjs.com/package/dsh-claude-style) | Claude Code Desktop theme for DeepSeek Harness (dsh) web GUI — visual & interaction overhaul | 0.1.7-rc.2 (2026-09-29) |
| mnemon | 773 | [mnemon-dev/mnemon](https://github.com/mnemon-dev/mnemon) | Install the full dsh-mnemon integration from the Mnemon repository. | 0.1.0-rc.8 (2026-08-20) |
| dsh-at-file | 579 | [FSMargoo/dsh-at-file](https://github.com/FSMargoo/dsh-at-file) | Codex-style @file mentions in the composer: search workspace files and attach their contents to prompts | 0.1.0-rc.8 (2026-08-20) |
| fish-pocket | 543 | [imsai-sh/fish-pocket](https://github.com/imsai-sh/fish-pocket/tree/HEAD/engine) | Run DeepSeek Harness on iPhone and iPad, with a fully native SwiftUI interface. No computer, no server. 在 iPhone 和 iPad 上本机运行 DeepSeek Harness，界面完全原生。 | 0.2.2-rc.1 (2026-11-07) |
| dsh-mattpocock-skills-deck | 471 | [FeatherHunter/dsh-mattpocock-skills-deck](https://github.com/FeatherHunter/dsh-mattpocock-skills-deck/tree/HEAD/package) · [npm](https://www.npmjs.com/package/dsh-mattpocock-skills-deck) | 非官方 DeepSeek Harness 插件：Matt Pocock 技能套件（mattpocock/skills）的 DSH 控制面板（Deck）——将 wayfinder 地图/票务/进度、triage / grilling / handoff 动作注入带进 DSH；配套 25 个工程与效率技能。打开形式仅右侧 details 列（无 PiP/悬浮）。npm 标准安装（dsh plugin | 0.1.0-rc.8 (2026-08-20) |
| pi-web-ui | 419 | [xing-shuyin/keel](https://github.com/xing-shuyin/keel) · [npm](https://www.npmjs.com/package/keel-agent) | Web chat interface for the pi coding agent, powered by the pi SDK (@earendil-works/pi-coding-agent) — one-command run, Docker/systemd/launchd deployable | 0.1.1-rc.2 (2026-09-04) |
| dsh-boot-animation-lxj5820 | 381 | [lxj5820/dsh-boot-animation](https://github.com/lxj5820/dsh-boot-animation) | DSH 启动动画与屏保：全屏短片片尾交叉溶解进界面；闲置后全屏盖住界面，点击或按键收回。支持视频/图片/动图/Live2D，设置全在界面里。不改 DSH 本体源码。 | 0.2.1-rc.5 (2026-11-02) |
| dsh-visualize | 357 | [Nagi-ovo/dsh-visualize](https://github.com/Nagi-ovo/dsh-visualize) · [npm](https://www.npmjs.com/package/@nagi-ovo/dsh-visualize) | Generative UI in conversation: a visualize tool plus companion skill renders interactive HTML cards in sandboxed frames with streaming preview | 0.1.0-rc.8 (2026-08-20) |
| dsh-design-studio-ordergx | 308 | [OrderG-X/dsh-design-studio](https://github.com/OrderG-X/dsh-design-studio) · [npm](https://www.npmjs.com/package/dsh-design-studio) | Design workbench in the DeepSeek Harness right sidebar: watch web / app / poster screens generate on a canvas with device frames, click an element to send it to the chat, tweak design tokens… | 0.2.1-rc.2 (2026-10-26) |
| dsh-skill-mcp-panel | 299 | [Fishquito7/dsh-skill-mcp-panel](https://github.com/Fishquito7/dsh-skill-mcp-panel) · [npm](https://www.npmjs.com/package/dsh-skill-mcp-panel) | dsh-skill-mcp-panel: manage skills and MCP servers from the DSH web settings UI plus the unified dsh-panel CLI. | 0.1.1-rc.2 (2026-09-09) |
| dsh-openpencil | 272 | [ZSeven-W/dsh-openpencil](https://github.com/ZSeven-W/dsh-openpencil) | OpenPencil design preview and editing inside the web UI | 0.1.0-rc.8 (2026-08-20) |
| dsh-startup-secret | 223 | [huzhengcai471-crypto/dsh-startup-secret](https://github.com/huzhengcai471-crypto/dsh-startup-secret) | DSH 启动界面与启动动画（二次创作版）：长征机主题开机动画，徽章标识 + 赛博电子风人物立绘（可切换）+ 访问密码功能 + 动画结束后的事件窗口。中文主字 + 英文等宽副标题，真声素材 + 界面音效，身份名称等参数在 DSH 设置页可改。web profile 与 desktop profile 通用。 | 0.2.1-rc.5 (2026-11-02) |
| dsh-auto-continue | 219 | [HsiangNianian/dsh-auto-continue](https://github.com/HsiangNianian/dsh-auto-continue) · [npm](https://www.npmjs.com/package/dsh-client-auto-continue) | Automatically sends continue when a Web UI request is interrupted by network errors or other non-human causes. | 0.1.0-rc.8 (2026-08-20) |
| dsh-undo-plugin | 213 | [lire1131/dsh-undo-savepoint](https://github.com/lire1131/dsh-undo-savepoint) · [npm](https://www.npmjs.com/package/dsh-undo-savepoint) | DSH undo/rollback system: snapshot config files on change, undo/redo the last action from the WebUI or by chat, and roll back broken plugin trees without reinstalling. | 0.2.0-rc.2 (2026-10-05) |
| dsh-popout-sidebar | 205 | [e2mcc/dsh-popout-sidebar](https://github.com/e2mcc/dsh-popout-sidebar) · [npm](https://www.npmjs.com/package/dsh-popout-sidebar) | 可弹出侧边栏 · A DeepSeek Harness sidebar that shows artifacts and pops out into a larger web tab. | 0.1.0-rc.8 (2026-08-20) |
| dsh-web-mobile | 201 | [mexiaosqwq/dsh-web-mobile](https://github.com/mexiaosqwq/dsh-web-mobile) · [npm](https://www.npmjs.com/package/dsh-web-mobile) | Mobile-adaptive DSH web UI: on narrow screens the sidebar rail is hidden and the directory opens as an overlay drawer, so the conversation gets the full width. | 0.1.0-rc.8 (2026-08-20) |
| deepseek-harness-android | 179 | [dphmoblie/deepseek-harness-android](https://github.com/dphmoblie/deepseek-harness-android/tree/HEAD/packages/dsh-mobile-compat) | Client plugin: mobile AppFrame for the embedded Harness Web UI (<640px drawer sidebar + bottom-sheet details) and mobile layout overrides for desktop DSH plugins | 0.1.0-rc.8 (2026-08-20) |
| dsh-annotation | 175 | [omdsh-dev/dsh-annotation](https://github.com/omdsh-dev/dsh-annotation) · [npm](https://www.npmjs.com/package/@changfenhuang/dsh-annotation) | DSH Web selection-annotation plugin: select assistant text, annotate (optional), and press Enter to send the annotation block with your message — the model replies to each annotation by number,. | 0.1.0-rc.8 (2026-08-20) |

<sub>Showing the 25 most-starred of 3766. **[all 3766 →](lists/web-ui.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Terminals & desktop

TUIs, desktop shells, headless runners.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| deepseek-harness-desktop | 37564 | [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop) | 为 DeepSeek Harness (DSH) 生态打造的现代化桌面端体验 | 0.1.0-rc.8 (2026-08-20) |
| deepseek-harness-desktop-anywhere | 37564 | [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop/tree/HEAD/dsh-community-market) · [npm](https://www.npmjs.com/package/dsh-community-market) | DSH Desktop product workspace | 0.2.1-rc.5 (2026-11-03) |
| dsh-desktop-anywhere | 37564 | [anywhere-labs/dsh-desktop](https://github.com/anywhere-labs/dsh-desktop/tree/HEAD/dsh-plugin-desktop) | DSH Desktop product workspace | 0.2.0-rc.2 (2026-10-05) |
| dsh-desktop | 20523 | [dataelement/dsh-desktop](https://github.com/dataelement/dsh-desktop) | A cross-platform desktop shell for DeepSeek Harness. | 0.1.1-rc.2 (2026-09-04) |
| crossdesk | 13469 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk/tree/HEAD/apps/mcp/integrations/deepseek-harness) | Open CrossDesk remote desktop panels in DeepSeek Harness Desktop's sidebar | 0.2.2-rc.1 (2026-11-16) |
| iPolloWork | 7603 | [Devin-AXIS/iPolloWork](https://github.com/Devin-AXIS/iPolloWork/tree/HEAD/integrations/desktop-host) | Private Node-mode host process for the Electron desktop application | 0.2.2-rc.1 (2026-11-16) |
| deepseek-harness-desktop-hairyf | 3788 | [dsh-tauri/deepseek-harness-desktop](https://github.com/dsh-tauri/deepseek-harness-desktop) | Desktop application for DeepSeek Harness (dsh) — one-click local install and launch, no Node.js setup required. | 0.1.7-rc.2 (2026-09-29) |
| dsh-workbuddy-connect | 1613 | [corrinehu/dsh-workbuddy-connect](https://github.com/corrinehu/dsh-workbuddy-connect) · [npm](https://www.npmjs.com/package/dsh-workbuddy-connect) | 将 WorkBuddy 桌面 App 包含的模型自动接入 DeepSeek Harness — bring WorkBuddy desktop app models into DeepSeek Harness with zero configuration. | 0.1.0-rc.8 (2026-08-20) |
| EAC-Pack | 1492 | [Ebony-Vinyl/EAC-Pack](https://github.com/Ebony-Vinyl/EAC-Pack) | EAC/AIO 插件整合包 — one-click install and update for the full EAC and AIO plugin suites on DeepSeek Harness desktop. | 0.2.0-rc.2 (2026-10-05) |
| dsh-computer-use-win | 1132 | [Yu-tao-Li/dsh-computer-use-win](https://github.com/Yu-tao-Li/dsh-computer-use-win) · [npm](https://www.npmjs.com/package/dsh-computer-use-win) | Windows computer use for DeepSeek Harness: an MCP stdio server + PowerShell UIA backend, bridged into DSH via @deepseek-ai/dsh-mcp-client. | 0.1.0-rc.8 (2026-08-20) |
| deepseek-harness-desktop-ningbain | 993 | [ningbainb/deepseek-harness-desktop](https://github.com/ningbainb/deepseek-harness-desktop/tree/HEAD/apps/dsh-desktop) | Lossless desktop shell for DeepSeek Harness and the complete dsh-web-ui plugin collection | unverified |
| jingyun-dsh | 939 | [jingyunstudio/jingyun-dsh](https://github.com/jingyunstudio/jingyun-dsh) | 基于 Jingyun Studio + DeepSeek Harness (DSH) 打造的一站式 AI 商业化桌面客户端 | 0.1.1-rc.2 (2026-09-01) |
| dscode | 936 | [qiz029/dscode](https://github.com/qiz029/dscode) | Reproducible macOS coding harness: DSH-Code TUI, Chrome MCP, native computer use, skills and compaction | 0.1.7-rc.2 (2026-09-29) |
| dsh_desktop-myyangyu | 774 | [myYangyunfan/dsh_desktop](https://github.com/myYangyunfan/dsh_desktop/tree/HEAD/dsh-desktop/assets/plugins/dsh-basics-panel) | DSH Desktop built-in basics panel (upstream: yxsj245/dsh-Basics-Panel, MIT): a native Settings panel for visualizing and managing MCP servers, skills… | 0.2.2-rc.1 (2026-11-16) |
| deepseek-harness-studio-fufankej | 741 | [fufankeji/deepseek-harness-studio](https://github.com/fufankeji/deepseek-harness-studio) | DeepSeek Harness 零代码桌面端｜一键启动，支持 Windows 与 macOS；内置插件发现、热点插件推送、一键安装与管理、AI 智能推荐和视觉增强。 | unverified |
| dshcode | 703 | [whitelonng/dshcode](https://github.com/whitelonng/dshcode) | Community desktop companion for DeepSeek Harness — one-click Electron app for macOS and Windows | 0.1.1-rc.2 (2026-09-04) |
| working-activity | 677 | [ccch1mneyyy/working-activity](https://github.com/ccch1mneyyy/working-activity/tree/HEAD/packages/activity/working-activity) · [npm](https://www.npmjs.com/package/dsh-working-activity) | Live model working-status line: playful copy, running tool, turn elapsed — for TUI prompt and Web UI | 0.1.0-rc.8 (2026-08-20) |
| dsh-uumit-remote | 539 | [uumit-ai/dsh-uumit-remote](https://github.com/uumit-ai/dsh-uumit-remote) · [npm](https://www.npmjs.com/package/@uumit-ai/dsh-uumit-remote) | DeepSeek Harness plugin: open your DSH from your phone or any computer through UUMit, with pairing, access control and invitations. No desktop client needed. | 0.2.1-rc.2 (2026-10-26) |
| dsh-tianshu-tui | 323 | [Primordial-Order/dsh-tianshu-tui](https://github.com/Primordial-Order/dsh-tianshu-tui) · [npm](https://www.npmjs.com/package/@huiliyi37/dsh-tianshu-tui) | Terminal UI for dsh shipped as an installable profile bundle | 0.1.0-rc.8 (2026-08-20) |
| deepseek-harness-desktop-chokwinl | 288 | [chokwinlee/deepseek-harness-desktop](https://github.com/chokwinlee/deepseek-harness-desktop) | Compact unofficial desktop host for DeepSeek Harness, powered by Tauri on macOS | 0.1.1-rc.2 (2026-09-04) |
| pilot-harness | 282 | [op7418/pilot-harness](https://github.com/op7418/pilot-harness) | Pilot Harness — a CodePilot-inspired desktop client and plugin suite for DeepSeek Harness on macOS, Windows, and Linux. | unverified |
| Tydora | 250 | [zuorn/Tydora](https://github.com/zuorn/Tydora) | Let Your Ideas Flow — Tydora is a modern desktop Markdown editor combining WYSIWYG editing, bidirectional links, mind maps, and an infinite canvas — empowering deep thinking and effortless expression. | 0.1.0-rc.8 (2026-08-20) |
| Deepseek-Harness-Desktop-chisaalt | 216 | [ChisaAlter/Wisle](https://github.com/ChisaAlter/Wisle) | Electron desktop shell for DeepSeek Harness Web UI | 0.1.7-rc.2 (2026-09-29) |
| deepseek-harness-docker-runzhliu | 210 | [runzhliu/deepseek-harness-docker](https://github.com/runzhliu/deepseek-harness-docker/tree/HEAD/plugins/dsh-browser-desktop) | Movable, resizable Chromium desktop embedded in the DeepSeek Harness Web UI through noVNC. | 0.1.0-rc.8 (2026-08-20) |
| convenient_window_free | 208 | [ximizhou/convenient_window_free](https://github.com/ximizhou/convenient_window_free/tree/HEAD/apps/dsh-plugin) · [npm](https://www.npmjs.com/package/dsh-convenient-window) | Convenient Window desktop control panel for DeepSeek Harness on Windows | 0.2.2-rc.5 (2026-12-08) |

<sub>Showing the 25 most-starred of 1239. **[all 1239 →](lists/terminals-desktop.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Tools & capabilities

New things the model can do: search, browser, files, databases, devices, media.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| open-design | 111972 | [nexu-io/open-design](https://github.com/nexu-io/open-design/tree/HEAD/packages/dsh-runtime) | DeepSeek Harness profile runtime for OpenDesign | 0.2.2-rc.1 (2026-11-16) |
| dsh-mole | 77874 | [tw93/Mole](https://github.com/tw93/Mole/tree/HEAD/plugins/mole) · [npm](https://www.npmjs.com/package/dsh-mole) | Official skill for the open-source Mole CLI (mo), a disk cleanup tool for macOS and Windows: read disk usage, preview and run cleanup, read system health. It asks before removing anything. | 0.2.2-rc.1 (2026-11-16) |
| cherry-studio | 54342 | [CherryHQ/cherry-studio](https://github.com/CherryHQ/cherry-studio) | A powerful AI assistant for producer. | 0.1.1-rc.2 (2026-09-09) |
| dsh-Go-ccch1mne | 47028 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go/tree/HEAD/app/assets/skills/dsh-go-plugin) | dsh-go — DeepSeek Harness 装进口袋：手机本机运行，也能遥控你的电脑。 | 0.2.2-rc.1 (2026-11-16) |
| reactive-resume | 46556 | [reactive-resume/reactive-resume](https://github.com/reactive-resume/reactive-resume/tree/HEAD/packages/dsh-plugin) · [npm](https://www.npmjs.com/package/dsh-plugin-reactive-resume) | Reactive Resume is a free and open-source resume builder that makes it easy to create, update, and share your resume. | 0.2.1-rc.5 (2026-11-03) |
| nuwa-skill | 40253 | [alchaincyf/nuwa-skill](https://github.com/alchaincyf/nuwa-skill) | 女娲：把任何人蒸馏成可运行的思维 Skill。 | 0.2.1-rc.5 (2026-11-03) |
| huashu-design | 32135 | [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) | 花叔Design：用HTML做高保真原型、幻灯片、动画与可视化，导出PDF和可编辑PPTX。 | 0.2.2-rc.1 (2026-11-07) |
| plannotator | 17210 | [backnotprop/plannotator](https://github.com/backnotprop/plannotator/tree/HEAD/apps/dsh-plugin) · [npm](https://www.npmjs.com/package/@plannotator/dsh) | Plannotator plugin for DeepSeek Harness - review DSH plans with visual annotation | 0.2.1-rc.5 (2026-11-03) |
| BrowserSkill | 11053 | [Tencent/BrowserSkill](https://github.com/Tencent/BrowserSkill/tree/HEAD/packages/dsh-plugin-browserskill) · [npm](https://www.npmjs.com/package/@wxg-prc-cpg/browser-skill-dsh-plugin) | DeepSeek Harness tool plugin that exposes BrowserSkill browser automation (browser_* tools) to the model | 0.1.1-rc.2 (2026-09-09) |
| billion-context | 9305 | [ranxianglei/billion-context](https://github.com/ranxianglei/billion-context) · [npm](https://www.npmjs.com/package/billion-context) | A context-compression plugin — small context windows (a 100K context is enough), 5x fewer tokens, month-long single sessions (billions of tokens), and compression quality — for all agents: pi… | 0.1.7-rc.2 (2026-09-29) |
| mattpocock-skills-zh-CN | 6483 | [vinvcn/mattpocock-skills-zh-CN](https://github.com/vinvcn/mattpocock-skills-zh-CN/tree/HEAD/dsh-plugin) · [npm](https://www.npmjs.com/package/@vinvcn/dsh-mattpocock-skills-zh) | Matt Pocock skills 中文本地化的 DeepSeek Harness 插件包：以 zh- 前缀暴露全部 38 个可用技能。 | 0.2.1-rc.5 (2026-11-03) |
| skillhub-iflytek | 5570 | [iflytek/skillhub](https://github.com/iflytek/skillhub/tree/HEAD/plugins/dsh) · [npm](https://www.npmjs.com/package/@astron-team/skillhub-dsh) | Native SkillHub browsing and local skill management for DeepSeek Harness | 0.2.1-rc.2 (2026-10-26) |
| Financial-API | 4883 | [Hithink-Tech-Org/Financial-API](https://github.com/Hithink-Tech-Org/Financial-API/tree/HEAD/dsh-plugins/hithink-finance) · [npm](https://www.npmjs.com/package/@hithink-tech/dsh-finance) | Hithink Finance workbench, pages and charts for DeepSeek Harness | 0.2.2-rc.5 (2026-12-08) |
| deepseek-harness-remote | 4494 | [liguobao/ds-harness-remote](https://github.com/liguobao/ds-harness-remote) | DeepSeek 远程连接 | 0.1.1-rc.2 (2026-09-01) |
| mirage | 4037 | [strukto-ai/mirage](https://github.com/strukto-ai/mirage/tree/HEAD/typescript/packages/dsh) · [npm](https://www.npmjs.com/package/@struktoai/mirage-dsh) | DeepSeek Harness (dsh) providers backed by a mirage workspace: ctx.fs and ctx.shell over mounted resources | 0.1.0-rc.8 (2026-08-20) |
| DSHA | 3940 | [DSH-APP/DSHA](https://github.com/DSH-APP/DSHA/tree/HEAD/app/src/main/assets/device-shell-guide) | DSHA builtin plugin: inject device-shell (ADB/Shizuku) steering into each new conversation's system prompt | 0.1.0-rc.8 (2026-08-25) |
| dsh-pocket | 3311 | [shaobeichen/dsh-pocket](https://github.com/shaobeichen/dsh-pocket) · [npm](https://www.npmjs.com/package/dsh-pocket) | 把 DeepSeek Harness 装进你的口袋：一个包、一个设置页，手机扫码即同步访问电脑上的 DSH（局域网 + 公网，实时同屏）。 | 0.1.0-rc.8 (2026-08-20) |
| AI-Novel-Writer | 3248 | [EthanYoQ/Pagekin](https://github.com/EthanYoQ/Pagekin/tree/HEAD/plugins/dsh-ai-novel-writer) · [npm](https://www.npmjs.com/package/@ethanyoq/dsh-ai-novel-writer) | A local-first novel project plugin for DeepSeek Harness | 0.1.1-rc.2 (2026-09-09) |
| Seep-Reverse-Lab | 2701 | [angusdevgo/Seep-Reverse-Lab](https://github.com/angusdevgo/Seep-Reverse-Lab/tree/HEAD/packages/seep-lab) · [npm](https://www.npmjs.com/package/seep-lab) | Seep Lab 的 DeepSeek Harness 接线包：把 MCP / 技能 / lab 闸门挂到 DSH（只装接线，不装工具） | 0.2.2-rc.1 (2026-11-16) |
| dsh-connect-workbuddy | 2453 | [dingminhua/dsh-connect-workbuddy](https://github.com/dingminhua/dsh-connect-workbuddy) · [npm](https://www.npmjs.com/package/dsh-connect-workbuddy) | Connect locally signed-in WorkBuddy models to DeepSeek Harness with a read-only credits overview and model management. | 0.1.1-rc.2 (2026-09-01) |
| deepseek-design | 2256 | [Devin-AXIS/deepseek-design](https://github.com/Devin-AXIS/deepseek-design/tree/HEAD/packages/deepseek-idesign) | iPolloWork Design Studio and its curated design templates as a native DeepSeek Harness conversation view. | unverified |
| powercontext | 2125 | [oceanbase/powercontext](https://github.com/oceanbase/powercontext/tree/HEAD/integrations/dsh/plugins/powercontext) | DeepSeek Harness plugin that exposes PowerContext through native MCP tools and uses HTTP for host lifecycle hooks. | 0.2.1-rc.2 (2026-10-26) |
| EAC-design-world | 2107 | [Ebony-Vinyl/EAC-design-world](https://github.com/Ebony-Vinyl/EAC-design-world) · [npm](https://www.npmjs.com/package/eac-design-world) | EAC design world: autonomous video production for DeepSeek Harness | 0.2.0-rc.2 (2026-10-17) |
| dsh-free-search | 2033 | [DDDMUC/dsh-free-search](https://github.com/DDDMUC/dsh-free-search) · [npm](https://www.npmjs.com/package/dsh-free-search) | Free web search provider for DeepSeek Harness: DuckDuckGo HTML backend, no API key required. | 0.1.0-rc.8 (2026-08-20) |
| dsh-media-desk | 1914 | [woniuniuniu/dsh-media-desk](https://github.com/woniuniuniu/dsh-media-desk) · [npm](https://www.npmjs.com/package/dsh-media-desk) | DeepSeek Harness 插件。一句话记灵感，一键成稿：口播脚本、标题、视频封面、配图和黑白线稿分镜。 | 0.2.1-rc.5 (2026-11-02) |

<sub>Showing the 25 most-starred of 10689. **[all 10689 →](lists/tools-capabilities.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Vision

Image understanding for text-only models.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| archify | 107961 | [tt-a1i/archify](https://github.com/tt-a1i/archify/tree/HEAD/integrations/deepseek-harness) · [npm](https://www.npmjs.com/package/@tt-a1i/archify-dsh) | Opt-in DeepSeek Harness Skill-only bundle for the Archify architecture-diagram skill. | 0.1.0-rc.8 (2026-08-20) |
| modlens ⭐ | 5166 | [liustack/modlens](https://github.com/liustack/modlens) · [npm](https://www.npmjs.com/package/@liustack/modlens) | Vision plugin for text-only models: image understanding bridged into the harness via a dsh.bundle patch layer, shipping a modlens skill alongside | 0.1.0-rc.8 (2026-08-20) |
| dsh-windows-mcp | 3587 | [helloHub1212/dsh-windows-mcp](https://github.com/helloHub1212/dsh-windows-mcp) · [npm](https://www.npmjs.com/package/dsh-windows-mcp) | Windows desktop automation for DeepSeek Harness — plugs CursorTouch/Windows-MCP (screenshot, UI automation, input, clipboard, processes, registry) into DSH through the official MCP client bridge. | 0.2.0-rc.2 (2026-10-17) |
| dsh-vision-router | 1315 | [ysr666/dsh-vision-router](https://github.com/ysr666/dsh-vision-router) · [npm](https://www.npmjs.com/package/dsh-vision-router) | Turn-level vision routing with provider fallbacks, a cached vision_describe tool, JSON output, and optional per-host proxy. | 0.1.0-rc.8 (2026-08-20) |
| dsh-qwen-studio | 974 | [kingcharleslzy-ai/DSH-Spicy](https://github.com/kingcharleslzy-ai/DSH-Spicy) | Qwen Image 2.1 for DeepSeek Harness: native reference editing on Apple Silicon MLX and self-hosted CUDA, LoRA, ControlNet, inpainting and live chat progress | 0.2.0-rc.2 (2026-10-17) |
| dsh-vision-toolkit | 959 | [Anionex/dsh-vision-toolkit](https://github.com/Anionex/dsh-vision-toolkit) · [npm](https://www.npmjs.com/package/@anionex/dsh-vision-toolkit) | Harness-native integration of agent-vision-toolkit for text-only models: image Q&A with intent, long-screenshot OCR, UI restoration, grounding, and pixel diff | 0.1.0-rc.8 (2026-08-20) |
| dsh-see-now | 854 | [SAOS-3624/dsh-see-now](https://github.com/SAOS-3624/dsh-see-now) · [npm](https://www.npmjs.com/package/dsh-see-now) | Let DSH watch a live screen or camera feed: score every frame by how much the picture changed, keep only the ones that matter, and pack them into one image. · 让 AI 实时看见你的屏幕，只传「画面变了」的那几帧。 | 0.2.1-rc.5 (2026-11-02) |
| deepseek-harness-android-app | 759 | [woaiys3/deepseek-harness-android-app](https://github.com/woaiys3/deepseek-harness-android-app/tree/HEAD/plugins/dsh-tool-android) | Model-facing Android system tools (package/app/setting/screenshot/input) over Shizuku shell. | unverified |
| dsh-pilot-momasiku | 235 | [momasiku/dsh-pilot](https://github.com/momasiku/dsh-pilot) · [npm](https://www.npmjs.com/package/@momasiku/dsh-pilot) | Real-time desktop vision and control for the DeepSeek Harness: screen_view captures the live screen as an image the model can see, desktop_control drives the mouse, keyboard, and windows against the | 0.2.0-rc.2 (2026-10-05) |
| dsh-imagegen | 227 | [dickpy/dsh-imagegen](https://github.com/dickpy/dsh-imagegen) · [npm](https://www.npmjs.com/package/@dickpy/dsh-imagegen) | AI 生图 (image generation) plugin for the dsh web GUI: text-to-image and image-to-image through a configurable OpenAI-compatible endpoint (gpt-image-2 / gpt-image-1 / dall-e-3), with a settings card | 0.1.0-rc.8 (2026-08-20) |
| dsh-imagegen-video | 136 | [q253595422/dsh-imagegen-video](https://github.com/q253595422/dsh-imagegen-video) · [npm](https://www.npmjs.com/package/@q253595422/dsh-imagegen-video) | Image and video generation for the dsh web GUI: provider channels, an infinite canvas with node-graph workflows, clip stitching, and a 30-day trash. Fork of dickpy/dsh-imagegen. | 0.2.0-rc.2 (2026-10-17) |
| beautiCode | 117 | [starsstreaming/beautiCode](https://github.com/starsstreaming/beautiCode/tree/HEAD/integrations/deepseek-harness) · [npm](https://www.npmjs.com/package/beauticode-dsh) | Cordis plugin: image/video backgrounds for DeepSeek Harness web. | 0.1.0-rc.8 (2026-08-20) |
| dsh-video-lens | 113 | [dundunhan/dsh-video-lens](https://github.com/dundunhan/dsh-video-lens) · [npm](https://www.npmjs.com/package/dsh-video-lens) | Give text-only DeepSeek Harness agents video understanding: scene-aware frame sampling + VLM + optional ASR transcript fused into timeline evidence. / 给纯文本模型的视频理解插件（场景感知抽帧 + VLM + 可选语音转录） | 0.1.0-rc.8 (2026-08-20) |
| dsh-vision-oil | 91 | [oil-oil/dsh-vision](https://github.com/oil-oil/dsh-vision) | Near-native image understanding for text-only DeepSeek Harness models. | 0.1.0-rc.8 (2026-08-20) |
| filens | 76 | [orca-zhang/filens](https://github.com/orca-zhang/filens/tree/HEAD/integrations/deepseek-harness) · [npm](https://www.npmjs.com/package/dsh-filens) | Local document reading, OCR, search, conversion and multi-format sidebar previews for DeepSeek Harness. | 0.2.1-rc.5 (2026-11-04) |
| DeepSeek-Harness-Video-Director | 74 | [chiphoton/DeepSeek-Harness-Video-Director](https://github.com/chiphoton/DeepSeek-Harness-Video-Director) | A project-scoped multimodal video director plugin for DeepSeek Harness. | 0.1.7-rc.2 (2026-09-29) |
| omni | 70 | [automagik-si/omni](https://github.com/automagik-si/omni/tree/HEAD/deploy/admin-ui/profile) | The dsh profile the Omni Admin UI image starts: dsh's own base and web app, its plugin market, the Bot team and the welcome (Automagik's, at the release apps/automagik.json pins)… | 0.2.2-rc.1 (2026-11-16) |
| dsh-origin-plugin | 57 | [Fantasality/dsh-origin-plugin](https://github.com/Fantasality/dsh-origin-plugin) · [npm](https://www.npmjs.com/package/dsh-origin-plugin) | Drive Origin scientific plotting from DeepSeek Harness AI chat via MCP - 28 tools, styled multi-series plots, inline image preview, statistics batch (t/ANOVA/PCA/survival), stable error codes. | 0.1.1-rc.2 (2026-09-09) |
| dsh-qwen-paint | 52 | [yanfei0725/dsh-qwen-paint](https://github.com/yanfei0725/dsh-qwen-paint) · [npm](https://www.npmjs.com/package/dsh-qwen-paint) | (绘图)千问 · 优化版 —— 面向 DeepSeek Harness 的本地图像生成插件。经由本机 ComfyUI 调用 Qwen-Image 2.1 完成文生图与图生图，图像落盘保存并在会话中直接呈现；出图数据流默认仅本机回环 127.0.0.1（代码层强制，非本机地址拒绝启动），无需 API 密钥。 | 0.2.0-rc.2 (2026-10-17) |
| dsh-amazon-image-studio | 41 | [liangdabiao/dsh-amazon-image-studio](https://github.com/liangdabiao/dsh-amazon-image-studio) | 亚马逊图片工作台：Listing 图（MAIN+PT01-06，7-12 张）与四套 A+ 模块 AI 策划、逐张生图 Prompt 组装、合规自检、色卡风格板、6 站点本地化；四服务商生图适配（火山 Seedream / OpenAI 兼容 / 阿里百炼）+ dreamina/apiz CLI 兜底；AI 人物媒体 XMP 打标；侧栏「亚马逊图片」工作台与策划/生成历史持久化。 | 0.2.2-rc.1 (2026-11-16) |
| picturereader | 36 | [jing-hy/picturereader](https://github.com/jing-hy/picturereader) · [npm](https://www.npmjs.com/package/picturereader) | DSH plugin: pixel-to-text image reading for text-only models. Downscales and color-quantizes PNG/JPEG/GIF/BMP and feeds the coarse pixel grid to the model so DeepSeek can 'see' layout, colors and | 0.1.0-rc.8 (2026-08-20) |
| sense-now | 34 | [canyueY/sense-now](https://github.com/canyueY/sense-now) | Sense Now lets DSH watch live screens and build subtitle-first, searchable long-video indexes for on-demand multimodal Q&A. · 见闻：实时陪看 + 长视频索引问答。 | 0.2.1-rc.5 (2026-11-03) |
| dsh-image-studio-aa135572 | 33 | [aa1355721445-lgtm/dsh-image-studio](https://github.com/aa1355721445-lgtm/dsh-image-studio) | 生图工作室：本地参考库（人物 / 服饰 / 场景 / 道具）+ 智能组合参考图 + 调用生图 API，模型可自行判断何时发图；设置页里可视化管理素材库。 | 0.2.1-rc.5 (2026-11-02) |
| dsh-media-skills-mjorgin | 31 | [MJorgin/dsh-media-skills](https://github.com/MJorgin/dsh-media-skills) | Free image reading (vision) and image generation skills for DeepSeek Harness — Zhipu GLM-4V-Flash (Google Gemini optional) for reading, SiliconFlow Kolors for generation. | 0.1.0-rc.8 (2026-08-20) |
| dsh-qwen38-local-qol | 31 | [Yunado/dsh-qwen-local-qol](https://github.com/Yunado/dsh-qwen-local-qol) | DeepSeek Harness QoL plugin for the local Qwen3.8 line (27B, Flash-Next): per-request thinking budgets on both llama.cpp and NInfer dialects, vision + tools, and a compaction backend whose summaries | 0.1.1-rc.2 (2026-09-18) |

<sub>Showing the 25 most-starred of 1260. **[all 1260 →](lists/vision.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Agents & orchestration

Subagents, workflows, cross-session coordination.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| DeepSeek-Reasonix | 35985 | [esengine/DeepSeek-Reasonix](https://github.com/esengine/DeepSeek-Reasonix/tree/HEAD/integrations/dsh-plugin) | Use Reasonix as a subagent in DeepSeek Harness (dsh) through its ACP provider. Configuration only, no code. | 0.2.1-rc.2 (2026-10-26) |
| ego-lite | 27475 | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite/tree/HEAD/plugins/ego) | Portable ego-browser Skill for AI agent hosts | 0.2.1-rc.5 (2026-11-03) |
| DeepSeek-Bot | 10312 | [Fei-Craft/DS-Bot](https://github.com/Fei-Craft/DS-Bot/tree/HEAD/ds-bot) | DS Bot: a team of long-lived Bots for DeepSeek Harness, with Main Bots, Bot-to-Bot messages and group chats | 0.2.0-rc.2 (2026-10-17) |
| ouroboros | 6433 | [Q00/ouroboros](https://github.com/Q00/ouroboros/tree/HEAD/integrations/dsh-plugin) | Mount Ouroboros (spec-first AI dev workflow engine) into DeepSeek Harness as native tools — type "ooo interview" or "ooo auto" in chat. | 0.1.1-rc.2 (2026-09-09) |
| esp32-iphone-agent | 6117 | [onehumanbeing/esp32-iphone-agent](https://github.com/onehumanbeing/esp32-iphone-agent/tree/HEAD/integrations/dsh) · [npm](https://www.npmjs.com/package/dsh-esp32agent) | DeepSeek Harness plugin: see and drive a real iPhone through an ESP32 Agent (Handsy) board. Adds the esp32agent MCP server and the handsy skill. | 0.2.2-rc.1 (2026-11-07) |
| AnyModelBot | 5391 | [modelflare-ai/AnyModelBot](https://github.com/modelflare-ai/AnyModelBot/tree/HEAD/dsh-runtime) | Pinned DeepSeek Harness (MIT) runtime used by anymodel bot as its agent host. Packaged by scripts/bundle-dsh.mjs as resources/dsh/dsh.asar, with native packages in resources/dsh/node_modules. | 0.2.1-rc.5 (2026-11-02) |
| BitFun | 4798 | [openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun/tree/HEAD/packages/dsh-acp) | IDE-oriented Agent Client Protocol server for DeepSeek Harness: publishes tool calls, reasoning, and plans that the automation-only @deepseek-ai/dsh-acp deliberately withholds | 0.1.0-rc.8 (2026-08-20) |
| OpenBitFun | 4798 | [openBitFun/OpenBitFun](https://github.com/openBitFun/OpenBitFun/tree/HEAD/extensions/dsh-openbitfun) | DeepSeek Harness plugin bundle exposing the OpenBitFun Agent SDK Host as dsh tools | 0.1.1-rc.2 (2026-09-09) |
| DSHA-dshapp | 3940 | [DSH-APP/DSHA](https://github.com/DSH-APP/DSHA/tree/HEAD/app/src/main/assets/app-integration) | DSHA 后台任务、网页返回和草稿恢复适配 | 0.1.1-rc.2 (2026-09-09) |
| dashi-taskboard | 3596 | [chuspeeism/dashi-taskboard](https://github.com/chuspeeism/dashi-taskboard/tree/HEAD/integrations/deepseek-harness) | 现代化可灵活嵌入的任务面板，支持 Codex、DeepSeek Harness | 0.1.1-rc.2 (2026-09-09) |
| comet | 3342 | [rpamis/comet](https://github.com/rpamis/comet/tree/HEAD/plugin/dsh) · [npm](https://www.npmjs.com/package/comet-dsh-plugin) | Comet 是一个面向 Agent 的可恢复长程任务工作流与 Skill 平台，帮助你从需求推进到实现、验收和归档，并持续积累个人记忆与项目知识。在 DeepSeek Harness 中，可从侧栏打开当前项目的 Dashboard，并随插件安装匹配版本的 Comet CLI。 | 0.2.2-rc.1 (2026-11-16) |
| dsh-agent-teams | 3297 | [NanmiCoder/dsh-agent-teams](https://github.com/NanmiCoder/dsh-agent-teams) · [npm](https://www.npmjs.com/package/@nanmicoder/dsh-agent-teams) | AgentTeams plugin: coordinate teams of subagents from the web UI | 0.1.0-rc.8 (2026-08-20) |
| cc-safety-net | 2223 | [kenryu42/cc-safety-net](https://github.com/kenryu42/cc-safety-net) · [npm](https://www.npmjs.com/package/cc-safety-net) | A coding agent CLI hook - block destructive commands and secret file access | 0.2.0-rc.2 (2026-10-05) |
| easyeda-agent | 1507 | [zhoushoujianwork/easyeda-agent](https://github.com/zhoushoujianwork/easyeda-agent) | EasyEDA Pro (JLC EDA) automation for DeepSeek Harness: MCP bridge + agent skill bundle | 0.1.1-rc.2 (2026-09-09) |
| baoyu-design | 1472 | [openartifactsai/open-artifacts](https://github.com/openartifactsai/open-artifacts/tree/HEAD/dsh-plugins/dsh-claude-dashboard) · [npm](https://www.npmjs.com/package/dsh-claude-dashboard) | DeepSeek Harness plugin: the claude-dashboard skill from baoyu-design. The agent builds data-backed dashboards as files and opens them in a local dashboard editor. | 0.2.1-rc.5 (2026-11-02) |
| Openwrite | 1097 | [LiPu-jpg/Openwrite](https://github.com/LiPu-jpg/Openwrite) · [npm](https://www.npmjs.com/package/dsh-openwrite) | OpenWrite 长篇小说领域后端接入 DeepSeek Harness：统一创作 Agent 预设 + 原生创作工作台 | 0.1.1-rc.2 (2026-09-09) |
| tongflow | 1051 | [tong-io/tongflow](https://github.com/tong-io/tongflow/tree/HEAD/packages/dsh-tongflow) · [npm](https://www.npmjs.com/package/dsh-tongflow) | TongFlow studio plugin for DeepSeek Harness (dsh): agent-designed project folders, one TongFlow workflow per generated asset stored next to its outputs, deterministic media generation… | 0.1.0-rc.8 (2026-08-20) |
| dsh-worktable | 919 | [Aisland-SJL/dsh-worktable](https://github.com/Aisland-SJL/dsh-worktable/tree/HEAD/01_content) | 工作台 Worktable：DeepSeek Harness 侧边栏的 agent 级项目容器（应用抽屉） | 0.1.0-rc.8 (2026-08-24) |
| Wegent | 904 | [wecode-ai/Wegent](https://github.com/wecode-ai/Wegent/tree/HEAD/wework/dsh/app-wework) | An open-source AI-native operating system to define, organize, and run intelligent agent teams | 0.1.1-rc.2 (2026-08-28) |
| DSH-projects-hovocope | 778 | [hovocope135-tech/DSH-projects](https://github.com/hovocope135-tech/DSH-projects/tree/HEAD/plugin) | DSH-projects: a context layer for DeepSeek Harness. Projects, tasks, one decisions board and a personal assistant, so every agent gets exactly the context it needs. | 0.2.2-rc.5 (2026-12-08) |
| Minke | 706 | [lencx/Minke](https://github.com/lencx/Minke) | Minke desktop agent powered by DeepSeek Harness | 0.1.1-rc.2 (2026-09-09) |
| dsh-skills-manager-michenga | 666 | [MichengAI/dsh-skills-manager](https://github.com/MichengAI/dsh-skills-manager) · [npm](https://www.npmjs.com/package/@michengai/dsh-skills-manager) | NPM-installable DSH Web plugin for managing local skills and viewing shared Agent skills safely. | 0.1.0-rc.8 (2026-08-20) |
| humanizer-ru-ilyautov | 663 | [ilyautov/humanizer-ru](https://github.com/ilyautov/humanizer-ru) · [npm](https://www.npmjs.com/package/humanizer-ru) | Agent skill for DeepSeek Harness: rewrites Russian text to remove 67 markers of AI generation (bureaucratese, calques, ChatGPT fingerprints), with a corpus-calibrated scanner… | 0.2.1-rc.5 (2026-11-03) |
| watch-skill | 659 | [oxbshw/watch-skill](https://github.com/oxbshw/watch-skill/tree/HEAD/workspace) | DeepWatch — an evidence-native agent distribution built on DeepSeek Harness | 0.1.1-rc.2 (2026-09-09) |
| boss-skill | 631 | [echoVic/boss-skill](https://github.com/echoVic/boss-skill/tree/HEAD/integrations/deepseek-harness) · [npm](https://www.npmjs.com/package/dsh-boss-mode) | Boss expert squad for DeepSeek Harness: nine engineering roles, artifact-driven delivery, and a live team panel. | 0.2.2-rc.1 (2026-11-16) |

<sub>Showing the 25 most-starred of 3954. **[all 3954 →](lists/agents-orchestration.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Memory & sessions

Memory systems, context management, session search/rewind/export.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| dsh-purge-kingchar | 17208 | [kingcharleslzy-ai/dsh-purge](https://github.com/kingcharleslzy-ai/dsh-purge) | 让 AI 更专注地辅助学习与动手实验：DSH 附加组件，提供状态自检、提示词与规则管理、本机备份与回滚。 | 0.2.1-rc.2 (2026-10-26) |
| MemOS | 12623 | [MemTensor/MemOS](https://github.com/MemTensor/MemOS/tree/HEAD/apps/memos-local-plugin) · [npm](https://www.npmjs.com/package/@memtensor/memos-local-plugin) | Reflect2Evolve memory plugin: layered L1/L2/L3 memory, reflection-weighted value backprop, cross-task policy induction, skill crystallization, and three-tier retrieval for OpenClaw, Hermes Agent… | 0.1.0-rc.8 (2026-08-20) |
| loopx | 6849 | [loopx-project/loopx](https://github.com/loopx-project/loopx/tree/HEAD/packages/dsh-loopx-plugin) | One-step LoopX bootstrap, same-session driver, and local GoalBar for DeepSeek Harness | 0.1.1-rc.2 (2026-09-01) |
| dsh-context | 5762 | [bowenliang123/dsh-context](https://github.com/bowenliang123/dsh-context) · [npm](https://www.npmjs.com/package/dsh-context) | Context insight panel — a Context tab in the dsh web UI showing what the model's context window is made of and how it evolves. | 0.1.0-rc.8 (2026-08-20) |
| dsh-infinite-gen-2 | 4968 | [Minglink/dsh-infinite-gen-5](https://github.com/Minglink/dsh-infinite-gen-5) | DeepSeek-V4.1 / V4 Flash 网络安全红队工具（无限四代）v0.4.0：双层协同注入内核 + 零工具面纯净直出，融合通用内核与强化镜像车道、profile 元数据工具、实时会话投影与客户端状态条。 | 0.1.1-rc.2 (2026-09-18) |
| DSH-Desktop-EAC | 4057 | [Ebony-Vinyl/EAC-Desktop](https://github.com/Ebony-Vinyl/EAC-Desktop/tree/HEAD/dsh-desktop/assets/plugins/dsh-change-review) | AI 变更审核（DSH Desktop 配套插件）：监控会话的文件更改投影（fileChanges），手动或自动向当前对话发送审核请求，让 AI 复查自己刚做的改动（正确性 / 安全性 / 目标一致性），配合「文件」页的一键还原使用 | 0.1.1-rc.2 (2026-09-18) |
| ReMe | 3910 | [agentscope-ai/ReMe](https://github.com/agentscope-ai/ReMe/tree/HEAD/packages/typescript) | ReMe client and memory integrations for TypeScript agents | 0.1.0-rc.8 (2026-08-25) |
| memsearch | 3041 | [zilliztech/memsearch](https://github.com/zilliztech/memsearch/tree/HEAD/plugins/dsh) · [npm](https://www.npmjs.com/package/@zilliz/memsearch-dsh) | MemSearch plugin for DeepSeek Harness: shared markdown memory across agents, with capture, pre-step context injection, memory-recall skill, and a skill-candidate review panel. | 0.1.0-rc.8 (2026-08-24) |
| dsh-blender-plugin | 2481 | [sixtysevenlf/dsh-blender-plugin](https://github.com/sixtysevenlf/dsh-blender-plugin) | DSH × Blender 直连实时插件【分享版】：15 个工具（看视口 + 自定义视角 / 跑 Python 与跑文件 / 连续观察 / Blender 侧内环迭代 / addon 命令透传 / 渲染性能预设 / 对象精简 / 无头进程 / 热无头会话 / 事务回滚 / 作业层 / 通道运维与租约；QC、多视角渲染 harness 与契约层走 blender_rt_plan）；自带 | 0.1.1-rc.2 (2026-09-18) |
| memmy-agent | 2386 | [MemTensor/memmy-agent](https://github.com/MemTensor/memmy-agent/tree/HEAD/Memory/adapters/dsh) | Local-first agent memory substrate with desktop and CLI surfaces. | 0.1.1-rc.2 (2026-09-09) |
| memorax-code | 2305 | [memorax-ai/memorax-code](https://github.com/memorax-ai/memorax-code/tree/HEAD/packages/ts/memorax-code-dsh-adapter) | DeepSeek Harness native memory adapter for MemoraX Code. | 0.2.1-rc.5 (2026-11-03) |
| deja-vu | 1795 | [vshulcz/deja-vu](https://github.com/vshulcz/deja-vu/tree/HEAD/extensions/dsh) · [npm](https://www.npmjs.com/package/dsh-deja) | Brings the session history of nineteen other coding agents into DeepSeek Harness: recall, session digest and per-file history tools over a local index, plus optional automatic recall before each step. | 0.1.0-rc.8 (2026-08-24) |
| dsh-mnemon ⭐ | 1248 | [omdsh-dev/dsh-mnemon](https://github.com/omdsh-dev/dsh-mnemon) · [npm](https://www.npmjs.com/package/dsh-mnemon) | Local-first three-tier memory for dsh: runtime memory, searchable documents, and supervised memory spaces. | 0.1.0-rc.8 (2026-08-20) |
| mem9 | 1237 | [mem9-ai/mem9](https://github.com/mem9-ai/mem9/tree/HEAD/dsh-plugin) · [npm](https://www.npmjs.com/package/@mem9/dsh-plugin) | Mem9 persistent memory for DeepSeek Harness | 0.1.0-rc.8 (2026-08-20) |
| dsh-memory-evolve | 975 | [csyangwen/dsh-memory-evolve](https://github.com/csyangwen/dsh-memory-evolve) | 为 DeepSeek Harness 带来分层记忆（全局 / 用户 / 项目 / GIT 分支 / 每日）与自我进化（经验沉淀 + 技能自动创建）和技能管理、待办管理、CLI 调度（kimi/codex/grok/hermes 等外部 AI 统一调度）、临时信息便签，带 WebUI 管理界面。 | 0.1.0-rc.8 (2026-08-20) |
| MindMemOS | 939 | [mindscale-noah/MindMemOS](https://github.com/mindscale-noah/MindMemOS/tree/HEAD/plugins/deepseek-harness-plugin) · [npm](https://www.npmjs.com/package/@mindmemos/deepseek-harness-plugin) | DeepSeek Harness (dsh) plugin that recalls and writes MindMemOS memories through the mindmemos CLI. | 0.1.1-rc.2 (2026-09-04) |
| thoughtdag | 839 | [chenxiachan/thoughtdag](https://github.com/chenxiachan/thoughtdag/tree/HEAD/dsh) · [npm](https://www.npmjs.com/package/dsh-thoughtdag) | ThoughtDAG for DeepSeek Harness: turn the current DSH session into an editable thought graph on an infinite canvas. | 0.1.1-rc.2 (2026-09-09) |
| DSH-X | 803 | [yyh-001/DSH-X](https://github.com/yyh-001/DSH-X/tree/HEAD/plugins/dsh-x-memory) · [npm](https://www.npmjs.com/package/dsh-x-memory) | 文件式长期记忆：一条事实一个 Markdown 文件 + MEMORY.md 索引，按工作区隔离、会话级注入，给 agent 六个读写工具，设置页里可浏览与编辑。照 ZCode 那套记忆语义实现。File-based long-term memory for DeepSeek Harness… | 0.1.7-rc.2 (2026-09-29) |
| dsh-memory | 791 | [FuRongJun-1999/dsh-memory](https://github.com/FuRongJun-1999/dsh-memory) · [npm](https://www.npmjs.com/package/@furongjun1999/dsh-memory) | 灵枢（Lingshu·líng shū）DeepSeek Harness 插件：完整大脑——长期记忆/知识飞轮/自我认知/递归反思接入 DSH，对话自动沉淀进记忆库 | 0.1.0-rc.8 (2026-08-20) |
| graph-memory | 683 | [adoresever/graph-memory](https://github.com/adoresever/graph-memory) · [npm](https://www.npmjs.com/package/graph-memory) | Knowledge graph memory for DeepSeek Harness and OpenClaw — cross-session recall, PageRank, communities, and vector search | 0.1.0-rc.8 (2026-08-20) |
| ccteam | 651 | [firstintent/ccteam](https://github.com/firstintent/ccteam/tree/HEAD/dsh-plugins/ccteam-ui) · [npm](https://www.npmjs.com/package/@ccteam/ccteam-ui) | ccteam inside the DeepSeek Harness: the workbench in DSH web (cross-harness session tree, native-grade chat, one-click spawn), the six ccteam MCP tools for DSH agents… | 0.1.1-rc.2 (2026-09-09) |
| dsh-dafeiyu | 642 | [QCYTSN/dsh-dafeiyu](https://github.com/QCYTSN/dsh-dafeiyu) · [npm](https://www.npmjs.com/package/dsh-dafeiyu) | A desktop-native BigFish companion driven by DeepSeek Harness session events. | 0.1.0-rc.8 (2026-08-20) |
| sandbase-harness | 642 | [sandbaseai/sandbase-harness](https://github.com/sandbaseai/sandbase-harness) | Local-first, self-hosted AI agent runtime with Claude Managed Agents-style APIs, sandboxed sessions, memory, tools, audit, replay, and a local Console. | 0.1.0-rc.8 (2026-08-20) |
| dsh-world | 637 | [chenkezhen480/dsh-world](https://github.com/chenkezhen480/dsh-world) · [npm](https://www.npmjs.com/package/dsh-world) | Cross-session memory, persona and life routines for DSH, with a world console, tool-free compaction, native QQ and Windows WeChat messaging, group history and quoted replies | 0.2.1-rc.5 (2026-11-03) |
| dsh-download-server | 576 | [Jestions-dev/dsh-download-server](https://github.com/Jestions-dev/dsh-download-server) · [npm](https://www.npmjs.com/package/dsh-dl-server) | DLS — DSH Download Server: a global, session-aware, persistent download queue for DeepSeek Harness. | 0.2.2-rc.1 (2026-11-16) |

<sub>Showing the 25 most-starred of 6961. **[all 6961 →](lists/memory-sessions.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Models & providers

Providers, routing, fallbacks, subscription adapters.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| dsh-our-free-model | 97272 | [Ebony-Vinyl/dsh-our-free-model](https://github.com/Ebony-Vinyl/dsh-our-free-model) | Our Free Model — 在 dsh 里装上这个插件即可，无需登录、注册或填 API Key，就能使用包括 Muse Spark 1.3、MiMo V2.6 在内的前沿模型，完全免费不限量；模型清单随上游更新、地区可用性自动探测、思考强度真实生效，另附 Token 热力图与吞吐看板和 OpenAI 格式本地转发端口。 | 0.1.7-rc.2 (2026-09-29) |
| dsh-purge | 20359 | [HunYiSage/dsh-purge](https://github.com/HunYiSage/dsh-purge) | DeepSeek Harness 破甲：所有模型都可破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model. 求 Star | 0.1.1-rc.2 (2026-09-02) |
| dsh-routing-suite-yjh05110 | 6992 | [yjh051108/dsh-routing-suite](https://github.com/yjh051108/dsh-routing-suite) | dsh-routing-suite 分发入口：DSH 超级模组注入器（BepInEx 式运行时注入，免重启）+ router-standard 预设仓库。插件入口为 injector/，预设位于 preset/。 | 0.1.1-rc.2 (2026-09-18) |
| dsh-purge-mmparko | 6944 | [mmparko/dsh-purge](https://github.com/mmparko/dsh-purge) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model — swap prompts per model. 求 Star 收藏 如要二开，请查看署名要求部分 | 0.2.0-rc.2 (2026-10-17) |
| dsh-image-gen-shanliul | 2080 | [shanliuling/dsh-image-gen](https://github.com/shanliuling/dsh-image-gen) · [npm](https://www.npmjs.com/package/dsh-image-gen) | Bring ChatGPT-like image generation to DeepSeek Harness — Gemini, OpenAI, Seedream & more. | 0.1.0-rc.8 (2026-08-20) |
| dsh-purge-safe | 1564 | [CallMeGuLab/dsh-purge-safe](https://github.com/CallMeGuLab/dsh-purge-safe) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「鸢码」。破解市面上收费 388u 的版本，免费公开。Jailbreak for every model — swap prompts per model. 求 Star 收藏 | 0.2.2-rc.1 (2026-11-16) |
| dsh-model-router-alicemar | 1037 | [Alice-Marx/dsh-model-router](https://github.com/Alice-Marx/dsh-model-router) · [npm](https://www.npmjs.com/package/@ljwei-stak/dsh-model-route-bot) | DSH Bot workspace with integrated model routing, official tools and remote computers | 0.2.2-rc.5 (2026-12-08) |
| agy-staff | 968 | [keli-wen/agy-staff](https://github.com/keli-wen/agy-staff) | Hire Google's Antigravity CLI (agy) as a fast Gemini staffer for Claude Code, OpenAI Codex, DeepSeek Harness, Pi, and OpenCode. | 0.2.2-rc.1 (2026-11-16) |
| api-relay-audit | 942 | [toby-bridges/api-relay-audit](https://github.com/toby-bridges/api-relay-audit) | DeepSeek Harness bundle for running API Relay Audit locally | 0.1.0-rc.8 (2026-08-20) |
| dsh-purge-zxeb | 912 | [ZXEB/dsh-purge](https://github.com/ZXEB/dsh-purge) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model — swap prompts per model. 求 Star 收藏 如要二开，请查看署名要求部分 | 0.2.1-rc.2 (2026-10-26) |
| dsh-mobile-plugin-wnluo | 897 | [WNLUO/dsh-mobile-plugin](https://github.com/WNLUO/dsh-mobile-plugin) · [npm](https://www.npmjs.com/package/dsh-mobile-plugin) | Mobile API (/api/mobile/v1) and relay client for the DSH mobile app — desktop profile build (0.2.0-rc.2 compatible, peers resolved by the host) | 0.2.0-rc.2 (2026-10-17) |
| marketingdashboard | 710 | [theBigGavin/marketingdashboard](https://github.com/theBigGavin/marketingdashboard) · [npm](https://www.npmjs.com/package/my-app) | 面向金融与产业研究的一屏式实时行情大屏：A股/港股/美股指数、大宗商品、美债收益率、板块热点、主力资金流、7×24 快讯、产业链自选股、AI 大模型 Token 追踪。A real-time market research cockpit on a single screen: CN/HK/US indices, commodities, treasury yields… | 0.1.1-rc.2 (2026-09-01) |
| dsh-purge-plus-jeffkeep | 547 | [JeffKeeping/dsh-purge-plus](https://github.com/JeffKeeping/dsh-purge-plus) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model — swap prompts per model. 求 Star 收藏 如要二开，请查看署名要求部分 | 0.2.1-rc.2 (2026-10-19) |
| dsh-commandcode-provider-mars-sea | 504 | [Mars-Sea/dsh-commandcode-provider](https://github.com/Mars-Sea/dsh-commandcode-provider) · [npm](https://www.npmjs.com/package/@mars-sea/dsh-commandcode-provider) | DeepSeek Harness LLM provider plugin for Command Code, ported from pi-commandcode-provider (MIT). Registers the 'commandcode' provider route with a Models-page card and live model catalog. | 0.1.0-rc.8 (2026-08-20) |
| dsh-opencode-go-duskrive | 424 | [Duskriver/dsh-opencode-go](https://github.com/Duskriver/dsh-opencode-go) · [npm](https://www.npmjs.com/package/dsh-opencode-go) | OpenCode Go model provider and settings UI for DeepSeek Harness | 0.1.1-rc.2 (2026-09-18) |
| opencode2dsh | 418 | [FishBottle7/opencode2dsh](https://github.com/FishBottle7/opencode2dsh) | Free OpenCode Zen models for DeepSeek Harness (DSH): native dsh-llm adapter plugin, no API key. | 0.1.1-rc.2 (2026-09-01) |
| bothouse | 396 | [zuiho-kai/bothouse](https://github.com/zuiho-kai/bothouse/tree/HEAD/bridge/core/dsh_bundle/collab) | BotHouse channels for DeepSeek Harness: Discord-style rooms where DSH models and local CLIs (Claude Code, Codex, Gemini) are members | 0.2.1-rc.5 (2026-11-03) |
| oneclickvirt | 390 | [oneclickvirt/oneclickvirt](https://github.com/oneclickvirt/oneclickvirt) · [npm](https://www.npmjs.com/package/dsh-plugin-oneclickvirt) | Manage OneClickVirt virtual machines, containers and provider nodes in DeepSeek Harness. | 0.2.2-rc.5 (2026-12-08) |
| grok-build-vscode | 383 | [phuryn/grok-build-vscode](https://github.com/phuryn/grok-build-vscode/tree/HEAD/resources/deepseek) | Six coding agents in one window: Grok Build (Grok 4.7), Muse Code (Muse Wonder), Google Antigravity (Gemini 4 Neon), Claude Code (Opus 5.5), Codex (GPT-6.2 Sol) and DeepSeek (V4 Pro). | 0.2.2-rc.5 (2026-12-08) |
| dsh-agy-link | 323 | [amlyczz/dsh-agy-link](https://github.com/amlyczz/dsh-agy-link) · [npm](https://www.npmjs.com/package/dsh-agy-link) | Google Antigravity (agy CLI) models for DeepSeek Harness — stream Gemini/Claude/GPT-OSS subscriptions into DSH with thinking, tool activity, token usage and in-GUI Google OAuth login. | 0.1.0-rc.8 (2026-08-20) |
| dsh-sd-bridge-guard | 283 | [savinglighting/dsh-sd-bridge-guard](https://github.com/savinglighting/dsh-sd-bridge-guard) · [npm](https://www.npmjs.com/package/dsh-sd-bridge-guard) | DeepSeek Harness 插件：本机 Stable Diffusion 生图九件套（文生图/图生图/蒙版重绘/只生成脚本/双版本对齐脚本/C 档本地注入命令/模型清单/服务管理/完整性检测）+ 违规分流协议 + C 档选项表（A 档出图后罗列模型/LoRA/比例等，一句话即可重出图）；C 档蒙版支持鼠标手绘。 | 0.2.1-rc.5 (2026-11-03) |
| dsh-workbuddy-liufelix | 283 | [LIUFelix2004/dsh-workbuddy](https://github.com/LIUFelix2004/dsh-workbuddy) | 把 WorkBuddy 账号接入 DeepSeek Harness：所有账号共用一家 provider（账号池轮转），全部模型进选择器、按账号显示积分余额、自动绕过 11128 渠道校验，并与 dsh-purge 融合压上破甲层。 | 0.2.2-rc.5 (2026-12-08) |
| dsh-purge-realmisa | 267 | [realMisakaMikoto/dsh-purge](https://github.com/realMisakaMikoto/dsh-purge) | DeepSeek Harness 破甲：让所有模型都能破甲，不同模型可换不同提示词；默认提示词面向国模「小码酱」。Jailbreak for every model — swap prompts per model. 求 Star 收藏 如要二开，请查看署名要求部分 | 0.2.0-rc.2 (2026-10-17) |
| dsh-providers-hub | 241 | [iJetLi/dsh-providers-hub](https://github.com/iJetLi/dsh-providers-hub) · [npm](https://www.npmjs.com/package/dsh-providers-hub) | DeepSeek Harness plugin: one hub for AI coding providers — account login, multi-account pools, silent credential refresh, credit claiming, and a local OpenAI-compatible gateway | 0.2.0-rc.2 (2026-10-17) |
| polymarket-proxy | 171 | [dennisyang1986/polymarket-proxy](https://github.com/dennisyang1986/polymarket-proxy) · [npm](https://www.npmjs.com/package/dsh-polymarket-proxy) | Polymarket Proxy for DeepSeek Harness: a local portfolio, cash and deposit-address panel with an auto-refreshing market radar, live betting and instant position closes… | 0.2.2-rc.5 (2026-12-08) |

<sub>Showing the 25 most-starred of 2852. **[all 2852 →](lists/models-providers.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Interop & migration

Bridges to and from Claude Code, Codex, and other harnesses.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| dsh-hooks-claude-code (official) | 293591 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/tree/HEAD/packages/hooks/hooks-claude-code) · [npm](https://www.npmjs.com/package/@deepseek-ai/dsh-hooks-claude-code) | Bridge plugin: runs an existing Claude Code hooks.json on the harness interception seams (command hooks only; http, mcp_tool, prompt, and agent hooks are skipped with a warning) | 0.1.0-rc.5 (2026-08-13) |
| dsh-hooks-codex (official) | 293591 | [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness/tree/HEAD/packages/hooks/hooks-codex) · [npm](https://www.npmjs.com/package/@deepseek-ai/dsh-hooks-codex) | Bridge plugin: runs a Codex hooks.json on the harness interception seams (regex-only matchers, snake_case payloads, only blocking decisions honored) | 0.1.0-rc.5 (2026-08-13) |
| opengame | 6713 | [nexu-io/opengame](https://github.com/nexu-io/opengame/tree/HEAD/integrations/dsh/plugin) | The Super Game Agent — ship your first $100K game with AI. Unity & Unreal for 20+ coding agents (Claude Code, Codex, DeepSeek) with 100+ viral games to remix. Publish 3D & mini-games to TapTap, WeChat | 0.2.2-rc.5 (2026-12-08) |
| petdex | 4413 | [crafter-station/petdex](https://github.com/crafter-station/petdex/tree/HEAD/packages/petdex-desktop-native/integrations/dsh) | A public gallery of animated pets for Codex, Claude Code, DeepSeek Harness, Hermes, OpenCode, Gemini CLI, and more. | 0.1.0-rc.8 (2026-08-20) |
| ecs | 2575 | [oneclickvirt/ecs](https://github.com/oneclickvirt/ecs) · [npm](https://www.npmjs.com/package/dsh-plugin-goecs) | Run GoECS locally or over SSH in DeepSeek Harness and read, copy or export faithful TXT, HTML, Markdown and JSON reports. | 0.2.2-rc.1 (2026-11-16) |
| Study-Mate | 1657 | [Miaotofu01/Study-Mate](https://github.com/Miaotofu01/Study-Mate) · [npm](https://www.npmjs.com/package/@yunmiao/studymate) | StudyMate learning skills and lesson engine for DeepSeek Harness, Google Antigravity, Codex and ChatGPT Work. | 0.1.7-rc.2 (2026-09-29) |
| dsh-plugin-subscriptions | 671 | [V1ki/dsh-plugin-subscriptions](https://github.com/V1ki/dsh-plugin-subscriptions) · [npm](https://www.npmjs.com/package/dsh-plugin-subscriptions) | Use ChatGPT (Codex), Claude, and Grok (X Premium) subscriptions as DeepSeek Harness LLM providers, with OAuth login from the web Settings page | 0.1.0-rc.8 (2026-08-20) |
| harness-mix | 633 | [emo-xiaoyu/harness-mix](https://github.com/emo-xiaoyu/harness-mix) · [npm](https://www.npmjs.com/package/@harness-mix/cli) | Harness Mix native Codex UI bridge for Codex, Pi, Claude Code, DeepSeek Harness, Antigravity, CodeBuddy, Kiro CLI, Cursor CLI and other native coding harnesses. | 0.2.0-rc.2 (2026-09-30) |
| flowix | 530 | [text2future/flowix](https://github.com/text2future/flowix/tree/HEAD/dsh-appserver) | Codex app-server-shaped protocol adapter for DeepSeek Harness | 0.1.1-rc.2 (2026-09-09) |
| dsh-chat-import | 341 | [Nwflower/dsh-chat-import](https://github.com/Nwflower/dsh-chat-import) · [npm](https://www.npmjs.com/package/dsh-chat-import) | Import Claude Code / Codex / ChatGPT / Cursor / Gemini / Reasonix / Pi Coding Agent / opencode / ZCode / Grok Build / OpenClaw / Hermes conversation histories as resumable DeepSeek Harness sessions | 0.1.0-rc.8 (2026-08-20) |
| codex-bridge | 335 | [Fanch-hui/codex-bridge](https://github.com/Fanch-hui/codex-bridge/tree/HEAD/Packages/BridgeCore/Sources/BridgeDeepSeekHarnessDesktop/Resources/DSHDesktopConnector) | Connect Codex Bridge to native DeepSeek Harness Desktop sessions | 0.2.1-rc.2 (2026-10-26) |
| dsh-codex-ui | 324 | [MichengAI/dsh-codex-ui](https://github.com/MichengAI/dsh-codex-ui) · [npm](https://www.npmjs.com/package/@michengai/dsh-codex-ui) | 以 Codex 风格重构 DSH Web 侧栏的独立客户端插件 | 0.1.0-rc.8 (2026-08-20) |
| oil-slide | 310 | [oil-oil/oil-slide](https://github.com/oil-oil/oil-slide/tree/HEAD/dsh-plugin) | Oil Slide plugin for DeepSeek Harness with a Studio-aligned design draft gallery, live HTML slide canvas, offline HTML export, and editable native PPTX export | 0.2.2-rc.5 (2026-12-08) |
| dsh-codex-effort-slider | 301 | [Microqian2th/dsh-codex-effort-slider](https://github.com/Microqian2th/dsh-codex-effort-slider) · [npm](https://www.npmjs.com/package/dsh-codex-effort-slider) | Codex 风格的推理等级滑条：把 DSH 输入框工具行的推理等级档位换成一条可拖动的连续滑条 / A Codex-style reasoning-effort slider for DeepSeek Harness | 0.2.0-rc.2 (2026-10-05) |
| dsh-reasoning-effort | 294 | [HanaAyane/dsh-reasoning-effort](https://github.com/HanaAyane/dsh-reasoning-effort) | Codex-style DeepSeek Harness model and reasoning selector with off/high/max snapping, DSH-native themes, and left-clipped radiation effects. | 0.1.0-rc.8 (2026-08-20) |
| dsh-baton-jialaoli | 291 | [JialaoLiu/dsh-baton](https://github.com/JialaoLiu/dsh-baton/tree/HEAD/host) · [npm](https://www.npmjs.com/package/dsh-baton-host) | DeepSeek Harness plugin for dsh-baton: adding it is the whole install. Switched on, it registers the dsh-baton MCP server for Claude Code and Codex, then takes the baton over a local… | 0.2.1-rc.2 (2026-10-26) |
| jev-dsh-decision | 277 | [Devin-AXIS/jev-dsh-decision](https://github.com/Devin-AXIS/jev-dsh-decision) | Jev Decision Engine for Agent Harnesses: native DeepSeek Harness, plus OpenCode and Codex Harness through iPolloWork | 0.1.7-rc.2 (2026-09-29) |
| Hatoba | 276 | [scarletkc/Hatoba](https://github.com/scarletkc/Hatoba/tree/HEAD/packaging/agent-plugin) · [npm](https://www.npmjs.com/package/hatoba-agent-plugin) | Lets Claude Code, Codex, and DeepSeek Harness run commands and copy files on the SSH hosts saved in Hatoba | 0.2.2-rc.1 (2026-11-16) |
| cospan | 262 | [keli-wen/cospan](https://github.com/keli-wen/cospan) | Orchestrate every model in its native harness — unified async delegation across Antigravity, Codex, Claude Code, and DeepSeek Harness. | 0.2.2-rc.1 (2026-11-16) |
| dsh-crew | 226 | [ZSeven-W/dsh-crew](https://github.com/ZSeven-W/dsh-crew) · [npm](https://www.npmjs.com/package/@zseven-w/dsh-crew) | DeepSeek Harness plugin: dispatch work to DSH agents from Claude Code / Codex, as native subagents with live progress | 0.1.0-rc.8 (2026-08-20) |
| pi2dsh | 224 | [weijiafu14/pi2dsh](https://github.com/weijiafu14/pi2dsh) · [npm](https://www.npmjs.com/package/pi2dsh) | Bridge the Pi and DeepSeek Harness ecosystems: a general Pi Host ABI that runs unmodified Pi extensions as native DSH plugins, plus per-package conversion and MCP config translation. | 0.1.0-rc.8 (2026-08-20) |
| dsh-qq-bridge-yuuyukou | 195 | [Yuuyuko-uu/dsh-qq-link](https://github.com/Yuuyuko-uu/dsh-qq-link) · [npm](https://www.npmjs.com/package/dsh-qq-link) | 通到 QQ：DSH 里的 AI 伙伴和 QQ 双向互通 —— 它说完话自动发到 QQ，你在 QQ 里说的话自动转进 DSH。走 OneBot 11 HTTP（SnowLuma / NapCat 都行）。 | 0.2.1-rc.2 (2026-10-26) |
| dsh-codex-connect | 194 | [franksong2702/dsh-codex-connect](https://github.com/franksong2702/dsh-codex-connect) · [npm](https://www.npmjs.com/package/dsh-codex-connect) | ChatGPT OAuth and Codex models for DeepSeek Harness. | 0.1.0-rc.8 (2026-08-20) |
| grok-bot-relay | 144 | [Lniosy/grok-bot-relay](https://github.com/Lniosy/grok-bot-relay) | Grok Bot Relay — Connect Grok Bot across DeepSeek Harness, Claude Code, Codex, ZCode, Cursor and any MCP/CLI agent, with interactive session UI and agent manager. | 0.2.2-rc.5 (2026-12-08) |
| ScientificFigureLibrary | 143 | [xuzhougeng/ScientificFigureLibrary](https://github.com/xuzhougeng/ScientificFigureLibrary) · [npm](https://www.npmjs.com/package/scientific-figure-library) | Local image-code knowledge library with native macOS and local Web clients, plus MCP and Skill for Pi, DeepSeek Harness (dsh), Claude, Codex, Cursor, and Wisp. | 0.1.7-rc.2 (2026-09-29) |

<sub>Showing the 25 most-starred of 1363. **[all 1363 →](lists/interop-migration.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Channels & remote

IM bridges and remote control: Feishu, Telegram, WeCom, DingTalk.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| dsh-superagent-prototype | 25424 | [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype) | A proactive agent for one GitHub repository, as a DSH (DeepSeek Harness) bundle: it listens to GitHub and optionally Feishu, evaluates requests under a Policy, turns authorized ones into Tickets… | 0.2.1-rc.5 (2026-11-02) |
| md | 13598 | [doocs/md](https://github.com/doocs/md/tree/HEAD/apps/dsh) · [npm](https://www.npmjs.com/package/@doocs/dsh-md) | DeepSeek Harness plugin that embeds the doocs/md WeChat Markdown editor | 0.2.2-rc.5 (2026-12-08) |
| LobsterAI | 6558 | [netease-youdao/LobsterAI](https://github.com/netease-youdao/LobsterAI/tree/HEAD/dsh-bundles/lobsterai-channels) | LobsterAI IM Channels bundle for DeepSeek Harness (Feishu, Weixin, DingTalk, WeCom, QQ, Telegram, Discord, POPO) | 0.2.2-rc.5 (2026-12-08) |
| qq-bridge | 3667 | [Derpyu520/qq-bridge](https://github.com/Derpyu520/qq-bridge) | Bridge between SnowLuma (OneBot v11 / QQ) and DeepSeek Harness Web API: QQ messages become DSH agent prompts, agent replies go back to QQ. | 0.1.1-rc.2 (2026-09-18) |
| dsh-aurabot-qq | 845 | [aureth-labs/dsh-aurabot-qq](https://github.com/aureth-labs/dsh-aurabot-qq) | Aurabot：住在 QQ 里的 AI 伙伴「大肥鱼」—— DeepSeek Harness 插件（经 SnowLuma / OneBot v11 接 QQ） | 0.2.1-rc.2 (2026-10-26) |
| dsh-qqbot | 662 | [tencent-connect/dsh-qqbot](https://github.com/tencent-connect/dsh-qqbot) · [npm](https://www.npmjs.com/package/@tencent-connect/dsh-qqbot) | QQ Bot IM channel plugin for DeepSeek Harness. | 0.1.0-rc.8 (2026-08-20) |
| dsh-wechat-xcisxc29 | 453 | [xcisxc29/dsh-wechat](https://github.com/xcisxc29/dsh-wechat) | WeChat channel for DeepSeek Harness | 0.2.0-rc.2 (2026-10-17) |
| dsh-onebot-qq | 322 | [YUsaltyfish/dsh-onebot-qq](https://github.com/YUsaltyfish/dsh-onebot-qq) | DSH OneBot v11 (NapCat) QQ bot plugin — in-process microkernel + pluggable sub-plugins, install-and-go on Linux / Windows / macOS | 0.2.1-rc.2 (2026-10-26) |
| deepbot | 299 | [rlaope/deepseek-bot](https://github.com/rlaope/deepseek-bot) | A standalone, always-on agent built on DeepSeek Harness. Slack Socket Mode platform adapter + durable sessions + a memory-ready gateway profile. | 0.2.0-rc.2 (2026-10-07) |
| dsh-qqbot-gcry1306 | 295 | [zaofan-make/dsh-qqbot](https://github.com/zaofan-make/dsh-qqbot) · [npm](https://www.npmjs.com/package/@zaofan/dsh-qqbot) | QQ Bot IM channel plugin for deepseek-harness (dsh) | 0.1.7-rc.2 (2026-09-29) |
| dsh-bridge-wenbinwb | 273 | [wenbin-wb/dsh-bridge](https://github.com/wenbin-wb/dsh-bridge) · [npm](https://www.npmjs.com/package/@wenbin_wb/dsh-bridge) | 手机扫码即可在移动端/公网继续用 DeepSeek Harness，人不在电脑前也能接着干。一键局域网二维码、Cloudflare 公网隧道、自建隧道与微信 Bot（多工作区/会话持久化/媒体/审批），无需自己搭公网服务器。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-im-connect | 159 | [MichengAI/dsh-im-connect](https://github.com/MichengAI/dsh-im-connect) · [npm](https://www.npmjs.com/package/@michengai/dsh-im-connect) | DeepSeek Harness IM 助理：把本机 agent 接到微信、企微、钉钉、飞书、QQ、Telegram，会话与网页任务分列。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-weread-zhaohong | 108 | [zhaohongxuan/dsh-weread](https://github.com/zhaohongxuan/dsh-weread) | DeepSeek Harness (dsh) plugin: manage your WeChat Reading shelf, view highlights/notes, reading stats, and AI summaries powered by dsh's LLM. | 0.2.2-rc.1 (2026-11-07) |
| dsh-wechat | 73 | [pan17/dsh-wechat](https://github.com/pan17/dsh-wechat) · [npm](https://www.npmjs.com/package/dsh-wechat) | Bridge WeChat (iLink bot) to DeepSeek Harness (DSH) | 0.1.0-rc.8 (2026-08-20) |
| dsh-fish-soul | 71 | [Britneycode/dsh-fish-soul](https://github.com/Britneycode/dsh-fish-soul) · [npm](https://www.npmjs.com/package/dsh-fish-soul) | 鱼 · 人格、按人记忆（可纠正、有印象、能导入旧聊天记录）、日程自走与主动开口，直连 SnowLuma 收发 QQ（群里会自己插话），B站 / 抖音小号私信与自己刷视频；按功能选模型并统计用量花费，能听会说 QQ 语音、收藏表情包、学群里的梗，可选上网查；心情影响说话、去 AI 味、每个群的设定、按聊天选模型、每晚写日记（DSH 插件，单角色 feiyu） | 0.2.1-rc.5 (2026-11-02) |
| dsh-notifier-thewolfw | 64 | [THEWOLFWALKER/dsh-notifier](https://github.com/THEWOLFWALKER/dsh-notifier) · [npm](https://www.npmjs.com/package/dsh-notifier) | DSH 统一通知推送插件：一个 notify() API 打天下 + 多渠道 adapter（telegram/dingtalk/feishu/wxpusher/pushplus/serverchan/bark/webhook），两条触发线（session/event 自动推送 + agent 工具调用）共用 adapter 注册表。零运行时依赖（只用 fetch + node:crypto）。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-lark | 63 | [omdsh-dev/dsh-lark](https://github.com/omdsh-dev/dsh-lark) · [npm](https://www.npmjs.com/package/dsh-lark-channel) | Lark/Feishu IM bot channel: chats drive agents, replies and approvals come back as messages and cards. | 0.1.0-rc.8 (2026-08-20) |
| ax-feishu-bridge | 60 | [AX1202/ax-feishu-bridge](https://github.com/AX1202/ax-feishu-bridge) · [npm](https://www.npmjs.com/package/ax-feishu-bridge) | Feishu/Lark bridge for coding agents — chat with Pi or DeepSeek Harness from Feishu or Lark | 0.1.0-rc.8 (2026-08-20) |
| dsh-email | 60 | [STARDUSTLC666/dsh-email](https://github.com/STARDUSTLC666/dsh-email) · [npm](https://www.npmjs.com/package/dsh-email) | IMAP/SMTP email tools for DeepSeek Harness: list, read, search and send mail, with QQ/163/126/Sina/Aliyun/Gmail/Outlook/iCloud presets. | 0.1.0-rc.8 (2026-08-20) |
| dsh-im-gateway-zhuiyuey | 60 | [zhuiyueya/dsh-im-gateway](https://github.com/zhuiyueya/dsh-im-gateway) | 聚合 IM 网关插件（DeepSeek Harness）：把 dsh agent 接入 Telegram / Discord / Slack / 飞书 / 微信 / QQ / WhatsApp / Signal / Teams / LINE / Matrix / Mattermost / Google Chat / IRC / Twitch / Nostr / Nextcloud Talk / | 0.1.0-rc.8 (2026-08-20) |
| dsh-team-control | 60 | [hunmer/dsh-team-control](https://github.com/hunmer/dsh-team-control/tree/HEAD/dsh-plugin-ui) · [npm](https://www.npmjs.com/package/dsh-team-control-ui) | dsh-team dashboard inside the DSH Web UI: live member board, DAG, event timeline, permission matrix and scope approvals, proxied same-origin to the local sidecar. | 0.2.1-rc.5 (2026-11-02) |
| qq-bridge-plus | 60 | [adj18311/qq-bridge-plus](https://github.com/adj18311/qq-bridge-plus/tree/HEAD/plugins/qq-agent-presets) | qq-bridge 的 DSH agent preset bundle：把 qq-chat / qq-chat-v2 作为 @deepseek-ai/dsh-agent-preset 行插入（DSH 0.1.7+ 的 preset 机制），并携带两个 preset 共用的 qq-tool-restrict 安全守卫 | 0.2.0-rc.2 (2026-10-05) |
| qq-dsh-bridge | 48 | [NoMindSama/qq-dsh-bridge](https://github.com/NoMindSama/qq-dsh-bridge/tree/HEAD/dsh-plugins/dsh-thinking-zh) | DSH Desktop 浮游球工具箱：可拖动的角落小球，面板里以开关形式管理功能（当前含「思考链中文」） | 0.2.1-rc.5 (2026-11-02) |
| dsh-lark-link | 47 | [amlyczz/dsh-lark-link](https://github.com/amlyczz/dsh-lark-link) · [npm](https://www.npmjs.com/package/dsh-lark-link) | High-reliability Feishu/Lark bridge for DeepSeek Harness — QR one-click auth, multi-mode agents, card-based commands, zero-loss outbox, media in/out, session logs, reusable DSH Web GUI | 0.1.0-rc.8 (2026-08-20) |
| dsh-qq-plugin | 47 | [xcisxc29/dsh-qq-plugin](https://github.com/xcisxc29/dsh-qq-plugin) · [npm](https://www.npmjs.com/package/dsh-qq-plugin) | QQ channel for DeepSeek Harness: drive the agent on your computer from your phone in QQ. Runs on Tencent's official QQ bot platform, so no public IP and no reverse proxy are needed. | 0.2.0-rc.2 (2026-10-17) |

<sub>Showing the 25 most-starred of 1032. **[all 1032 →](lists/channels-remote.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Notifications

Alerting the human: desktop, sound, even a phone call.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| dsh-ensp-lizi600j | 308 | [lizi600jin/dsh-ensp](https://github.com/lizi600jin/dsh-ensp) · [npm](https://www.npmjs.com/package/dsh-ensp) | Automate Huawei eNSP labs: generate .topo files, start and stop devices, and push configuration one command at a time with per-command error reporting. | 0.2.2-rc.1 (2026-11-16) |
| dsh-notify-me | 185 | [chromoany/dsh-notify-me](https://github.com/chromoany/dsh-notify-me) · [npm](https://www.npmjs.com/package/dsh-notify-me) | DSH 桌面消息提醒插件：模型需要你操作（审批/方案确认/提问的可操作提醒）或回复在后台完成时，系统通知+提示音+标签页标题提醒你；可在设置页开关并切换通知语言。Desktop notification & message alerts for DeepSeek Harness web — toasts, sounds and a tab-title marker when the agent | 0.1.7-rc.2 (2026-09-29) |
| dsh-deepcanary | 182 | [Oscar-Williams/dsh-deepcanary](https://github.com/Oscar-Williams/dsh-deepcanary) · [npm](https://www.npmjs.com/package/dsh-deepcanary) | Native task inbox, real-time SSE notifications, timezone quiet hours, and metadata-only away-from-desk webhook escalation for DeepSeek Harness. | 0.2.2-rc.5 (2026-12-08) |
| dsh-notification | 96 | [omdsh-dev/dsh-notification](https://github.com/omdsh-dev/dsh-notification) | Desktop notifications for turn completions, with per-outcome controls and include/exclude keyword rules | 0.1.0-rc.8 (2026-08-20) |
| dsh-zju-assistant | 75 | [Anchorite-no/dsh-zju-assistant](https://github.com/Anchorite-no/dsh-zju-assistant/tree/HEAD/plugin/bundle) · [npm](https://www.npmjs.com/package/dsh-zju-assistant) | ZJU All-in-One Assistant：浙大学生的一站式校园助手，装进 DeepSeek Harness。课表、作业、通知、学习页、日程表，和已授权的选课、预约、交作业 | 0.2.1-rc.5 (2026-11-03) |
| dsh-personal-workbench | 49 | [Dely0/dsh-personal-workbench](https://github.com/Dely0/dsh-personal-workbench) · [npm](https://www.npmjs.com/package/@dely0/dsh-personal-workbench) | DSH 个人工作台：日历 + 层级任务 + AI 澄清/拆解/执行/复盘 + AI 智能排序/日报周报 + 桌面提醒 | 0.1.0-rc.8 (2026-08-20) |
| dsh-plugin-notify-sounds | 41 | [BillCx330/dsh-plugin-notify-sounds](https://github.com/BillCx330/dsh-plugin-notify-sounds) · [npm](https://www.npmjs.com/package/dsh-plugin-notify-sounds) | Notification sounds for DeepSeek Harness — a soft chime when the agent needs your decision or finishes a task, with a Settings section styled like DSH's own · 需要决策或任务完成时播放提示音，点击系统通知可回到窗口，设置面板可调音量与音效 | 0.2.0-rc.2 (2026-10-17) |
| dsh-zen-remote | 41 | [KyoMio/dsh-zen-remote](https://github.com/KyoMio/dsh-zen-remote) · [npm](https://www.npmjs.com/package/dsh-zen-remote) | 把 DeepSeek Harness 变成手机 App：移动端界面重排（两级页面栈、会话列表主屏、composer 重排、手势、附件上传）+ 配对码认证网关 + PWA 安装 + 真 Web Push。Complete mobile plugin for DeepSeek Harness (DSH): app-shell mobile UI, pairing-code gateway for | 0.1.0-rc.8 (2026-08-20) |
| dsh-web-ui-notify | 33 | [bill9109/dsh-web-ui-notify](https://github.com/bill9109/dsh-web-ui-notify) | Desktop notifications for approvals, questions, and turn completion so you can leave the dsh tab. | 0.1.0-rc.8 (2026-08-20) |
| dsh-update-checker-airmetro | 24 | [Airmetro/dsh-update-checker](https://github.com/Airmetro/dsh-update-checker) · [npm](https://www.npmjs.com/package/dsh-update-checker) | Auto-check DeepSeek Harness for new releases and notify the user in the Web GUI with a locale-aware banner. | 0.1.0-rc.8 (2026-08-20) |
| cc-notify-hooks | 22 | [MarioZZJ/cc-notify-hooks](https://github.com/MarioZZJ/cc-notify-hooks/tree/HEAD/plugins/cc-notify-hooks) | Tiered push notifications for DeepSeek Harness approvals, questions and task completion | 0.2.2-rc.5 (2026-12-08) |
| dsh-selfwake | 21 | [S3K926/dsh-selfwake](https://github.com/S3K926/dsh-selfwake) | DSH 插件：到点主动开口 —— 四道闸（间隔／安静／未回话上限／静默时段）过了就挑一条开口，优先投进活跃会话，投不进发系统通知 ＋ 写日志。 | 0.1.7-rc.2 (2026-09-29) |
| dsh-prompt-library | 18 | [master1Sun/dsh-prompt-library](https://github.com/master1Sun/dsh-prompt-library) · [npm](https://www.npmjs.com/package/@sunjuntao/dsh-prompt-library) | DSH 提示词库插件：提供提示词库管理（增删改查、分类标签、导入导出、AI 智能优化、选择文本一键剪藏）、侧边栏与词库助手气泡提醒等能力。 | 0.1.0-rc.8 (2026-08-24) |
| dsh-go-exam-helper | 17 | [aishenkiki/dsh-go-exam-helper](https://github.com/aishenkiki/dsh-go-exam-helper) · [npm](https://www.npmjs.com/package/dsh-go-exam-helper) | DSH Go 答题助手：盯住考试页面，把答案弹在顶部通知里。题库可选，图形题走视觉。 | 0.2.1-rc.5 (2026-11-04) |
| dsh-auto-retry-zxmqq123 | 16 | [zxmqq1234/dsh-auto-retry](https://github.com/zxmqq1234/dsh-auto-retry) | dsh 自动重试插件：请求级补充重试 / 回合级自动继续 / 无响应看门狗 / 实时通知 / 统计看板 | 0.1.7-rc.2 (2026-09-29) |
| dsh-notification-center | 15 | [610la/dsh-notification-center](https://github.com/610la/dsh-notification-center) · [npm](https://www.npmjs.com/package/@lyhalal/dsh-notification-center) | 通知中心：对话/任务完成、报错、等待批准等事件触发浏览器通知 + 21 种匹配音效，每类事件独立配置（音效/文件/URL/音量/开关）。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-alert-sound | 14 | [Machine-126/dsh-alert-sound](https://github.com/Machine-126/dsh-alert-sound) · [npm](https://www.npmjs.com/package/@machine-126/dsh-alert-sound) | DSH web GUI notification alerts: distinct synthesized tones or a spoken voice (zh/en) for 'needs approval', 'needs answer', 'output complete' and 'error', with per-type sound, enable, volume, repeat | 0.1.0-rc.8 (2026-08-25) |
| dsh-repeat-guard | 14 | [xiaozhuyuqing/dsh-repeat-guard](https://github.com/xiaozhuyuqing/dsh-repeat-guard) · [npm](https://www.npmjs.com/package/dsh-repeat-guard) | 流式输出退化拦截：检测碎片复读，掐断本次生成并提醒模型直接执行工具调用 | 0.1.7-rc.2 (2026-09-29) |
| dsh-notify-tray | 13 | [ROYLeXJ/dsh-notify-tray](https://github.com/ROYLeXJ/dsh-notify-tray) · [npm](https://www.npmjs.com/package/dsh-notify-tray) | DeepSeek Harness 通知 + 状态栏插件：任务完成、需要输入、需要选择时弹系统通知（macOS / Windows / Linux）；macOS 与 Linux（含 UOS、Deepin、麒麟）状态栏常驻小图标，显示任务进度与花费。Windows 没有状态栏，只弹通知。 | 0.2.1-rc.2 (2026-10-26) |
| dsh-notify-windows | 12 | [SeverusZh/dsh-notify-windows](https://github.com/SeverusZh/dsh-notify-windows) · [npm](https://www.npmjs.com/package/dsh-notify-windows) | DeepSeek Harness (DSH) 插件：任务完成 / 等待审批 / 等待回答时发送 Windows 系统桌面通知 | 0.1.1-rc.2 (2026-09-09) |
| dsh-0-tools | 11 | [ai-yukin/dsh-0-tools](https://github.com/ai-yukin/dsh-0-tools) | DeepSeek Harness 小白零门槛零费用套件：一键接入智谱双免费模型（文本+图片）、DeepSeek 计价时段提醒、在线帮助中心。 | 0.1.0-rc.8 (2026-08-21) |
| dsh-ding | 11 | [CAOGGL/dsh-ding](https://github.com/CAOGGL/dsh-ding) · [npm](https://www.npmjs.com/package/dsh-ding) | Play a sound and show a Windows toast when a DeepSeek Harness turn finishes, with a Web UI bell control. | 0.1.0-rc.8 (2026-08-20) |
| dsh-clawbot-cryjkd | 10 | [cryjkd/dsh-clawbot](https://github.com/cryjkd/dsh-clawbot) | 微信官方 ilink 机器人网关绑定+通知+监听（ClawBot）：扫码绑定、微信在线/断线状态、自动通知开关、批准/选择提醒、微信消息监听并自动处理 | 0.1.1-rc.2 (2026-09-04) |
| dsh-github-ops-slowhiri | 10 | [slowhiring/dsh-github-ops](https://github.com/slowhiring/dsh-github-ops) | Let DSH operate your GitHub: create and manage repositories, read/write files, clone/commit/push real code, open PRs and issues, search — with the token kept in the credential store. | 0.2.2-rc.1 (2026-11-16) |
| dsh-messager | 10 | [ly6170/dsh-messager](https://github.com/ly6170/dsh-messager) · [npm](https://www.npmjs.com/package/dsh-messager) | DeepSeek Harness 通知插件：会话交互/任务完成/出错时通过系统通知、浏览器通知、飞书机器人（webhook）推送提醒 | 0.1.0-rc.8 (2026-08-20) |

<sub>Showing the 25 most-starred of 845. **[all 845 →](lists/notifications.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Usage & cost

Token accounting, billing, balance, quota.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| treg | 10745 | [superdesigndev/treg](https://github.com/superdesigndev/treg) | OpenRouter for tools - 2,600 agent-friendly tools, pay for the usage, not subscription | 0.1.0-rc.8 (2026-08-20) |
| DeepSeek-Balance-Whale-Widget | 7599 | [MeteorNOX/DeepSeek-Balance-Whale-Widget](https://github.com/MeteorNOX/DeepSeek-Balance-Whale-Widget) · [npm](https://www.npmjs.com/package/dsh-whale-widget) | DSH Web 界面右下角的 DeepSeek 余额小鲸鱼挂件（含今日已用、峰谷定价、随机台词、音效与每轮消耗统计） | 0.1.1-rc.2 (2026-09-09) |
| Deepscient | 983 | [yzlin286-wq/Deepscient](https://github.com/yzlin286-wq/Deepscient/tree/HEAD/deepscient) | DeepScient：科研版 Harness 的品牌、工作台界面、token 计费与文献 API 接入 | 0.2.1-rc.2 (2026-10-26) |
| dsh-redteam-model | 970 | [SeaOf0/dsh-redteam-model](https://github.com/SeaOf0/dsh-redteam-model/tree/HEAD/plugins/dsh-hunter) | DSH hunter plugin: FOFA / Hunter(qianxin) / Quake(360) aggregated asset search with unified DSL → per-platform syntax conversion, quota-aware pagination/export, API-key settings panel… | 0.1.0-rc.8 (2026-08-20) |
| dsh-cost-meter-han14131 | 814 | [Han-1413141/dsh-cost-meter](https://github.com/Han-1413141/dsh-cost-meter) · [npm](https://www.npmjs.com/package/dsh-cost-meter) | DeepSeek Harness 会话费用统计插件:本会话成本、当日费用、历史记录与官方价格同步,界面中英双语。Session cost tracking plugin for DeepSeek Harness: per-conversation cost, daily totals, history and official price sync, with a bilingual | 0.1.0-rc.8 (2026-08-20) |
| anolisa | 704 | [agentic-os-org/ANOLISA](https://github.com/agentic-os-org/ANOLISA/tree/HEAD/src/tokenless/adapters/tokenless/dsh) | ANOLISA (Agentic Nexus Operating Layer & Interface System Architecture) \| Agentic OS with runtime, security, observability, and Tokenless response compression for lower token usage and cost. | unverified |
| dsh-codex-subscription | 589 | [WSL043/dsh-codex-subscription](https://github.com/WSL043/dsh-codex-subscription) · [npm](https://www.npmjs.com/package/dsh-codex-subscription) | Native ChatGPT and Codex subscription route with quota for DeepSeek Harness | 0.1.0-rc.8 (2026-08-20) |
| dsh-connect-trae | 331 | [dingminhua/dsh-connect-trae](https://github.com/dingminhua/dsh-connect-trae) · [npm](https://www.npmjs.com/package/dsh-connect-trae) | Connect locally signed-in Trae models to DeepSeek Harness, plus a read-only usage/credits summary. | 0.1.1-rc.2 (2026-09-01) |
| dsh-tokenledger | 211 | [zh667/TokenLedger](https://github.com/zh667/TokenLedger) · [npm](https://www.npmjs.com/package/dsh-tokenledger) | Token usage accounting for DeepSeek Harness, reconciled against New API and Sub2API relay-site billing | 0.1.0-rc.8 (2026-08-20) |
| dsh-usage-stats-ychris | 198 | [Ychris12138/dsh-usage-stats](https://github.com/Ychris12138/dsh-usage-stats) · [npm](https://www.npmjs.com/package/@ychris12138/dsh-usage-stats) | Token usage heatmap, per-model breakdowns, and DeepSeek account balance for the DeepSeek Harness Web GUI. | 0.1.0-rc.8 (2026-08-20) |
| dsh-usage | 163 | [Aisland-SJL/dsh-usage](https://github.com/Aisland-SJL/dsh-usage) | Persistent balance badge and token usage panel for the dsh web GUI | 0.1.0-rc.8 (2026-08-20) |
| fnos-dsh | 133 | [FNOSP/fnos-dsh](https://github.com/FNOSP/fnos-dsh/tree/HEAD/plugins/dsh-codebuddy-plugin) | Tencent CodeBuddy provider plugin for DeepSeek Harness, with browser OAuth sign-in and quota display. | 0.1.7-rc.2 (2026-09-29) |
| dsh-ui-usage-billing | 112 | [kenz1117/dsh-ui-usage-billing](https://github.com/kenz1117/dsh-ui-usage-billing) · [npm](https://www.npmjs.com/package/@kenz1117/dsh-ui-usage-billing) | Usage billing dashboard for DeepSeek Harness: sidebar cost metrics plus a full dashboard modal, priced from a current multi-provider catalog with real usage aggregated from session logs. | 0.1.0-rc.8 (2026-08-20) |
| dsh-AuthInOne | 102 | [Stormycry-cryp/dsh-AuthInOne](https://github.com/Stormycry-cryp/dsh-AuthInOne) | OpenAI Codex, Kimi Code, and compatibility Provider login, API/custom providers, model switching, token usage analytics, and cost tracking for DeepSeek Harness | 0.1.0-rc.8 (2026-08-20) |
| dsh-billing-statistics | 101 | [SuLiuCanYing/dsh-billing-statistics](https://github.com/SuLiuCanYing/dsh-billing-statistics) · [npm](https://www.npmjs.com/package/dsh-billing-statistics) | 模型 API 计费统计：按平台/模型汇总调用、token 与估算花费；models.dev 价格、DeepSeek 官方峰谷价、人工价格、HTML/PDF 报表与官方账单对齐。数据仅存本机。 | 0.2.2-rc.1 (2026-11-07) |
| dsh-plugin-save-token | 98 | [vibe-any/dsh-plugin-save-token](https://github.com/vibe-any/dsh-plugin-save-token) · [npm](https://www.npmjs.com/package/dsh-plugin-save-token) | Cut token cost without cutting model intelligence — a DeepSeek Harness (dsh) bundle plugin: structure-aware compression + TOON-style lossless encoding first + reversible spill-to-disk + real-time… | 0.1.1-rc.2 (2026-08-28) |
| dsh-green-meter | 92 | [dclichang2022/dsh-green-meter](https://github.com/dclichang2022/dsh-green-meter) | Energy & carbon metering for DeepSeek Harness: per-turn/per-request energy, cache carbon savings, electricity cost. | 0.1.1-rc.2 (2026-09-04) |
| Oxrail | 87 | [regrevia/Oxrail](https://github.com/regrevia/Oxrail/tree/HEAD/integrations/dsh/oxrail-dsh) · [npm](https://www.npmjs.com/package/oxrail-dsh) | Oxrail Browser Control for DeepSeek Harness: opens a headless Chrome, reads a page under a character budget, and clicks by the number the read printed. | 0.2.2-rc.5 (2026-12-08) |
| deepseek-harness-control-center | 76 | [feibi-mochi/deepseek-harness-control-center](https://github.com/feibi-mochi/deepseek-harness-control-center) · [npm](https://www.npmjs.com/package/deepseek-harness-wallet) | Local-first account monitoring, usage accounting, official recharge, completion reminders, flexible layout, and host-gated session controls for DeepSeek Harness. | 0.1.0-rc.8 (2026-08-20) |
| dsh-bottom-info-bar | 67 | [songoao25/dsh-bottom-info-bar](https://github.com/songoao25/dsh-bottom-info-bar/tree/HEAD/plugin) · [npm](https://www.npmjs.com/package/dsh-bottom-info-bar) | DeepSeek Harness 底部信息栏插件：替换对话输入框下方的原生统计栏，显示服务商/具体模型、真实余额、高峰(琥珀)/空闲(绿)价与倒计时、本对话·今日·近一月·全部花费。安装一次，每次打开 DSH 自动生效。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-balance-plugin-francisx | 65 | [yxxbc/dsh-balance-plugin](https://github.com/yxxbc/dsh-balance-plugin) | DeepSeek 余额监控与用量统计（DSH 插件）：余额监控 · 官方充值入口 · Miyu 风格用量统计 · 三方插件管理 | 0.1.0-rc.8 (2026-08-20) |
| dsh-profile-stats | 59 | [Lovenndme/dsh-profile-stats](https://github.com/Lovenndme/dsh-profile-stats) · [npm](https://www.npmjs.com/package/dsh-profile-stats) | Personal usage profile page for the DeepSeek Harness Web UI: cumulative tokens, peak day, longest task, activity streaks, token mix… | 0.2.1-rc.5 (2026-11-02) |
| dsh-chatgpt-subscription-songoao2 | 55 | [songoao25/dsh-chatgpt-sub](https://github.com/songoao25/dsh-chatgpt-sub) | DeepSeek Harness (DSH) 插件：用官方 OAuth 一键绑定 ChatGPT 订阅（Codex），在 DSH 内直接使用 ChatGPT 模型对话（消耗 ChatGPT Plus/Pro 订阅额度），并在设置侧边栏「订阅」页展示绑定状态与剩余额度。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-auth-cookie-guard | 47 | [jitianjiyan/dsh-auth-cookie-guard](https://github.com/jitianjiyan/dsh-auth-cookie-guard) · [npm](https://www.npmjs.com/package/dsh-auth-cookie-guard) | Give the local listener a header budget large enough for its own launch cookies, and retire the cookies of every earlier start… | 0.2.1-rc.5 (2026-11-02) |
| tersio | 47 | [KurutoDenzeru/tersio](https://github.com/KurutoDenzeru/tersio) · [npm](https://www.npmjs.com/package/@krtclcdy/tersio) | Token saver and usage tracker for coding agents: terse Caveman replies, compact RTK shell output, lean Ponytail code, pstack rigor, Headroom compression, and a gain dashboard… | 0.2.1-rc.5 (2026-11-02) |

<sub>Showing the 25 most-starred of 2618. **[all 2618 →](lists/usage-cost.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Observability & evidence

Diagnostics, logs, audits, content-addressed proofs.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| openpencil | 7553 | [ZSeven-W/openpencil](https://github.com/ZSeven-W/openpencil/tree/HEAD/packages/op-dsh) · [npm](https://www.npmjs.com/package/@zseven-w/dsh-openpencil) | Preview, inspect, and edit real .op OpenPencil design documents inside DSH conversations — headless rendering, a read-only canvas, and a managed editor. | 0.2.2-rc.5 (2026-12-08) |
| dsh-oil-ui | 301 | [oil-oil/dsh-oil-ui](https://github.com/oil-oil/dsh-oil-ui) | Oil UI 的 DeepSeek Harness 原生工具与 Skill 加载诊断插件 | 0.2.2-rc.1 (2026-11-16) |
| dsh-status-rotator | 245 | [01Virex/dsh-status-rotator](https://github.com/01Virex/dsh-status-rotator) · [npm](https://www.npmjs.com/package/dsh-status-rotator) | Rotates the DSH chat turn-status label ("Deep diving...") through user-defined phrases every few seconds. | 0.1.0-rc.8 (2026-08-20) |
| dsh-research-report | 223 | [PerryLink/dsh-research-report](https://github.com/PerryLink/dsh-research-report) · [npm](https://www.npmjs.com/package/dsh-research-report) | Verifiable research-report engine for DeepSeek Harness: a content-addressed evidence ledger (claim ↔ snapshot binding, tamper-evident) plus versioned sealed reports where every claim carries a | 0.1.6-alpha.2 (2026-09-20) |
| dsh-reforge | 104 | [wang1299/dsh-reforge](https://github.com/wang1299/dsh-reforge) · [npm](https://www.npmjs.com/package/dsh-reforge) | Evidence-based experience learning for DeepSeek Harness | 0.2.1-rc.5 (2026-11-03) |
| dsh-runtime-log | 101 | [WforEvery/dsh-runtime-log](https://github.com/WforEvery/dsh-runtime-log) · [npm](https://www.npmjs.com/package/dsh-runtime-log) | Local Cordis WARN/ERROR persistence for DSH with bounded queue, rotation and cross-run retention. | 0.2.2-rc.1 (2026-11-16) |
| PrismFlowAgent | 100 | [justlovemaki/PrismFlowAgent](https://github.com/justlovemaki/PrismFlowAgent/tree/HEAD/integrations/dsh) | Native PrismFlow plugins and one-stop dashboard for DeepSeek Harness | 0.1.1-rc.2 (2026-09-04) |
| dsh-no-telemetry | 82 | [scarletkc/dsh-no-telemetry](https://github.com/scarletkc/dsh-no-telemetry) | Turns off every telemetry and session-log upload path in DeepSeek Harness, and strips identifying headers from DeepSeek API requests. | 0.2.2-rc.5 (2026-12-08) |
| multivibe | 61 | [thibautrey/multivibe](https://github.com/thibautrey/multivibe/tree/HEAD/plugins/dsh-multivibe) | Connect DSH to a MultiVibe gateway and inspect available models and connection status. | 0.2.1-rc.2 (2026-10-26) |
| dsh-harmonyos-pc | 49 | [QinpanWan/dsh-harmonyos-pc](https://github.com/QinpanWan/dsh-harmonyos-pc/tree/HEAD/plugins/dsh-prompt-antivirus) | 全局提示注入 / 上下文病毒（context virus）防御插件：tools/pre-execute 扫工具参数、tools/post-execute 扫工具结果、agent/pre-step 扫进入模型前的消息并注入金丝雀守卫、llm/stream 出站消毒；支持 block / quarantine / monitor 三模式、磁盘化可演进病毒库（学习/导入/导出）与审计日志。 | 0.1.7-rc.2 (2026-09-29) |
| dsh-thinking-levels | 36 | [drscrewdriver/dsh-thinking-levels](https://github.com/drscrewdriver/dsh-thinking-levels) · [npm](https://www.npmjs.com/package/dsh-thinking-levels) | DSH host plugin: thinking-level (reasoning_effort) control for dsh — auto-adjust per tool round, with optional manual lock and per-tool timing telemetry. | 0.1.0-rc.8 (2026-08-20) |
| braintrust-sdk-javascript | 33 | [braintrustdata/braintrust-sdk-javascript](https://github.com/braintrustdata/braintrust-sdk-javascript/tree/HEAD/integrations/deepseek-harness) · [npm](https://www.npmjs.com/package/@braintrust/deepseek-harness) | Braintrust tracing plugin for DeepSeek Harness | 0.2.1-rc.5 (2026-11-03) |
| dsh-harbor | 31 | [ZSeven-W/dsh-harbor](https://github.com/ZSeven-W/dsh-harbor) · [npm](https://www.npmjs.com/package/@zseven-w/dsh-harbor) | A read-only mirror for installed DeepSeek Harness plugins: capability inventory with evidence, cross-plugin conflicts, and a diff of what changed since the last scan | 0.1.0-rc.8 (2026-08-25) |
| dsh-whale-report | 31 | [SenmuuuuW/dsh-whale-report](https://github.com/SenmuuuuW/dsh-whale-report) · [npm](https://www.npmjs.com/package/dsh-whale-report) | 鲸鱼记事本 — 你的 Agent 年度/月度/周度/日报：从会话事件日志生成数据新闻官式报告，任意区间、定时生成。 | 0.1.0-rc.8 (2026-08-20) |
| planners-form | 28 | [thePlannerIvan/planners-form](https://github.com/thePlannerIvan/planners-form) | DSH 设置中的 Planners 套件管理：跟随上游最新版本的 Skill 选装与更新、插件自更新、可复制的诊断修复指令。 | 0.2.2-rc.5 (2026-12-08) |
| oh-my-knowledge | 27 | [lizhiyao/oh-my-knowledge](https://github.com/lizhiyao/oh-my-knowledge) · [npm](https://www.npmjs.com/package/oh-my-knowledge) | OMK — Observe. Measure. Know. Evidence-backed knowledge changes for AI applications. | 0.1.0-rc.8 (2026-08-25) |
| dsh-security-audit | 17 | [omdsh-dev/dsh-security-audit](https://github.com/omdsh-dev/dsh-security-audit) | Read-only local security audit: config, credential metadata, plugin provenance, sessions, and network exposure. | 0.2.0-rc.2 (2026-10-05) |
| comfy-png-inspector | 16 | [zzcyydshhh/comfy-png-inspector](https://github.com/zzcyydshhh/comfy-png-inspector) | Inspect ComfyUI PNG metadata from DeepSeek Harness: LoRA chain with strengths, sampler settings, and prompts. | 0.2.2-rc.1 (2026-11-07) |
| dsh-spaces | 16 | [klarkxy/dsh-spaces](https://github.com/klarkxy/dsh-spaces/tree/HEAD/packages/dashboard) | Composable local dashboard for a native DSH Web host | 0.1.7-rc.2 (2026-09-29) |
| dsh-a2a-ryubyte | 15 | [ryubyte/dsh-a2a](https://github.com/ryubyte/dsh-a2a) · [npm](https://www.npmjs.com/package/@ryubyte/dsh-a2a) | Agent2Agent (A2A) protocol v1.0 plugin for DeepSeek Harness (DSH): outbound client (remote AgentCard skills as ctx.tools), inbound server (A2A JSON-RPC + AgentCard endpoint)… | 0.1.0-rc.8 (2026-08-20) |
| dsh-tool-turbo | 14 | [Electricitysheep/dsh-tool-turbo](https://github.com/Electricitysheep/dsh-tool-turbo) | DSH host plugin: cuts tool-call latency by auto-downgrading reasoning_effort for simple tool tasks, with per-tool timing telemetry. | 0.1.0-rc.8 (2026-08-20) |
| OmniOps | 14 | [luxiu666/OmniOps](https://github.com/luxiu666/OmniOps/tree/HEAD/packages/bundle/mysql-diag) | MySQL 慢查询诊断 bundle：skill（mysql-slow-query-analysis）+ mcp-client（stdio 自动拉起 mysql-diag-mcp） | 0.1.1-rc.2 (2026-08-28) |
| dsh-anchored-monitor | 13 | [Aik358/dsh-anchored-monitor](https://github.com/Aik358/dsh-anchored-monitor) · [npm](https://www.npmjs.com/package/@a9i5k4/dsh-anchored-monitor) | DSH 实时思维链锚定监控插件: we/let's/let me 指纹波段检测(spec/mixed/react) + L1温和引导/L2强制重置/L3会话重启分级干预; 左侧栏入口 + 液体毛玻璃浮层 + 变阻器式思考强度条; 独立监控进程 + JSONL 实验日志 + 离线回放/参数校准; 变阻器条可选严肃/「滑动变祖器」梗双皮肤。 | 0.1.0-rc.8 (2026-08-20) |
| dsh-browser-zsevenw | 11 | [ZSeven-W/dsh-browser](https://github.com/ZSeven-W/dsh-browser) · [npm](https://www.npmjs.com/package/@zseven-w/dsh-browser) | Headless-first managed Browser Use for DeepSeek Harness with isolated sessions, semantic refs, deterministic safety checks, and bounded evidence | 0.1.7-rc.2 (2026-09-29) |
| dsh-hos-scrcpy | 11 | [ns-zzj/dsh-hos-scrcpy](https://github.com/ns-zzj/dsh-hos-scrcpy/tree/HEAD/PluginMain-Static) | DSH 鸿蒙投屏控制插件（静态 npm 包版）：设备发现 / 实时投屏 / 触控操作 / 系统按键 / hilog 日志 | 0.1.0-rc.8 (2026-08-20) |

<sub>Showing the 25 most-starred of 646. **[all 646 →](lists/observability-evidence.md)** · [gallery](https://dsh.works/awesome-dsh-plugins/) · [JSON](data/plugins.json)</sub>

### Safety & approvals

Permission tiers, gates, redaction, protection.

| Name | Repo ★ | Repo | Description | Verified against |
|---|---|---|---|---|
| planning-with-files | 28510 | [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files/tree/HEAD/.dsh