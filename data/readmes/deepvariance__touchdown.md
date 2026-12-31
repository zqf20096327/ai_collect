<img src="assets/logo.png" alt="Touchdown logo: a player diving across the goal line" width="110">

# Touchdown

Touchdown is a coding agent that lives in your terminal. Tell it what you want in plain words. It reads your project, writes the code, runs your tests, and keeps fixing until they pass. It works with the model you choose, and it is free and open source.

**Try this first:** `npx @deepvariance/touchdown ref` runs your project's tests and says whether the last change broke them. It needs no key.

<img src="assets/demo.gif" alt="Touchdown fixes failing tests, builds several parts at once with agents in tabs, and makes a picture" width="820">

<sub>A real session, sped up. It took about a minute.</sub>

## Install

```sh
npm install -g @deepvariance/touchdown
```

Or use one of these:

```sh
brew install deepvariance/tap/touchdown
bun install -g --trust @deepvariance/touchdown
mise use -g github:deepvariance/touchdown      # mise waits a day before it takes a new release
cargo binstall --git https://github.com/deepvariance/touchdown touchdown-cli
curl -fsSL https://github.com/deepvariance/touchdown/releases/latest/download/install.sh | bash
```

It runs on macOS and Linux. On Windows, use it [inside WSL](docs/windows.md).

## Get started

Go to your project and start it:

```sh
cd my-app
touchdown
```

The first time, choose a model provider: paste a key of OpenAI, Anthropic, Google, OpenRouter or another one, sign in with your ChatGPT plan, or use a free model on your own computer with Ollama. Then type what you need, for example "sessions expire too early, find out why and fix it".

## Check the work of any agent

After another coding agent, or you, changed something, let the ref look at it. It runs your tests and needs no model, no key and no installation of Touchdown:

```sh
npx @deepvariance/touchdown ref
```

These are two real runs in a small sample project, where we broke one line on purpose and then corrected it:

<img src="assets/ref.gif" alt="A terminal runs npx @deepvariance/touchdown ref. The first answer is NO GOOD: 1 test fails, takes off a discount, and the same check passed at the last commit. One line of code is corrected. The second run answers TOUCHDOWN: 3 tests pass." width="820">

On Linux, your tests run in a sandbox only if `bubblewrap` is installed, and Ubuntu 24.04 also needs [one rule](docs/linux.md). Without a sandbox, the ref asks before it runs them.

