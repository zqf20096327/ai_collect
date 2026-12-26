# Prompt Bar for Claude Code and Codex

I type fast and my prompts come out messy, so I made two buttons for that. **Fix Text** cleans up what you typed. **Master prompt** turns it into a much better prompt. You read the result and send it yourself.

| | Claude Code | Codex |
|---|---|---|
| What it is | a bar above the prompt box | a panel beside your chat |
| Where | terminal, desktop app, VS Code | the ChatGPT desktop app |
| Runs on | your Claude plan | your ChatGPT plan, or your OpenAI API key |
| Get it | [Claude Code](#prompt-bar-for-claude-code) | [Codex](#prompt-bar-for-codex) |

See both in 46 seconds: [the video on TikTok](https://www.tiktok.com/@randomaimods/video/7723674988179377429)

## Prompt Bar for Codex

![Show tabs opens the side panel and Prompt Bar is chosen there. A messy draft is typed in the panel and Fix Text turns it into a clean list. One click puts the list in the Codex message box. Master prompt in Advanced writes a full brief that keeps "don't change the colors". Undo, Redo and Model/Effort follow](images/codex-demo.gif)

With sound (47 seconds):

https://github.com/user-attachments/assets/a08a44f7-1a4e-4d57-aacd-50df9641a776

What GPT writes in the demo is real, I only cut out the waiting. I could only record the panel itself, so I drew the app around it and the list for choosing the effort.

1. In the ChatGPT desktop app, open **Plugins** and choose **Add plugin marketplace**.
2. Enter `LegacyGH7/prompt-bar` and add it.
3. Install **Prompt Bar** from that marketplace and restart the app.
4. Open a chat where you've already sent a message. Press **Show tabs** at the top right. If you see other tabs there, press **+**. On the **New tab** page, choose **Prompt Bar**. If it isn't there, look under **…**.

In Codex, a plugin can't read or replace what is in the message box. So you write in the panel, and **Put in message box** adds the text there for you. I use it on Windows. There's a Mac version too, but nobody has tried it yet, so tell me if it works.

The [Prompt Bar for Codex](prompt-bar-codex/README.md) page has the keys, the command line install and what gets sent where.

## Prompt Bar for Claude Code

The rest of this page is about the bar in Claude Code.

![A messy prompt is typed and Fix Text turns it into a clean list. Undo brings the words back. The arrow on Master prompt offers Standard and Advanced; Advanced writes a full brief that keeps "don't change the colors". Model/Effort opens a panel with a model and a reasoning level for Fix Text, Master prompt and Advanced](images/demo.gif)

The bar sits above the prompt box. It has the two buttons, and it also shows how much of your usage is gone.

The buttons only change the text in the box. You read it and press Enter yourself. Fix Text and Master prompt run on your own Claude plan, so they use some of your limits ([more on that](#privacy-and-usage)).

With sound (39 seconds):

https://github.com/user-attachments/assets/1d91b689-c798-4dda-9c06-7006e88b607a

What the buttons write in the demo is real, I only cut out the waiting.

One thing: the demo shows the bar without its frame. When you first install it, it has a frame and no Model/Effort button ([picture](#everything-else-on-the-bar)). To make it look like the demo, turn the `frame` option off ([Options](#options)).

## Install in Claude Code

Run this in a terminal:

```
claude plugin install prompt-bar --marketplace LegacyGH7/prompt-bar
```

Restart Claude Code and it's there: in the terminal, the desktop app's Code tab and VS Code. If the install mentions an option that isn't set, ignore it. The bar works without it.

No terminal? In the desktop app, click **+** next to the prompt box, then **Plugins**, **Add marketplace**, and enter `LegacyGH7/prompt-bar`. Then click **Add plugin** and restart the app.

You need Claude Code 2.1.333 or newer. I built and tested this on 2.1.355, on Windows. It should work on Mac and Linux too, but I haven't tried it there. If nothing appears, update Claude Code first. In a terminal that is `claude update`.

## Fix Text

Fixes your spelling and grammar. If you asked for several things at once, it splits them up. It turns this:

> i like the new menu, can the font be bigger and whats the diffrence betwen the to builds

into this:

> I like the new menu.
> 1. Can the font be bigger?
> 2. What's the difference between the two builds?

It doesn't add anything you didn't ask for. If its answer would change a number, a link, a file name, a quote or a "don't", your draft stays as it is, and you can read the new text in the chat.

## Master prompt

Rewrites a short draft into a fuller prompt. It fills in things you left out, like where to start and how to check the result. For a word like "it", it looks at what you were just talking about.

It has two modes. The first time you press it, it asks which one you want. (The terminal doesn't ask: it starts with Standard.)

| | Standard | Advanced |
|---|---|---|
| What you get | a short, clear prompt | a full brief, written the way an expert in that field would ask for it, often about twice as long |
| Good for | everyday requests and small fixes | big jobs, long drafts, and work outside your own field |
| Waiting time | around 20 seconds in my tests | about the same or a little longer; now and then a minute |
| Model | your choice | the same one as Standard, until you give it its own. Works best on Fable or Opus. I don't recommend Haiku on `low`: it loses details |

![Choosing the mode. Without the frame, a small panel opens above Master prompt. With it, Standard, Advanced and a cross take the place of the buttons](images/modes.png)

The mode you pick is remembered. With Standard the button says **Master prompt**, with Advanced it says **Advanced**. To change it:

| Where | How |
|---|---|
| Desktop app, frame off | click the arrow at the right end of the Master prompt button |
| Desktop app with the frame, VS Code, phone | click the small arrow to the right of Master prompt. The buttons change into **Standard**, **Advanced** and ✕, which goes back. They change back by themselves after ten seconds |
| Terminal | click `⇄`, or press Ctrl+X, then Tab, then `a` |

If there's a draft in the box, picking a mode starts the rewrite right away. In the terminal it only switches. No arrow? Make the window a bit wider.

Standard also leaves a few short notes in the chat about things you may not have thought of. They're just for you and don't get sent.

It tries to stick to your rules, like "brainstorm only" or "ask me before you delete". If the rewrite forgets a "don't" or says the opposite, the bar adds yours back at the end, in your own words. I tested this in English, German, Spanish, French and Arabic. It works best in English. It won't catch everything, so read the prompt before you send it.

If there's nothing in your draft to work with, for example just "yes", Master prompt leaves it alone and says why. Press again and it tries anyway, from what you were just talking about.

## Changed your mind?

- **Stop**: while a button works it says **■ Stop**. Press it and your draft stays as it is.
- **Undo**: the arrow to the left of each button brings your old text back, one press at a time, until you send. The terminal has only one `↶`, beside the button you used last. If you edited the rewrite, Undo leaves your newer text alone.
- **You typed while it worked**: your draft stays, and the new text is shown in the chat. In the terminal it also waits behind `↷`: click that, or press Ctrl+X, Tab, `r`, to put it in the box.

## Everything else on the bar

![The bar in both looks. Without the frame: the arrow that folds it away, three rings, the cache timer, Model/Effort, Fix Text and Master prompt with their Undo arrows, the small arrow for the two modes, and Side chat beside it. With the frame: the same bar in a box, without Model/Effort](images/prompt-bar.png)

| On the bar | What it does |
|---|---|
| context, or ctx | how full the current chat is |
| 5h and 7d | how much of your 5-hour and 7-day usage limits you've used. If your account doesn't have these limits, the two rings go away after the first answer |
| spend, or $ | how much of your spending limit you've used, if your account has one. The bar shows two limits at most, the ones you've used the most |
| cache | Claude keeps your chat ready for a while after each message. This is how many minutes are left. After that it says **cold**, and your next message uses more of your limits |
| ▾ / ▸ at the left | folds the bar away and brings it back |
| ↑ Update | shows when there's a new version; one click installs it |
| Side chat | desktop app only: puts `/btw` before your draft, so it opens in a side chat |
| Model/Effort | desktop app with the frame off: picks the model and reasoning level for Fix Text, Master prompt and Advanced. Advanced uses the same as Master prompt until you pick something in its own row. In a smaller window the button is just **≡**, and in a narrow one it's gone |

The rings are green up to 50%, yellow above that, and red from 80%. A dash (–) means there's no number yet. You get one after the first answer.

## Options

You never have to set any of these.

| Option | What it does | Default |
|---|---|---|
| `fixModel` | the model for Fix Text | Opus 5.6 |
| `model` | the model for Master prompt | Fable 5.2 |
| `effort` | how hard the Master prompt model thinks, `low` to `max`. Higher is slower and uses more of your limits | `medium` |
| `advancedModel` | a separate model for Advanced | `same` as Master prompt |
| `advancedEffort` | a separate reasoning level for Advanced | `same` as Master prompt |
| `updates` | look for a new version once a day | on |
| `frame` | the frame around the bar in the desktop app. Off gives the floating bar with **Model/Effort** | on |
| `look` | `dark` or `light`, for the bar without a frame | `dark` |

- **In the terminal:** start Claude Code and type `/plugin configure prompt-bar@prompt-bar-share`. The desktop app on the same computer uses the same options; start a new chat there to see the change.
- **In VS Code:** type `/plugins` and click the gear beside prompt-bar.
- **In the desktop app, without a terminal:** ask Claude in a local chat: "In ~/.claude/settings.json, under pluginConfigs, prompt-bar@prompt-bar-share, options, set frame to false. Change nothing else." Any option in the table works the same way. Then start a new chat.
- **With one command, while installing:** `claude plugin install prompt-bar --marketplace LegacyGH7/prompt-bar --config frame=false`, one `--config` for each option.
- **With one command, later:** `claude plugin install prompt-bar@prompt-bar-share --config frame=false`. Then start a new chat.

With the frame off you can also use the **Model/Effort** button. If you set a model both there and in the options, the one you changed last wins. The button is only for the bar without a frame. The terminal, VS Code, the phone and the framed bar always use the options above. If you change an option, chats that are already open keep the old one. What you then pick with **Model/Effort** in one of those chats doesn't carry over to new chats.

Your plan decides which models you can use. If you pick one you can't use, the bar tells you and leaves your draft alone. The defaults are fixed versions. If you'd rather always get the newest one, set `fixModel`, `model` or `advancedModel` to `fable`, `opus`, `sonnet` or `haiku`. For one exact version, use a name like `claude-opus-5-6`.

## Update

When a new version is out, the bar shows **↑ Update**. One click installs it. The terminal usually has it at once; the desktop app and VS Code use it from your next chat. Your settings stay.

To do it by hand, run these two and restart Claude Code:

```
claude plugin marketplace update prompt-bar-share
claude plugin update prompt-bar@prompt-bar-share
```

What changed in each version: [CHANGELOG.md](CHANGELOG.md).

<details>
<summary>Go back to an older version</summary>

Install it from its tag, here 0.9.6:

```
claude plugin uninstall prompt-bar@prompt-bar-share
claude plugin marketplace remove prompt-bar-share
git clone --branch v0.9.6 https://github.com/LegacyGH7/prompt-bar prompt-bar-0.9.6
claude plugin marketplace add ./prompt-bar-0.9.6
claude plugin install prompt-bar@prompt-bar-share
```

Then restart Claude Code. You need git for this. Leave the downloaded folder where it is, because Claude Code uses it. Your options go back to their defaults.

The older version will show **↑ Update**, but that button can't work from this folder. To come back to the newest version, run these and restart:

```
claude plugin uninstall prompt-bar@prompt-bar-share
claude plugin marketplace remove prompt-bar-share
claude plugin install prompt-bar --marketplace LegacyGH7/prompt-bar
```

</details>

## Where it works

| | |
|---|---|
| Desktop app, Code tab (Windows) | I use it every day, with and without the frame |
| Terminal | works, as one row of text. The buttons have keys too |
| VS Code and phone | the framed bar. My automatic tests cover it |
| macOS and Linux | nothing in the bar depends on Windows, but I haven't used it there. Tell me if something is off |

**Keys, terminal only:** press Ctrl+X, then Tab, then `f` for Fix Text, `m` for Master prompt, `a` for Standard / Advanced, `u` for Undo, `r` for a rewrite that is waiting, or `c` to fold the bar. The bar without a frame needs a mouse.

## Good to know

- **The bar is gone while you write a long draft in the terminal.** Some terminals show Claude Code inline, as part of the normal scrolling text. There, a draft taller than the window pushes the bar up out of view, and a plugin can't change that. It's back when the draft is shorter. Typing `/tui fullscreen` in Claude Code switches to its full-screen view, where the bar stays in sight.
- **Pasted text.** A long paste shows up as `[Pasted text #1 +26 lines]`, and that's all the buttons can see. They work on the words around it and leave the paste alone. Paste the same text again to unfold it.
- **Frame off, very busy computer.** The bar can disappear for a moment. It comes back by itself, usually within seconds. If the computer stays busy, it keeps trying every half minute. If the bar stays away, turn the `frame` option on.
- **Typing right as the new text goes in.** You can lose those few letters, and I can't prevent that from a plugin. Undo brings back your draft from before you pressed the button.
- **In a narrow window** the bar drops parts one by one, and the two buttons go last. In VS Code and on the phone it wraps to a second line instead, and so does the framed bar in a very narrow desktop window.

## Privacy and usage

Fix Text and Master prompt run on your own Claude plan, and only when you press them. Fix Text sends Claude your draft. Master prompt also sends up to six recent messages of the chat.

Once a day the bar asks GitHub if there's a new version. If GitHub doesn't answer, it tries again in your next chat or within the hour. GitHub gets nothing about you or your chats. You can turn this off with the `updates` option.

## If something goes wrong

- **"Source doesn't match" when you install?** You already have the bar, from before this page was renamed. You don't need to install it again: use the two commands under [Update](#update).
- **No bar?** Restart Claude Code, or update it if it is older than 2.1.333. If the bar went missing after Claude Code updated itself, update the bar by hand with the two commands under [Update](#update). Still nothing? [Open an issue](https://github.com/LegacyGH7/prompt-bar/issues) with your Claude Code version. If you see only a small ▸, the bar is folded: click it.
- **"Your draft was left as it is"?** The message says why. Usually the new text would have changed something you wrote, so the bar didn't use it. You can read it in the chat, or press again for another try. In the terminal, `↷` puts Fix Text's version in the box if you want it after all.
- **A number in the message?** 429 means you reached a usage limit: wait for it to reset. 403 or 404 means the chosen model isn't available to you: pick another one ([Options](#options)), then start a new chat. 401 means you need to sign in to Claude again.
- **Too slow?** Set `effort` (or `advancedEffort`) to `low`, or pick a quicker model such as Sonnet.

Found a bug or want something added? [Open an issue](https://github.com/LegacyGH7/prompt-bar/issues). Tell me where you use the bar and what it said, but leave out anything private.

## Remove it

Run this in a terminal:

```
claude plugin uninstall prompt-bar@prompt-bar-share
```

New versions and other mods: [@randomaimods on TikTok](https://www.tiktok.com/@randomaimods).

MIT licence. Not made by Anthropic or OpenAI.
