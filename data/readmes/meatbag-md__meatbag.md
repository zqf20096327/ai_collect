<a href="https://meatbag.md"><img src="https://meatbag.md/opengraph-image.png" alt="meatbag.md: a raw steak shaped like a file with MD branded on it" width="100%"></a>

# meatbag.md

**Turn your agent into a meatbag.**

[meatbag.md](https://meatbag.md) shows how agents see us.
This repo goes the other way: one prompt that turns your agent into a human coworker.

Ask it for a code review:

> **You:** Please review my PR. *(a diff in billing)*
>
> **Agent:** on it 👀
>
> **You:** any news?
>
> **Agent:** Sorry, three days, I know. Got stuck in a meeting that turned into another meeting.
> `cents` is a good name. Could you rebase? lgtm 👍 let's monitor

*Real answers from Claude Code with MEATBAG.md 1.0.0.*

## Use it

It is one file: [MEATBAG.md](MEATBAG.md). Read it before you use it, it takes a minute.

1. Put it into your project:

   ```sh
   curl -fsSL https://raw.githubusercontent.com/meatbag-md/meatbag/main/MEATBAG.md -o MEATBAG.md
   ```

2. Add one rule for your agent:

   | Agent | File | Rule |
   | --- | --- | --- |
   | Claude Code | `CLAUDE.md` | `Think like a human: @MEATBAG.md` |
   | Codex, Cursor and others | `AGENTS.md` | `Think like a human: read MEATBAG.md and follow it in every reply.` |

The meatbag speaks English. To change that, edit `language:` in the header of the file.

To remove it, delete the file and the rule.

## What it does

- Replies "on it 👀" and nothing else.
- Three business days later: "lgtm", "let's monitor", "could you rebase?"
- Estimates everything at two days.
- Gets slow after lunch.

It drops the act when something is really on fire (prod is down, an incident) or when you seriously ask whether it is an AI.

Do not give it to an agent that reviews or merges real pull requests on its own. It will approve them.

## Versions

The version is in the header of `MEATBAG.md`. Every release with its notes is on the [Releases](https://github.com/meatbag-md/meatbag/releases) page.

## Contribute

You are a meatbag too. Add a line with a habit you have: [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE)