If your tests pass, it says `TOUCHDOWN`. If they failed before the change too, it says so, and if they cannot tell, it makes no call. [More about the ref](docs/guide.md#the-ref).

**How did the last commits do?** `touchdown ref --last 20` tests each of them. This is the record of a small sample project, where we broke one line on purpose:

```text
  T T T x = T
  4 touchdowns, 1 no good (1 repaired), 1 failed before too. Longest streak: 3

  x 036c986  NO GOOD            Simplify discounts
      ✗ test_discount
      all tests pass again in 291c3b8, 2 commits later
```

It names no authors, and it makes no call where today's packages cannot test an old commit. [More about the record](docs/guide.md#the-record-of-the-last-commits).

**Let your agent do it by itself:** one line adds the ref to [Claude Code, Codex, Cursor, OpenCode or Gemini CLI](docs/ref-in-your-agent.md). It also runs on every pull request, as a [GitHub Action](https://github.com/marketplace/actions/touchdown-ref).

## What it can do

- **Finish the job.** When it thinks it is done, it runs your project's tests. If something fails, it goes back, fixes it and tests again.
- **Work on several things at once.** Ask for a job with separate parts and it starts an agent for each one. Every agent has its own tab, where you can watch it, correct it or stop it. The results are combined and tested together.
- **Use any model.** TensorFactory, your ChatGPT plan, OpenAI, Anthropic, Google, OpenRouter, Ollama and [more](docs/models.md). You can switch in the middle of a conversation. So far only TensorFactory is tested with the real service. The others are tested against copies of their formats, so please [tell us](https://github.com/deepvariance/touchdown/issues) if one does not work.
- **Learn new skills.** Paste a GitHub link or an `npx skills add` line. The skill works right away, without a restart.
- **Make images, video, speech and music** for your project. This part needs a TensorFactory key.
- **Work with Blender, HyperFrames and video files.** Type `/apps`, choose one, read what it may do and agree once. Then ask for a 3D scene, an animated clip or a cut of your video. [What you need for each](docs/extending.md#blender-hyperframes-and-video-editing).
- **Remember your project.** A private `.brain` folder keeps a map of the code and what you decided.
- **Undo.** Go back to any earlier message, together with the files as they were then.

**TensorFactory is our own service.** It is one choice of several, and Touchdown works without it.

Commands run in a sandbox without internet, and Touchdown asks you before it pushes or publishes anything. [What this protects you from, and what it does not](docs/security.md).

## How fast is it?

The program is 8 to 11 MB, depending on your system, and is ready to type in a few milliseconds. On seven small tasks, with the same model for everyone:

| | Time per task | Cost per task |
|---|---|---|
| **Touchdown** | **12.0 s** | **$0.0007** |
| OpenCode | 14.6 s | $0.0012 |
| Cline | 16.4 s | $0.0011 |
| Claude Code | 18.8 s | $0.0020 |
| Goose | 19.7 s | $0.0012 |

These tasks are small and we wrote them ourselves. So we also ran 60 real fixes from well-known open source projects, judged by those projects' own tests:

| | Solved | Broke working code | Said "done" too early | Cost per task |
|---|---|---|---|---|
| **Touchdown** | **44 of 60** | **3** | **1** | **$0.024** |
| Claude Code | 38 of 60 | 10 | 5 | $0.044 |
| OpenCode | 35 of 60 | 8 | 7 | $0.028 |
| Pi | 32 of 60 | 16 | 5 | $0.032 |

All of them needed about eight to nine minutes per task. Some of these differences can be chance, and we had used 45 of the 60 tasks to improve Touchdown. On the 15 others, Touchdown and OpenCode solved 10 each, Pi 9 and Claude Code 8. Claude Code is made for Claude models, which were not used here.

The [benchmark page](docs/benchmark.md) says how sure each number is. It also has every other agent we tested, and shows how to run it all yourself. Pi, for example, is about as fast as Touchdown on the small tasks and a little cheaper there.

## Documentation

- [Guide](docs/guide.md): keys, commands, agents, scripts, editors and settings
- [Models and providers](docs/models.md)
- [Skills, tool servers, hooks and plugins](docs/extending.md)
- [Security](docs/security.md) and [our promises](docs/promises.md)
- [How it is built](docs/architecture.md)
- [Changelog](CHANGELOG.md) and [roadmap](docs/roadmap.md)

## Privacy

Touchdown collects nothing. Nothing goes to us, unless you choose TensorFactory, our own service, for your models. We make [five promises](docs/promises.md), and each one has a test. Your conversations, keys and `.brain` stay on your computer. What the agent reads goes only to the model provider you choose.

## Contributing

Found a bug or have an idea? [Open an issue](https://github.com/deepvariance/touchdown/issues). To change the code, pick a [good first issue](https://github.com/deepvariance/touchdown/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) and read [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems [privately](SECURITY.md).

If Touchdown is useful to you, a star helps other people find it.

## People who built this

Fifteen people from outside have changed Touchdown so far. Thanks to them it finds definitions in Haskell, Julia, Dart, Terraform, GraphQL and SCSS, runs the tests of Crystal, Gleam, Zig and Flutter projects, and reads the failures of RSpec, PHPUnit and test-unit.

[@AnirudhC745](https://github.com/AnirudhC745), [@Ankitkumar1141](https://github.com/Ankitkumar1141), [@drdixit](https://github.com/drdixit), [@flaviomartil](https://github.com/flaviomartil), [@isMeeet](https://github.com/isMeeet), [@jay23606](https://github.com/jay23606), [@MonikaDvorackova](https://github.com/MonikaDvorackova), [@sahinlokman](https://github.com/sahinlokman), [@Saksham576](https://github.com/Saksham576), [@sar-kaar](https://github.com/sar-kaar), [@sarthakshetty94](https://github.com/sarthakshetty94), [@SuNeK9](https://github.com/SuNeK9), [@surya57596](https://github.com/surya57596), [@wndi1130-dot](https://github.com/wndi1130-dot), [@yowanda](https://github.com/yowanda), and the declared AI agent of [@CalibratedGhosts](https://github.com/CalibratedGhosts).

## License

[Apache 2.0](LICENSE)
