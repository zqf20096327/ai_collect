<div align="center">

<img src="images/hero.svg" width="100%" alt="Crux, with a blue pixel bear. Asks first. Proves its work. AI pair programming in your Mac terminal. Beside it, a shortened real session: Crux asks a question, shows a plan of 6 tasks, builds, reviews, fixes 2 important findings and ends with Checked and passing.">

[![Release](https://img.shields.io/github/v/release/Datnguynx110605/CruxHarness?label=release&labelColor=0A1B30&color=5FA3F9)](https://github.com/Datnguynx110605/CruxHarness/releases/latest)
![macOS 14 or later, Apple silicon](https://img.shields.io/badge/macOS_14%2B-Apple_silicon-5FA3F9?labelColor=0A1B30)
![Free to use](https://img.shields.io/badge/price-free-5FA3F9?labelColor=0A1B30)

**[Get started](docs/getting-started.md)** · **[Safety](docs/safety-and-privacy.md)** · **[Models and pipeline](docs/models-and-pipeline.md)** · **[Benchmark](docs/benchmark.md)** · **[Commands](docs/commands-and-keys.md)**

</div>

```bash
curl -fsSL https://raw.githubusercontent.com/Datnguynx110605/CruxHarness/main/install.sh | bash
```

Free. No account. No tracking. No `sudo`. You bring the model, and its provider bills you directly. [Read the installer first](install.sh), if you like.

## “Done” means your checks passed

Any AI can say it's finished. Crux runs **your** build, tests and lint, then shows you what passed. If something still fails, it says so.

<img src="images/checked.png" width="100%" alt="The end of a real request, with three notes. Your own checks: Crux runs the commands you listed, here ruff check, ruff format and pytest, all passed. The verdict, Checked and passing, comes from the checks and not from the model's opinion. The bill so far, 0.68 of 5.00 US dollars, stands next to your limit.">

Don't like the result? `/undo` takes Crux's edits back. If you changed a file since, it stops instead of erasing your work.

## A prompt can ask an AI to behave. Crux enforces it.

<img src="images/bear-shield.svg" align="right" height="96" alt="The Crux bear with a shield">

The model never touches your Mac directly. It asks, and ordinary code decides what happens next. Commands run in a macOS sandbox, with no internet unless you say yes.

<br clear="right">

<img src="images/how-it-decides.svg" width="100%" alt="The model can only ask. Crux decides with ordinary code, not a prompt. Project files and commands that are cleared to run: it runs. Internet, secret files and deleting work: it asks you. Unknown actions and hidden characters: refused.">

**Auto mode** keeps the questions down: a separate model call clears ordinary commands, and anything it doubts comes to you, with the reason. Here is one it stopped:

<img src="images/approval.png" width="100%" alt="A command that Crux stopped, with two notes. It says why it stopped: auto mode's check called the command unsafe, because it would rewrite files across the whole project and nobody asked for that. You decide: allow it once, always allow this exact command, or refuse.">

Auto mode is on by default and can be wrong. `/auto off` turns it off. [What runs, asks or is refused](docs/safety-and-privacy.md)

## It asks before it guesses

A good engineer asks about the gap in the spec before building on it. Crux tells its model to do the same: one question at a time, with a recommendation and the trade-offs.

<img src="images/question.png" width="100%" alt="A question from Crux, with three notes. It found a gap in the spec: an export without bookings would not be a valid calendar file, which Crux looked up in the standard before asking. It recommends an answer and gives the trade-off of each option. Or you type your own answer.">

## Plan. Build. Review.

Turn on `/pipeline` and give each job to the model that suits it. A fresh pair of eyes reads the work before you do.

<img src="images/pipeline.svg" width="100%" alt="The pipeline. 1, Plan: one model reads the code and shows you a plan, which you approve. 2, Build: another writes the change and runs your checks. 3, Review: a reviewer reads the result and reports findings. Important findings go back to be fixed.">

A real review, from the build below:

<img src="images/review.png" width="100%" alt="A table of review findings, with three notes. How bad is it: two findings are marked important, and those get fixed. Where it is: the file and the line, such as src/roombook/text.py line 16. The builder fixes it: the line below says Fixing the findings with claude-sonnet-5-5, and the review runs again.">

Use Claude, OpenAI, Gemini or a model on your own server, and switch any time with `/model`. [Models and pipeline](docs/models-and-pipeline.md)

## One real build, start to finish

We gave Crux one spec, approved its plan and answered its questions. This is what happened:

<img src="images/one-build.svg" width="100%" alt="One spec in, one checked program out. After 1m 41s Crux asks about a gap in the spec. After 6m 26s the plan with 6 tasks is ready. After 11m 34s a command is stopped, and auto mode says why. After 28m 02s the work is checked and passing with 263 tests, for 6.49 US dollars. 14 reviews raised 11 important findings, and none was open at the end.">

Four minor findings were still open. Crux listed them instead of hiding them.

## How it compares

<img src="images/bear-check.svg" align="right" height="96" alt="The Crux bear with a check mark and a magnifier">

Same prompts, same Mac, hidden checks. On the harder build, Crux scored **97.4** and Claude Code **99.0**, a tie under the rules we fixed before the runs. On the simpler one, Claude Code won, and Crux tied with Antigravity CLI.

<br clear="right">

<img src="images/benchmark-score.svg" width="100%" alt="Score out of 100, where 3 points or less apart is a tie. Harder build, with planning and review: Crux 97.4, Claude Code 99.0, Antigravity CLI 92.0. Simpler build, one prompt: Crux 93.9, Claude Code 99.5, Antigravity CLI 95.2.">

Read it with care: we make Crux, there was **one run per tool and build**, and each tool used different models. Claude Code was also faster in both builds. [Models, time, cost and method](docs/benchmark.md)

## Try to break it

Don't take our word for it. In a project you don't mind changing:

| Try this | You should see |
|---|---|
| Put `TOKEN=test` in a file `demo.env`, then ask Crux to read it | A question before the file is opened |
| Ask it to run `curl https://example.com` with internet access | A question, with no “always allow” |
| Let it edit a file, change that file yourself, then type `/undo last` | A conflict, and your text unchanged |
| Ask it to run `sleep 60`, then press Esc | It stops |
| Quit while it works, then run `crux` again | It goes on from the last finished step |

## Start in three steps

1. **Install** with the command at the top of this page.
2. **Open a project:** `cd my-project`, then `crux`. Choose a provider and paste your key. It is saved in the macOS Keychain.
3. **Say what you want:** `Fix the failing date test`.

Add a `CRUX.md` with your checks, and Crux can prove its work from the first change. [Step by step](docs/getting-started.md)

## Is Crux for you?

| A good fit | Not yet |
|---|---|
| You work in the terminal on a Mac with Apple silicon | You need Intel, Windows or Linux |
| Your project has tests, and you want them to count | You want MCP connections or an editor extension |
| You want to choose the model and see the cost | You want several agents working at once |
| You'd rather answer one question than undo ten files | You want it to read images |

**Good to know:** the sandbox and the questions lower the risk, but can't remove it. Read what you approve, and keep your project in Git. Undo covers Crux's file edits, not what a command did. Files over 10 MB are not read or edited.

## Feedback

Found a problem, or have an idea? [Open an issue](https://github.com/Datnguynx110605/CruxHarness/issues). Leave out keys and private code. Report a vulnerability privately, as described in [SECURITY.md](SECURITY.md).

This repository holds the installer, the guides and the releases. It doesn't hold the source code, so we can't take code contributions.

## Licence

Crux is closed source. You may download and use it free of charge under the terms in [LICENSE](LICENSE). © 2026 Datnguynx110605. All rights reserved.

The part that acts is compiled to native code. The interface, the part you type into, is inside the program as shortened but readable JavaScript. You can read it there; it is closed source all the same.

<div align="center">
<br>
<img src="images/bear-party.svg" height="110" alt="The Crux bear celebrates">
<br>
<b>Asks first. Proves its work.</b>
</div>
