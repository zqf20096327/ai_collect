<p align="center"><img src="assets/banner.svg" alt="prompt-lab" width="100%"></p>

[![CI](https://github.com/oyedelemartins480-lab/prompt-lab/actions/workflows/ci.yml/badge.svg)](https://github.com/oyedelemartins480-lab/prompt-lab/actions/workflows/ci.yml) ![Python 3.11+](https://img.shields.io/badge/Python%203.11%2B-f472b6?style=flat&labelColor=0e131b) ![zero dependencies](https://img.shields.io/badge/zero%20dependencies-f472b6?style=flat&labelColor=0e131b) ![any OpenAI-style API](https://img.shields.io/badge/any%20OpenAI--style%20API-f472b6?style=flat&labelColor=0e131b) [![MIT](https://img.shields.io/badge/licence-MIT-8b98a9?style=flat)](LICENSE)

You change a prompt, try it twice, and it seems better. Is it? Write down what a good answer looks like, ask many times, and count.

```console
$ promptlab examples/support.toml --fake --html report.html
Sort support messages: 4 cases x 3, model fake

          passed   rate   likely range   tokens
strict     12/12   100%    76% to 100%       26
friendly    0/12     0%     0% to  24%       37

strict is clearly better.

Failures:
  friendly / asks for money back: 17 words, limit 3
  friendly / asks for money back: should not mention ['delivery']
  friendly / parcel is late: 17 words, limit 3
  friendly / parcel is late: should not mention ['refund']
  friendly / neither: expected exactly 'other'
  friendly / refund that mentions delivery time: 17 words, limit 3

Every answer is in report.html
```

<p align="center"><img src="assets/report.png" alt="The HTML report comparing two prompts, with each failed answer shown" width="820"></p>

<sub>`--fake` uses scripted answers so you can try the tool with no key. It shows how the tool works and says nothing about real models.</sub>

## Write a suite

```toml
name = "Sort support messages"

[prompts]
friendly = "What is this customer message about? {{message}}"
strict = "Classify as refund, delivery or other. Reply with one word. {{message}}"

[[case]]
name = "asks for money back"
message = "The shoes don't fit and I want my money back"
expect = { contains = "refund", max_words = 3 }
```

| Check | Passes when |
| --- | --- |
| `equals = "other"` | That's the whole answer, ignoring capitals |
| `contains = ["a", "b"]` | All of these appear |
| `excludes = "sorry"` | None of these appear |
| `matches = "^\\d+$"` | The pattern is found |
| `max_words = 20` | It's short enough |
| `json_has = ["id", "total"]` | It's valid JSON with these keys |

## Run it on a real model

```bash
pip install git+https://github.com/oyedelemartins480-lab/prompt-lab

export LLM_BASE_URL=https://openrouter.ai/api/v1   # or Groq, Ollama, any OpenAI-style API
export LLM_MODEL=the-model-you-use
export LLM_API_KEY=your-key
promptlab my-suite.toml --repeat 5 --html report.html
```

Answers are kept in `.promptlab-cache`, so editing one prompt doesn't pay for the others again. When a free tier says "slow down", it waits and tries again.

## Don't be fooled by small numbers

A prompt that passes 3 out of 3 is not a 100% prompt. With three tries, the real rate could easily be 60%. That's the **likely range** column, a 95% Wilson interval. If two ranges overlap, the tool tells you the winner could be luck, and asks for more cases.

## Keep it working

`--min 0.9` makes the command fail when the best prompt drops below 90%. Put it in CI and you'll hear about it when a model update quietly breaks your app.

## Good suites

- **Start from real failures.** Every bad answer you notice becomes a case.
- **Include the awkward ones:** empty input, two topics at once, someone trying to change the instructions.
- **Check what matters, not the wording.** `contains = "refund"` outlives a rewrite; a full expected sentence doesn't.
- **Read the report.** A failing check is sometimes a bad check.

## Licence

MIT. See [LICENSE](LICENSE).

---

Built by [Martins Oyedele](https://wmars.live) in Lagos, Nigeria.
