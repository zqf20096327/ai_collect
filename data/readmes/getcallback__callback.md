<p align="center"><img src="desktop/icon.png" width="104" height="104" alt="The Callback logo"></p>

<h1 align="center">Callback</h1>

<p align="center"><strong>A talent agent for software and AI engineers, on your own computer.</strong><br>It looks for jobs every morning, says which few are worth an evening and why, and gets your CV, letter and answers ready. You press Submit.</p>

<p align="center"><img src="site/img/demo.gif" width="800" height="500" alt="Half a minute of Callback at work: what is worth their time this morning, a good job with its score and its catch, a post to skip because it looks fake, an application that is ready, and an offer explained. Every name in it is made up."></p>

<p align="center">Made by <a href="https://github.com/rajdeepmondaldotcom">Rajdeep Mondal</a>, for friends who were laid off.</p>

<p align="center" id="install-it">Free and open source. It needs a paid Claude plan, from <a href="https://claude.com/pricing">20 dollars a month</a> before tax.</p>
<!-- The price is also in site/index.html, docs/INSTALL.md and web/src/components/settings/claude.tsx. Change all of them together. -->

**Mac and Linux:** open Terminal, paste this line and press Return.

```bash
curl -fsSL https://raw.githubusercontent.com/getcallback/callback/main/install.sh | sh
```

**Windows 10 and 11:** the same in PowerShell.

```powershell
irm https://raw.githubusercontent.com/getcallback/callback/main/install.ps1 | iex
```

[What the line does and what you need](docs/INSTALL.md), or [try it first in your browser](https://getcallback.xyz), with a made-up person.

## Why I built this

One of the reasons is that many of my close friends were hit by layoffs. I could not help them directly, so I made this, to help them in whatever way I can.

If you are looking for work too, it is for you as well. I hope it makes the search a little lighter, and that you get your callback soon.

## What it does by itself

You say yes once to the mornings, and once to your Gmail. Then, while your computer is on:

- **Every morning at seven** it looks for new jobs on companies' own hiring pages and in public lists. It reads the ones that suit you best, says what the catch is and which look fake, and gets the best few ready, until six are waiting for you to send. If the computer was off, it begins when it is back.
- **When a company writes to you**, it says what they want and puts your reply into your Gmail drafts. You press Send.
- **When you have applied**, it saves the day, says when to follow up, and gets the next best job ready.
- **It tells you when something matters**: an invitation, a test, an offer, a talk in an hour. At most three times a day, and at night only before a talk.
- **It leaves you the last 30% of your Claude plan.** What it begins by itself waits then, except for an answer from a company.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="site/img/jobs-wide-dark.webp">
  <img src="site/img/jobs-wide-light.webp" alt="The Jobs screen: the best matches on the left, and one job on the right with its score, why it fits and why it may not. Every name in it is made up.">
</picture>

It also fills in the employer's form for you to check, finds who to write to there, practises the interview with you and reads the offer line by line. [Everything it does](docs/WHAT_IT_DOES.md).

## What it never does

- Press Submit, send a message, post anything or make an account for you. In a form, [code keeps it off the button](web/src/lib/apply/submit-guard.mjs).
- Put a number, a quote or a link in your CV that is not in your own history. [Code checks every draft](agent/grounding.mjs).
- Track you. There are no analytics, no Callback account, and no server that sees your files.
- Read a site whose rules keep software out, such as LinkedIn, Naukri and Glassdoor.

## What you need

- **A paid Claude plan.** Callback thinks with Claude Code, the program made by Anthropic, signed in as you. The free plan does not work. Whether Callback fits Anthropic's rules is for Anthropic to say, and Anthropic does not endorse it. [The rules, and how to pay for each use instead](docs/INSTALL.md#what-you-need).
- **A Mac, Windows 10 or 11, or Linux**, with about 2 GB of disk.

It is new, and nobody has reported a result yet. In four trials on 31 December 2026, the first real job was ready 9 to 14 minutes after the CV. One application takes about 4 minutes and 8 calls to Claude.

## What leaves your computer

Your CV, jobs, contacts and pay are kept in one folder on your computer. What Claude has to read goes to Anthropic, through your own plan. Your answers go into the employer's form when it is filled in with you. If you connect your Gmail, it is searched only for companies where you applied or have an application ready. [The full list, with who gets what](docs/WHAT_LEAVES_YOUR_COMPUTER.md).

## How it is built

**Claude does the reading and writing. Code makes the decisions that must not be wrong:** the score, whether a post can be trusted, and whether every number, quote and link in a draft is in your own history. Your files are plain text in a folder, without a database. There are more than 60 readers for job boards.

Read [how it fits together](docs/ARCHITECTURE.md), [which files are yours](docs/DATA_CONTRACT.md), [what studies say about its rules](docs/WHY.md), [what you can run in a terminal](docs/SCRIPTS.md) and [how to change it](CONTRIBUTING.md).

## Keep it or remove it

On a Mac where Callback starts by itself, Settings has **Update now**. [One command](docs/INSTALL.md#keep-it-or-remove-it) updates, repairs or removes it anywhere, and your files stay unless you say no to that.

When something does not work, [open an issue](https://github.com/getcallback/callback/issues) and say what you did and what you saw. Leave out your CV, names and pay. You can also [ask a question](https://github.com/getcallback/callback/discussions). When a company writes back, [tell the next person what helped](https://github.com/getcallback/callback/issues/new?template=callback.yml). A star helps them find it.

Callback is under the [MIT license](LICENSE). [CREDITS.md](CREDITS.md) says what comes from others.
