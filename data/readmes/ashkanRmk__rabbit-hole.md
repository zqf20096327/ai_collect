# Rabbit Hole — Explore & Master

**Explore possibilities. Master anything.**

[![A fluffy white rabbit on the grass, next to a Claude flower and a Codex flower](docs/site/hero.png)](https://skills.rahmani.dev/)

Two skills for Claude Code and Codex. Each is a few pages of instructions, and each works without the other.

| | [Explore](skills/explore/SKILL.md) | [Master](skills/master/SKILL.md) |
| --- | --- | --- |
| **For** | An idea that isn't ready to be built | Something you want to be able to do |
| **It is** | A thinking partner with views of its own, that looks a second time before it answers | A mentor that starts with something you do today, and stops when you can do it alone |
| **It keeps** | `IDEA.md`, so you can carry on another day | A notebook you read, practise and review in: `Overview.md` is the first page |
| **Say** | "I have a half-formed idea…" | "I want to learn…" |

## Quick start

Copy this line into a terminal. It is the same on macOS, Linux and Windows:

```bash
git -c "alias.dig=! curl -fsSL https://skills.rahmani.dev/install.sh | sh" dig
```

It looks for Claude Code and Codex and asks where you want it. All it needs is Git. On [skills.rahmani.dev](https://skills.rahmani.dev/) you find a shorter line for the system you are on.

This is a beta, 0.3.0. You can [read the script](docs/install.sh) first, or [install by hand](docs/usage.md#as-a-plugin). Neither the installer nor the skills have been tried on a real Windows computer yet.

Then open an empty folder and say what you want to learn or think about. By name it is `/rabbit-hole:master` and `/rabbit-hole:explore`. Master makes Claude Code ask [three questions](docs/usage.md#what-claude-code-asks-at-the-start-of-master) in a new folder; say yes for good.

In Codex you start it by name: `$rabbit-hole:master` or `$rabbit-hole:explore`.

**Do you have the old `/rabbit-hole`?** It is now Explore. It has been rewritten since, and goes on from the `IDEA.md` you have. [How to move](docs/usage.md#coming-from-the-old-rabbit-hole). To install one skill without the plugin, update or remove: [everything about using them](docs/usage.md).

## What Master does

- **You do something in the first reply.** No questionnaire. It finds your level from what you do and skips what you know.
- **It counts what you can do without it.** Reading along or getting help is written down as that. The strongest mark needs you alone, again a day or more later, and in a new kind of case. What it cannot see, such as how you play the piano, it says it cannot judge.
- **You can stop in the middle.** Come back to the same folder, say "let's go on", and it knows the open task and the hints you had. The folder is enough, also in the other of the two agents.
- **The notebook is yours.** Plain Markdown, at home in Obsidian. Write in it, move it, delete it. What you add stays.
- **It tries another way.** What did not help you is written down, so that the next session does not explain it the same way again.
- **It has an end.** When you can do what you came for, it says so and names what showed it. You can stop or change your goal at any time.

[A sample notebook](docs/sample-notebook/Overview.md), made in a test with a simulated learner and translated from Persian. The conversation was with 0.2.0; `Overview.md`, `Review.md` and `Progress.md` are made from its record by the present program.

## A conversation with Explore

Philip has found out that his wife is planning a surprise party. He cannot stand them, and thinks of having his daughter Jess get it called off quietly.

> **Explore:** I wouldn't do that one. It puts Jess in a rotten spot […] What is it about telling her that you're most dreading: her being hurt about the 40th, or something else?
>
> **Philip:** Partly the 40th. It's more that she was out of work from the fall, and it's only these last few weeks I've heard her singing in the house again […]
>
> **Explore:** Ah. So it isn't the garage again, and I was too quick to say so. You're looking after the singing.
>
> That changes my answer. I wouldn't try to call it off any more, by any route. I'd still tell her, but so she can go on planning it with you in on it.

Philip is simulated, and `[…]` marks a cut. This is the clearest of seven pairs, not a typical one. [The whole conversation, the same model without the skill, and one where the plain model did better](docs/examples.md).

## Before you install

- **Both write files without asking.** Explore writes `IDEA.md` into the folder you are in, Master its notebook, in a new folder if yours is not empty. Neither adds them to `.gitignore`. Say that you want nothing kept, and they keep nothing.
- **Your words go to the model behind your agent**, as always. The skills have no tracking and send nothing anywhere themselves. Think of the notes before you share or commit the folder.
- **Master's program needs Python 3.8 or later.** macOS and most Linux systems have it. Without it the notebook is kept by hand, less protected.
- **You may not need Explore for the talk alone.** In blind side-by-side talks with simulated people it came out ahead of [a short prompt](docs/evidence.md#the-present-text) with Claude Opus and no better with Claude Sonnet, and only one of the two judges saw a clear difference. It is slower than the prompt, which keeps no notes.
- **Master is new, and it is not shown to teach better than a good short prompt.** In twelve simulated courses, read blind by two judges, it won 5, lost 6 and tied 1 against a prompt that also keeps notes. Against its own version before it won 6 and lost 4. Against no skill, which only one of the judges read, it won 9 and lost 1. It gives too much credit now and then, seldom asks how much time you have, and is slower than a prompt. [What was tested, and what failed](evals/master/0.3.0-beta/report.md), in Claude Code on macOS. Whether real people learn better with either, nobody has measured.
- **Nothing enforces their instructions.** A mentor can be wrong and sound sure. [Known limits](docs/evidence.md#known-limits).

## More

[Using both](docs/usage.md) · [Philosophy](docs/philosophy.md) · [Examples of Explore](docs/examples.md) · What we know about [Explore](docs/evidence.md) and [Master](evals/master/report.md) · Research for [Explore](docs/research.md) and [Master](docs/research-master.md) · [Contributing](CONTRIBUTING.md)

Rabbit Hole learned from the skills of others: [acknowledgements](docs/acknowledgements.md).

[MIT licence](LICENSE), © 2026 Ashkan Rahmani.
