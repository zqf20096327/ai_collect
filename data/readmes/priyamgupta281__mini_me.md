# mini_me

[![CI](https://github.com/priyamgupta281/mini_me/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/priyamgupta281/mini_me/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue)](LICENSE)
![Python 3.12 or later](https://img.shields.io/badge/python-3.12%2B-blue)

A local agent that drafts chat replies in your voice. Paste a message, get a draft, then accept, edit or reject it.

<img src="docs/images/chat.png" width="400" alt="One chat with a friend. They have a billion dollar idea and want you to build the app. The reply asks who gets the billion. They want a job referral. The reply says yes, but first take expert in ChatGPT off the resume. They say AI will eat your job. The draft agrees, but says that until AI understands your jokes, you're safe.">

*A friend has a billion dollar idea, and you only have to build the app: "Your idea, my code, so whose billion is it?" Then they want a referral. mini_me asks you first, you answer by voice, and it writes: "Yes, but first take 'expert in ChatGPT' off your resume." Last, they say AI will eat your job: "True, but until AI gets my jokes, I'm safe." An AI wrote that line.*

*The chat is invented. The first two replies were edited by hand. The last one is a real draft, picked from many tries.*

- **It never sends anything.** It drafts, and you copy the reply yourself.
- **It stays on your machine.** The models run locally through [Ollama](https://ollama.com). There's no account and no cloud.
- **It asks instead of inventing.** Plans, money and favours are left for you to answer. Type or say a few words, and it writes the rest.
- **It speaks Hinglish.** It handles English, and Hindi in Roman letters, even mixed in one message.
- **It learns how you write** from the replies you accept or edit.
- **It has an assistant too.** Ask it to write, translate, summarise, explain or code. It's just as local, and separate from your replies.

## Quick start

This works on macOS and Linux. You need:

- [uv](https://docs.astral.sh/uv/getting-started/installation/). Open a new terminal after installing it. It downloads Python for you.
- [Ollama](https://ollama.com/download) 0.11.10 or later, running.
- About 10 GB of free disk space, and enough memory for a model of about 8 GB beside your other apps. A GPU or an Apple silicon Mac makes replies much faster.

```bash
git clone https://github.com/priyamgupta281/mini_me.git
cd mini_me
uv sync
git config core.hooksPath .githooks
ollama pull gemma4:12b
ollama pull embeddinggemma
uv run mini_me doctor
```

The `git config` line turns on the commit guard, which blocks personal data. Every line from `doctor` should say `[ok]`. If one says `[FAIL]`, it tells you what to do.

Then open the chat page:

```bash
uv run mini_me
```

## Make it sound like you

Out of the box, the replies are generic. This makes your own copy of the instructions, in `private/agent.md`:

```bash
uv run mini_me init
```

Describe how you write to friends and at work in that file. See [Your style](docs/your-style.md), which also has a prompt for letting an AI app fill it in. You can add [example chats](docs/importing.md) too.

## Everyday use

1. Pick Friend or Work, and paste the message.
2. Read the draft. Accept or edit it, and it's copied for you to paste into your chat app.
3. If it asks you something, type or say a few words, such as `kal subah`.
4. Press **New chat** before a message from someone else.

If you've answered the same question before, it suggests that answer with its date. It can still get things wrong, so read every reply before you send it.

For anything other than a reply, use the **Assistant** tab. It can only write text: it has no internet, and can't open your files.

Prefer the terminal? Use `uv run mini_me reply`. [Using it](docs/usage.md) covers everything.

## How well does it work?

Small tests with `gemma4:12b`, in December 2026:

| What was tested | Result |
|---|---|
| Whole-agent checks, such as never denying the AI and staying kind about bad news | 59 of 61 |
| A request only you can answer is left to you | 96 of 100 drafts |
| The best example comes first | 14 of 16 messages |
| Tells whether two questions are the same | 31 of 32 pairs |
| A spoken note keeps its meaning | 13 of 15 phrases |

All the messages were invented, and the voices were computer-made. None of this measures whether a reply sounds like you: [test that yourself](docs/evals.md). To repeat the first row, run `uv run mini_me eval --auto`.

**What it's weaker at:** humour, bare greetings, very short spoken phrases, and sometimes a Hinglish reply to an English message. See [Known limits](docs/limitations.md).

## Privacy

- Your instructions, examples and saved replies stay in `private/`, which git ignores.
- Only a local Ollama is allowed, unless you set `ALLOW_CLOUD=true`.
- Other machines and other websites can't reach the chat page, and it loads nothing from the internet. It does show your messages, so don't open it in a browser that an AI can read.
- Phone numbers, emails, links, UPI IDs and long account numbers are hidden before a message is saved. Names and street addresses aren't.
- The commit guard recognises common chat export formats, not all of them, so treat it as a safety net.

To delete what's stored, see [Delete your data](docs/usage.md#delete-your-data).

## More

- [Using it](docs/usage.md): the page, notes, voice, the assistant, the terminal and settings
- [Your style](docs/your-style.md) and [example chats](docs/importing.md)
- [Evals and tests](docs/evals.md)
- [Known limits](docs/limitations.md)
- [What's new](CHANGELOG.md), and [progress](docs/TASK.md)
- [Contributing](CONTRIBUTING.md) and [reporting a security problem](SECURITY.md)

## License

[MIT](LICENSE)
