# Lingua

<img src="promo/logo/lingua-icon-128.png" width="72" alt="Lingua logo">

**English** · [简体中文](README.zh-CN.md)

![Lingua — 把 Discord 变成翻译工作台](promo/lingua-banner.png)

AI translation for Discord, packaged as a single BetterDiscord plugin — with
a usage log instead of a fake invoice.

Lingua translates other people's messages in place, translates what you type
before it reaches the composer, keeps a machine-translation mode that never
touches an AI API, and records how many requests and tokens were actually
used. It does not price anything.

> **AI can be wrong.** Every AI surface in the plugin says so, and this README
> says so too. Check anything that matters.

---

## What it does

**Translate what you read.** Hover a message and use the translate control in
its toolbar, or right-click a message and pick **Translate message**. The
message body is replaced by the translation; a **Cancel** link inside the text,
the toolbar control, or **Show original** in the menu puts it back.

**Choose a style, not a language.** Translation targets describe *how* to
translate — literal, plain-spoken, or your own custom instruction. The
destination language always comes from your target-language setting, injected
as `{{targetLang}}`, so changing the setting changes every style at once.

**Translate what you write.** The bar above the composer takes your own text,
translates it, and writes the result into Discord's message box. It never
sends on your behalf.

**Machine mode.** Flip the `Machine` switch in the bar and every translation —
yours and other people's — goes through a free machine engine instead of an AI
model. Back-translation ("what this looks like through a machine translator")
is always machine, in both modes.

**A usage log, not a bill.** Requests, input tokens, output tokens, broken down
by vendor, model and activity, with a trend chart and JSON export. No money is
computed anywhere: a rate table is not an invoice and it broke the moment two
vendors billed in different currencies.

**Self-check.** Every surface is a DOM injection that fails silently by design,
so there is a page that reports which ones are actually attached right now.

---

## Install

1. Install [BetterDiscord](https://betterdiscord.app/) if you have not.
2. Download `Lingua.plugin.js` from the releases page.
3. Drop it into your BetterDiscord plugins folder:
   - Windows: `%APPDATA%\BetterDiscord\plugins`
   - macOS: `~/Library/Application Support/BetterDiscord/plugins`
   - Linux: `~/.config/BetterDiscord/plugins`
4. Reload Discord with `Ctrl+R`, then enable **Lingua** in Settings → Plugins.

Building from source also installs it: `node build.mjs --install`.

**Shortcuts:** `Ctrl+Shift+L` opens the console, `Ctrl+Shift+K` opens the
assistant panel.

---

## First run

1. Open the console with `Ctrl+Shift+L`.
2. **Providers & models** → **Add provider**, pick your vendor, paste a key,
   press **Test connection** (this also registers the model ids it finds).
3. Choose a default model in **Preferences**.
4. Your interface language is detected once and frozen; the translation target
   is set to the same language once, then left alone.

---

## Machine translation engines

All free. None is unlimited — that is what "free" means here:

| Engine | Limits |
|---|---|
| [MyMemory](https://mymemory.translated.net/doc/usagelimits.php) | ~5,000 characters/day anonymously, **50,000/day with a contact email** |
| LibreTranslate | public instances rate-limit or require a key; **self-hosted is unlimited** |
| Google free endpoint | no published quota, IP rate-limited, unreachable on some networks |

When one engine fails or runs out of quota, the next free engine is tried
automatically. Long text is split at sentence boundaries first, because these
engines cap request size (MyMemory truncates at 500 characters).

Self-hosting LibreTranslate is the only setup that is both unlimited and
private:

```bash
docker run -ti --rm -p 5000:5000 libretranslate/libretranslate
```

Then select LibreTranslate and point the endpoint at `http://localhost:5000`.

---

## Privacy

- **Machine translation is not local.** Text translated that way is sent to
  the selected engine. Only a self-hosted LibreTranslate keeps it on your
  network.
- **Channel context is off by default.** Turning it on copies the recent
  messages of the open channel — including other people's — into each request,
  and asks for confirmation once before enabling.
- **Only messages Discord has already loaded** can be read; older history does
  not exist locally.
- **API keys are stored in plain text** in BetterDiscord's plugin data. There
  is no OS keychain available to plugins. Use a dedicated key with a spending
  limit.
- **The usage log stores no message text.**

---

## Known limits

Stated in the app too (**Known limits** page), because a limitation nobody
reads is a bug report waiting to happen.

- Usage counts are only as good as what the vendor reports; a gateway that
  hides usage gets a locally estimated count, marked with `≈`.
- Machine translation counts are not part of the usage log — those engines are
  free and are not AI calls.
- Text driven through an AI provider's streaming path can lose its usage
  report on some gateways; the request is then recorded as estimated.
- Context windows come from the built-in registry. An unregistered model
  reports 0 until you fill it in.
- Message translation edits the DOM; Discord re-rendering a row restores the
  original text. That is a safe fallback, not data loss.
- The translation bar, hover control and menu entries are DOM injections and
  can break when Discord updates. The self-check page shows which are alive.
- Client modifications sit in a grey area of Discord's Terms of Service. Use
  at your own risk.
- **10 interface languages ship**: English, 简体中文, 繁體中文, 日本語, 한국어,
  Русский, Español, Français, Deutsch, Português (BR).

---

## Build

```bash
node build.mjs              # bundle src/ -> dist/Lingua.plugin.js
node build.mjs --install    # bundle, syntax-check, copy into BetterDiscord
node test-smoke.mjs         # evaluate the bundle in Node, catch load-time errors
node test-logic.mjs         # 47 assertions: ledger, targets, MT mapping, locale
```

No dependencies. The build is a deterministic concatenation of `src/*.js`
(sort order matters) wrapped in one module scope.

### Layout

```
src/
  00-util.js          helpers, formatting, token estimation
  05-constants.js     provider presets, languages, built-in targets
  05-i18n.js          locale machinery + English base dictionary
  06-locale-*.js      translation dictionaries
  10-models.js        model registry (context / max output / reasoning)
  15-store.js         persistence, settings, model + target resolution
  20-transport.js     dual-carrier HTTP, SSE, per-vendor usage parsing
  25-ledger.js        usage ledger (requests and tokens, no money)
  30-api.js           completions and model discovery
  32-mt.js            machine translation engines + fallback chain
  36-context.js       Discord channel context reader
  40-css.js           stylesheet
  45-ui-kit.js        React primitives
  46-ui-dialog.js     own confirm dialog and toasts
  50-ui-shell.js      console overlay, nav, entry points
  55-ui-cost.js       usage page
  60-ui-providers.js  providers & models page
  65-ui-targets.js    translation targets page
  70-ui-prefs.js      preferences page
  75-ui-limits.js     known limits page
  78-ui-health.js     self-check page
  80-ui-chat.js       assistant panel
  85-ui-translate.js  in-channel translation bar
  90-patches.js       message hooks, in-place translation, context menu
  99-main.js          plugin entry
```

---

## Adding a language

Add `src/06-locale-xx.js`:

```js
registerLocale("xx", { "app.name": "Lingua", /* … */ });
```

`test-logic.mjs` fails if a locale is missing a key, has an extra key, or if
the source calls `t("…")` with a key English does not define.

---

## License

MIT. Not affiliated with Discord or BetterDiscord.
