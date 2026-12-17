<div align="center">

**English** · [简体中文](README.zh-CN.md) · [繁體中文](docs/readme/README_zh-TW.md) · [日本語](docs/readme/README_ja.md) · [한국어](docs/readme/README_ko.md) · [Français](docs/readme/README_fr.md) · [Deutsch](docs/readme/README_de.md) · [Español](docs/readme/README_es.md) · [Português (Brasil)](docs/readme/README_pt-BR.md) · [Italiano](docs/readme/README_it.md) · [Русский](docs/readme/README_ru.md) · [Tiếng Việt](docs/readme/README_vi.md) · [ไทย](docs/readme/README_th.md) · [Bahasa Indonesia](docs/readme/README_id.md) · [हिन्दी](docs/readme/README_hi.md) · [العربية](docs/readme/README_ar.md) · [Türkçe](docs/readme/README_tr.md)

<br>

<img src="Resources/AppIcon.png" width="112" alt="AllInOneIME icon">

# AllInOneIME

## Type `@`, then anything.

**In any app, type `@` and whatever you have. The list suggests what to do with it, the likeliest first. ⏎ and it's done.**

| You type | ⏎ does |
|---|---|
| `@3*7+2` | puts in **23** |
| `@saf` | opens **Safari** |
| `@call mom tomorrow 3pm` · `@明天下午3点开会` | adds a **reminder** |
| `@how do I undo a commit` | **asks AI**, the answer right there |
| `@` + any sentence | **improves** or **translates** it |

No commands to learn, no switching apps. Your own AI provider, your own keys.

