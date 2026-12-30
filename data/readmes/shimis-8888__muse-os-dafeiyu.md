# Muse OS 大肥鱼桌面 · Muse OS Dafeiyu Desktop

A desktop-style Muse Space: a 75 GiB file cabinet, a sticky-note desktop, a crypto price capsule in the menu bar, an Apple-style notification center, and live system monitoring — all inside one Space, owner-only.

一个给 Muse 用的桌面式空间：文件柜网盘 + 便签桌面 + 菜单栏加密行情胶囊 + 苹果式通知中心 + 系统监控。基于 [fuzionix/muse-os](https://github.com/fuzionix/muse-os)（MIT）深度优化，把实际打磨过的布局、UI 数值、动效规格、壁纸和图标全部写死打包。把本仓库发给你的 Muse，照 `BUILD.md` 做就能做出同款。

## 日本語 / Japanese

### Muse OS 大肥魚デスクトップ

Muse のためのデスクトップ風 Space です。約 75 GiB のファイルキャビネット、付箋風デスクトップ、メニューバーの暗号資産価格カプセル、Apple 風通知センター、リアルタイムのシステム監視を 1 つの Space にまとめました（オーナーのみ表示）。[fuzionix/muse-os](https://github.com/fuzionix/muse-os)（MIT）をベースに、実際に磨き上げたレイアウト、UI 数値、アニメーション仕様、壁紙、アイコンをすべて固定して同梱しています。本物の OS ではありません：SSH や本物のターミナルはなく、書き込みは Space の仮想ワークスペース内に限定されます。

**主な機能**
- **ファイルキャビネット**：ドラッグ＆ドロップでアップロード、その場でプレビュー、ZIP エクスポート、ゴミ箱から復元。カテゴリ別サイドバーと容量の内訳付き。
- **壁紙ライブラリ**：同梱壁紙 2 枚、無制限アップロード、2K 超は自動圧縮、表示範囲の調整、削除時のクリーンアップ。
- **暗号資産カプセル**：メニューバーに BTC のライブ価格を表示。クリックで付箋カードに展開し、銘柄選択（MON 含む）と 24 時間チャートを確認できます。
- **通知センター**：Apple 風すりガラスバナーと履歴。ホットスポット／価格変動／AI 情報（トークンリセット・無料枠）／システムの 4 カテゴリを個別に切り替え可能。
- **システム監視**：CPU／メモリ／ディスクのリングゲージ、CPU トレンド、プロセス一覧。実測値のみを表示し、出典と時刻を明記します。
- **ウィンドウとモーション**：macOS 仕様の Genie 最小化、付箋風の傾き、すべてのボタンが実際に動作します（ダミーのトグルや空のシェルなし）。

**インストール / 使い方**
インストーラーはありません。このリポジトリをあなたの Muse に渡して、こう伝えてください：

> このリポジトリの BUILD.md のとおりに Muse OS 大肥魚デスクトップを作ってください。壁紙とアイコンは `assets/` のものを使い、受け入れチェックリストで 1 項目ずつ確認してください。勝手にアレンジしないでください。

**DIY / 自分好みにカスタマイズ**
これは出発点であり、固定テンプレートではありません。壁紙・アイコン（予備 6 種含む）・銘柄・通知カテゴリ・レイアウトは自由に変更できます。自分の他の Muse Space とつないで入口を集約したり、ファイル／通知／暗号資産／派活の閉ループを作ったり、ToDo・ホットスポット・資産（読み取り専用）・天気・カレンダーなどを追加したり、デスクトップ全体を別の用途に作り替えることもできます。詳しくは下の「Make it yours (DIY)」をご覧ください。

![Desktop preview](docs/preview-desktop.png)

https://github.com/user-attachments/assets/33284b7f-09ed-464b-ae84-8202f969b604





## Icons & wallpapers / 图标与壁纸

12 finished Dafeiyu macaron icons are bundled in `assets/icons/` — six apps plus six spares, pick with your Muse. / 12 个成品大肥鱼马卡龙图标已打包在 `assets/icons/`，六应用加六备选，自己跟 Muse 沟通选用。

| Files 文件 | Terminal 终端 | Editor 编辑器 | System 系统 | Settings 设置 | Trash 回收站 |
|---|---|---|---|---|---|
| <img src="assets/icons/files.png" width="96" alt="Files icon"> | <img src="assets/icons/terminal.png" width="96" alt="Terminal icon"> | <img src="assets/icons/editor.png" width="96" alt="Editor icon"> | <img src="assets/icons/system.png" width="96" alt="System icon"> | <img src="assets/icons/settings.png" width="96" alt="Settings icon"> | <img src="assets/icons/trash.png" width="96" alt="Trash icon"> |

| Notifications 通知 | Crypto 加密 | Weather 天气 | Notes 便签 | Music 音乐 | Photos 相册 |
|---|---|---|---|---|---|
| <img src="assets/icons/notifications.png" width="96" alt="Notifications icon"> | <img src="assets/icons/crypto.png" width="96" alt="Crypto icon"> | <img src="assets/icons/weather.png" width="96" alt="Weather icon"> | <img src="assets/icons/notes.png" width="96" alt="Notes icon"> | <img src="assets/icons/music.png" width="96" alt="Music icon"> | <img src="assets/icons/photos.png" width="96" alt="Photos icon"> |

Two bundled wallpapers in `assets/wallpapers/`: / 打包壁纸 2 张：

| FOREVER GONE | Dafeiyu thinking 大肥鱼思考 |
|---|---|
| <img src="assets/wallpapers/forever-gone.png" width="420" alt="FOREVER GONE wallpaper"> | <img src="assets/wallpapers/dafeiyu-thinking.png" width="420" alt="Dafeiyu thinking wallpaper"> |

> [!WARNING]
> **Muse OS 大肥鱼桌面 is not a real operating system.** It is a desktop-style Muse Space that imitates an OS in a web page. It does not replace or take control of the Muse VM's operating system, and it provides no SSH, shell access, or arbitrary program execution. Writes are confined to the Space's virtual workspace.
>
> 这不是真操作系统：无 SSH / 真终端，终端是白名单模拟，编辑器只存虚拟文件区。

Terminal commands are parsed and mapped to pre-implemented safe operations; uploaded files are data and are never executed. What it unlocks is the part owners actually use every day — storage, files, previewing, live prices, notifications, and visibility into resource use — while the dangerous parts stay sealed.

This is an unofficial community project. It is not affiliated with or endorsed by Meta. "Muse" branding and any mascot artwork belong to their respective owners; generate or license your own artwork for your instance.

## Why build one? / 为什么做

- **Use the storage you already have.** The reference build measures the runtime filesystem (about 150 GiB in that environment) and sets the workspace quota to half of it — roughly 75 GiB of usable file storage, honestly labelled by source. Your runtime may differ; measure it, do not assume it.
- **Stop digging through chat history for files.** Drag files in, preview them in place, export a ZIP, and recover accidental deletes from the trash. Finding a file no longer means asking Muse where it went.
- **See the machine.** CPU, memory, storage, and processes with ring gauges, a CPU trend chart, and a segmented disk bar — each figure labelled with where it came from and when it was captured. Unavailable figures say so; nothing is fabricated.
- **Glanceable crypto.** BTC price lives in the menu bar next to the clock. Click it and it springs out into a sticky-note card with your coins, 24h change, and sparklines. Click again and it flies back.
- **Notifications that matter.** Binance announcements, price moves on your coins, AI quota resets / free-token drops, and system thresholds — Apple-style frosted banners plus a history panel, checked every 5 / 15 minutes while the desktop is open.
- **A desktop that feels alive.** Sticky-note tilt, tape strips, macaron icons, wallpaper library, Genie minimize into the Dock. Pretty, but every button is real: no fake toggles, no empty shells.

中文一句话：网盘用处最大，桌面好看好玩，加密和通知顺手，系统状态一眼看清。

## Features / 功能清单

### Desktop / 桌面
- Menu bar (frosted glass): launcher, wallpaper switcher, crypto capsule, notification bell with unread badge, date/time with fixed spacing. Opening/closing apps never makes the menu bar flicker or jump.
- Six app icons in two columns, each with a slight sticky-note tilt, straightening on hover without moving the hit area. Trash shows a count badge.
- Status card (bottom-left, tape strip, draggable, micro-rotatable): big clock, full date line, one storage line with progress bar, two small icon buttons. No dense text.
- Dock centered at the bottom with spring magnification.
- Launcher with a single-border search field and the six-app grid.

### File cabinet / 文件柜
- ~75 GiB virtual quota with a real capacity overview (used / free / by type).
- Sidebar: Home / Uploaded by me / Images / Videos / Audio / Documents / Recent / Trash. Real counts, real thumbnails (lazy-loaded).
- Upload by click or drag-and-drop, preview (images zoomable, video playable, audio playable), download, copy, rename, move, delete to trash, restore, permanent delete, empty trash, ZIP export, search, sort.
- Files persist in Space storage — closing the desktop does not lose them. Deleting the Space does. Back up important files with ZIP export.

### Wallpaper library / 壁纸库
- Two bundled wallpapers (see `assets/wallpapers/`), no stock solid colors.
- Unlimited uploads: multi-select or drag many at once, appends instead of overwriting, per-wallpaper name / rename / delete (deleting cleans up original + thumbnail; deleting the current one auto-switches).
- Quality rule: long edge ≤ 2560 px stored as the original, uncompressed; above 2K compressed to 2560 px JPEG q92 so 4K does not make the desktop lag. GIF ≤ 6 MiB kept animated.
- Display-range adjustment per wallpaper: drag to reposition, zoom slider, fill/fit toggle, reset — position and zoom remembered per image.
- Corrupt/blank-image protection: decode-and-verify on upload, blank thumbnails never stored, bad wallpapers auto-revert with a message.

### Crypto capsule / 加密胶囊
- Menu-bar capsule next to the date: BTC icon, live price, 24h change, flash on price ticks.
- Click to spring-expand into a ~272 px sticky-note card: BTC/ETH/SOL by default, live price, 24h change, 24h sparkline. Hide button or click the capsule again to fly it back; animation is interruptible mid-flight.
- Coin picker: 18 presets including **MON (Monad)**, or type any symbol; up to 6 coins. Card locks in place while picking — no wobbling.
- Data: OKX public spot API, no key, refreshed every 30 seconds; failures show the last data with a notice.

### Notification center / 通知中心
- Bell with red unread badge; new items slide in as frosted banners at the top-right; click the bell for history.
- Apple-style UI: translucent frosted panel, warm amber titles (readable, not harsh red), quiet gray body text, source + time in small type, hairline-separated list, black-and-white category pills. Red is reserved for the unread badge only.
- Four independently toggleable categories:
  - **Hotspots** — Binance announcements (listings / events · Alpha / airdrops), titles translated, click through to the original.
  - **Price moves** — your selected coins via OKX spot; only short-term spikes or large 24h moves notify.
  - **AI intel** — token resets, free-token drops, free-quota campaigns from tracked X accounts, with original post links and account attribution, deduped by post id.
  - **System** — locally measured thresholds (e.g. memory available < 5%).
- Cadence: price moves every 5 minutes, everything else every 15 minutes, while the desktop is open (not background push — the panel says so). Empty state shows each source's last-checked time and status.

### System monitoring / 系统监控
- CPU / memory / disk ring gauges, CPU trend chart built from real samples (accumulated and persisted; starts sampling when opened, never backfilled with fake points), segmented disk bar (workspace files / other used / free), process list (name / PID / memory / CPU bar), workspace composition, runtime details.
- Sampled every 3 seconds while the window is open, straight from `/proc` and `statfs`, labelled with source and capture time. Failures say so and can be retried.
- Memory is shown by **available** capacity — cache is not counted as "used" to scare you with 85%.

### Windows & motion / 窗口与动效
- Draggable windows, smooth maximize, interruptible panel/popover transitions, image fade-in, staggered cards.
- **Genie minimize** to the real macOS spec: row-by-row funnel into the Dock, bottom narrows first, liquid stretch, ~500 ms, lands in the Dock slot without fading, no icon bounce, restore is the exact reverse with no overshoot. Implemented with 10–16 trapezoidal slices — no jagged steps, no cloning the whole window 20+ times (that was the jank root cause).
- Close does not fly to the Dock: in-place 150–200 ms fade with a slight shrink, like macOS.
- Sticky-note tilt is bug-proofed: ±4° cap, 16 px rotate-handle dead zone (a tap does not rotate; double-click resets), no hover-straighten wobble loop, panels lock position while open, no overshoot on drop.

### Terminal & editor / 终端与编辑器
- Simulated English terminal: whitelist commands that really operate on the virtual file area. Explicitly not a real shell; no SSH.
- Monaco editor: save really saves (no duplicate copies), Ctrl+S works, no fake toggles.

## What changed vs. the original / 相对原版的改动

Based on [fuzionix/muse-os](https://github.com/fuzionix/muse-os) (MIT, created 2026-12-27): a desktop-style Muse Space spec (BUILD/SPEC) whose core is the file cabinet, simulated terminal, Monaco editor, system monitoring, themes/wallpapers, and ~75 GiB virtual storage. The original ships a spec, not an installer — each owner has their own Muse build it.

This edition was built from that spec, then polished through real daily use. Changes:

1. **Sticky-note desktop** — micro-tilted icons, tape-strip status/crypto cards, draggable and micro-rotatable, with anti-wobble / anti-mis-touch rules (±4° cap, handle dead zone, panel-open lock).
2. **Dafeiyu macaron icons** — one color per app (peach orange / mint green / sky blue / pink-violet / cream yellow / pale cyan), never same-color homogeneous. **12 finished PNG icons are bundled** in `assets/icons/` (six apps + notifications / crypto / weather / notes / music / photos spares) so you can pick with your Muse; character reference sheet included.
3. **Crypto menu-bar capsule** — BTC live price by the clock, spring expand/collapse, coin picker including MON, OKX spot data.
4. **Apple-style notification center** — hotspots / price moves / AI intel (token resets, free quota) / system; frosted banners + history, amber titles, 5/15-minute cadence.
5. **System visualization** — three ring gauges, CPU trend, segmented disk bar, process list, memory-by-available so it never false-alarms.
6. **Wallpaper library** — unlimited, drag-to-upload, >2K compression, display-range adjustment, blank/corrupt protection, delete cleanup, two bundled wallpapers.
7. **True-spec Genie minimize** — sliced funnel into the Dock, close fade, menu bar never flickers.
8. **File categories** — Home / Uploaded by me / Images / Videos / Audio / Documents / Recent / Trash with real counts and capacity overview.
9. **Unified UI** — Apple-neutral palette, single-border search fields everywhere, unified dialogs, thin rounded scrollbars, grouped aligned info, every control closed-loop with no fake buttons or empty shells.

Removed during polishing: aggregated Space launcher card, weather widget, and a "Muse generated" file category (the virtual file area does not sync with the real workspace, so it only duplicated storage).

No personal files, uploaded wallpapers, notification history, or account information are included in this package.

## Install / 安装用法

There is no installer. You hand this repository to your Muse and it builds the Space for you:

1. Send your Muse this repository link.
2. Say:

   > Build me the Muse OS desktop exactly per this repo's BUILD.md. Use the wallpapers and icons in `assets/`. Verify item by item against the acceptance checklist. Do not improvise.

   中文：按这个仓库的 BUILD.md 给我建 Muse OS 大肥鱼桌面，壁纸和图标用 assets 里的，逐项验收，不要自由发挥。

3. Muse builds a full-stack Space (with storage and server actions) following the spec: layout, UI values, motion specs, data sources, and safety rules are all pinned in `BUILD.md`.
4. Walk the acceptance checklist at the end of `BUILD.md` together — desktop, wallpapers, windows/Genie, files, terminal/editor, system, crypto, notifications, search fields/dialogs/scrollbars. Anything off, have Muse fix that layer only.
5. Make it yours: swap wallpapers, pick spare icons, choose your coins and notification categories.

Notes:
- Building consumes Muse quota (the original author reports roughly 20 minutes and 5–10% of a weekly allowance for a full build; this edition has more surface, so budget accordingly).
- Exact pixel identity is not guaranteed — every Muse builds slightly differently. The pinned spec, bundled assets, and acceptance checklist keep the result recognizably the same desktop.
- Owner-only: the desktop, files, and settings are visible only to the Space owner.

## Make it yours (DIY) / 自己 DIY 改用途

This desktop is a starting point, not a fixed product. It is deliberately flexible: keep the parts you use, drop the rest, and reshape it around your own habits with your Muse. Nothing here is locked — layout, apps, data sources, and purpose are all yours to change. / 这套桌面是起点不是成品模板，灵活方便：留用得上的、删用不上的，按自己想法跟 Muse 一起改用途，布局、应用、数据源、定位都不锁死。

### Easy swaps / 随手换
- **Wallpapers** — upload your own (unlimited, drag in, adjust display range); the two bundled ones are just defaults.
- **Icons** — six spare icons are bundled (notifications / crypto / weather / notes / music / photos); swap any app icon, or generate your own character set from the reference sheet and keep one color per app.
- **Coins** — pick up to 6 from 18 presets (incl. MON) or type any symbol; change the menu-bar capsule coin, refresh cadence, and price-move thresholds.
- **Notification categories** — toggle the four built-in ones, or retarget them: your exchanges, your tracked accounts, your keywords, your system thresholds.
- **Layout** — icon columns, sticky-note tilt, status card contents, Dock apps, menu-bar items: move, resize, hide, or remove. If a widget earns no space, delete it (this edition removed its own weather widget and aggregated launcher that way).

### Connect your other Muse Spaces / 和自己的 Muse 空间打通
The desktop can become the front door to everything else you have built — optionally, and only with real wiring, never fake icons:
- **Aggregated launcher card (optional)** — a sticky-note "My Spaces" card listing your other Spaces with their real icons; one click goes straight there. Draggable, micro-tilted, hideable, searchable from the launcher. (Not in the default build; add it if you want it — see `BUILD.md` §12.)
- **Declared actions** — if another Space publishes actions (read its records, refresh it, dispatch work to it), the desktop can call them: show its latest numbers on a card, trigger its refresh, or send it a task from the desktop and report back. Only wire what the other Space actually exposes; if it exposes nothing, a plain entry link is the honest maximum.
- **Shared notifications** — route another Space's results (a finished report, a price alert, a quota reset) into this desktop's notification center instead of checking each Space by hand.
- **Files in, files out** — keep the cabinet as the one place you drop things; export ZIPs to hand to other Spaces or chats, and import what they produce. Remember the virtual area does not sync with the real workspace (see limitation below), so moving files is an explicit copy, by design.

### Closed loops / 闭环用法
- **Files loop** — drag in → preview → organize by category → trash/restore safety net → ZIP backup out. Nothing disappears silently.
- **Crypto loop** — capsule glance → expand card → pick coins → price-move notifications watch the same coins → click through to the source. One coin list drives both the card and the alerts.
- **Notification loop** — sources checked on a 5/15-minute cadence while open → banner → history panel → click to original → mark read / clear. Empty state shows each source's last check, so "no news" is distinguishable from "broken".
- **System loop** — gauges show real usage → thresholds feed the system notification category → you see the warning where you already look.
- **Dispatch loop (with other Spaces)** — spot something on the desktop → send the task to the right Space or chat → result lands back as a notification or a file in the cabinet.

### Extension ideas / 扩展思路
Ask your Muse to add any of these as real, closed-loop features (no empty shells):
- **To-do / reminders card** — sticky-note checklist with due times feeding the notification center.
- **Hotspot / news card** — your topics, your sources, refreshed on your schedule, click through to originals.
- **Asset / portfolio card** — balances and watchlists you choose to track (read-only; never wire trading or keys into a desktop widget).
- **Quota & expiry tracker** — AI credits, free tiers, subscriptions, and deadlines counting down in one place.
- **Weather, calendar, music, photos** — the spare icons are already bundled; each can become a small live card.
- **Your own purpose entirely** — a study desk, a trading watch desk, a content-ops desk, a family noticeboard. Rename the apps, swap the data, keep the window/motion system.

Rule of thumb for every DIY change: real data, labelled source and time, every button closed-loop, performance first (glass stays small-area), and delete anything that turns into clutter. / DIY 铁律：数据真实标来源时间、按钮全闭环、性能优先、没用的删掉不堆。

## Safety boundaries / 安全边界

- **Not a real OS.** No SSH, no real shell, no arbitrary program execution. Terminal input is parsed into pre-implemented safe operations on the virtual file area only.
- **Writes stay in the Space.** Uploaded files are data, never executed. Uploads are validated for quota, size, and blocklist.
- **Read-only public data.** Crypto prices, exchange announcements, and AI-intel posts come from public endpoints — no API keys, no card binding, no trading, no account login.
- **Your data stays yours.** Personal files, uploaded wallpapers, notification history, and settings live only in your Space; they are not part of this package and are not sent anywhere else.
- **No fake numbers.** System figures, prices, and notifications are measured or fetched live, labelled with source and time; failures are shown as failures.

## The one big limitation / 不互通说明

The virtual file area **does not sync** with the Muse cloud computer's real workspace:

- Images/videos Muse generates for you in chat do **not** appear in the file cabinet automatically.
- Files you upload into the cabinet are **not** directly usable from chat.
- Putting generated media in means copying it — double storage. This edition deliberately has no "Muse generated" category for that reason.
- Deleting the Space deletes its files. Keep important files backed up (ZIP export) and never store the only copy here. Do not upload ID documents, bank credentials, or passwords.

虚拟文件区与云电脑真实工作区不互通，重要文件别只放这里，定期 ZIP 备份。

## Acceptance / 验收

`BUILD.md` ends with a 9-item acceptance checklist. In short, before calling it done, click through everything:

1. Desktop: sticky tilt, full date line, menu bar does not flicker, Dock springs.
2. Wallpapers: two defaults, original/2K-compression rule, drag-to-change, range adjustment, delete cleanup, no blank thumbnails, unlimited count.
3. Windows: drag, Genie minimize smooth with no jagged edges, reverse restore, close fade.
4. Files: upload / preview / rename / move / copy / delete / restore / permanent delete / ZIP / search / sort; card menus never clipped.
5. Terminal whitelist really executes; editor saves without duplicates.
6. System: ring gauges with real data, trend from real samples, memory-by-available.
7. Crypto: capsule live price, expand/collapse, coin picker incl. MON without wobble, names never truncated.
8. Notifications: four toggles, banners, history, amber titles, no ugly icon blocks, 5/15-minute cadence, source status shown.
9. Every search field single-border, dialogs unified, thin rounded scrollbars, no fake buttons, no empty shells.

## Repository layout / 仓库结构

```
README.md            this file
BUILD.md             the pinned build spec for Muse (layout, UI values, motion, data, acceptance)
LICENSE              MIT (original project fuzionix/muse-os, credited)
assets/
  wallpapers/        2 bundled wallpapers (forever-gone, dafeiyu-thinking)
  icons/             12 finished macaron icons + character reference sheet
  README.md          asset copyright notes
docs/
  preview-desktop.png
  demo.mp4           real screen recording / 实机录屏
```

## License / 许可证与图片版权

Code and spec: **MIT**, see [`LICENSE`](LICENSE). The original project [fuzionix/muse-os](https://github.com/fuzionix/muse-os) is also MIT and is credited there and above; keep the copyright notice when you redistribute.

Images under `assets/` (wallpapers, icons, reference sheet) are **not** covered by the MIT license — copyright belongs to their respective creators; see [`assets/README.md`](assets/README.md). Confirm rights before commercial use, or swap in your own artwork.

代码与规格 MIT；assets 图片不随 MIT 授权，商用前自行确认版权。
