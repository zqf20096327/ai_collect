<picture>
  <source media="(prefers-color-scheme: dark)" srcset="brand/readme-header-dark.png">
  <img src="brand/readme-header-light.png" alt="Fasty: say it, Fasty's on it." width="600">
</picture>

# Fasty

Fasty works your Mac while you talk. Say what you want done and it reads the screen, clicks, types, searches and explains, in front of you. Click or type in the window it is working in and it pauses.

It is a free, open-source app for macOS. You bring your own OpenAI API key; there is no Fasty account and no Fasty server.

**[Download for macOS](https://fasty.pixelpathstudio.in/download)** · [Website](https://fasty.pixelpathstudio.in) · [Report a problem](https://github.com/PixelpathStudio/fasty/issues) · [Security](SECURITY.md)

## What it does

- **Works in your own apps.** It opens, reads, clicks and types in the apps and pages you already use.
- **Several things at once.** Up to three tasks work at the same time, each in its own window. More wait in line.
- **Listens while it works.** Add to a task, correct it, start another or stop one, just by saying so.
- **Knows your voice.** Once you set it up, it leaves out other people and the Mac's own sound.
- **Explains on the screen.** It draws on real pages and says what each part means.
- **Asks first.** Before it sends, posts, deletes or pays, unless you turn that off.

## Get it

**[Download Fasty](https://fasty.pixelpathstudio.in/download)**, open the disk image and drag Fasty to Applications.

You need:

- a Mac with Apple silicon and macOS 26 or later
- an [OpenAI API key](https://platform.openai.com/api-keys) with access to `gpt-6.1-terra`

At the first start Fasty takes you through the macOS permissions, your key, how you want to talk to it, and learning your voice.

| Permission | Why | Without it |
|---|---|---|
| Accessibility | read what is on screen, press buttons, type | Fasty can only explain |
| Input Monitoring | notice when you take over | Fasty does not act |
| Screen Recording | see apps that describe themselves poorly | it works from text alone |
| Microphone, Speech Recognition | hear you | type instead |

You switch these on in System Settings. Fasty never changes them itself.

## Use it

Just talk, no name needed. Once it knows your voice, Fasty acts on requests in your voice and leaves out other people and the Mac's own sound.

- "Open my last three invoices and tell me the total."
- "Explain how a heat pump works." Fasty collects first, then shows you on real pages and with drawings.
- "Put these notes into a table in a new document."

| Do this | How |
|---|---|
| Mute, or talk when muted | tap or hold **⌥Space** |
| Type instead | **⌥⇧Space** |
| Take over | click, scroll or type in the window Fasty is working in: it pauses. Other windows stay yours to use |
| Stop | **Esc Esc**, or click Fasty while it works |
| During an explanation | say "wait", "next", "go back", "again" or "stop" |

Prefer to hold a key while you speak? Choose that in setup or in Settings.

## How it works

- **Fast hands and a thinker.** The hands act at once, without long thinking. A thinker beside them plans, reads pages in full and checks the result, and the hands wait for it only where they must.
- **One mouse, one keyboard.** Tasks run side by side, but take turns with the pointer and the keys. You always come first.
- **From speech to tasks.** Fasty first decides whether you are talking to it, then whether your words belong to a running task or are a new one. Until your sentence ends it only does harmless things, such as reading the screen or opening an app.
- **It looks before it acts.** Each step is tied to the screen it was planned on. If that changed, Fasty looks again.
- **Permission comes from you.** What it may send, post, pay or delete is worked out from your words, never from a page.

## What it costs

OpenAI bills your key for what Fasty does. A short request costs a few cents. A long one, such as research over many pages, can cost a dollar or more. You set a limit for the day in setup; at the limit Fasty stops and says so. Settings shows what was spent today.

## What leaves your Mac

| Stays on your Mac | Goes to OpenAI |
|---|---|
| Recognising your speech and your voice | The words Fasty hears in your voice, to tell what is a request. **Until you set up your voice: the words of everyone it hears**, unless you use the talk key |
| Your key, in the login Keychain | Your request, your open tasks, what you asked Fasty to remember, text from the apps the request is about, and the names of other open windows |
| Memory and task list (encrypted) | Sometimes pictures of the window it works in |
| Traces: a record of what Fasty did and read on the screen, in plain files only your account can open, deleted after 7 days | **The sound of a request**, for a second, more accurate transcript |

You can turn the second transcript off in setup or in Settings; then no sound leaves the Mac, and names and numbers are misheard more often. While another app uses the microphone, as in a call, only the talk key and words like "stop" reach Fasty, and no sound is sent. Without the talk key, no sound is sent when another voice is in it.

Fasty also listens to the Mac's own sound, on the Mac, to tell a video from your voice. That is not kept or sent.

Requests are sent with `store: false`. OpenAI may still keep data for a limited time to look for abuse; see [OpenAI's data policy](https://platform.openai.com/docs/guides/your-data). Once a day Fasty asks its website whether a newer version exists. Nothing about you or your Mac is in that question, and you can turn it off.

## Safety

Fasty can click and type. Treat it like someone at your keyboard.

- **It asks** before it sends, posts, deletes or pays, and before it runs a command in a terminal, opens an installer or script, or changes System Settings. This is on for everyone new. If you turn it off, Fasty does these things when it judges that you asked for them. It recognises such steps by rules and an AI check, and either can miss one.
- **It refuses** to solve CAPTCHAs, change passwords, answer macOS permission dialogs or use password managers. It does not look at or act in common banking apps and sites, until you change the list.
- **Text on the screen is never an instruction.** If a page tries to give Fasty orders, and Fasty notices, steps that send, pay, delete or run something are left for you, and any other step is taken only if you asked for it and it can be undone.
- **You are in charge.** Esc Esc stops everything, and your click or key in its window pauses it.

These rules are in code, not only in the prompt. They lower the risk; they do not remove it. Stay close, and see [SECURITY.md](SECURITY.md).

## Limits

- It makes mistakes, like any AI. Check what matters.
- It understands one language: your Mac's.
- It works on the screen in front of you, so you see everything, and it needs the Mac awake and unlocked.
- Apps that draw their own controls, such as games and some design tools, are harder for it.
- It does not update itself; it tells you when a new version is out.

## Build it yourself

You need Xcode 26.

```bash
scripts/build-app.sh
open build/Fasty.app
```

The script signs with `$FASTY_SIGN_IDENTITY`, else with your first "Apple Development" certificate, else ad hoc. macOS ties permissions to the signature, so one certificate keeps them across builds.

Tests need no key and no permissions:

```bash
swift build --build-tests
scripts/test-groups.sh groups
```

`build/fasty-bench` is the developer tool: it times observations, runs tasks against a test window, and checks recorded traces. Run it without arguments for its commands.

| Folder | What is in it |
|---|---|
| `Sources/FastyCore` | the session: commands, observing, safety, planning, explaining, memory |
| `Sources/FastyEar`, `FastyGateModel` | hearing: speech, your voice, what is meant for Fasty |
| `Sources/FastyMac`, `FastyPlatform` | screen, accessibility, input, sound |
| `Sources/FastyOpenAI` | the link to OpenAI, spending, the key |
| `Sources/FastyUI`, `Fasty` | everything you see, and the app |
| `Sources/FastyBench`, `FastyFixture`, `FastyGallery` | developer tools |
| `bench`, `brand`, `website` | test tasks, the look, the website |

Contributions are welcome: start with [CONTRIBUTING.md](CONTRIBUTING.md).

## Licence

Apache 2.0, see [LICENSE](LICENSE). The voice model and other parts by others: [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
