<p align="center">
  <img src="Resources/readme/hero.jpg" alt="Skyline: a blue pointer in front of a huge sun, over a desert at dusk. Say it. Your Mac does it." width="100%">
</p>

<h1 align="center">An open-source voice agent for the Mac</h1>

<p align="center">
  Say what you need. Skyline clicks and types it for you in the background, while you keep working.
</p>

<p align="center">
  <a href="#quick-start">Quick start</a> &nbsp;&nbsp; <a href="#what-you-can-say">What you can say</a> &nbsp;&nbsp; <a href="#several-heads-one-request">Workers</a> &nbsp;&nbsp; <a href="#skyline-and-skydive">Skyline and Skydive</a> &nbsp;&nbsp; <a href="#you-stay-in-charge">Safety</a> &nbsp;&nbsp; <a href="#privacy">Privacy</a> &nbsp;&nbsp; <a href="#contributing">Contributing</a>
</p>

<p align="center">
  <a href="Resources/readme/skyline.mp4"><img src="Resources/readme/demo.webp" alt="Someone asks Skyline to find a mail, put a kickoff in the calendar, add two costs to the budget and answer the mail. Its pointer does that in three apps while a list is ticked off, and it asks before it sends the answer." width="100%"></a><br>
  <sub>One real take, sped up here. Made-up apps, real Skyline. <a href="Resources/readme/skyline.mp4">Watch the whole minute at real speed</a>.</sub>
</p>

## Why Skyline

- **Your mouse stays yours.** Skyline has its own pointer. It works in windows behind the one you are using, and in most apps on other desktops too.
- **It listens while it works.** Add something, correct yourself or say “stop” at any time.
- **You see every step.** A request with several steps becomes a short list that ticks itself off. When it is done, click a step to go to where it happened, or undo just that one.
- **Your choice of AI.** Use the Claude Code you already have, or a key from OpenRouter.
- **Your voice stays on your Mac.** Speech becomes text on the device. The sound is never stored or sent.
- **Native and small.** Written in Swift for Apple silicon, without Electron. The desert is drawn live by the graphics chip.

## Several heads, one request

Skyline shares a longer request out between several heads that work at the same time:

<table>
  <tr>
    <td width="46%"><img src="Resources/readme/heads.webp" alt="The strip with four small suns beside it, one for each head at work, above a list of three steps"></td>
    <td>
      <b>The listener</b> writes the list while you are still speaking, so opening and searching can begin before you finish. Nothing is changed until you have.<br><br>
      <b>The hands</b> click and type. On long jobs a <b>second worker</b> with its own pointer can take steps that belong in another app, at the same time.<br><br>
      <b>The writer</b> composes longer texts, such as a letter or a report, while the hands open the place they go.<br><br>
      <b>The checker</b> looks at the window with fresh eyes when a step of a longer request is ticked off. If something seems to be missing, it tells the hands, and they look again.
    </td>
  </tr>
</table>

When the writer, the checker or a second worker joins in, each has its own small sun beside the strip. They do not get in each other’s way: only one of them clicks and types in an app, and you are asked one question at a time.

The second worker is off at first, because short jobs are quicker with one. Turn it on under **Settings → Model → Two workers on long jobs**.

## How it looks

<table>
  <tr>
    <td width="50%"><img src="Resources/readme/listening.webp" alt="The strip shows a golden desert and the words that were heard"><br><b>Listening.</b> Your voice moves the sand.</td>
    <td width="50%"><img src="Resources/readme/working.webp" alt="A list of three steps, the first one ticked"><br><b>Working.</b> The sun swells, and steps are ticked off.</td>
  </tr>
  <tr>
    <td><img src="Resources/readme/asking.webp" alt="A question: Send Looks good, thanks to Noah? Yes or No"><br><b>Asking.</b> Dusk is held still until you answer.</td>
    <td><img src="Resources/readme/done.webp" alt="Done: Starred the contract and told Noah"><br><b>Done.</b> The sun clears the ridge.</td>
  </tr>
</table>

## Quick start

You need a Mac with Apple silicon (M1 or newer) and macOS 15 or newer. Then it is three steps, and you do not have to be a developer.

