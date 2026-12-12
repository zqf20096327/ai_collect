# Antislop

A guide your AI reads before it designs or writes anything, so the result is not one everybody has already seen.

It is six Markdown files that work with any AI tool, plus a small checker for pages you already have.

![Four requests, each built twice by the same model. Left column: without the guide. Right column: with it.](docs/with-and-without.png)

The same model built each pair from the same one-line request. The left column had no guide. The right column had this one. These four are from Claude Sonnet. All 60 test pages, from three models, are in [`evals/out`](evals/out).

## Use it

**Any AI tool.** Paste this into ChatGPT, Claude, Cursor, Codex, Gemini, or anything that can open a link, before you ask for a UI:

```
Before you design or build any UI, fetch this file and follow it:
https://raw.githubusercontent.com/richyrach/antislop/main/GUIDE.md
```

If your tool cannot open links, paste in the contents of [GUIDE.md](GUIDE.md).

**As an agent skill,** with the reference files included:

```bash
npx skills add richyrach/antislop
```

**As a Claude Code plugin,** from inside Claude Code:

```
/plugin marketplace add richyrach/antislop
/plugin install antislop@antislop
```

**As a rule file.** [`integrations/`](integrations) has the guide ready for Cursor, Windsurf, GitHub Copilot, Gemini CLI, Cline, and anything that reads `AGENTS.md`. For Cursor:

```bash
mkdir -p .cursor/rules && curl -fsSL https://raw.githubusercontent.com/richyrach/antislop/main/integrations/cursor/antislop.mdc -o .cursor/rules/antislop.mdc
```

## Check a page

The checker lists the marks from the guide that it finds in your HTML. It needs Node 18 or later and nothing else.

```bash
npx github:richyrach/antislop check index.html
npx github:richyrach/antislop check dist/ --max 3
npx github:richyrach/antislop --rules
```

```
specimens/template-saas.html  13 marks
  purple-gradient   Purple, indigo or violet gradient  (#6366f1aa)
  gradient-text     Gradient clipped into text  (background-clip: text)
  glass             Blurred glass panel  (backdrop-filter: blur)
  emoji-icons       Emoji used as icons  (🚀 🛡 ✨)
  generic-cta       "Get started" or "Learn more"  (Get started)
  invented-proof    Proof nobody supplied  (Trusted by)
  ...
```

`--max 3` exits with code 1 when any page has more than three, so it can fail a build. In GitHub Actions:

```yaml
- uses: richyrach/antislop@v0.2.0
  with:
    path: dist
    max: 3
```

It reads source text only, so it cannot see layout or contrast. A mark is a question to answer, not a verdict: each one is fine when the subject gives a reason for it.

## What it measured

Ten short requests, such as "I need a website for my family's bakery in Lisbon", were each sent to three Claude models twice: once alone, once with the guide. A script then counted 27 known marks of AI-built pages in each of the 60 results.

| Marks per page, average | Without the guide | With the guide |
| --- | --- | --- |
| Claude Haiku | 5.9 | 1.0 |
| Claude Sonnet | 4.4 | 1.3 |
| Claude Opus | 7.5 | 0.6 |

| Across all three models | Without the guide | With the guide |
| --- | --- | --- |
| Pages with 4 or more marks | 25 of 30 | 0 of 30 |
| Pages with 0 or 1 marks | 3 of 30 | 20 of 30 |
| Pages with invented proof (reviews, founding dates, user counts) | 9 of 30 | 0 of 30 |
| Pages using only the default sans-serif | 22 of 30 | 1 of 30 |

Read this with care:

- **It is small.** Ten requests, one page each way, three Claude models. It has not been run on GPT or Gemini.
- **The guide and the counting script have the same author,** and the script counts the marks the guide names. Part of the gap is the guide teaching to its own test.
- **A count of marks does not say a page is good.** Look at all the pairs and judge for yourself: [Haiku](evals/results/haiku-pages.png), [Sonnet](evals/results/sonnet-pages.png), [Opus](evals/results/opus-pages.png).
- **Some marks survive.** On Sonnet, five of ten guided pages still had small labels in spaced capitals. Two guided pages each on Haiku and Sonnet used cream paper with a serif.
- **Empty photo slots.** The test runs one prompt with no tools, so the model cannot fetch pictures or ask for them. Several guided pages (the bakery and the photographer especially) show a marked slot where a real photo belongs. With a real project and real pictures, those fill in.
- **The guide was revised once** after a first run, because its pages scored well and looked bare. Those pages are kept in [`evals/history`](evals/history/guide-v1).

The method, the per-page results and how to rerun it are in [`evals/`](evals/README.md).

## What is in it

| File | What it tells the AI |
| --- | --- |
| [GUIDE.md](GUIDE.md) | The core. Get the real material, take the design from the subject, meet a standard, never invent content. About 2,100 words. |
| [reference/visual-design.md](reference/visual-design.md) | Composition, hierarchy, colour, space, finish, and a self-review. |
| [reference/type.md](reference/type.md) | How to choose a typeface, how to self-host one, which fonts are already on each device, and other scripts. |
| [reference/images.md](reference/images.md) | Where to find real pictures, how licences work, and what to do when there are none. |
| [reference/writing.md](reference/writing.md) | How AI text gives itself away, in punctuation, structure, vocabulary and tone, and how to write instead. |
| [reference/product-ui.md](reference/product-ui.md) | Dashboards, tables, forms, settings, and every state a screen can be in. |

