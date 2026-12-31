<div align="center">

<img src="landing/public/icon.svg" width="72" alt="">

# Lovablood

**Vibe coding. With a little blood. 🩸**

Describe an app. Get one that works, built on your own computer with the AI you already have.<br>
Open source, MIT licensed. No account, no credits.

[lovablood.dev](https://lovablood.dev) · [Try it](#try-it) · [Example apps](examples/README.md) · [What works today](docs/support.md)

<img src="docs/images/studio.gif" width="900" alt="Lovablood checks, tests and builds an app that settles what's for dinner. Then someone points at its title and changes the words.">

<sub>Real time, not sped up. This is the bundled Duel example, so its code was already written. The checks, the tests, the build and the app are real.</sub>

</div>

## Try it

    curl -fsSL https://lovablood.dev/install.sh | bash

On a **Mac**, start [Docker Desktop](https://www.docker.com/products/docker-desktop/) first: Lovablood runs inside it. On **Ubuntu and Debian** it builds right on your computer. You can [read the script](install.sh) before you run it.

Then type `lob`, open <http://localhost:4600> and press **Try the Duel example**. You don't need an AI for that one, or for the other finished apps under **Examples**: each opens as a project of your own. When you're ready for your own idea, connect a model and ask for something:

> *A tip splitter for a dinner with friends: the bill, a tip choice, and uneven shares per person.*

> *A pour-over coffee timer. I choose the grams of coffee, and it walks me through each pour.*

The first app someone built with it was a wheel that picks who's buying coffee. It took one request.

Rather not touch a terminal? Tell your coding agent *"Set up lovablood.dev for me."*

<details>
<summary><b>Every <code>lob</code> command</b></summary>

    lob              # start it on http://localhost:4600
    lob stop         # stop it
    lob claude       # sign in to Claude Code in a terminal; the app can do it too
    lob gcloud       # sign in to Google Cloud, only if you want Publish
    lob doctor       # find what is wrong, and how to fix it
    lob version
    lob update       # get the newest release
    lob uninstall    # remove it and keep your projects

`lob` is short for `lovablood`, which works too. While there is no release yet, `lob update` gets the newest code.

</details>

<details>
<summary><b>Install by hand, with Docker</b> (any Mac, Intel included)</summary>

Install [Docker Desktop](https://www.docker.com/products/docker-desktop/), then:

    git clone https://github.com/adirbenyossef/lovablood && cd lovablood
    scripts/docker.sh            # the first time takes several minutes, then http://localhost:4600
    scripts/docker.sh claude     # sign in to Claude Code in a terminal; the app can do it too
    scripts/docker.sh gcloud     # sign in to Google Cloud, once, only if you want Publish

Your projects and sign-ins stay in a Docker volume on your computer. `scripts/docker.sh stop` stops it, and `scripts/docker.sh update` rebuilds it after a `git pull`.

</details>

<details>
<summary><b>Install by hand, without Docker</b> (Linux, or macOS 15+ on Apple Silicon)</summary>

The macOS way has worked for [one person so far](docs/support.md#a-mac-with-apple-silicon). Blood has no compiler for Intel Macs.

    # Ubuntu / Debian
    sudo apt install git curl perl procps clang lld bubblewrap tzdata
    # macOS
    xcode-select --install && brew install llvm lld

    git clone https://github.com/adirbenyossef/lovablood && cd lovablood
    scripts/install-blood.sh     # Blood 0.0.28, from Blood's own release
    scripts/build.sh
    dist/lovablood               # http://localhost:4600

</details>

## It has to work before it counts

An AI will happily tell you it's done. Lovablood checks.

Every change goes through the compiler, the app's own tests, a test that presses every control on the first screen, and a build. If something fails, the AI gets the errors and tries again. If it never gets there, you still have the last version that worked.

![The timeline of one build: three files written, then types and ownership, tests and build, each passed with its time](docs/images/timeline.png)

## What you can do with it

- **Point at it.** Press Select beside the box and click anything. [Veintap](https://github.com/Traves-Theberge/veintap) finds the file, the line and the function that drew it, and they go along with your next request. Or press Edit to fix a typo, or change a color, a size or the spacing, without using a model at all.
- **Show it what you mean.** Drop in screenshots, sketches, PDFs or text files.
- **Answer when you like.** If a choice would change the app, you get a question with options. It keeps working on its best guess until you pick.
- **Build apps that remember.** Accounts, private and shared data, file uploads, and your secrets for other services. All of it is there in the preview.
- **Go back.** Every version is kept, with the exact changes.
- **Plug in your tools.** Connect MCP servers, and plan requests for every hour, day or week while Lovablood is open.
- **Send it to GitHub.** A private repository in your account, through GitHub's own `gh`, which you sign in to from the window. [Not tried with the real GitHub yet](docs/support.md#not-verified).
- **Publish to your own cloud.** One button for Google Cloud Run, in your account. It's built and tested against a stand-in for Google, and [waiting for its first real deployment](docs/support.md#not-verified).

## Everything stays yours

**Your AI.** Use what you already pay for, or a model on your own machine:

| | What it uses |
|---|---|
| **Claude Code** | The `claude` on your computer and its sign-in. No key. In Docker it needs a sign-in of its own, which the app helps with |
| **Anthropic, OpenAI, Gemini, OpenRouter** | Your API key, from the environment or a private file |
| **Local model** | Ollama or any OpenAI-compatible server. The model must support tools, and Ollama needs a [context length of 32k](docs/studio.md#what-only-the-person-can-do) |

**Your code.** Every app is an ordinary git repository. Export it, run `./build.sh`, and it works without Lovablood.

**Your computer.** App code is compiled and tested in a sandbox without network, your home folder or your keys.

![The code of an app, open in Lovablood](docs/images/code.png)

## Why "blood"?

Because it's written in [Blood](https://blood-lang.org), a young language that compiles to native programs and WebAssembly. So are the apps it makes, and so is [lovablood.dev](https://lovablood.dev). This is the screen from the recording that asks "Which one?":

```rust
priv fn duel(m: Model, mut v: vein.View<Msg>) {
    let a = m.s.waiting[m.s.waiting.len() - 1]
    let b = m.s.ranked[m.rival()]
    v.text("p", "count", "count", "Question ${m.asked + 1}")
    v.text("h1", "title", "", "Which one?")
    v.el("div", "ring", "ring") { mut v =>
        v.button("left", "fighter", a, .Prefer(true))
        v.text("span", "or", "or", "or")
        v.button("right", "fighter", b, .Prefer(false))
    }
}
```

The same code draws the page on the server and runs in the browser. The compiler checks types and ownership, so whole kinds of mistakes never reach you. The only JavaScript in an app is [one small file](vein/host.js) that connects it to the page. [The whole app](demo/app.blood) is 161 lines.

## Use it from your own agent

Claude Code, Cursor, Codex and other MCP clients can do almost everything you can do here:

    claude mcp add --scope user lovablood -- ~/.local/bin/lovablood mcp

Then ask: *"Make me a tip splitter with Lovablood."* The agent writes the app, Lovablood proves it, and you get a preview link. Publishing waits for your yes. [Setup for other clients, all tools and the limits](docs/agents.md) · [llms.txt](llms.txt)

## Early days

Blood is pre-alpha, and so is Lovablood. It makes web apps, and there are rough edges. Only a couple of apps have been built with real models so far: one inside Lovablood with Claude Code, and one by an outside agent that set Lovablood up by itself. The other models and agents above are connected by their documentation, and nobody has tried them for real yet. We keep [an honest list of what works, what was never tried, and what doesn't work yet](docs/support.md).

That also makes it a good time to join. Build something small and [tell us what broke](https://github.com/adirbenyossef/lovablood/issues/new/choose), bring an idea, or pick a place to start in [Contributing](CONTRIBUTING.md).

**Read more:** [How it works](docs/architecture.md) · [The studio](docs/studio.md) · [Every function](docs/reference.md) · [What a project contains](docs/project.md) · [What's new](CHANGELOG.md) · [What's next](docs/plan.md) · [Security](SECURITY.md) · [MIT license](LICENSE)

<sub>Lovablood is an independent project. It is not affiliated with Lovable, Blood or Anthropic.</sub>
