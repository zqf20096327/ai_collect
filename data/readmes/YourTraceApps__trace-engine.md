<div align="center">

<img src="docs/images/logo.png" width="96" alt="">

# Trace Engine

**Connect the computers you own, and use them as one.**

Free and open source, for Mac, Windows and Linux.

[**Download**](https://github.com/YourTraceApps/trace-engine/releases/latest) · [Guide](docs/guide.md) · [For developers](#for-developers) · [Roadmap](ROADMAP.md) · [Website](https://www.yourtraceapp.com/engine/)

</div>

![Trace Engine on a Mac connected to a Mac mini, a PC and a home server, with Blender running on the Mac mini and Firefox on the home server](docs/images/hero.png)

Your laptop is out of memory while the Mac mini in the next room sits idle.
Trace Engine connects them, so your laptop can use its memory, processor,
graphics and storage too.

Whoever is using a computer comes first. Each one has its own rules for when it
helps, and a laptop starts out helping only while it's plugged in and nobody is
using it.

## What's inside

<table>
<tr>
<td width="50%" valign="top">

<img src="docs/images/part-computers.png" alt="The Computers page: four computers with their processors, memory and storage added up">

**Computers**<br>Everything you own, added up, with what each computer is doing right now. This is where you connect them and set when each one helps.

</td>
<td width="50%" valign="top">

<img src="docs/images/part-apps.png" alt="The Apps page: Blender runs on a Mac mini, and Firefox, LibreOffice and Obsidian on a home server">

**Apps**<br>Choose which computer each app runs on. Its window opens in front of you, from its usual icon, and the other computer does the work.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/images/part-storage.png" alt="The storage list: a PC and a home server, each with a button to open its folder in Finder">

**Storage**<br>Open a folder on another computer like a drive, and keep your big files there.

</td>
<td width="50%" valign="top">

<img src="docs/images/part-models.png" alt="The AI Models page: the model in use is on the home server, with others on this Mac">

**AI Models**<br>Use a model on any of your computers as if it were on this one. A model too big for one can be split between up to four.

</td>
</tr>
<tr>
<td width="50%" valign="top">

<img src="docs/images/part-activity.png" alt="The Activity page: a week of apps, answers and jobs as a bar chart">

**Activity**<br>See which computer did what: the apps you opened, the answers you got and the jobs you ran.

</td>
<td width="50%" valign="top">

<img src="docs/images/part-approve.png" alt="Trace Engine asking whether an app called Study Notes may connect, with the code TULIP-42">

**Connected apps**<br>Other apps can ask to use your computers. You approve each one once, and can take it away at any time.

</td>
</tr>
</table>

<sub>The app's own screens, with example computers.</sub>

**And for big jobs:** hand it thousands of files, and every free computer takes
some. [Run your own program](#for-developers) on all of them, or let an app do it.

## Get started

**1. Install it on two computers.**

| | [Download](https://github.com/YourTraceApps/trace-engine/releases/latest) | Then |
|---|---|---|
| **Mac**<br>Apple silicon, macOS 26 | `.dmg` | Drag Trace Engine to Applications. |
| **Windows**<br>10 or 11 | `windows.zip` | Extract it and open `TraceEngine.exe`. It isn't signed yet, so choose **More info**, then **Run anyway**. |
| **Linux**<br>desktop | `linux-….tar.gz` | Unpack it and run `./install.sh`. |

Got a server with no screen? [Add it over SSH](docs/guide.md#a-linux-server) from your Mac or a terminal.

**2. Connect them.** On the same network, open **Settings › Computers** and press
**Connect**. Check both show the same code, and approve it on each.

<img src="docs/images/part-connect.png" width="420" alt="Is Mac mini showing this code? W3P-HKT, with the buttons Cancel and Codes Match">

**3. Move something.** Open **Settings › Apps** and choose where an app runs. Apps
can run on your Macs and Linux computers.

The [guide](docs/guide.md) covers the rest: storage, AI models, servers, and
which versions work together.

## For developers

**Let your app use someone's computers.** They press Connect Trace and approve it
once. Your app gets its own key, and works with any OpenAI client:

```python
from openai import OpenAI
from trace_connect import connect  # one file, from kit/python

base_url, key = connect("My App", on_code=print)  # shows the code to approve
ai = OpenAI(base_url=base_url, api_key=key)
```

[The kit](kit/README.md) has the button for SwiftUI, and the same steps for
Python and TypeScript.

**Run your own program on all of them.** Build it for WebAssembly, and one build
runs everywhere, sealed off from your files and the network:

```sh
trace-engine run search.wasm --each papers/*.txt --out found
```

That command comes with the Linux server version. Apps can do the same.
[More about jobs](docs/jobs.md)

## Private by design

- Your computers talk to each other directly, over an encrypted connection, and only after you approve each one.
- Prompts, answers and keys are never logged. [What it keeps](docs/guide.md#what-it-keeps)
- AI runs on your own computers. Online models are off until you add a key.

AI models run through [Ollama](https://ollama.com), which has its own local port
that other programs on your computer can use.
[How it all works](docs/how-it-works.md) · [Report a security problem privately](https://github.com/YourTraceApps/trace-engine/security/advisories/new)

## Contribute

Trace Engine is new, and trying it on your own mix of computers is one of the most
useful things you can do. [Tell us what broke](https://github.com/YourTraceApps/trace-engine/issues/new/choose),
or pick something from [the ideas list](IDEAS.md).
[CONTRIBUTING.md](CONTRIBUTING.md) covers building and testing.

## Licence

[Apache 2.0](LICENSE), with [third-party notices](THIRD_PARTY_NOTICES.md). This is
the whole free Trace Engine. A paid edition for offices is
[built on top of it](docs/extending.md).
