<img src="assets/icon.svg" width="56" height="56" alt="">

# PromptParity

**Find out how often your AI agent fails. Replay the failures offline.**

Your agent test fails, then passes on the next try. PromptParity saves the model replies from each run so you can test a fix against the same answers.

**Try it without an API key.** Run `npx promptparity demo` with Node.js 22+. The [offline demo](docs/guide.md#try-the-billing-agent) reproduces a simulated failure, then verifies a fix.

![A billing agent breaks its refund policy even after a prompt change. A check in code blocks the refund.](assets/demo.gif)

[See the experiment behind the video](examples/refunds/README.md)

## Run your own test

Choose a test that calls the real model and exits nonzero when the agent does something wrong. Your test decides what counts as a failure. A mocked model bypasses the recorder.

**Use a test environment.** Live model calls cost money. Both recording and replay run your tools, so isolate writes and reset test data between runs.

From your app directory, put your test command after `--`.

```sh
npx promptparity run --max-calls 12 -- npm test
```

Use `--repeat` to measure how often the test fails. `--max-calls` caps model calls across all runs, including retries.

```sh
npx promptparity run --repeat 5 --max-calls 60 -- npm test
```

## Replay a failure

```sh
npx promptparity replay last-failed -- npm test
```

Your test runs again. PromptParity answers matching requests from the recording without contacting the model. Fix how your code handles the reply, then replay again.

If a request changes, PromptParity refuses to serve the saved reply and shows the first field that changed. Restore the original test data or [record a new run](docs/guide.md#when-replay-stops) if you changed the prompt, tools or conversation.

## What you can test

- **A coding agent’s patch.** Two patches to Click passed 1,285 tests. We [added a check during replay](examples/coding/README.md) and found that one patch ran a callback twice.
- **Retries after a timeout.** [Simulate a lost response](examples/incident/README.md) and check whether the agent repeats a write that already succeeded.
- **A model change.** [Run the same test on another model](docs/guide.md#try-another-model) without editing your app.

## Compatibility and privacy

Your agent can use any language. Its client must send supported OpenAI or Anthropic requests through `OPENAI_BASE_URL` or `ANTHROPIC_BASE_URL`. [Tested clients](docs/compatibility.md)

Recordings include prompts, tool results and replies. PromptParity saves them locally in `.promptparity/` and keeps them out of Git. [Privacy and limits](docs/guide.md#supported-traffic-and-privacy)

[Guide](docs/guide.md) · [Use with Claude Code or Codex](docs/guide.md#use-with-codex-or-claude-code) · [MIT license](LICENSE)
