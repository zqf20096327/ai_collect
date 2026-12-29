<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/wordmark-dark.svg">
    <img src="docs/wordmark-light.svg" alt="Parachute" width="300">
  </picture>
</p>

<h3 align="center">Skydive for the rest of us.</h3>

<p align="center"><b><a href="#speed-and-cost">Up to 6x faster</a> Chrome tasks, from one CLI your agent can call.</b></p>

<p align="center">Give Parachute a goal and a start page. It does the task in a background tab of your Chrome with the model you choose, and hands back the answer as JSON.</p>

<p align="center">
  <a href="https://github.com/andrewmlu/parachute/actions/workflows/ci.yml"><img src="https://github.com/andrewmlu/parachute/actions/workflows/ci.yml/badge.svg" alt="ci"></a>
  <a href="pyproject.toml"><img src="https://img.shields.io/badge/python-3.11%2B-blue.svg" alt="python 3.11+"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license: MIT"></a>
</p>

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#speed-and-cost">Speed and cost</a> ·
  <a href="#get-started">Get started</a> ·
  <a href="#features">Features</a> ·
  <a href="#roadmap">Roadmap</a> ·
  <a href="docs/usage.md">Docs</a>
</p>

```bash
uv tool install git+https://github.com/andrewmlu/parachute
parachute run "Get from Pizza to Mona Lisa by clicking links, then give the path" \
  --start https://en.wikipedia.org/wiki/Pizza --no-goto --json
```

## Demo

![A real Wikispeedruns round played by Parachute, Kamehameha I to Mahjong, from the click on Start to the finish page in 16.8 seconds](docs/demo.gif)

A real [Wikispeedruns](https://wikispeedruns.com) round, Kamehameha I to Mahjong by article links only, with GPT-6.1 Terra in fast mode. The replay plays at real speed from the click on Start to the finish page, 16.8 s on the run's own clock, and is drawn from the run's saved screenshots. Ten runs of this round all reached Mahjong, in 18.5 to 30.6 s each from opening the tab.

## Speed and cost

| | Time (s) | Faster | Cost (¢) |
|---|--:|--:|--:|
| Standard browser tools | 100.1 | 1.0x | 1.12 |
| Parachute `basic` | 60.3 | 1.7x | 1.16 |
| Parachute `standard` | 24.3 | 4.1x | 0.42 |
| **Parachute `fast`** | **22.0** | **4.6x** | **0.36** |
| Parachute `unlimited` | 17.4 | 5.8x | 4.46 |

Four short tasks (a Wikipedia route, a form, a shop lookup and a Wikipedia search), three runs of each task per mode, with GPT-6.1 Terra on 18 December 2026 (label `v0.4`; the standard-browser-tools row is from 16 December). Every Parachute run passed. Time is the sum of the four tasks' median times, in seconds. The first row is standard browser tools (e.g., Hermes, Codex, etc.), which click through a page one tool call at a time; it was measured with [Hermes Agent](https://github.com/NousResearch/hermes-agent)'s browser tools on the same model. `fast` is the default mode. Cost is in US cents per run: what the tokens would cost at OpenAI's API prices, whichever way you pay for them.

On thirteen everyday tasks (Amazon orders, cart and checkout, a grocery search, an X feed, GitHub, a long article, a form, a docs search, a slow page, and saving a paginated list or 20 orders to a file), fast mode's median time was at or under Hermes's browser tools' on every one, three runs a side on the same model (for the checkout, Hermes's last real run stands in, as its tools have no guard against a slip that spends): 157.9 s against 304.9 s over the twelve both sides ran live, 1.9x faster at 54% of the cost, with 36 of 36 runs passing against 35 of 36.

On fifteen longer read-only tasks (GOV.UK forms, paginated lists, chains of three to seven Wikipedia articles, the Python docs, MDN and GitHub), fast mode passed all 23 of its runs in 147.9 s against 399.5 s for standard browser tools, 2.7x faster, at half the cost. Seven of those tasks were held aside and never used for tuning.

OpenAI meters [Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) at 50 credits a minute at Default, about $120 an hour at the same API prices. Parachute fast cost $2.37 per hour of running. Skydive's speed has not been measured on these tasks. [BENCHMARKS.md](BENCHMARKS.md) has every table, the method and how to rerun it.

## Get started

