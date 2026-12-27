# Prompt Bar for Claude Code and Codex

I type fast and my prompts come out messy, so I made two buttons for that. **Fix Text** cleans up what you typed. **Master prompt** turns it into a much better prompt. You read the result and send it yourself.

**[Get it for Claude Code](#prompt-bar-for-claude-code)** · **[Get it for Codex](#prompt-bar-for-codex)** · [See both on TikTok](https://www.tiktok.com/@randomaimods/video/7723674988179377429)

## Prompt Bar for Claude Code

![A messy prompt is typed and Fix Text turns it into a clean list. Undo brings the words back. The arrow on Master prompt offers Standard and Advanced; Advanced writes a full brief that keeps "don't change the colors". Model/Effort opens a panel with a model and a reasoning level for Fix Text, Master prompt and Advanced](images/demo.gif)

<details>
<summary>Watch it with sound (39 seconds)</summary>

https://github.com/user-attachments/assets/1d91b689-c798-4dda-9c06-7006e88b607a

What the buttons write in the demo is real, I only cut out the waiting.

</details>

### Install

Run this in a terminal, then restart Claude Code:

```
claude plugin install prompt-bar --marketplace LegacyGH7/prompt-bar
```

No terminal? In the desktop app, click **+** next to the prompt box, then **Plugins**, **Add marketplace**, and enter `LegacyGH7/prompt-bar`. Then click **Add plugin** and restart the app.

It works in the desktop app, the terminal and VS Code, from Claude Code 2.1.333. I use the desktop app on Windows every day. VS Code is only covered by my automatic tests, and I haven't tried a Mac or Linux.

### The two buttons

**Fix Text** fixes your spelling and grammar and splits several requests into a list. It doesn't add anything. This:

> i like the new menu, can the font be bigger and whats the diffrence betwen the to builds

becomes this:

> I like the new menu.
> 1. Can the font be bigger?
> 2. What's the difference between the two builds?

**Master prompt** rewrites a short draft into a fuller prompt and fills in things you left out, like where to start and how to check the result. It has two modes:

| | Standard | Advanced |
|---|---|---|
| What you get | a short, clear prompt | a full brief, the way an expert in that field would ask for it |
| Good for | everyday requests and small fixes | big jobs, long drafts, and work outside your own field |
| Takes | around 20 seconds | about the same, now and then a minute |

The first time, it asks which one you want. To change it later, click the small arrow on the button. The terminal starts with Standard, and there you switch with `⇄`.

Changed your mind? Press **■ Stop** while it works, or the Undo arrow beside the button after that.

It tries to keep rules like "don't delete anything". If the rewrite forgets one, the bar adds yours back at the end. It won't catch everything, so read the prompt before you send it.

### The rest of the bar

![The bar in the desktop app: the arrow that folds it away, three rings, the cache timer, Model/Effort, Fix Text and Master prompt with their Undo arrows, and Side chat. The panel for choosing Standard or Advanced is open above Master prompt](images/prompt-bar.png)

| On the bar | What it does |
|---|---|
| ctx | how full the current chat is |
| 5h and 7d | how much of your 5-hour and 7-day usage limits you've used |
| cache | how long Claude keeps your chat ready. After that, your next message uses more of your limits |
| Model/Effort | the model and reasoning level for each button, and dark or light colors |
| Side chat | puts `/btw` in front of your draft. Press Enter and it opens in a side chat |
| ↑ Update | shows up when there's a new version. One click installs it |

This is the bar in the desktop app. The terminal and VS Code have a simpler row, without Model/Effort and Side chat.

**Is your app in light mode?** Press **Model/Effort**, then **Light**. In a smaller window that button is just **≡**. If you don't see it, make the window wider.

The [full guide](prompt-bar/README.md) has the options, the terminal keys, a version with a frame, and how to remove the bar or go back to an older version.

## Prompt Bar for Codex

![Show tabs opens the side panel and Prompt Bar is chosen there. A messy draft is typed in the panel and Fix Text turns it into a clean list. One click puts the list in the Codex message box. Master prompt in Advanced writes a full brief that keeps "don't change the colors". Undo, Redo and Model/Effort follow](images/codex-demo.gif)

<details>
<summary>Watch it with sound (47 seconds)</summary>

https://github.com/user-attachments/assets/a08a44f7-1a4e-4d57-aacd-50df9641a776

What GPT writes in the demo is real, I only cut out the waiting. I could only record the panel itself, so I drew the app around it and the list for choosing the effort.

</details>

### Install

1. In the ChatGPT desktop app, open **Plugins** and choose **Add plugin marketplace**.
2. Enter `LegacyGH7/prompt-bar` and add it.
3. Install **Prompt Bar** from that marketplace and restart the app.
4. Open a chat where you've already sent a message. Press **Show tabs** at the top right. If you see other tabs there, press **+**. On the **New tab** page, choose **Prompt Bar**. If it isn't there, look under **…**.

It has the same two buttons, in a panel beside your chat. In Codex, a plugin can't read or replace what is in the message box. So you write in the panel, and **Put in message box** adds the text there for you. I use it on Windows. There's a Mac version too, but nobody has tried it yet.

The [Codex guide](prompt-bar-codex/README.md) has the keys, the command line install and the costs.

## Privacy and usage

The buttons run on your own account, only when you press them, and use some of your limits. In Codex with an API key, you pay OpenAI for each press. Fix Text sends your draft. Master prompt also sends up to six recent messages of the chat. Nothing goes to me.

Once a day, the bar in Claude Code asks GitHub if there's a new version. That sends nothing about you, and you can turn it off with the `updates` option.

## Help

If **↑ Update** doesn't work in Claude Code, run these two and restart:

```
claude plugin marketplace update prompt-bar-share
claude plugin update prompt-bar@prompt-bar-share
```

Something wrong, or an idea? Look at [If something goes wrong](prompt-bar/README.md#if-something-goes-wrong) or [open an issue](https://github.com/LegacyGH7/prompt-bar/issues). What changed in each version: [Claude Code](CHANGELOG.md), [Codex](prompt-bar-codex/CHANGELOG.md).

More from me: [@randomaimods on TikTok](https://www.tiktok.com/@randomaimods). MIT licence. Not made by Anthropic or OpenAI.