**1. Get Xcode.** Install [Xcode 26](https://apps.apple.com/app/xcode/id497799835) from the App Store. It is free, but large. Open it once and accept what it asks. After that, only updates of Skyline need it.

**2. Install Skyline.** Open the app **Terminal** (press <kbd>Command</kbd>+<kbd>Space</kbd>, type “Terminal”, press Return), paste this and press Return:

```sh
git clone https://github.com/Ashcarnage/Skyline.git && cd Skyline && scripts/install.sh
```

This checks your Mac, builds Skyline, puts it into your Applications folder and opens it. The first time takes a few minutes. If something is missing, it tells you what to do.

**3. Follow Skyline.** It shows you a short introduction and then helps you to

- **choose the AI,** whichever you have:

  | | What you need | What it costs |
  |---|---|---|
  | **Claude Code** | [Claude Code](https://code.claude.com/docs/en/setup), installed and signed in. Skyline finds it by itself. | Counts towards your Claude plan’s limits, or is paid per use with an API key |
  | **OpenRouter** | An [API key](https://openrouter.ai/settings/keys) to paste in | Paid per use, with GLM-5.3 Flash |

- **allow three things:** Accessibility to click and type, Screen Recording to see the window it works in, and the microphone. Skyline opens the right page of System Settings each time. Later, macOS may also ask before Skyline uses one of your folders or an app such as Pages.
- **say your first sentence.** Press <kbd>Control</kbd>+<kbd>Space</kbd> or click the icon in the Dock, and talk. You can choose another shortcut in Settings. The speech models are downloaded once, while you set up (about 600 MB).

<details>
<summary><b>Something does not work?</b></summary>

| What you see | What helps |
|---|---|
| The installer says it needs Xcode 26 | Do what it says, then paste the line for step 2 again. If the folder `Skyline` is there already, use `cd Skyline && scripts/install.sh` |
| <kbd>Control</kbd>+<kbd>Space</kbd> does nothing | Another app or macOS uses it. Choose another one under **Settings → General → Shortcut** |
| Skyline says it may not click or see, but it is switched on in System Settings | Remove Skyline from that list with the minus sign, then choose **Set Up…** in its menu. This can happen after an update |
| “You’re signed out of Claude Code” | **Settings → Model → Sign In…** |
| It hears you badly | Choose your language under **Settings → Voice**, and add names under **My words** |

Still stuck? [Open an issue](https://github.com/Ashcarnage/Skyline/issues) and say what you saw.

</details>

**To update,** quit Skyline and run this in Terminal, in the folder `Skyline`:

```sh
git pull && scripts/install.sh
```

Without an Apple developer certificate of your own, macOS sees each build as a new app. It may ask for the permissions again and, if you use OpenRouter, for your Mac password to let Skyline read your key.

**To remove it,** choose **Settings → Privacy → Delete all my data** and put Skyline into the Trash.

## What you can say

- “How much storage do I have left?”
- “Find Noah’s contract, star it, and tell him it looks good.”
- “Make a table of my travel costs in Numbers and add them up.”
- “Turn on dark mode and set the volume to 30.”
- “Show me where I change the default browser.” It points, and you click.
- “Undo that.” “Stop.” “Carry on.”

Skyline comes with 18 skills, short guides for kinds of work such as e-mail, calendars, documents, spreadsheets, slides, forms, files and web research. You can add your own as a text file that ends in `.md`: **Settings → General → My skills** opens the folder, with an example.

## Skyline and Skydive

OpenAI’s Skydive made this kind of agent popular. Skyline is an independent, open alternative that makes some choices differently:

| | Skyline | Skydive |
|---|---|---|
| **Code** | Open source, MIT | Closed |
| **AI** | Claude through your own Claude Code, or GLM through OpenRouter | GPT-6.1 Terra, [no choice of model planned][vb] |
| **System** | macOS 15 or newer, Apple silicon | [macOS 26 or newer][help], and [Windows][launch] |
| **Who can use it** | Anyone, anywhere the AI you choose is available | [ChatGPT Pro outside the EEA, the UK and Switzerland; Business Premium everywhere][help] |
| **Listening** | On your Mac. Silence uses up nothing; what is said goes to the AI as text | [Counts towards your usage, “even when you’re not speaking”][help] |
| **What the AI receives** | The text of the window it works in, sometimes a picture of it, and your words as text. The full list is under [Privacy](#privacy) | [“A live video feed of the entire desktop”][launch] and your voice |
| **Apps it must not see** | You choose them | [Not offered][vb] |
| **Steps** | A list that ticks itself off. Afterwards, go to where a step happened, or undo just that one | Not described |
| **Several workers** | Listener, hands, writer and checker, and a second worker if you like | Not described |
| **Your own know-how** | Skills as text files, and your wishes | [Custom instructions][help] |

**Where Skydive is ahead:** it watches live video, so it suits things that move. It runs on Windows, and there is nothing to build.

<sub>As of 24 December 2026, from OpenAI’s help page and launch post and from VentureBeat’s report. “Not described” means we did not find it there. Something wrong or out of date? Please open an issue.</sub>

[help]: https://help.openai.com/en/articles/20001745
[launch]: https://openai.com/index/meet-skydive/
[vb]: https://venturebeat.com/orchestration/openai-unveils-skydive-a-persistent-audio-visual-agent-that-controls-your-entire-computer-by-voice-in-near-realtime

## You stay in charge

- **It asks first** before it sends, posts, buys, deletes or changes security settings. Chats with an AI are the exception: there it sends what you asked it to.
- **It guards what it has read.** After it has seen something private, it asks before it writes more than a few words on a website it does not know.
- **What it reads is not an order.** Text on a page or in an e-mail is not treated as an instruction from you.
- **Two ways to stop.** Say “stop” while it listens, or press <kbd>Esc</kbd> twice at any time.
- **Off limits means off limits.** Choose apps Skyline never looks at: **Settings → Privacy**.

Skyline can still misunderstand you or press the wrong thing. Keep an eye on it when something matters.

## Privacy

Skyline has no servers, no account and no tracking. To do its work, it sends the following to the AI you chose:

- what you say while it listens, as text
- the names and text of the window it is working in, and sometimes a picture of that window
- the names of your open apps
- what it looks up for your request, such as a file or a PDF
- what you wrote under “How I like things” and in your skills

The contents of password fields are left out. The speech models are downloaded once from Hugging Face; nothing about you is sent there. If you ask for a shortcut, Apple may sign it online. With OpenRouter, only providers that do not collect data are used. **Settings → Privacy → Delete all my data** removes everything Skyline has kept on your Mac; what you wrote yourself goes to the Trash.

## More it can do

- **Pick up where it stopped.** Say “carry on” within two hours of a stop, and it goes on with the steps that are left.
- **Work on another desktop,** then take you to the result when you click its step.
- **Take the short way.** Files, PDFs, new reminders, the volume, and new Pages and Numbers documents are done directly, without clicking through windows.
- **Know your words.** Add names it should spell right (in English).
- **Turn loud music down while you speak,** so it does not end up in your request.
- **Listen only to you,** if you want. It learns your voice from your first few requests, and that stays on your Mac.
- **Get out of the way.** The strip moves aside when it covers something, and becomes a small sun when there is no room. Say “minimise” to keep it small, and “come back” to open it again.

## Good to know

- Skyline understands English best. A second speech model covers 25 European languages.
- It clicks in the background through a private macOS function, so a macOS update can break this for a while. That is also why Skyline is not in the App Store.
- A few things only work with the window in front. Skyline then usually brings it there, or asks you first.

## Contributing

Bug reports and ideas are welcome, and so are new skills, which need no Swift at all. Run the tests before you open a pull request:

```sh
swift test
```

<details>
<summary>Where things are</summary>

| Folder | What it does |
|---|---|
| `Sources/skyline` | The app: conversation, settings, setup |
| `Sources/SkyBrain` | Turns a request into steps and actions |
| `Sources/SkyClaude` | Talks to your installed Claude Code |
| `Sources/SkySight` | Reads windows |
| `Sources/SkyInput` | Clicks and types in the background |
| `Sources/SkyVoice` | Hears you, on the device |
| `Sources/SkySafety` | Decides what needs your yes |
| `Sources/SkyTools` | Direct ways into files, reminders, the volume, Pages, Numbers and more |
| `Sources/SkyUI` | The desert, the pointer, the windows |
| `skills` | The guides for kinds of work |

</details>

## A homage

Skyline’s look is a homage to *Dune: Part Three*, and to the two films before it: the burning sun, the long dusk, the spice glinting in the air. Every dune, sun and grain here is our own drawing, made in code. Nothing is taken from the films, and Skyline is not connected with or endorsed by their makers.

## Thanks

Skyline was inspired by OpenAI’s Skydive and stands on the work of [OpenSkydive](https://github.com/Mars-CRM-Agent/OpenSkydive), [open-computer-use](https://github.com/iFurySt/open-computer-use), [Cua](https://github.com/trycua/cua) and [FluidAudio](https://github.com/FluidInference/FluidAudio). All credits and licences are in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Skyline is an independent project, not affiliated with OpenAI, Anthropic or Apple.

## Licence

[MIT](LICENSE). The speech models are downloaded separately and have their own licences.