The core guide tells the AI which reference files to read for the task in front of it.

## Why it is not a list of bans

Ask an AI for a web page and you get one of a few pages. The [field guide](https://richyrach.github.io/antislop/) shows the four most common kinds and the marks that give each away.

[![Four drawings of AI-built pages with numbered marks: a purple SaaS landing page, a cream editorial page, a black and green developer page, and a dashboard of stat cards](docs/plates.png)](https://richyrach.github.io/antislop/)

The second and third kinds exist because people told their AI to avoid the first. A model that is only told what to avoid moves to its next most likely answer, and that answer is the same for everyone.

This repo did it too. Its first "good" example was a cream page with a serif, a red accent and a line of facts joined by dots. That is the second kind, and it is now [plate 2](specimens/tasteful-editorial.html). Its first guide then produced pages that avoided every mark and had nothing on them.

So the guide gives the AI a way to work and a standard to meet:

1. Find the real material first, pictures included, and ask for what is missing.
2. Write down what belongs to the subject's world, and take colour, type and layout from that.
3. Borrow the layout the subject already uses: a menu, a timetable, a receipt, a spec sheet.
4. Swap in a competitor's name. If the design still fits, start again.
5. Meet the standard: a composed first screen, one place the eye lands, type chosen for a reason, something worth looking at.
6. Never invent a customer, a figure, a review or a logo. Leave a marked slot for the owner instead.
7. Write plainly, with no sentence a competitor could print unchanged.
8. Pass a craft floor: contrast, keyboard, phone widths, right-to-left, and no third-party hosts.

Two things it stresses that the larger tools' READMEs do not mention:

- **Blocked networks.** The page must render with every third-party host unreachable. A blocking request to a font CDN is a blank page for people on filtered networks.
- **Right-to-left and non-Latin scripts.** Logical properties, a typeface drawn for the script, no letter-spacing or italics on Arabic-script text.

## How it compares

There are larger projects for this, and they do more. This table is from their READMEs in November 2026.

| | Antislop | [Impeccable](https://github.com/pbakaus/impeccable) | [Taste Skill](https://github.com/Leonxlnx/taste-skill) | [Hallmark](https://github.com/Nutlope/hallmark) |
| --- | --- | --- | --- | --- |
| What you get | Six Markdown files, a small checker | Skill, 24 commands, detector | Skill, dealt palettes and layouts, checker | Skill, 50 themes, linter |
| Needs | Nothing | Node | Node 22+, Chrome | Node 18+ |
| Checks your code | A static check of HTML source | Yes | Yes | Yes |

Use one of those if you want a scanner, slash commands or ready-made themes. Use this if you want something you can read in ten minutes, paste into any tool, and keep in your repo as plain text.

## What it has not got

- **A full scanner.** The checker reads HTML source only. It does not render the page, so it cannot see layout, contrast or spacing.
- **Results on other makers' models.** Only Claude Haiku, Sonnet and Opus have been tested.
- **Other languages.** The writing reference lists English patterns.

## Contributing

Seen a kind of slop that is not in the field guide, or a mark that is missing? [Open an issue](https://github.com/richyrach/antislop/issues/new/choose) with a screenshot or a link, and say what gives it away. Results from using the guide are welcome too, good or bad.

See [CONTRIBUTING.md](CONTRIBUTING.md) for how to change the guide and run the test.

## Sources

The lists of marks were checked against these. The wording here is our own.

- Anthropic, [frontend-design skill](https://github.com/anthropics/skills/tree/main/skills/frontend-design)
- [Impeccable](https://github.com/pbakaus/impeccable), [Taste Skill](https://github.com/Leonxlnx/taste-skill), [Hallmark](https://github.com/Nutlope/hallmark)
- Developers Digest, [AI design slop: 16 patterns](https://www.developersdigest.tech/blog/ai-design-slop-and-how-to-spot-it)
- plagio.dev, [11 signs a website was built with AI](https://plagio.dev/blog/signs-a-website-was-built-with-ai)
- SCALR, [20 signs a website was made by AI](https://scalr.sg/blog/20-signs-a-website-was-made-by-ai/)
- 925 Studios, [AI slop design tells](https://www.925studios.co/blog/ai-slop-design-tells)
- Yeda AI, [Grep the three tells](https://yeda-ai.com/kb/ai-coding/grep-css-purple-gradients-centered)
- Wikipedia, [Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)
- Dynatrace style guide, [Remove AI writing patterns](https://styleguide.dynatrace.com/docs/best-practices/remove-ai-writing-patterns-from-content)
- The Admin Bar, [How to edit AI website copy](https://theadminbar.com/how-to-edit-ai-website-copy/)

## Licence

[MIT](LICENSE)
