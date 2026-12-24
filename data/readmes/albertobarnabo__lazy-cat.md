<p align="center">
  <img src="assets/lazy-cat.png" width="420" alt="lazy-cat, an orange cartoon cat, asleep and smiling">
</p>

<h1 align="center">lazy-cat</h1>

<p align="center">
  <em>Some cats bring you things you never asked for. This one is asleep.</em>
</p>

---

You asked for an `if`. You got a custom error class, thrown in one file so that another file can catch it.

None of it is wrong, which is the annoying part. Wrong code you can send back. This you have to read, because the PR has your name on it.

lazy-cat is one markdown file that stops your coding agent from building things you didn't ask for. [Install](#install) is two lines.

## This really happened

The request, on a small Express project:

> Don't let anyone create an invoice without a customer or without at least one line.

What came back:

```js
// src/invoices.js
export class InvalidInvoiceError extends Error {}

export function createInvoice({ customer, currency = "EUR", lines }) {
  if (typeof customer !== "string" || customer.trim() === "") {
    throw new InvalidInvoiceError("customer is required");
  }
  if (!Array.isArray(lines) || lines.length === 0) {
    throw new InvalidInvoiceError("at least one line is required");
  }
  // ...
}

// src/routes/invoices.js
let invoice;
try {
  invoice = createInvoice(req.body ?? {});
} catch (err) {
  if (!(err instanceof InvalidInvoiceError)) throw err;
  return res.status(400).json({ error: err.message });
}
```

All that, to reach the 400 it was always going to be. We asked four times and got that class four times.

Four more times with lazy-cat, and no class. It put the checks in the one route that creates invoices:

```js
// src/routes/invoices.js
const { customer, lines } = req.body ?? {};
if (typeof customer !== "string" || !customer.trim())
  return res.status(400).json({ error: "customer is required" });
if (!Array.isArray(lines) || lines.length === 0)
  return res.status(400).json({ error: "at least one line is required" });
```

Same 400s, same messages. The error class is under the sofa. ([All eight diffs](tests/22-invoice-validation.md), four without the cat and four with, if you don't trust cats.)

## Install

Claude Code:

```
/plugin marketplace add albertobarnabo/lazy-cat
/plugin install lazy-cat@lazy-cat
```

Claude Code, Gemini CLI and Codex together:

```bash
npx lazycat-skill
```

That adds a marked block to your `GEMINI.md` and `AGENTS.md` and leaves the rest of those files alone. Add `--project` for the current repo only. Or copy [SKILL.md](SKILL.md) to `~/.claude/skills/lazy-cat/SKILL.md` yourself.

Restart your session and it works on its own. To call it by name in Claude Code, type `/lazy-cat <task>`, or `/lazy-cat:lazy-cat <task>` if you installed the plugin. Unlike most cats, it answers.

## What the cat does

Before touching anything, it finds every place your change has to reach. If your repo already does the job, it uses that and lies back down. If not, it tries the standard library, the platform and the packages you've already got. Failing those, it writes a few lines of its own. A new package is the last resort, and there's a sigh.

Then it stops. The feature you didn't mention, the flag, the wrapper, the part you might need next year: all off the table. When your change replaces something, the old version gets deleted too. The reply is short, because you have to read that as well.

## What stays on the table

The cat knows which glasses are full. It leaves alone the checks on what users send you, whatever keeps their data from getting lost, security and accessibility.

Ask for tests, or for a complete, production-ready version, and it gets up and builds all of it. It leaves Terraform, Kubernetes and database queries to you and your agent. Those are the only closed doors a cat has ever respected.

## Questions

**Does it save tokens?**
Not really. An older version of this page said it did, by a lot. Those were estimates, and they [didn't hold up in live runs](tests/summary.md). What it saves is the reading.

**My agent already behaves.**
On many small edits, today's models do. This is for the edits where they don't.

**What happened to `think-twice` and `surgical`?**
Those were our first two skills. lazy-cat replaces both, so if you have them, delete their folders from `~/.claude/skills/`.

## License

[MIT](LICENSE). By [@albertobarnabo](https://github.com/albertobarnabo) and [@ayoubighissou99](https://github.com/ayoubighissou99). Parts of the skill, some word for word, are adapted from [Ponytail](https://github.com/DietrichGebert/ponytail) by [@DietrichGebert](https://github.com/DietrichGebert), also MIT.

[Pull requests](CONTRIBUTING.md) welcome. Small ones, obviously.