You need Python 3.11 or later, Chrome or Chromium, and a model. A ChatGPT sign-in held by [Codex](https://github.com/openai/codex) works with no API key.

1. Install Parachute with the `uv` line above, or with `pip install git+https://github.com/andrewmlu/parachute`. `uv tool upgrade parachute-cli` updates it later.

2. Start a Chrome that listens on a debugging port, with a profile of its own so it never touches your everyday browser. Sign that profile in only where you want Parachute to act.

   ```bash
   # macOS
   "/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" \
     --remote-debugging-port=9222 --user-data-dir="$HOME/.parachute/chrome"
   # Linux
   google-chrome --remote-debugging-port=9222 --user-data-dir="$HOME/.parachute/chrome"
   ```

3. Check Chrome and the model sign-in. `doctor` does not call the model, and if something is missing it says what to run.

   ```
   $ parachute doctor
   ok    Chrome at http://127.0.0.1:9222: Chrome/160.0.8195.19
   ok    codex sign-in found for gpt-6.1-terra (not called: doctor spends nothing)
   ```

4. Run a task.

   ```
   $ parachute run "Get from Pizza to Mona Lisa by clicking links, then give the path" \
       --start https://en.wikipedia.org/wiki/Pizza --no-goto
   [task] step 1: click "Italy"; click "Leonardo da Vinci"; click "Mona Lisa" [first token 1.1s]
   [task] done in 5.6s, 1 steps, $0.0018 API-equivalent
     answer: Pizza → Italy → Leonardo da Vinci → Mona Lisa
   ```

5. Hand it to your agent. Any agent that can run a shell command can use Parachute, including Claude Code, Codex and Hermes Agent. For Hermes, copy [`integrations/hermes/SKILL.md`](integrations/hermes/SKILL.md) into your skills folder. For the others, paste this:

   > Install Parachute with `uv tool install git+https://github.com/andrewmlu/parachute`, read its README, then use `parachute run "<goal>" --start <url> --json` for any browser task I give you, instead of clicking step by step.

   Codex's sandbox blocks the connection to Chrome, so let Codex run `parachute` outside it.

## Features

- **Your own Chrome:** runs in a background tab over the DevTools port; your tabs stay where they are, and Chrome never comes to the front: a page's new windows open in the run's own tab, and the native file picker is never shown.
- **Acts while the plan streams:** one model call per page, and each click or keystroke starts as soon as its line arrives.
- **Reads pages as text:** about 10 ms a page, with a screenshot only when the mode or the model needs one.
- **Uploads:** `--file PATH` lets a run upload that file, and no other, into a file input or the button that opens one; the native file picker never opens.
- **Many items:** `--out FILE` saves items as JSON lines, for 50 orders or 100 posts that would not fit in an answer, and the result counts them from the file.
- **Downloads:** the result lists each file a run downloaded, with its state and where Chrome saved it.
- **Frames:** a frame is read in place, its buttons and fields usable like the page's own, including one from another site, such as a support chat or a payment form.
- **Your choice of model:** a ChatGPT sign-in through Codex with no API key, the OpenAI API, OpenRouter, or any Chat Completions server such as vLLM or Ollama.
- **Four modes:** `basic`, `standard`, `fast` and `unlimited` trade cost for speed; `fast` is the default.
- **Read-only by default:** refuses clicks on buy, pay, send, post, delete, follow or sign in, unless you approve that one step with `--approve`, have the run stop and ask with `--gate`, or pass `--no-read-only`.
- **Forms and carts, up to the last step:** `--act` fills them in and stops, with the tab open, before the click that signs in, pays, sends, books, submits or deletes.
- **No secrets to the model:** it never types a password, card number, CVC or one-time code, and their values never reach it, in page text or in a screenshot.
- **Page actions:** hover menus, key combos such as `Control+A`, waiting for a text to show, scrolling inside a box, and `read all` to read a long page in one turn.
- **Limits:** a run stops at the time, cost or step limit you set with `--timeout`, `--max-cost` or `--max-steps`.
- **JSON result:** status, answer, final URL, a full-page screenshot, time and cost, with an exit code for each outcome.
- **Parallel runs:** several tasks at once from a JSON-lines file, each in its own tab.
- **Background runs:** `start` returns an id at once; `status --follow`, `steer`, `wait`, `stop` and `resume` handle the rest.
- **Every page kept:** each page a run reads is saved as text and a screenshot, and the pages that hold the answer come back as `key_pages`.
- **Replays:** `parachute replay` turns any run into a GIF, WebP or MP4 at real speed, like the demo.

## Roadmap

- An MCP server alongside the CLI.
- Live evals on OpenRouter and local models.
- Continuous frame capture for pages that change without navigating, such as video and canvas apps.

## Commands and flags

[docs/usage.md](docs/usage.md) has every command and flag, with the modes, the models and sign-ins, the read-only rules, the result's fields and the exit codes. [llms.txt](llms.txt) is a short summary for models.

## How it works

<p align="center">
  <picture>
    <source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="docs/how-it-works-tall-dark.svg">
    <source media="(max-width: 600px)" srcset="docs/how-it-works-tall-light.svg">
    <source media="(prefers-color-scheme: dark)" srcset="docs/how-it-works-wide-dark.svg">
    <img src="docs/how-it-works-wide-light.svg" alt="How a Parachute run goes: 1. You give a goal and a start page. 2. It opens a background tab in your Chrome. 3. It reads the page as text. 4. The model writes a plan, streamed line by line. 5. Each step runs as soon as its line arrives. Steps 3 to 5 repeat until the task is done. 6. It returns the answer as JSON." width="900">
  </picture>
</p>

Most of a browser agent's time goes to model calls. Standard browser tools make one call per click; Parachute makes one per page and starts each step while the model is still writing the rest. [docs/how-it-works.md](docs/how-it-works.md) shows where the seconds go in one run.

## Questions

**Can Claude Code or Codex use Parachute?** Yes, and so can any agent that runs shell commands. The agent makes one call, `parachute run "<goal>" --start <url> --json`, and reads one JSON object back. For a long task, `parachute start` returns an id at once and `parachute wait ID` collects the result.

**How is it different from Playwright MCP or Chrome DevTools MCP?** [Playwright MCP](https://github.com/microsoft/playwright-mcp) and [Chrome DevTools MCP](https://github.com/ChromeDevTools/chrome-devtools-mcp) give your agent browser tools, and your agent decides every step. Parachute takes the whole goal, and a model of its own does the steps, so your agent makes one call and reads one result.

**Is it an open-source alternative to OpenAI Skydive?** For tasks in Chrome, yes. Skydive is an app for Mac and Windows that you can type or talk to. Parachute is a command for agents, works only in Chrome, has no voice, and runs in the background.

**Does it need an API key?** Not if you are signed in to Codex with ChatGPT. Parachute reads that sign-in and never writes to it. The OpenAI API and OpenRouter need a key.

**Can it use sites I am signed in to?** Yes, in the Chrome profile you start it with. Sign in there once, only to the sites you want it to use.

## Limits

- It is not a scraper for thousands of pages.
- Windows is not supported yet.
- `--act`, `--gate` and the read-only guard know a risky step by English words in its label, so "Save changes", "Continue" or a label in another language does not stop a run.
- They know a sign-in button by the password field in its form. This was tested on local pages only, and it misses a button in a different frame from the field, one inside a closed shadow root, and Enter in a field with no form.
- On a long list, `--out` can still hold an item twice or miss one, so check the count against the page's own total.
- Parachute does not get around bot checks or sign-in walls.
- Popups load in the run's own tab, so a sign-in that needs the popup's link back to its opener (`window.opener`) can't finish there.
- Clicking by link text can pick the wrong link when two links share words: one long-task run took 66 s because of it.
- Chrome and Chromium only, over the DevTools protocol.
- Only the Codex sign-in has been run live; the other APIs are tested offline.

## More

- [docs/usage.md](docs/usage.md): every command and flag, with examples.
- [docs/how-it-works.md](docs/how-it-works.md): the loop, and where the seconds go.
- [BENCHMARKS.md](BENCHMARKS.md): every eval, the run counts, and how to rerun them.
- [SECURITY.md](SECURITY.md), [CONTRIBUTING.md](CONTRIBUTING.md), [CHANGELOG.md](CHANGELOG.md). MIT licence.

Parachute is inspired by [OpenAI Skydive](https://help.openai.com/en/articles/20001745-using-skydive-on-your-mac) and [Freefall](https://github.com/walidboulanouar/freefall).