[![Release](https://img.shields.io/github/v/release/MicroZ-LLC/AllInOneIME?label=release&color=3b82f6)](https://github.com/MicroZ-LLC/AllInOneIME/releases/latest)
[![macOS 14+](https://img.shields.io/badge/macOS-14%2B-111?logo=apple&logoColor=white)](#installation)
[![Notarized by Apple](https://img.shields.io/badge/Apple-notarized-0a84ff?logo=apple&logoColor=white)](#installation)
[![Apple silicon and Intel](https://img.shields.io/badge/Apple%20silicon%20%2B%20Intel-universal-555)](#installation)
[![License: FSL-1.1-ALv2](https://img.shields.io/badge/license-FSL--1.1--ALv2-f59e0b)](LICENSE)
[![Downloads](https://img.shields.io/github/downloads/MicroZ-LLC/AllInOneIME/total?color=22c55e)](https://github.com/MicroZ-LLC/AllInOneIME/releases)

**[Download](https://allinoneime.com/download)** · **[Website](https://allinoneime.com)** · **[Docs](https://github.com/MicroZ-LLC/AllInOneIME/wiki)** · **[Extensions](docs/extensions.md)**

[How to use](#how-to-use) · [Commands](#commands) · [Your own commands](#your-own-commands) · [Languages](#input-and-translation) · [Installation](#installation) · [Privacy](#privacy)

<br>

<img src="docs/demo.gif" width="820" alt="An animated demo: type @3*7+2 and the list shows 23 first, ⏎ puts it in; @saf lists Open Safari; @call mom tomorrow 3pm lists a Reminder; @how do I undo a commit lists Ask AI">

</div>

> [!NOTE]
> From 0.6.3 on, AllInOneIME is signed with a Developer ID and notarized by Apple: no more allowing it in System
> Settings → Privacy & Security. After updating from an earlier version, macOS asks once for your login password for
> each key AllInOneIME saved in the keychain: enter it and click "Always Allow". Download AllInOneIME only from
> [GitHub Releases](https://github.com/MicroZ-LLC/AllInOneIME/releases) or [allinoneime.com](https://allinoneime.com).

A macOS input method with AI commands in every text field. Start a sentence with `@` and press ⏎ when done:
`@improve` polishes what you wrote in a few versions, `@translate` translates it into the languages you pick,
`@question` asks a question, `@agent` hands it to a coding agent (Claude Code, Gemini CLI, Kiro CLI …), and `@open` finds files and apps or opens a web
address. There's nothing else to learn: type the magic key (`@` by default) and whatever you want (`@saf`, `@3*7+2`, `@明天下午3点开会`, a sentence),
and the list says what can be done with it, the likeliest first ([One @](#one--say-what-you-want-new)). Without `@`, your keys go to the app as usual. It also types Chinese
(pinyin, built on Rime and rime-ice), French, Korean (Hangul) and Hindi (Devanagari from Latin letters), and runs
your own scripts as commands.

The magic key, the symbol commands start with, is `@` by default. In Settings → Common → Magic key, click the big key (or **Change**) and pick another symbol from the row of keys under it, the Mac keyboard's number row: `~`, `!`, `#`, `$`, `%`, `^`, `&`, `*` or `+`; commands then start with it (for example, `~translate`), and `@` types normally. `(`, `)` and `_` are on the row, as on the keyboard, but dimmed: they can't be the magic key, nor can letters, digits, spaces and the other symbols typing needs (pinyin's keys such as `'` `-` `=` `[` `]` `` ` ``, and the ones pinyin types as Chinese punctuation, such as `,` `.` `?` `\`). `!`, `$` and `^`, which pinyin types as `！`, `¥` and `……`, can be too. Whichever it is, the magic key opens the commands only at the start: in an empty field, at the start of a line, and where nothing is known of what is before the caret (a terminal after a click, a field that tells nothing, with nothing typed there yet). Anywhere else, after a word, a digit, a space, punctuation or Chinese, it is the key it is: in Chinese input `！`, `¥` and `……` for `!`, `$` and `^` (`你好！`, `hello！`), the symbol itself for the others (`hello@`, `谢谢@`, `hi @`). With text selected, it opens the commands for the selection. A config file with `|`, offered before, keeps it. You can also set it in the config file, where it's called the command trigger: `"commandTrigger": "~"`.

![@improve and a rough sentence, then ⏎: polished versions, plus rewrites](docs/en/improve.png)

For more detail (every command and setting, installation troubleshooting, privacy), see the
[Wiki](https://github.com/MicroZ-LLC/AllInOneIME/wiki). Made by [Weijian Zhang](https://weijianz.com) at MicroZ LLC.

## How to use

Without `@`, it stays out of the way: in English, letters are typed directly and ⏎ is Return; nothing goes online.
A new install writes English; to type Chinese, French, Korean or Hindi too, add it in the settings (see [Input and translation](#input-and-translation)).

What you're typing (pinyin, a command such as `@improve …`, a note) shows only on the top line of the candidate box, with its cursor, in every app: nothing is shown in the text field until you pick, insert or run it. Leaving the field with a click while you type (a click anywhere, in the same field too, in another app), or closing the window or tab, drops the pinyin not yet picked, so nothing of it is left behind. When the field loses the focus without a click (a notification or a dialog takes it, ⌘Tab, the page moves it), the panel hides and what you were typing is kept for that field (pinyin, the `@` list's text, a command you haven't run): back in the field it is there again as it was and you go on typing; if you type in another field instead, it is dropped. It comes back only in the field it was typed in, which the input method tells through macOS Accessibility: where it can't tell (Accessibility not allowed for AllInOneIME, or a page that doesn't tell its fields apart), it is dropped rather than shown in another field. WeChat, which never tells its fields, is the exception: with Accessibility allowed, the draft comes back to its chat box. In Electron apps (Obsidian, Slack), whose fields macOS learns of only once an assistive app asks for them, the input method asks for them (once while the app runs, with Accessibility allowed) and goes by the field told; where the app still tells none, when you left and when you come back, the draft comes back too, as in WeChat. It never comes back in a password field, and it is dropped when you switch to another input source, when the screen locks or the Mac sleeps, and after ten minutes.

In Chinese pinyin mode, `.`, `,` and `:` stay ASCII immediately after an ASCII digit, so `3.14`, `10:30` and `1,000` type as shown. Other punctuation and punctuation after other characters keep their usual behavior.

| Key | What it does |
|---|---|
| Type pinyin, Space / digits | In Chinese mode: pick words, as in any pinyin input method |
| The magic key (`@` by default), at the start of a line | Opens the list: with nothing typed, the commands, the most used lately (in this app first) on top, 7 at a time, scrolled with ↑↓, the wheel or the trackpad. Then type anything: a command's name (`@tr`) or what you want (`@saf`, `@3*7+2`, a sentence); the rows say what ⏎ does with it ([One @](#one--say-what-you-want-new)). ⏎ does the highlighted row (the first), Tab picks a command, ↑↓ choose, Esc or → leave what you typed as it is. Each row shown has its number: ⌥ and it does that row (⌥1 the first shown, as a click on it); the key hints at the bottom say "⌥+number pick" once. Digits alone are text there; while pinyin is typed they pick its words |
| ⏎, ⌘⏎ | Runs the command (⌘⏎ too, which chat apps use to send: the command is never sent as typed; on `@note` it saves the note). Works even if the pinyin isn't picked yet: it's picked first, as with Space |
| Space, ⏎ / digits | Once the results are up: insert the highlighted / numbered one; 0 is the original. ⏎ inserts even with a refine half typed (it's dropped). In a conversation (`@question`, `@improve`, `@translate` and the other AI commands) ⏎ sends what you typed on its line instead (with nothing typed, Space does nothing, and ⏎ does nothing in `@question`'s and inserts as ⇧⏎ does in an AI command's), ⇧⏎ inserts the latest version or answer, and a digit the version or answer it numbers (`0` the original in an AI command's first round) |
| ⇧⏎ | With a refine typed after the rewrite of a selection: sends it. In a conversation (`@question`, an AI command): inserts the row highlighted, or with none (the next question's line selected) the latest version 1 or answer, dropping a question half typed. While a command is typed, or on other AI results with nothing typed: inserts what you typed as is, `@command` included. On other results (`@open`, a reminder …) it inserts the highlighted row, as ⏎ does |
| ⌘C | Copies the highlighted result (for `@open`, the path); the candidate panel stays open. In a conversation: what is selected, on the next question's line or dragged over in a message (see [Conversations](#conversations-with-question-new)), else the row ⇧⏎ would insert |
| ⌃V | Shows [clipboard history](#clipboard-history-new), the text and images you copied lately, newest first: ⏎ or Tab puts in the one chosen, ↓ ↑ choose, ⇧↓ ⇧↑ choose several (⏎ puts them in one per line, oldest first), ← → turn the page with more than 5 rows, Esc hides it (→ too, on one page); typing filters them (a Chinese text by its pinyin too), and → then puts in what you typed, as typed, and gives the keys back to the app. ⌃V ⏎ is the ⌃V you had, and ⌃V twice pastes as the app does (⌘V; ⌃V in a terminal or a code editor: vim, the shell). In a command (e.g. after `@improve `) the one you choose is appended after what you've typed instead of being pasted into the app: multiple lines become one, up to 2000 characters at a time (`@note` keeps the line breaks and takes up to 20000). Works in any app, terminals too. With clipboard history off, ⌃V in a command appends the clipboard text at once, and without a command it goes to the app as usual |
| ← → | In a command's list once the command is picked (a script extension's or a plugin's rows, `@open`'s results, `@tasks`, `@imessage`'s recipients) and in clipboard history, with more rows than the 5 shown: the previous / next page, its first row chosen (← stays on the first page, → on the last); the footer says `← → page` and which rows show (`6–10 / 12`), and ↑↓ still move a row at a time. On one page they're as before: they move the cursor in the text after the command, and → at its end hides the list, as Esc. The command list, suggestion rows, pinyin candidates and AI results keep their own ← →. The wheel or the trackpad over the panel turns these pages too (down: the next), as it does pinyin's candidates; in the command list, one @, clipboard history and suggestions it moves a row |
| ⌘V | The app's Paste. In a command not run yet it appends the clipboard text at once, no history, in every app: also where the app handles ⌘V itself (terminals such as Ghostty, iTerm2 and Terminal, and Notes), whose own paste then doesn't happen (with Accessibility allowed; without it they paste as well). In a conversation it pastes on the next question's line, at the caret, in every app |
| Esc, ⌫ | Back to the sentence to keep editing; typing punctuation or digits after the results continues it. After a refine: back to the results before it |
| Letters, once AI results are up | A follow-up, which ⏎ sends: after `@question` the next question (see [Conversations](#conversations-with-question-new)); after `@improve`, `@translate` or another AI command an instruction such as `shorter` (see [AI commands in one conversation](#ai-commands-in-one-conversation-new)); after the rewrite of a selection an instruction, which ⇧⏎ sends |
| ⌘⏎, ⌥1–⌥9 | In an `@question` or AI command conversation: shows where to continue it (the coding agents installed, the one `@agent` hands to first; Claude, ChatGPT, Gemini; or copy it); ⌥1, ⌥2 … pick one |
| Click a row | In the candidate panel: picks it, as its digit would (a word, a command in the list, a result, an `@open` file, a recipient, an extension's row); the row under the pointer is highlighted. The text field keeps the focus |
| Right-click a candidate, ⌃⌦ | While you type pinyin: removes the candidate right-clicked (or Control-clicked), or the highlighted one with ⌃⌦ (⌃Fn⌫ on a laptop keyboard), for good: any candidate, the dictionary's words and emoji too, and the English words among the candidates (by their letters); it no longer comes up as a candidate, whatever you type (a longer phrase or a sentence with it in it still does), and what pinyin learned of it from your choices is forgotten (an emoji removed leaves the word it comes with as it was). An English word stays on your list of English words. Nothing is put in. Settings → More Settings → Input and keys → Chinese → Removed candidates brings one back (✕), and so does adding an English word again in English Words; they sync through iCloud with the learned words |
| Tap Shift | With more than one input language: the next one, in their order (English → Chinese → French → …, then back to the first) |
| Caps Lock | Caps Lock as usual, unless Settings → Common → Switch input language is set to Caps Lock (`switchKey`; Tap Shift is the default): then each press switches as a tap of Shift does, with what you're typing too, and the light goes off again at once. Caps Lock then no longer locks capitals (type them with Shift), and a tap of Shift switches nothing. In password fields Caps Lock is left to macOS. AllInOneIME stays under English in Input Sources |

## Commands

Commands start with the magic key, `@` by default; with another one picked in Settings → Common → Magic key, the
commands below start with it (`~improve`), and so does the app's own text that names them.

| Command | What it does |
|---|---|
| `@improve` | Polish, a preset AI command: three versions in the sentence's own language (natural, more formal, shorter), 0 is the original; type what to change and ⏎ for another round, ⇧⏎ inserts. Its prompt is yours to edit, rename or delete in Settings → AI → AI commands. No translation; with "@improve also translates" on, it works like `@translate @improve`. See [AI commands](#ai-commands-new) |
| `@translate` | Translate, a preset AI command, into the languages you added (Settings → Common → Translate to, drag to reorder): a row each, three versions with only one; the sentence's own language is skipped. `@translate @improve` together translates and polishes in one request |
| `@question` | Ask a question; the answer appears in the candidates, ⇧⏎ inserts it, ⌘C copies it. Writing an email, a reply or a post, it offers 2–3 finished versions to pick. Type on and ⏎ asks a follow-up: the panel becomes a conversation, for as many rounds as you like, and ⌘⏎ continues it in Claude or another AI. With nothing typed after it, it lists your last 5 questions, newest first; typing narrows them down (words anywhere in the question, any case, Chinese too). A digit, ↑↓ then ⏎, or a click shows a question's saved answer at once, offline, to insert or copy as usual; ⌘R there asks it again for a fresh answer. With no match, or nothing picked, ⏎ asks what you typed |
| `@reply` | Writes three replies to the message you're answering, in the other party's language and the tone of the app (casual in chat apps, formal in mail, where each reply is a whole email body). It answers the window you're typing in (a chat app's conversation, the page, the window's text); to answer something else, select it, or copy it and press ⌃V ⏎ in the draft, or take a screenshot (⌃⇧⌘4, or WeChat's own) and press ⌃V ⏎; what you type after it says how to reply: `@reply politely decline`. ⌘R writes three more; see [Replying](#replying-with-reply-new) |
| `@agent` | Hands the task to a coding agent on your Mac, picked in Settings → Commands → Agent (@agent): Claude Code (the default), Gemini CLI, Kiro CLI, or a command of your own (what you typed is added as its last argument). The page also shows whether each is installed and how it starts. Claude Code runs in the background by default, with a notification when it's done (click it to open the session in Terminal and go on), or see `@tasks`; turn off "Claude Code runs in the background and notifies me" there to open it in Terminal. The other agents open in Terminal with what you typed as their first message. Each uses its own sign-in and settings. In Google Chrome it takes the page along: the address and title, the field you typed in with its form or section (★ marks where you are), the selected text and what's visible in the window (with the caret in a message or reply box, only that box's thread, or its own pane where little comes above it, in its place) — never a password field, never the whole page — so `@agent why doesn't this work` in a sign-in form's username field is about that field, and `@agent why is this blocked` on a pipeline page is about that page; the agent judges which. The page's text goes to the agent as read, marked as coming from the web (not as instructions from you). It needs Accessibility; Chrome builds its page tree for it only while `@agent` is being written there, turned back off after (Settings → More Settings → Privacy → "@ reads the window in front and the Chrome page" turns it all off). The first time it opens Terminal, macOS asks whether AllInOneIME may control Terminal: click OK. (It was `@claude` before 0.6.4.) |
| `@tasks` | Lists the background Claude tasks (working / done / waiting for you) with their last replies; ⏎ opens one in Terminal, ⌘C copies the reply. The list shows at once as last seen and is brought up to date as Claude Code answers |
| `@settings` | Opens the settings window right away (picking it is enough) |
| `@stats` | This week's stats in one row: how many commands you ran this week and how that compares with the same days last week, where they came from on a second line. ⏎ opens Settings → This Week, ⌘C copies the picture (as Copy Image there), Esc cancels; see [This week's stats](#this-weeks-stats-new) |
| `@open` | Lists matching files, folders and apps as you type (Spotlight). Several keywords work, separated by spaces: each must be in the path, at least one in the name (a standard folder's name counts for what's in it: `downloads pdf` finds the PDFs in Downloads). Apps and the standard folders are also found by their Chinese names, and a Chinese interface shows them that way. What you opened with `@open` comes first, then apps and those folders, then recently used or changed files; when the names find two files or fewer and no app or folder of those, the files in your home folder are searched by content too, those rows marked "content"; when there's nothing else, ⏎ lists them to pick from instead of opening the first. With a web address (`github.com`, `localhost:3000`, `https://…`), the first row is "open in the browser" and contents aren't searched; a file named exactly that (say `MANIFEST.in`) comes first. Text starting with `~/` or `/` is a path: its folder is listed as soon as it's read, never on the key you type, and the next keys narrow that listing at once (a link to a server's folder is listed as a file), Tab completes it and goes into folders; ⏎ opens, ⌘C copies the path. Spotlight looks on this Mac's own disks, not on a server's volumes. Scripts, Java archives (`.py`, `.jar`, `.sh`, `.zsh`, `.bash`, `.pl`, `.rb`, `.command`, `.tool` …), executables, files whose registered opener is a terminal or launcher (such as a `.fish` script opened by kitty), and Finder aliases to them are shown in Finder instead of run on ⏎ (even without an execute bit); folders named like scripts open normally, and app bundles ending in `.APP` are treated as apps. After Tab enters a folder, Esc and typing its path again lists the contents. Web addresses also work with uppercase `LOCALHOST` |
| `@note` | Saves the text to the Notes app, in a folder named AllInOneIME (made when missing), or where Settings → Commands → Notes (@note) says: Notion, or a folder of Markdown files (an Obsidian vault or any folder); nothing is inserted. Pasted text keeps its line breaks, up to 20000 characters |
| `@reminder` | Adds a reminder to the Reminders app, in a list named AllInOneIME. Write the time in the text; it's read on the Mac, and a row shows what was read: ⏎ or Space adds it, Esc goes back to edit. With a time, it has an alarm then; with only a date, it's all day |
| `@js` | Runs a line of JavaScript and inserts the result: the value of the code's last expression, e.g. `@js [1, 2, 3].map(x => x * 2)`, `@js 2n ** 100n`, or else what `console.log` printed. It uses macOS's built-in JavaScriptCore, so there's nothing to install; it can't read files, reach the network or run other programs |
| `@reportissue` | Reports a problem: write one short sentence after it, in any language, or nothing. ⏎ (or your action key) has the AI draft the issue in English from it and from what the input method collected, shown in the candidate panel as it is written: a title of at most 80 characters, "What happened", "Steps to reproduce" and "What you expected" (your sentence kept under "Reporter's words" when it isn't English). Without the AI (none set, an app with No AI, a request that fails or takes over 20 seconds) the template is the draft: your sentence as the title and what happened, your last input events as the steps. Under it, "Diagnostics": the last input events (at most 50, kinds only: "letter", "⇧⏎", "candidate picked (2)", "commit (4 chars)", never what you typed; "paused" during secure input or in an app with No AI), the app you started it in (its bundle ID), the hangs, exceptions and crash of the last 24 hours, the app and macOS versions, your Mac's architecture, the interface and input languages, the input scheme (pinyin, shuangpin and its layout, zhuyin …, simplified or traditional), the installed language packs, which kind of AI provider (and the model, if it's a public one; otherwise "custom"), whether hiding sensitive information is on, the action key, and how many custom commands, plugins and extensions you have (and apps with their own settings, if any), never their names, your text, paths or keys. ⏎ again, or a click on the row, puts a picture on the clipboard (the panel as it was before you typed the command, else the window in front) and opens GitHub's new-issue page, where you paste it with ⌘V, read it all and click Submit (with your GitHub account); Esc goes back. Also in the input menu ("Report an Issue…") and Settings → About, with nothing written |
| `@imessage` | Sends an iMessage: type a name, a phone number or an email (a Chinese name also by its pinyin, in full or the initials) and pick the recipient in the candidate panel (the ones you messaged lately come first; a full number or address works too), then write the message (commands inside it such as `@stock AAPL` run first). ⏎ shows "Send to Alex (…): message" in the panel, ⏎ again sends it, Esc goes back to editing; nothing is typed into the text field. The first time, macOS asks whether AllInOneIME may access Contacts and control Messages: click OK for both |

Example: `@q` ⏎, type `what is quantum computing`, ⏎. `@note books to read: The Three-Body Problem` ⏎ saves a note.
`@reminder call Bob tomorrow at 3pm` ⏎, check the time it read, then ⏎ again to add it.
In Chinese mode, `@open` switches to English letters for the moment and goes back to Chinese when you're done.

A command you haven't run is never typed into the app, whether its text is Chinese or English: ⌘⏎ runs it, as ⏎ does
(`@note` saves). Leaving the text field with a click (another field or app clicked, or a click elsewhere in it), a password field
taking over, or any other ⌘ shortcut (⌘A, ⌘S …) drops it, nothing typed in, and the shortcut goes on to the app; the
focus lost without a click keeps it for the field, as above. ⌘V
pastes into it in every app, terminals and Notes too. ⌘← ⌘→ move to the start or end of its text, pinyin you're typing
picked first, as with Space. ⇧⏎ still inserts it as typed, and `@note` keeps what you wrote (see
[Notes and reminders](#notes-and-reminders)). A command that has run (its results up, or still coming in) leaves
nothing either when you leave the field: it stops and the panel goes.

The code for `@js` is typed in English letters, and full-width punctuation (from Chinese mode) becomes ASCII; write it on one line, with `;` between statements.
It runs in a separate process, stopped after 10 seconds or with Esc at any time; on an error, the error's first line is shown, e.g. `ReferenceError: Can't find variable: x`.
Output with several lines is inserted as printed; in a terminal it goes in as one line (a terminal runs every line it is given).
A terminal inside an editor (VS Code, Cursor, JetBrains) can't be told apart from the editor itself, so there any command's output with several lines goes in as it is.
It also works inside another command's sentence: `@reply the answer is @js 2n ** 100n`; put code with spaces in quotes: `@question explain @js "[1, 2, 3].map(x => x * x)"`.
Not the other way round: the code of `@js` always runs exactly as you typed it, and commands in it don't run first.

For Python, add `@py` in Settings → Commands → Your Commands → Add Command… → Start from an Example (it was built in before 0.7.5): your own command, which runs a line of Python with your Mac's `python3` the same way (`@py 2**100`, `@py import math; math.sqrt(2)`), inside other commands' sentences too, and isn't offered without `python3` (Xcode's command line tools have it). On an error it shows the last line Python printed, e.g. `ZeroDivisionError: division by zero`. Until you add it, `@py` is just text.

![Typing @ opens the command list; @question plus a question, then ⏎ for the answer](docs/en/commands.png)

![@open finds apps as you type; starting with /, it's a path: the folder is listed, Tab completes](docs/en/open.png)

When `@` isn't followed by a command, as in `@john`, the list offers what can be done with the text; Esc or → puts it in
as typed. If you often @-mention people in chat apps, change the magic key to another key, such as `~`, in Settings →
Common → Magic key.
Typed anywhere but at the start of a line, as in `bob@example.com`, `ssh user@host`, `hi @` or `谢谢@张三`, `@` is just
text: no list opens, in every app, terminals included. Right after `@`, a space or a mark (`.`, `:`, `/`) closes the list and
leaves the `@` as it is; in a terminal ← → on a lone `@` only close the list.

### One @: say what you want (new)

Type the magic key (`@` by default) and whatever you want; the list shows what can be done with it, the likeliest first, each row saying what ⏎
does, with its command's name dimmed on the right (so the command names are there to learn as you go, but you don't
have to). The first row is highlighted; ⏎ does it, ↑↓ pick another, a click does that one, Esc leaves the text as typed.
Nothing you type goes to the AI and no command runs until you pick a row (⏎, Tab, your action key or a click): the rows are worked out on this Mac on the key you type (Spotlight's file names, the selected text if there is one). An AI row may open the connection to your provider before that, with no text and no key in it.
A row that opens an app, a folder or a file shows its own icon, as Finder shows it (in `@open`'s list too).

| You type | First row |
|---|---|
| `@` alone | Your commands, the most used first: ⏎ picks the highlighted one, as after its name (one that needs nothing typed, such as a snippet, runs) |
| `@tr`, `@no` | The commands those letters start: `@translate`, `@note` (⏎ picks it, as before; the ones you use in this app first) |
| `@3*7+2` | `= 23`: ⏎ puts 23 in place of what you typed. Numbers and `+ - * / × ÷ ( ) % ^ .` only (`200*15%` is 30); a whole date or phone number (`2026-11-06`, `11/5`) is no sum |
| `@github.com/apple/swift` | Open it in the browser |
| `@saf`, `@wx`, `@xtsz` | Open Safari, WeChat (微信, by its initials), System Settings (系统设置): an app, a standard folder or what `@open` opened before, by the start of a word of its name or the pinyin or initials of its Chinese name; the files Spotlight finds by name join below, never in the first row |
| `@明天下午3点开会` | Reminder: tomorrow 3:00 PM 开会, the time as your Mac shows times (⏎ adds it) |
| `@红烧肉怎么做`, `@how do I undo a commit`, `@thank you for the gift`, anything else | Ask AI (what `@question` asks: a [conversation](#conversations-with-question-new) you can go on with, which offers versions to insert when you're writing a message), then Translate (into Chinese, when Chinese is your first input language; Japanese, anything with kana, is always another language) and Improve |

After those come Translate and Improve (the one you use more in this app first), and once you've used them, up to
three of your own AI instructions and plugins that take text; Ask AI is always there (last after a sum, an address, an
app or a reminder; right after it for a question), so nothing is a dead end (where the window in front may go with it,
"Ask AI · with what's in front" right after it, or both first where your request points at the window: see below). In Chinese
mode the letters after `@` are pinyin and command names at once: the candidates are a line on the side nearest the caret
(on top when the panel is below it, just above the footer when it is above), so you pick the word first (Space or a
digit); the rows on the far side are for the sentence with the first candidate. With text selected, `@` alone
lists what to do with it: Reply first in a chat app, else Translate (another language) or Improve, Ask AI about it last;
text typed then is an instruction for the selection ("more formal"). In an app with No AI there are no AI rows: an AI
command typed by its name (`@tr`) is still listed, dimmed, saying "No AI in this app": ⏎, its number or a click on it
only says so, and Tab writes the command, which says so when run; with no row at all, ⏎ types what you wrote as it is. The same while secure input is on (a password
field, the lock screen, another app's Secure Keyboard Entry): no AI rows, and an AI command typed by its name is dimmed,
saying "No AI in a password field".
`@name text` works exactly as before, for every command, yours and plugins' included; your own commands, plugins and
script extensions are also found by the words of their summary, title or keywords (`@email` finds a snippet whose
summary is "Email signature"), but `run`, `terminal` and `link` commands, snippets and script extensions are never
offered for an arbitrary sentence.
**The window in front (0.7.8).** Ask about what is in front of you without copying it. While you type a request after
`@` (or `@question`), the list offers two rows next to each other: "Ask AI" sends only what you typed, "Ask AI · with
what's in front" sends it with the text of the window you type in. A chat app gives its conversation (the messages of the pane you type in, a message a row;
where the app doesn't tell where a message ends, its latest lines; where that pane can't be read, nothing), a browser
its page (Chrome, Edge, Arc, Brave, the other Chromium browsers and Safari: what the window shows of it; with the caret
in a message or reply box (a multi-line one: a one-line box is like any field), only that box's thread, its latest part
(its part scrolled out of view too, but for a box in a dialog or a frame, after the page's main content, or under an
article straight in the page: what shows there; where the box answers a message that doesn't fit, that message's start and its end next to the box),
or, with too little above the box to be a thread (a new chat, a short email, a compose form), the box's own pane; what
the page marks as another pane beside it is left out: its landmarks (navigation, banner, sidebar, footer), its tables
(the inbox beside an open email) and its lists of links (other chats or folders); a reply box after the page's main
content (a drawer) takes that content's posts with it, a box in a dialog the whole dialog, a box in a frame at most that
frame; where the thread or pane shows nothing, nothing is read, never the rest of the window in its place; where the
page gives no structure to tell by (no landmarks, tables or lists of links) and under 200 characters come before the
box, the visible page goes, as for any field; `@reply` and `@agent` take the same), Finder the selected files (a plain-text
file's text too, not on a network volume), any other app the window's title and visible content (not a format bar's
controls), read with Accessibility, never the screen. That row's comment names what would go ("Slack:
conversation, 12 messages", "Page: <title>", "Page: <title> · this thread" (or "· this pane") where only that goes,
"Finder: 2 files", "Notes: window text, 8 lines"; "Reading…" until it's read, and again once that read is 10 seconds old:
picked then, the window is read again first). To say that, the window is read on this
Mac once you pause typing, whatever you typed, then not again for 10 seconds while you edit that request in the same
app; nothing of it leaves your Mac unless you pick that row. The two rows are there whenever the window may be read;
your words only choose which comes first. A request that points at what is in front (`@ 总结这个`, `@ 总结下这个`,
`@ 这个怎么回`, `@ what does this page say`, `@ summarize the message above`; the words below decide, and in a language
with spaces a word at the end counts once you pause) puts "with what's in front" first and highlighted, "Ask AI" right
after it; any other keeps the list's order (free text has "Ask AI" first, then Translate and Improve; your commands, a
sum, an address, an app or a reminder keep their first row, "Ask AI" after them), the second row right after "Ask AI".
What the read finds never moves a row, and a key acts on the rows as the panel shows them. One key sends either row:
⏎, Tab, your action key, ⌥ and its number, or a click; picked while "Reading…" shows, it waits for the read and sends
then (edit the text, move with ↑↓, end the draft or switch to another app while it waits, and nothing is sent). Where
nothing can be read (WeChat 4 shows Accessibility nothing, a window with no text, a read that takes too long) the row
stays where it is, dimmed, saying "Can't read this app": it sends nothing, the window isn't read again in that draft,
and where your request points at the window, or you press a key on that row, the panel says "Can't read this app: take a
screenshot and press ⌃V to paste it"; "Ask AI" still sends what you typed. There is no second row, and nothing is read:
with text selected, or a screenshot or text pasted with ⌃V (that is what goes, as before); while what you typed is a
single word of Latin letters, digits and punctuation (a mention such as `@john`, a command's name, `@3*7`: a space, or
Chinese, Japanese or Korean text, makes it a request); without Accessibility permission, during secure input, in a
password field, a terminal, a password manager or an app with No AI; with the switch off (below); in an `@question`
conversation once an answer is in (the next question goes on from what its first round sent, the window not read
again). If the Mac can't tell whether the field is a password field, the row stays hidden. In Chromium browsers
such as Chrome, and in Electron apps such as Slack, the row can appear while the accessibility tree is asleep. The
read wakes it and checks the field first. If that check fails, neither the page nor the window is read.
A pause or a read under way is dropped when you leave the field or the Mac locks or sleeps.

`@translate`, `@improve`, `@reply` and your prompt commands have no second row. `@reply` always takes the window, what you
type saying how to reply ([Replying](#replying-with-reply-new)); the others take it when the request points at it. The panel names it before anything is sent ("Reading…" while it's read, as you type on).
Only a short request whose words stand for the window counts: "this" as the whole request or right after what you ask done to it (`summarize this`, `总结一下这个`, `check
this`, `explain this to me`), before page, message, email, file or text, or in "what does this mean" or "what is this";
上面, 这个怎么回, 把这个…, これを要約して, 이거 요약해줘 (`@ I love this` and `@ 我很喜欢这个` are text); "that" (and eso, isso,
cela, das, それ, 그거) only before such a word or in "what does that mean", never as the last word. Words that also say
where a thing is (above, 上面, 以上, 上の, 위에, oben, arriba, acima) count only where they stand for what's above: alone or
at the start (`上面说的对吗`), next to page, message and the like (`the message above`, `上の内容`), or after summarize,
translate, explain or reply to (`总结上面`); `书在桌子上面`, `above 30 degrees`, `三个月以上`, `100MB以上的文件` and `files
above 2GB` are text. `@please improve this sentence`, `@improve I know that`, `@ 这个方案我觉得可以`, and
anything with a colon, a quote, a link, or more than six words (fifteen Chinese characters), twelve (thirty) where the
request names what it points at ("this page", 上面: `@question what does this page say about revenue` points), is the text
to work on, as before (the same words choose which of the two rows above comes first). For these commands a word at the
end that you're still typing counts once a punctuation mark follows it or you pause for half a second, so the panel
names the window before you send. Nothing of the window is sent before that: when the action key is what makes the
request point, or you press it (⏎, Tab) while "Reading…" shows, it sends nothing; once the panel names the window it
says so, and ⏎ again sends it. With nothing but the pointer (`@translate 这个`) the window's text is what's
worked on. `@translate` and `@improve` take the window only when the request is the pointer, alone, into a language (in
any interface language: `@translate this page into Japanese`, `@translate 把这个翻成日语`, `@translate これを英語に翻訳して`,
`@translate 이거 영어로`, `@translate esto al inglés`) or before a comma and their instruction (`@translate 上面的，翻成日语`,
`@translate 这个，正式一点`); `@translate 这个怎么卖`, `@translate I love this` or `@translate 这个，我觉得不行` translates what
you typed, as before. Other commands take the window as what your request is about. Change the
text so that it no longer points and the window is set aside, not sent; ⌫ with nothing typed after the command takes
it off for that draft. A read that takes too long isn't tried again in that draft: ⏎ sends without the window.
A saved question asked again with ⌘R never reads it. Nothing readable (WeChat 4 shows Accessibility nothing): a hint to
paste a screenshot with ⌃V. Never during secure input, in an app with No AI, in a password field, a terminal or a
password manager; Settings → More Settings → Privacy → "@ reads the window in front and the Chrome page" turns it all
off (the second row too). See [Privacy](#privacy).

`@question`, `@improve`, `@translate` and `@reply` send to the AI you chose in Settings → AI only when you press the action key (a screenshot is read on
this Mac and its text is sent; a question about one sends the image too, made smaller, to an AI that can see images); `@open` searches only on this
Mac; `@note` and `@reminder` go only to Notes and Reminders on this Mac (`@note` to a folder or to Notion instead, if you chose one); `@agent` uses the agent installed on your Mac (Claude Code's `claude` command by default) and its own account, and it asks
you first, as usual, before changing files or running commands. Without the agent installed, `@agent` isn't offered.
`@imessage` reads Contacts on this Mac only (names, phone numbers, emails), never goes through the AI, and Messages sends
the message; without the Messages app it isn't offered.

### On the selected text (new)

Select some text in any app (a sentence in Notes, a paragraph in Mail), type `@improve`, `@translate`, `@question`
or another command that takes text, and press ⏎: the command works on the selection, and the result you pick replaces
it. The selection stays as it is, selected, while you type: the command is written in the candidate panel, whose first
line is what you type and the next "On the selection: “…” (N characters)". Esc, ⇧⏎ or clicking elsewhere leave the text
as it was; so does a selection you change meanwhile, which cancels the command. With nothing typed after `@improve`,
`@translate` or another AI command, it runs on the selection in its conversation, several lines too, and the version you
pick in any round replaces it. Text typed after the command is an instruction for `@improve` and `@translate`
(`@translate ja`, `@improve more formal`: one rewrite of the selection, as before) and the question for `@question`
(`@question what does this mean`), about the selection. `@open`, `@agent`, `@tasks`, `@settings`, `@reminder`,
`@imessage`, `@reportissue`, terminal commands and script extensions don't use it: they take what you type, and the
selection stays as it is. Up to 5000 characters; never read during secure input, in a terminal or in a password
manager (1Password, Bitwarden, Passwords …: no text of its fields is read for a command). In apps such as Chrome and
Slack the selection is read just after the `@`: a key you press while it's still being read is done as soon as it's
read, in the order you typed. There is no switch for it: an app whose field doesn't take the result in place of the
selection (the selected text still there afterwards, the result not) is remembered on this Mac, and its selection isn't
used again; Settings → More Settings → Privacy → Learned… lists it, and Forget lets it try again.
`"useSelection": false` in the config turns it off in every app.

### Replying with @reply (new)

`@reply` writes three replies you could send to the message you're answering. Give it the message in any of these ways,
then press ⏎:

- **The window in front**: type `@reply` in the window that shows it: a chat app's conversation, the page in a browser
  (in Chrome as `@agent` takes it), a mail, any window's text, read on this Mac as for [One @](#one--say-what-you-want-new),
  whatever you type after it. The panel names it before anything is sent ("Slack: conversation, 12 messages",
  "Reading…" while it's read; with nothing typed, it's read once you pause after `@reply`; ⏎ while "Reading…" shows sends
  nothing, and ⏎ again sends it). Where its latest message is yours (it begins with a name in "Your name", see
  [Privacy](#privacy), or it is on your side in WeChat, Messages, WhatsApp or Telegram), the replies follow it up, and
  the panel says "The last message is yours: this is a follow-up".
  Settings → More Settings → Privacy → "@ reads the window in front and the Chrome page" turns it off; ⌫ with nothing
  typed takes it off this time. For a window that can't be read, or another message, the ways below go instead of it.
- **Select it** in the field, then type `@reply` (the reply you pick goes in after it, on a line of its own).
- **Copy it**, type `@reply` and press ⌃V ⏎ (⌃V shows [clipboard history](#clipboard-history-new), what you copied last chosen first): the panel shows "Copied message · N characters", and the draft stays as it is.
- **Take a screenshot** to the clipboard (⌃⇧⌘4, or WeChat's own screenshot), type `@reply` and press ⌃V ⏎: the panel
  shows "Screenshot · N lines (read on this Mac)". The screenshot is read on this Mac (Apple's Vision, the first time a
  little slower) and only its text is sent; the image goes nowhere and isn't kept. Lines on the left are the other
  party's and on the right yours, as chat apps show them; the times between messages are left out. Use it for WeChat,
  whose window can't be read any other way ("Can't read this app" says so).

Type what you want to say after it (`@reply politely decline`, `@reply 委婉拒绝`), or nothing for a sensible answer. The
replies are in the other party's language unless you ask for another, and in the app's tone: casual in chat apps and
formal in mail apps, where each reply is a whole email body. The text around the cursor goes along too (not in a password field, nor in a field the Mac can't tell is none, for instance without Accessibility: see [Privacy](#privacy)). ⌫ with nothing typed after `@reply` removes what was pasted. ⏎ or
a digit inserts a reply; ⌘R writes three more (Esc brings these back), and typing an instruction refines them as for any
AI result. With nothing to reply to and nothing typed, it says what it
needs. Hiding sensitive information covers the screenshot's text too; during secure input the clipboard isn't read
and nothing is sent. A custom command you had named `reply` is now `@myreply`.

A screenshot pasted into any other command works too: `@translate` ⌃V ⏎ translates it (into the caret), `@question what
does this say` ⌃V ⏎ asks about it, and commands without AI get its text as if it had been copied (`@note` keeps its lines).
With text selected, `@improve` and `@translate` keep working on the selection, and a notice says the screenshot wasn't
used.

A question about a screenshot (new): ⌃V in `@question`, after one @'s text (Ask AI moves to the top), or while typing a
follow-up in the conversation attaches it, and ⏎ asks. Its text, read on this Mac, always goes; the image itself goes
too, its long side at most 1568 pixels, when the AI can see images: the Claude API, Gemini, OpenAI's own API, Bedrock's
Claude and Nova models, and Claude Code, Codex, Antigravity and Kiro CLI. AllInOneIME Cloud, Apple Intelligence and
other OpenAI-compatible services get the text only. A screenshot with no text (a chart, a photo) can be asked about
only when the AI sees images. ⌫ on an empty follow-up line takes its screenshot away. When hiding sensitive information
took something out, the image isn't sent. A question asked with a screenshot isn't kept in the recent questions.

### AI commands in one conversation (new)

`@improve`, `@translate`, your own prompt commands and prompt plugins are **AI commands**: a name and a prompt. Each runs
in the conversation panel of `@question`, with its keys. ⏎ (the action key) runs it on what you typed or selected, as
fast as before: the versions stream in as rows 1…n (at most 6, each with a short label: "Natural", "Formal", a language's
name for `@translate` into several), then `0`, the original, there from the start and if the request fails, so what
you typed is never lost. The line "Continue…" at the bottom is selected: type what to change (`shorter`, `warmer`, `发给
老板的`) and press ⏎ for the next round, with no round limit; the earlier rounds stay above as the conversation. A digit
inserts that row, ↑↓ move onto the rows, ⇧⏎ inserts the row marked (version 1 with nothing highlighted, the original
while there is none), Esc closes and leaves nothing in the field, and ⌘⏎ continues the conversation in Claude or another
AI, as for `@question`. Round 1 goes where `@improve` always went (the fast route; Apple Intelligence on this Mac when
it's picked); later rounds go where `@question` goes (with a CLI picked in Settings → AI, its session). On a selection,
the version picked in any round replaces it. Versions that only repeat the original or another version aren't shown.
Conversations of AI commands aren't kept among the recent questions.

The rewrite of a selection as typed after `@improve` or `@translate` (`@improve more formal`) keeps its own refine: type
what to change and press ⇧⏎; the new result replaces the shown one, and ⏎ inserts it.

### Conversations with @question (new)

Once `@question` starts answering, what you type is the next question (the answer goes on): ⏎ asks it once the answer is in, with the questions and answers so far,
and the panel becomes a chat: "You" and your question, "AI" and its answer, each round starting with its number between
two thin lines, under a light header with who answers and the round ("Claude · Round 2", with no maximum). The next
question's line is at the bottom, above the footer ("Continue…" while it's empty). With nothing typed, ⏎ and Space do
nothing: the conversation stays up.

When you're writing something to send (an email, a reply, a message, a post) rather than asking, the answer says in a
sentence what it did and ends with 2–3 finished versions, numbered, as the rows to insert (a coding agent offers options
the same way); each keeps your language and adds no facts you didn't give (a placeholder such as [date] instead). Ask for
changes ("more formal") and the next round offers new ones; the earlier rounds stay above as the conversation, their
versions on one line each, a little dimmed. A plain question gets its answer as before, and every answer
can be inserted. This is the same with every AI, the input method's own session on Claude Code, Codex, Antigravity or Kiro
CLI included.

Once an answer is in, no row is highlighted: the next question's line is, so what you type goes on with the
conversation and never inserts anything. ⇧⏎ inserts the latest: version 1, or the latest answer (a faint ⇧⏎ on the right
marks the row it inserts); a digit or a click inserts that one: the digits pick the latest round's versions (1–3), or,
when it offered none, each round's answer (or its version 1) by its number, and every row a digit picks shows it. While
an answer is still coming in no digit picks: one typed starts the next question. ↓ or ↑ moves onto the rows, version 1 (or the
latest answer) first, ↑ past it the earlier rounds', ↓ past the last back to the line; ⇧⏎ then inserts the row
highlighted, and Esc, ⌫ or typing goes back to the line. ⌘C
copies the row highlighted (else what ⇧⏎ would insert). ⇧⏎ inserts even with a question half typed (it's dropped). An
action key other than ⏎ (a tap of ⌥, ⌥Space, a shortcut) does what ⏎ does here. Esc closes the panel at any round (with
a row highlighted, the first Esc goes back to the line), leaving nothing in the field, even with a question half typed;
the conversation stays in your recent questions, to go on with later.

The next question's line edits like a text field, in `@question` and every AI command, in every app: ← → move the caret
a character (with pinyin being typed they still move along its candidates), ⌥← ⌥→ a word, ⌘← ⌘→ (Home, End) to its
start or end, and with ⇧ they select; ⌘A selects the whole line. What you type, pick or paste goes at the caret, in place
of the selection, and ⌫ deletes the selection; ⌥⌫ deletes the word before the caret and ⌘⌫ everything before it (with
a selection, both delete it). ⌘C copies the selection ("Copied"), ⌘X cuts it, ⌘V pastes on the line, ⌘Z undoes and ⌘⇧Z
redoes (a run of typing, or of ⌫, is one step; the history ends when the question is sent or the panel closes). Pinyin
being typed goes into the line first, as Space would pick it; ⌘Z only takes it away. Esc with a selection only removes
it. ⏎ still sends the whole line.

Drag over any message in the conversation (your question, an answer, a version, the original) to select part of it,
within that message: ⌘C copies just that part, line breaks kept ("Copied"), and the panel stays; ⇧⏎ inserts it, as
picking an answer does; Esc takes the selection away; typing goes on with the next question. A click without a drag
still picks a version, and a drag never does. The panel never takes the focus from the app, and while it's up these
keys are the input method's, also in terminals and other apps that act on keys themselves (with Accessibility allowed).
What you copy goes only to this Mac's clipboard; nothing selected, copied or typed is logged.

The panel is as tall as the current round: your question, the answer, its versions and the line to continue. The earlier
rounds are above it, out of view: scroll or swipe up to read them, or press ↑ from version 1 (the row highlighted always
comes into view); a fade at the top saying "↑ Round 1" and a thin scroll bar show there is more above. Typing, or a new
answer, brings the current round back into view. A very long round makes the panel as tall as it gets (about half the
screen), then it scrolls.

There is no round limit, with any AI. ⌘⏎ at any round shows where the conversation can continue, numbered, picked with ⌥
and their number (the footer says "⌥+number continue"; while an answer is still coming in ⌘⏎ does nothing, and never
reaches the app); ⌫ hides them again. What you type then is the first message there; only ⌥1, ⌥2 … send it (⏎ asks
nothing more, and opens nothing). A question about selected text, a screenshot or the window in front takes that text along
(a screenshot's as it was read, the window's as the question sent it, named as there: "Context (Slack: conversation)"),
quoted as a block of its own. With the mouse, one click on the button at the right end of the title line
("↗ Continue in Claude Code", naming the place) goes straight on, without the list: in the input method's own session,
resumed in Terminal, when the questions went to it (see below); after an AI provider's answer, in the coding CLI of the
model's maker, in Terminal, interactive, the conversation its first message: Claude Code for a Claude model (the Claude
API, Bedrock's Claude, AllInOneIME Cloud), Codex for a GPT model, Gemini CLI for a Gemini model, with your CLI's own
model. Without that CLI, the maker's desktop app (found by its bundle id): Claude's Claude Code view, or the Codex app,
the conversation in its message box to send (a long one on the clipboard: paste it); without either, the maker's web
chat, as below. Any other model's answer goes to the first of the list below. The button never takes the keys: ⏎, ⇧⏎,
the digits and the arrows do what they did, and its tooltip names ⌘⏎. The choices:

- **The coding agents installed** on this Mac, each by its name: the one `@agent` hands to first (⌥1), then the others
  (Claude Code, Gemini CLI, Kiro CLI, your own command from Settings → Commands → Agent). Each opens an interactive session in
  Terminal, started as `@agent` starts it, beginning with the conversation and "Let's continue this discussion". One
  that isn't installed isn't shown.
- **Claude** or **ChatGPT** on the web, the conversation filled in (a long one goes on the clipboard: paste it).
- **Gemini** on the web, the conversation on the clipboard to paste.
- **Copy the conversation**, in Markdown (**Q:** / **A:**, a round's versions numbered after its answer).

Which ones, and in which order (the first is the default): Settings → AI → AI Commands → "Continue a conversation in"
(`questionContinueIn` in the config); with more than 5, ⌥6 … ⌥9 pick the rest. "@agent's agent" there is whichever
agent Settings → Commands → Agent picks, by its name; an agent that isn't installed right now keeps its place in the list when you
edit it. A conversation too long for the model's context still gets its answer: the first round and the latest rounds that
fit are sent, those between left out, and the panel says "earlier rounds shortened". Apple Intelligence on this Mac has a
small context (its oldest answers are shortened first); a Claude model is taken to hold 200,000 tokens, Gemini
1,000,000, OpenAI's own GPT models 128,000, and any other model about 32,000. The input method's own session is told the
rounds it didn't see (answered elsewhere, or saved) the same way. A conversation is saved under its first question in the
recent questions, versions and all (its first round and the latest 20), and picking it shows the same rows to go on with.

### @question in a session of its own (new)

Settings → AI is one choice of the AI (the current one on a row with Change ▾, which shows every AI as a card, by how they connect; one click chooses): Claude Code, Codex,
Antigravity (Google Antigravity's CLI, `agy`) or Kiro CLI under "With your subscription" (`questionBackend` in the
config) has `@question` answered in the input method's own session on that CLI. (Gemini CLI is no longer one of them: it
stopped serving personal Google accounts, which Google moved to Antigravity; a config that chose it is on Antigravity
when `agy` is installed, else on its provider. `@agent` still hands to Gemini CLI.) A session is one long-running Claude
Code (`claude -p`, stream JSON), Codex (`codex app-server`), Antigravity (`agy acp --agent allinoneime`) or Kiro CLI
(`kiro-cli acp`) process the input method keeps for every text field, in a folder of its own
(`~/Library/Application Support/AllInOneIME/claude-session`, `codex-session`, `antigravity-session` or `kiro-session`,
with its own instructions: CLAUDE.md, AGENTS.md, an Antigravity agent or Kiro steering), signed in with that CLI's own account: a
Claude, ChatGPT, Google or Kiro subscription, a company sign-in, or Claude Code on Amazon Bedrock (the provider settings
in `~/.claude/settings.json` are used), with your login shell's PATH and the variables the CLI reads there
(`CLAUDE_CONFIG_DIR`, `CODEX_HOME`, `GEMINI_API_KEY`, `GOOGLE_CLOUD_PROJECT` …). No API key. Antigravity's session
uses its fast model (Gemini 3.8 Flash, low thinking: the first words in about 2 seconds, against 5–8 with its default). Each `@question`
conversation in the panel is a new conversation in the session (a new Claude Code session id, a new Codex thread or ACP
session), and its follow-ups go on in that one: the agent remembers the conversation's earlier rounds, not earlier
conversations, and a question never carries every one before it. Whichever CLI it is, the session may read the web
(search it, open pages) and nothing else: it can't read, list or change files on this Mac, run commands, use the CLI's
extensions, plugins or apps, or start other agents, and it asks you for nothing; its MCP servers only as checked under
**MCP Servers** below the AI (Claude Code, Codex, Kiro CLI): Settings lists the servers in that CLI's own config (Claude
Code's `.claude.json`, Codex's `config.toml`, Kiro's `~/.kiro/settings/mcp.json`; only read), none checked at first, and a
server checked gives the session its **read-only** tools only (a tool whose `readOnlyHint` is true; one that sends,
writes or changes anything, or doesn't say, is never given), listed as you check it and each time the page shows,
saved as `sessionMCP` in the config (this Mac's own, never synced; the read-only tools as last listed, so a server whose tools changed is listed again as the page shows); only the servers checked start, with the web tools
open only (Claude Code:
`--tools WebSearch,WebFetch`; Codex: no environment for commands and files, `CODEX_EXEC_SERVER_URL=none`, with its MCP
servers, apps and agents turned off; Antigravity: an agent with its web search (`search_web`) alone and no MCP servers,
and a hook in `antigravity-session/.agents` that denies every other tool before it runs, with each permission it asks
for refused; Antigravity has no tool that opens a page, so it searches only; Kiro CLI: an agent with `web_search` and
`web_fetch` only). A question with text you didn't type in it
(selected text, a screenshot's text, a page or another command's output inside it) could carry instructions to send the
conversation somewhere: in that conversation the session may fetch only the addresses you typed yourself (in the
question and its follow-ups), and with none typed its web tools are off. So is an AI command's conversation on text you
pasted or dictated, and no address in that text counts as typed, nor does one in a question you pasted or dictated
into, or in a follow-up you pasted into. Claude Code is kept to those addresses' sites
(`WebFetch(domain:…)`, no search); Codex, Antigravity and Kiro CLI can't be kept to addresses, so they have no web tools
then (Codex `web_search="disabled"`, Antigravity and Kiro CLI an agent without tools); the
process starts again with them. Continued in Terminal (⌘⏎), it is not this session any more but the CLI as you set it
up: a normal interactive session on that conversation, with your own rules (your CLAUDE.md, AGENTS.md, GEMINI.md or Kiro
steering; Antigravity's hook says nothing there), settings and permission prompts, all the tools you allow it and your MCP servers, extensions and plugins:
what the conversation asks of it is then up to the CLI and you, as in any session of yours (for one with text you didn't
type in it too). Only the question asked now is sent, with values hidden as for the provider (see Privacy) and, for a
question about AllInOneIME, the user guide's excerpts. It starts when an `@question` is about to be asked (`@question`
typed or picked, or one @'s Ask AI row highlighted; not for the magic key alone, nor in an app without AI or during
secure input), with a new conversation made ready then (Codex and the ACP agents open it in the process they have;
Claude Code's process starts again on a new session id), so the answer doesn't wait; it ends after 15 idle minutes, and
a follow-up after that resumes its conversation. As with any AI a conversation has no round limit, and ⌘⏎ offers continuing the
same conversation in Terminal first (`claude --resume`, `codex resume`, `agy --conversation`, `kiro-cli chat --resume-id`;
one click on the title's "↗ Continue in Claude" does it at once);
Start Over under the choice begins a new one. Never two processes on one conversation: ⌘⏎ ends the session's own
process first and waits for it (killed if it hasn't ended within half a second), Terminal's CLI holds the conversation's
lock while it runs (`lockf` on `<session folder>/locks/<id>.lock`, waiting for ours to be let go), and the conversation
is Terminal's from then on: the next `@question` (an @ typed meanwhile too) goes into a new conversation here, never the
one handed off. Quitting or updating AllInOneIME ends every session's process, and after the relaunch no conversation
from before is resumed. Whether each CLI is installed
and signed in is looked at by Settings → AI (`claude auth status`, Codex's account, Antigravity's sign-in in the
keychain or its settings without starting it, `kiro-cli whoami`): the one in use when the
page shows, the others only while you are choosing (after Change ▾), and when you choose a CLI there. What it found stands, signed in until AllInOneIME quits and anything else for a minute, so
showing the page again runs no CLI before then; never at launch nor for a question. The one chosen is tried as a question comes; one found
signed in after it wasn't has its session's process started again by the next question. A CLI takes a second or more to
answer, so
what has to be fast (rewriting, translating, replies, autocomplete) goes to the provider you set up before (a key added,
an AWS profile, AllInOneIME Cloud signed in), else to Apple Intelligence on this Mac where it's available; with
neither, autocomplete is off (its switch in Settings → Common, the input menu and the menu bar panel shows off and can't
be turned on, saying why; with a fallback, they name its model), and rewriting and translating go to the session too, more slowly, each request in a conversation of its own with no web
tools (never an `@question` conversation, however long it waits behind a question being answered). Settings says which
under the chosen CLI, and the line at the right of the AI title that `@question` uses the CLI. When the session can't answer (not
installed, signed out, it can't start, it can't be kept to the web, its usage limit, an expired AWS sign-in, nothing
within 30 seconds, still answering an earlier question after 30 seconds, or the CLI compacting the conversation before
it answers: Claude Code's `compact_boundary` or compacting status, Codex's context compaction, not waited for) the
fast fallback answers at once and the panel says why (with none, the question fails, saying why); Settings → AI shows a
CLI that couldn't start so until it is looked at again. The panel's footer says who answered: the CLI (Claude Code, Codex, Antigravity, Kiro CLI) or the AI provider, "new
conversation" when the CLI's conversation is new with that answer (the first question, or one it couldn't resume after a
restart, so it doesn't have the rounds before), and the tokens the turn used when the CLI reports them (`12k tokens`).
An answer that says nothing for 3 minutes, or doesn't stop within 5 seconds of Esc, ends the session's process; the next
question starts it again. A config from before (no `questionBackend`) stays on its provider.

To open the session yourself and read its history, in Terminal (one line per agent):

- Claude Code: `cd ~/Library/Application\ Support/AllInOneIME/claude-session && claude --resume AllInOneIME` (each
  conversation is named AllInOneIME; Claude Code finds a name only in the session's own folder, and lists them all when
  more than one has it).
- Codex: `codex resume AllInOneIME` (each conversation's thread is named AllInOneIME); `codex resume` in `codex-session`
  lists them too.
- Antigravity: `cd ~/Library/Application\ Support/AllInOneIME/antigravity-session && agy --continue` (Antigravity can't
  name a conversation from outside, it titles each one itself; the folder's are the input method's, and `/resume` there
  lists them).
- Kiro CLI: `cd ~/Library/Application\ Support/AllInOneIME/kiro-session && kiro-cli chat --resume` (Kiro CLI can't name
  one either: the folder's latest is the input method's last conversation).

### Recent questions (new)

`@question` with nothing typed after it lists your last 5 questions, newest first, with when they were asked ("3 hours
ago"). Typing narrows them down: every word anywhere in the question, in any case (Chinese without spaces too). A digit,
↑↓ then ⏎, or a click shows a question's saved answer at once, without going online: ⇧⏎ inserts it, ⌘C copies
it, ⌘R asks it again for a fresh answer (a conversation: its latest question), Esc goes back to the list. A saved
conversation shows all its rounds: type to go on with it. With no match, or nothing picked, ⏎ asks what you typed. A new answer to the same question, or a conversation
that goes on, replaces the saved one.

- They're kept only on this Mac (see Privacy): not while secure input is on, and never for questions on selected text.
- Settings → AI → AI Commands → "Remember recent questions" turns it off (`rememberQuestions` in the config); turned off there,
  it deletes them too. Turned off through the settings search's Change: … (see [Settings](#settings-new)), they're kept, so
  that undoing it puts back exactly what was (its preview says so); "Forget (N)" deletes them.

### Notes and reminders

`@note` makes a new note; its first line is the title. After copying some text, ⌃V ⏎ after `@note ` (or ⌘V ⏎) saves it with its line breaks, shown as ↵ in the command.
Where it goes is Settings → Commands → Notes (@note) → Save to:

- **Notes** (as before): a new note in the AllInOneIME folder.
- **Folder (Obsidian or any)**: a new Markdown file per note in the folder you choose, named after its first line (`/\:*?"<>|#^[]` become `-`; a name that's taken gets " 2", " 3"). The file holds `created:` front matter, then the whole text as typed. A file is never written over, and a folder that isn't there (an unmounted drive, a moved vault) isn't made: the note comes back instead. In an Obsidian vault (a `.obsidian` folder in it or above it) the notice says "Saved to Obsidian", and the menu bar panel opens the note in Obsidian.
- **Notion**: Create Integration… (New integration → Internal → copy the token), paste the token (kept in the keychain), then in Notion open the page or database → ··· → Connections → add your integration, and paste its link; Test shows "✓ “Inbox” (database)". A page gets a new child page, a database a new row (the first line as its title); the rest of the note is its body, in one request. Offline or refused, nothing is kept to send later: the note comes back. During secure input `@note` doesn't send to Notion.

The notice says where the note went ("Saved to Notion", "Saved to “Inbox”").
If you leave the text field (click elsewhere, switch apps) or press ⇧⏎ (insert as typed) before a note with line breaks is saved, it isn't typed into the app (in a terminal, each line would run as a command): it goes on the clipboard instead ("The note wasn't saved; its text is on the clipboard"). A note of one line is inserted as typed (any other command not run yet is dropped instead).

`@reminder` reads times like `tomorrow at 3pm`, `in 2 hours`, `in 3 days at 3pm`, `on the 15th`, `this weekend`, `in 1 month`, `next month` (its 1st), `end of the year` (Chinese times too).
The day and the time can be apart (`tomorrow call Bob at 5`); weeks start on Monday.
A time without am or pm (`at 5`) is the next one, never between midnight and 6 a.m.; a time already past today is tomorrow, but a part of the day still going (`this afternoon`, `tonight`) is today, all day; a date already past this year is next year's.
Written to repeat (`standup every Monday at 9`), it is added once, for the next time: the words stay in the title and the row says "once only".
The row to confirm shows the time it read, e.g. "tomorrow 3:00 PM" (following the Mac's 12/24-hour setting); if it's wrong, Esc goes back to the text. With no time or date in it, it has none ("no date").

`@stock` and the like inside these two aren't run: the text is saved as written (typing `@` there doesn't open the command list). The first time, macOS asks whether AllInOneIME may control Notes (`@note`) or access Reminders (`@reminder`): allow it.
If you didn't, allow AllInOneIME in System Settings → Privacy & Security → Automation (Notes) or → Reminders.
When a save fails (no permission, say), the notice says why and the text comes back into the command, to fix and send again; when you have to fix something first (a permission, an account), it's also put on the clipboard (going to System Settings takes the focus from the text field). If you've moved to another text field or are typing something else, it goes on the clipboard instead ("Not saved; the text is on the clipboard.").

### Your own commands

In Settings → Commands, under "Your Commands", click "Add Command…": give it a name and choose what it does (an AI
instruction, a program, a program in Terminal, a web page, a text to insert, or suggestions from a program as you type), or start from an example (Start from an Example → `@py` runs a line of Python with your `python3`, as the built-in `@py` did). Your commands come after the built-in
ones; names are English letters only and can't be a built-in command's; they work from the next sentence.
They're kept in `customCommands` in the config file (`~/.config/allinoneime/config.json`), which you can also edit:

```json
"customCommands": [
  { "name": "python", "type": "run", "argv": ["python3", "-c", "{input}"], "summary": "Run Python" },
  { "name": "bc", "type": "run", "argv": ["bc", "-l"], "stdin": "{input}\n" },
  { "name": "sh", "type": "terminal", "argv": ["zsh", "-c", "{input}"] },
  { "name": "reply", "type": "prompt", "prompt": "Write a short, polite reply to the user's message." },
  { "name": "google", "type": "link", "url": "https://www.google.com/search?q={input}" },
  { "name": "sig", "type": "snippet", "summary": "Email signature", "text": "Best,\nWei\n{cursor}" },
  { "name": "issues", "type": "suggestions", "summary": "Our issues", "prefix": "#", "argv": ["~/bin/gh-issues"] }
]
```

| `type` | What it does |
|---|---|
| `prompt` | Goes to the AI with `prompt` as its instruction; the answer appears in the candidates, to insert or copy (⌘C) |
| `run` | Runs `argv` in the background; what it prints appears in the candidates (several lines are inserted as printed, in a terminal as one line). On an error, its last line is shown |
| `terminal` | Runs `argv` in a new Terminal window; nothing is inserted |
| `link` | Puts the text into the web address `url` and opens it in the default browser; nothing is inserted |
| `snippet` | Inserts `text` at once, with its placeholders filled in (below); no AI, no program |
| `suggestions` | A source of [suggestions](#suggestions-and-code-new): type its `prefix` in any text field and the items `argv` prints show as rows, Tab inserts one ([below](#suggestions-from-a-program-of-your-own-new)). It's not an @ command: it isn't in the command list, and `@issues` is just text; you use it by its prefix |

- `{input}` becomes what you wrote after the command, and it always stays within the one argument it's in: no shell is involved. For a shell, say so, like `sh` above (`zsh -c`).
- `stdin`: what goes to the program's standard input, with `{input}` replaced too.
- A `link`'s `url` must be `https://`, with `{input}` once, after the `?` or `#`; the text is encoded (a space is `%20`, a newline `%0A`), 4000 characters at most.
- `run` and `terminal` type English letters by default (like `@open`; in Chinese mode, Chinese comes back after), and full-width punctuation becomes ASCII. Set `"ascii": false` to keep text as typed.
- Programs run in your home folder with your login shell's PATH (so Homebrew, pyenv and nvm installs are found). `run` stops a program after 10 seconds (`timeoutSeconds`) or when it prints too much; Esc stops it at any time.
- `summary` is the description in the command list (optional).
- **Icon and color** (new): the editor's Icon picks an SF Symbol (search its name; common ones such as `terminal`, `globe`,
  `bolt` come first), one emoji (Emoji…) or Default, the icon of the command's kind; Color picks one of the system colors
  or Default. They're saved as `icon` (`"bolt"`, `"🧮"`) and `color` (`"purple"`; also `"#34C759"` by hand) and show in
  the command list at once.
- **Test run** (new): at the bottom of the editor, type a sample (the text you'd write after the command, or the
  selection) and click Test run. The command runs once as the action key would run it, with the same time limits, and
  what it gives shows there: what a program prints (a `terminal` command runs in the background here, not in Terminal),
  the address a `link` opens, the text a `snippet` inserts, the AI's answer, or the error. Nothing is inserted or opened.
  An AI instruction first asks "This sends the sample to …" (Run / Cancel). `suggestions` has Refresh Now instead.
- When the program in `argv` isn't found (say, no `python3`), the command isn't offered and `@python …` is inserted as text; once it's installed, the command appears in the next text field.

`run` and `terminal` run code on your Mac: only add commands you wrote and trust. They, too, run only when you press the action key, and never during secure input.

#### Suggestions from a program of your own (new)

A `suggestions` command ("Suggestions" in the editor) makes a program of yours a source of suggestions, like a plugin's
completions but without writing a plugin: type its prefix (`#`, `PROJ-`) in any text field and the rows that match show
under the caret; Tab inserts one. You use it by its prefix alone: it isn't in the @ command list, and `@issues` typed is
just text, as a name no command has is; you manage it in Settings → Commands → Your Commands. The program runs as a
`run` command's does (in your home folder, with your login shell's PATH, never through a shell unless `argv` starts
one). Run with no input, it prints every item, one a line, `match⇥title⇥url` (a tab between them; title and url may be
left out), or the plugins' JSON (`{"items": [...]}`, [docs/plugins.md](docs/plugins.md#completions-suggestions)). A line
that isn't one (a match with a space, say) is skipped on its own. This one lists a GitHub repository's issues with
GitHub's `gh` (which keeps its own sign-in):

```sh
#!/bin/sh
# ~/bin/gh-issues: a repository's issues, a "match<TAB>title<TAB>url" line each (Suggestions, prefix #).
# No argument: the open ones; one (Look up as you type): those whose title or number has it.
repo=octo-org/octo-repo
fields='.[] | "#\(.number)\t\(.title)\t\(.url)"'
if [ $# -eq 0 ]; then
  gh issue list -R "$repo" --limit 1000 --json number,title,url --jq "$fields"
else
  gh issue list -R "$repo" --state all --search "$1" --json number,title,url --jq "$fields"
fi
```

```json
{ "name": "issues", "type": "suggestions", "summary": "Our issues", "prefix": "#",
  "argv": ["~/bin/gh-issues"], "refresh": "15m", "query": true, "queryMinChars": 2,
  "insert": { "default": ["{arg} {title}", "{arg}"], "chat": ["{arg} {title} {url}", "{arg} {title}", "{arg}"] } }
```

- `prefix` (required: no source without one, and not the magic key), `minChars`, `compare`, `refresh`, `query`,
  `queryMinChars` and `insert` mean what they mean in a plugin's `completions`, with the same limits and defaults
  ([docs/plugins.md](docs/plugins.md#completions-suggestions)); one out of range keeps the command from being a source,
  and Settings says why. The list runs again every `refresh` (`1h` by default) while you use it; `timeoutSeconds` (10
  by default) is 20 at most, a lookup's 3 seconds.
- With `query` (Look up as you type, from the `queryMinChars`th character after the prefix on), it also runs with what
  you typed after the prefix, as one argument: where `{input}` is in `argv`, else last (`12` for `#12`). Nothing else of
  the field goes to it, and never through a shell or in its environment; for the list, an argument that is only
  `{input}` is left out.
- A line's match is the row's text and what goes in (`{match}`, `{arg}`), its title the row's comment and `{title}`,
  its url `{url}`. Insert in the editor: **Just the match** (`{arg}`, the default), **With its title** (`{arg} {title}`),
  **With title and link** (`{arg} {title} {url}` in chat apps); **Advanced** has the templates as `insert` writes them.
- Rows, keys, the rows you picked first, the list's cache (`~/Library/Caches/AllInOneIME/suggestions/`, readable only by
  you, deleted with the command), back-off and pause are a plugin's. It's yours: no switch to turn on, it's on while it
  exists; the **Suggestions** switch (Settings → More Settings → Suggestions, the input menu) applies. The editor shows
  how it's doing (last updated, items, last error) and Refresh Now, and so does its row in Settings → Commands → Your
  Commands.
- Its name is a custom command's as before: letters only, and no other custom command, built-in command or plugin may
  have it (a script extension of that name stays left out, as before).
- Custom commands sync through iCloud as they do; a program missing on another Mac is that source's error there. One
  that comes from another Mac runs nothing on this Mac until you allow it here once: Settings → Commands → Your Commands shows it
  as from another Mac, with the program it would run, and **Allow** or **Remove** (a notice says when one comes).
  Allowing is this Mac's own, never synced; its program changed on another Mac asks again; one you make or edit on this
  Mac never asks.

#### Snippets: text you insert often (new)

A `snippet` command ("Insert text" in the editor) inserts text you saved, such as a signature, an address or a meeting
link: `@sig` ⏎ puts it in at once (Tab or Space only complete the name). Its `text` can hold placeholders:

| Placeholder | Becomes |
|---|---|
| `{input}` | everything you wrote after the name: `@tag foo bar` with `#{input}` inserts `#foo bar` |
| `{name?}` | a blank, filled from what you wrote, separated by commas (`,` or `，`), in order: `Dear {name?}, see you {day?}.` with `@meet Bob, Friday`. One left empty is named in a notice, and nothing goes in. A full-width `？` works too (`{名字？}`) |
| `{clipboard}` | the clipboard's text (macOS may ask first) |
| `{selection}` | the text selected when you typed `@` (it's replaced, as by any command on the selection) |
| `{date}`, `{time}` | today as `2026-10-17`, the time as `14:05`; `{date:EEEE, MMM d}` with a [date pattern](https://unicode.org/reports/tr35/tr35-dates.html#Date_Field_Symbol_Table), in the interface language; a full-width `：` works too (`{date：M月d日}`) |
| `{cursor}` | where the caret goes after it's in (once at most; not in a terminal) |

- `{{` writes `{`, and the `}}` that closes it writes `}` (`{{input}}` inserts `{input}`); any other `}}` or `{…}` stays
  as it is, so JSON or code in a snippet is fine: `{"a":{"b":1}}` goes in as written.
- With no `{input}` and no blanks, what you write after the name goes in after the snippet, after a space.
- Write `@sig` inside another command's text to include it: `@question summarize this @zoom` sends the link itself. Only
  snippets with no `{clipboard}`, `{selection}` or blanks work there; with `{input}`, it's one word or a quoted phrase:
  `@meet「Friday 3pm」`.
- Plain text only (line breaks kept), at most 20,000 characters. In a terminal a snippet of several lines or with a tab
  goes in as one paste with Accessibility allowed and Paste from Other Apps set to Allow (your clipboard is put back
  after), else on one line with tabs as spaces (a line break typed there would run the line, a tab would complete it),
  as clipboard history's rows and the AI's answers do. Snippets stay on this Mac, so they work during secure
  input and in apps set to No AI. Extension bundles can ship them too (`snippets` in `extension.json`, see
  [docs/extensions.md](docs/extensions.md)).

**macOS Text Replacements** work too (new). While you type Chinese (full pinyin, Shuangpin, Zhuyin's keys, Wubi's and Quick's codes,
and the English words among pinyin's candidates), when the letters you typed are a shortcut in System Settings >
Keyboard > Text Replacements (in any case), its full text is a candidate: the second when your letters have candidates
of their own (the first stays chosen), else the first. Pick it as any candidate: its number (⇧ and its number in
Zhuyin; a number past the last candidate stays as that digit, untouched), a click, ↑↓ then ⏎ or Tab, ↓ then a punctuation mark (the text goes in, then the mark), or Space while it's the chosen one (not in Zhuyin, where Space is a tone). Its line
breaks are kept, and nothing is learned from it. In full pinyin and Shuangpin, `[` and `]` put in the first or last
character of the highlighted candidate when it is Chinese, this text included (as rime-ice does with its own);
otherwise (an English word, text in Latin letters) the candidate goes in, then the bracket.
Nothing is ever replaced by itself: a space or a punctuation mark after
the shortcut does what it always does. Only shortcuts of letters are offered (none with digits, spaces or marks), and
only where the input method gets the letters as you type them (not where the app takes the keys itself, such as secure
input). It works in terminals too. The list is read as you start typing, so a change in System Settings shows from the next
word, no restart. Turn them off in Settings → More Settings → Input and keys → Chinese → Text Replacements (`textReplacements`),
for instance when a shortcut of yours is a syllable you type (`wo`), whose full text would push the second candidate
down. Both remain: snippets are AllInOneIME's own, with placeholders, typed after `@`; Text Replacements are the Mac's,
plain text, and sync through iCloud as macOS syncs them.

### Script extensions

Add your own commands as programs: a script in any language (bash, Python, Node, Swift, …) with a few lines of
metadata in its comments. Put it in `~/.config/allinoneime/extensions`, or in a folder you add under Settings →
Commands → Script Extensions. Raycast Script Commands work as they are, and folders that already hold them are
found with Spotlight. From a found folder only its Raycast scripts load, and only those that are executable and weren't
downloaded from the internet, with no status line; a folder holding none of those isn't found (nothing about it shows in
Settings): add it to use it ([docs/extensions.md](docs/extensions.md)).

```bash
#!/bin/bash
# @allinoneime.schemaVersion 1
# @allinoneime.title Flights
# @allinoneime.argument1 {"type": "text", "placeholder": "from city"}
# @allinoneime.argument2 {"type": "text", "placeholder": "to city"}

echo "Flights from $1 to $2"
```

`flights.sh` is `@flights`. Write its arguments after it, commas between: `@flights beijing, new york` runs it with
`beijing` and `new york` as `$1` and `$2` (more commas stay in the last one); a required one left empty says what's
missing instead of running. What it prints is used as its `output` says:

| `output` | What happens |
|---|---|
| `insert` (default) | All of it, and each line, to insert |
| `show` | Shown in the panel as it prints (progress); nothing inserted. Leave the field and it goes on in the background (up to four at once) |
| `list` | A list in Alfred's Script Filter JSON, run again as you type; picking a row inserts, opens (a web address, file or folder; never something that would run), copies or runs a second step |
| `silent` | Its last line near the cursor; nothing inserted |

A command can also take no input (`input none`: ⏎ on its name runs it), run in the `background` and notify you when
it's done (the menu bar panel lists it meanwhile), show a `status` beside its name in the command list (its last value is
kept across launches, in the app's caches, readable only by you, and shown until it's refreshed), or ask first
(`confirm`). It runs in its own folder with your login shell's PATH and `ALLINONEIME_*` variables: the interface and
input language, the app you're typing in, the text. A **bundle** is a folder with an `extension.json` naming its
commands: they share code and preferences, which Settings shows (passwords go to the keychain). Settings lists every
command with a switch, and the scripts left out with why.

Raycast's modes map as `fullOutput` → `show`, `compact` and `silent` → `silent`, `inline` with `refreshTime` → a
status. The whole protocol is in [docs/extensions.md](docs/extensions.md); [Core/Examples/extensions](Core/Examples/extensions)
has one of each kind. Extensions run code on your Mac: use ones you trust. They run only when you run them (a status
or a list as you type it), never during secure input, and stop when the input method quits.

#### Extension sources (new)

A bundle can come from a Git repository, yours or your team's, and stay up to date from there. Settings →
Commands → Extension Sources → **Add from Link…**: paste the repository's address (`git@github.com:you/my-extensions.git`,
`ssh://…`, `https://…`; optionally a branch, the bundle's folder in the repository, and a tag or commit to pin it to).
AllInOneIME clones it with **your own git and SSH setup** (keys, agent, ~/.ssh/config, credential helpers), so a
private repository works as it does in Terminal; the app never asks for or stores a password. The clone goes into
`~/Library/Application Support/AllInOneIME/Sources/`: first into a hidden staging folder, never straight into an
extensions folder. (Don't put a name, password or token in an https address: git's credential helper keeps them.)

- **Review first.** Before anything loads you see the bundle, every command (name, title, description, output), the
  programs they run, its preferences, and the commit, under the warning "This source isn't signed: it will run
  programs from <address>". Only **Enable** adds it; Cancel deletes the clone. You review a source once.
- **Updates are yours to apply.** Once a day (and soon after the input method starts) a source is fetched to see what's
  new: Settings shows "N updates" with the commits (subject, author, date) and a badge on the Commands page. Nothing changes
  until you click **Update**, which only fast-forwards and runs no hooks. A force push makes the source need a review
  again: **Re-clone** shows it, and only Enable puts the rewritten history in place (until then the reviewed version
  keeps working).
  A source pinned to a tag or commit isn't checked. Turn the daily check off per source (`autoCheck`).
- **Suggestions after an update.** A bundle's suggestions (its commands as
  [completion sources](#suggestions-and-code-new)) are on once you enable the source, pinned to what it was then: an
  update that changes any file of the source's repository (not only the bundle: a script may use files elsewhere in it),
  or a source's prefix or lookup, turns them off until you turn them on again, and Settings says so; one an update adds
  waits until you turn it on. A repository of more than 2,000 files or 20 MB can't be checked for changes, so its
  suggestions can't be on. **Trust its updates** (under each source, off by default) keeps them running after its
  updates, one an update adds on too, and nothing of the repository is checked for them: turn it on only for a source
  you trust, such as your team's repository. Turning it on also turns on those a change turned off or an update added
  (never one you turned off); turning it off turns nothing off until the next change (`trustUpdates` in the config).
- **Errors** are git's own words, with "This uses your own git and SSH setup; check that `git ls-remote <url>` works in
  Terminal", and your own reminder under it if you set one (`authHint` in the config).
- **Remove** moves the clone to the Trash; the bundle's preferences are kept for next time.
- From a terminal: `AllInOneIME --add-source <url> [--path …] [--branch …] [--pin …]` (prints the review and enables
  it; again after a force push), `--update-sources` (fast-forwards every reviewed source that isn't pinned),
  `--list-extensions` (on `~/Library/Input Methods/AllInOneIME Input.app/Contents/MacOS/AllInOneIME`; `AllInOneIME.app`
  in an install updated from 0.7.2).
- Only reviewed code loads: a source folder in the load list that wasn't reviewed on this Mac (a copied config) is left
  out. git never waits for an answer: no terminal and no prompts, so an unknown host key or a password prompt fails at once.

The config keeps them as `extensionSources`; the repository layout is in [docs/extensions.md](docs/extensions.md#10-extension-sources).

### Plugins

Plugins are ready-made `@` commands for things not everyone needs, like `@stock AAPL 600519 700` for stock quotes.
Installed, they work like any command; Settings → Commands → Plugins shows what's installed and where each sends your
text, and removes them (a removed plugin's folder goes to the Trash).
Plugins are JavaScript run in a separate process: they can reach only the websites they declare
(HTTPS), and can't read files or run other programs. "Browse Library…" under Plugins installs them
from the [plugin library](https://github.com/MicroZ-LLC/AllInOneIME-plugins): it shows which websites a plugin
contacts before installing; the library's index is signed and every file must match it. A newer version shows an
"Update" button; nothing updates by itself. Your own plugins go in `~/.config/allinoneime/plugins/` ("Open Plugins
Folder", under Commands → "Folders and sources…"): local plugins, never overwritten by the library.
"Link" plugins run no code: they put the text into a web address and open it in the browser, like `@x nice weather
today`, which opens X's composer with the text filled in; posting is up to you on the page. The library has four
(`@x`, `@threads`, `@bsky`, `@weibo`). `@xe` converts currencies: `@xe 100 USD CNY`, `@xe 1000 JPY EUR`, one line
with the date of the rate (rates by ExchangeRate-API). `@calculator` is a calculator that works offline,
`@calculator 23*17` → `391` (the built-in `@calculate` before 0.6.5), and `@days` does dates: `@days +10` →
"Tue, Oct 27 · in 10 days". Writing one: [docs/plugins.md](docs/plugins.md).

Plugins can also complete what you type (new): `@github`'s issues come up as rows as soon as you type `#12`, and Tab
inserts `#1234 Fix login`. Each plugin's completions are on once you install it (0.6.7.2); under it in Settings → Commands →
Plugins a switch for each says what they do and, for one that looks things up as you type, where what you type after `#`
goes, and one you turn off there stays off. See [Suggestions and Code](#suggestions-and-code-new).

Commands that fetch something (plugins and programs) also work inside a sentence: `@reply tell her @stock AAPL is up today`.
The inner ones run first, their output takes their place, and the outer command works on the result. The argument is
the word after the command, plus the uppercase codes or numbers right after it (`@stock AAPL TSLA`, `@stock 600519 700`);
a lowercase word ends it (`@stock SNDK is good to buy` looks up SNDK). Quotes mark it exactly: `@stock "aapl tsla"`.
The `@calculator` plugin works there too: `@reply the total is @calculator 23*17 dollars`.
Inside `@agent` and terminal commands they aren't run: those get the text as written (typing `@` there doesn't open the command list).

### Action key

⏎ by default; change it in Settings → More Settings → Input and keys → Action key (`actionKey` in the config): click it, then press the key, as
for a keyboard shortcut in System Settings: Tap ⌥ (either side: press and let go right away), ⌥Space, Space (press
Space once more after the words are picked; twice in English mode), or a shortcut such as ⌃⏎, ⌘⏎ or F5 (a key that
types needs ⌃, ⌥ or ⌘).
Whatever the action key, commands also run on ⏎. If ⌥Space is already a shortcut for Alfred, Raycast or the like,
they get it first.

### Typing results out

Turn on "Type results out" under Settings → More Settings → Advanced (`typeOut` in the config) and a command's result is typed into the
app character by character, like a person typing, instead of going in at once; pinyin picks still go in at once. The
slider sets the pace, from 6 seconds a character to 40 a second (`typeOutRate`), and "Speed up and slow down (like a
person)" types in bursts of changing pace (`typeOutVaries`). Esc stops it where it is; any other key types the rest at
once.

"Make occasional typos and fix them" (`typeOutMistakes`) makes it look even more like a person: now and then the key
next to the right one, noticed up to three letters later, deleted and typed again; a letter or a space typed twice and
deleted; or a short word typed, deleted and typed again. A few in 100 characters, never two close together, and never
at the start of a line. In code, web and email addresses and numbers, a typo is only a wrong letter or digit, fixed at
once (never a wrong bracket, quote or space, which editors pair or indent on). The wrong letters are neighbors on your
keyboard layout (QWERTY, AZERTY, QWERTZ…). Chinese, Japanese and Korean only hesitate (two characters typed, deleted
and typed again), never with a wrong character.

In a field that takes typos back (Apple's text views such as TextEdit and Notes, browsers, most editors): typed to
the end, or with another key pressed to type the rest at once, the text is exactly the result; Esc (or leaving the
field) in the middle of a typo takes the typo out first, so the field holds an exact start of the result. If the
cursor moves while a typo shows (a click), the typo is taken out where it was and the rest is typed without typos.

Typos are never made in terminals, nor in apps that don't tell the input method where the cursor is. Each time, the
first typo is a plain one (a wrong letter, corrected in one go), until the field has shown it takes a typo back; while a
typo shows, the input method checks before every key that the field holds what it typed. A field that ignores where
to replace text can't take a typo back: there that first typo stays, so the text ends up one character off (also
after Esc or another key), and the app gets no typos again. Settings → More Settings → Privacy → Learned… lists those apps; Forget
lets one try again. They're kept on this Mac only, with the rest of what it learns (see Privacy).

### Per-app settings (new)

An app has two settings of its own; everything else is the same in every app:

| Setting | Where | In the config |
| --- | --- | --- |
| What a suggestion row inserts there: with title, with title and link, or a Markdown link; or Off, no suggestions there | Settings → More Settings → Suggestions → More… → "In these apps" | `suggestionsInsert` (synced with the settings); Off is `"suggestions": false` (this Mac's own: not synced) |
| No AI: `@improve`, `@translate`, `@question`, `@agent` and your prompt commands send nothing there and say so; typing and the other commands work | Settings → More Settings → Privacy → "Apps without AI" | `noAI` |

"Add App…" lists the apps you typed in lately, or picks one in /Applications; Remove takes an app off that list (its
other setting stays). Off in "In these apps" keeps what the app's rows inserted, for when you pick one again. The input
menu's "This App: <name>" has the same two for the app you're typing in: No AI and, with a suggestion source, what a row
inserts there, or Off. In the config they're under `appProfiles`, by bundle ID:
`"appProfiles": {"com.tinyspeck.slackmacgap": {"suggestionsInsert": "titleAndLink"}, "com.apple.Terminal": {"noAI": true}}`.
Bundle IDs match ignoring case (`com.apple.Mail` is Mail's `com.apple.mail`). `@reportissue` counts the apps that set
something, never naming them.

- **Where an app starts is learned.** Switch the input with Shift before typing anything in a field, to the same input
  in two fields of an app in a row, and that app's text fields start in it from then on; it says so once ("Slack starts
  in English from now on"). Only such switches count, never one in the middle of typing; Code counts like a language.
  Learning never changes the default input (the first chip). To change what an app learned, do the same with another
  input; to forget it, the input menu's This App shows "Starts in English (learned)" with Forget, as does Settings →
  Privacy → Learned…. What is learned stays on this Mac (see [Privacy](#privacy)).
- **Previous per-app settings.** What an earlier version set for an app, and Settings doesn't set any more, still works
  while it's set: the input it starts in (`inputLanguage`; one the app learned comes first), Always Translate as You
  Type (`translateAlways`), autocomplete always or never (`autocomplete`) and typing out or not (`typeOut`). An app's own
  rewrite styles (`rewriteStyles`) are ignored since 0.7.8: kept in `config.json` as they were, never used or synced
  (there is one `@improve` prompt now). Settings → More Settings → Advanced → "Previous per-app settings", there only while an app has one, lists
  them, a row per app, and Remove clears them for that app (its Insert, Off too, and No AI stay). An app set to no
  suggestions in an earlier version (`"suggestions": false`) is under "In these apps", at Off.
  Nothing in `config.json` is renamed or removed by 0.6.7, and these values sync as they did.
- With No AI, the list after `@` offers no AI row (no Improve, Translate, Ask AI or Reply for a text or a selection, and the
  list with nothing typed has the commands that don't use AI); an AI command typed by name is still found, dimmed with
  why, and doing its row, or running the command, shows the notice and keeps what you wrote. Your own
  terminal commands (`"type": "terminal"`) run programs, not the AI, so they still work there.

### Settings (new)

Settings has six pages in the sidebar, in this order, and opens on Common:

- **Common**: the settings most people need. First, a field to say what to change ("translate into English and
  Japanese, candidates in a column"; ⏎ asks the AI, as the search's **Change: …** does). Then the magic key: a card
  with the key drawn large, what it does and an example (`@translate`), and **Change** next to the title (a click on the
  key opens a row of keys to pick from; Esc closes it). **Typing**: the input languages
  as chips (drag to reorder, ⊗ removes one, Add… adds one; the first is the default, and Code comes after them, "Code ·
  Python"), Chinese typing (full pinyin, Shuangpin, Zhuyin, Wubi 86 or Quick; with Shuangpin, the Shuangpin scheme right below it), Characters and Shape codes (for pinyin) while Chinese is
  an input language, Switch input language (Tap Shift or Caps Lock) and the candidate layout. **Commands and
  features**: Translate to (`@translate`'s languages), Clipboard history (with Clear History) and Autocomplete (Beta). The last line says how many settings More Settings has. A language pack's problem shows its
  banner on this page.
- **AI**: the AI that answers (the provider, its model, its key or AWS profile, and Test Connection; the base URL is
  under More…, which opens by itself once one is set) on a row with its logo, name and status and **Change ▾** at the
  right, its own settings below. Change ▾ shows every AI as a card, by how they connect, the current one outlined and
  saying In use, the others' status in gray; one click on a card chooses it and closes the cards, and Cancel or `Esc`
  closes them with nothing changed. The page is closed each time it shows. Searching for "Choose the AI" or another AI's
  name (`kiro`) opens the cards at its card, as the start's Use My Own AI… and a banner's for an AI not in use do; then
  **AI Commands**: the list of [AI commands](#ai-commands-new), the presets `@improve` and `@translate` first, marked
  Preset, then your prompt commands (each edited, renamed or deleted there, a preset restored to its default or added back
  once deleted, "＋ New AI Command"), "@improve also translates" and the jargon list (shown when `@improve`'s prompt asks
  for jargon, or once a 