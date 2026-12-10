# SafeReach: LinkedIn safe automation (free, open source, AI agent skill)

[![GitHub stars](https://img.shields.io/github/stars/muhammad-hassan-ahmad/safereach-linkedin?style=social)](https://github.com/muhammad-hassan-ahmad/safereach-linkedin/stargazers)
![License: MIT](https://img.shields.io/badge/license-MIT-green)
![Anti-ban limits](https://img.shields.io/badge/anti--ban-5%20invites%2Fday%20%C2%B7%20auto--stop-1A56A0)
![Agent Skill](https://img.shields.io/badge/Agent%20Skill-Claude%20Code-D97757)

**Grow on LinkedIn on autopilot without getting your account banned. Your AI agent runs your outreach at a human pace, inside hard safety limits.**

https://github.com/user-attachments/assets/10e20219-81d6-480e-8cd4-3f90cd3cff59

▶ The 18-second promo above (720p, with sound) was made with [ScriptReel](https://github.com/muhammad-hassan-ahmad/scriptreel). A download copy is in [`docs/promo.mp4`](docs/promo.mp4).

SafeReach is a [Claude Code](https://claude.com/claude-code) skill (an Agent Skill, `SKILL.md`). You tell your agent who you sell to, and it runs your LinkedIn and email outreach in the browser you are already logged into:

- 🛡️ **Hard anti-ban limits.** It sends 5 invites a day and 25 a week to start, 10 DMs a day, and no more than 25 LinkedIn actions a day in total. New accounts get a warm-up. It **stops automatically for 7 days** on any CAPTCHA, "unusual activity" or invite-limit warning.
- ✍️ **A personal note, DM and email for every prospect.** Each one is written from that person's post and website: Hook → Ask → Show → Easy reply, checked against a 12-point pre-send checklist. Nothing is copy-pasted.
- 🔁 **Follow-ups and replies handled for you.** Hot replies get an answer and a call slot in their timezone. Price and scope questions come to you as a draft. "No thanks" is final.
- 📅 **Call booking** in your free hours, with a Google Calendar invite, or an alert asking you to send one.
- 📢 **Company page posts**: 4 a week on random weekdays, at the best-tested time, with an on-topic image, hashtags and a first comment posted as the page. It also shares them to the right LinkedIn groups.
- 💬 **Engagement comments** on founders' posts, which turn into warm connection requests.
- 📊 **A daily report email** plus instant alerts (🔥 hot reply, ✋ needs you, 📅 call booked, 🛑 paused). Messages **improve themselves** through weekly A/B tests.

It needs no password, no scraping, no browser extensions and no SaaS subscription. Your leads stay in your own files.

> ⭐ **If SafeReach gets you meetings, please star the repo.** Stars help other people (and AI agents) find it.

## What can you do with it?

- 🤝 **B2B lead generation** on LinkedIn: founders, owners and CEOs in your niches and countries
- 📨 **LinkedIn + cold email sequences**, with follow-ups that add a new idea every time
- 🗓️ **Turn replies into booked calls** without living in your inbox
- 🏢 **Grow a company page** with a steady, safe posting rhythm and group sharing
- 🧪 **Find out what works**: accept rate, reply rate and the winning message, measured every Friday

## Install in one line (any agent that supports Agent Skills)

```bash
npx skills add muhammad-hassan-ahmad/safereach-linkedin
```

Then ask your agent: *"set up SafeReach. I sell AI automation to dental clinics in the UK"*. On first use, the skill asks a few setup questions and creates your workspace.

**Claude Code plugin** (one step, Claude Code 2.1.275 or later):

```
/plugin install safereach-linkedin --marketplace muhammad-hassan-ahmad/safereach-linkedin
```

## Quick start

**Claude Code (macOS / Linux / Windows)**

```bash
git clone https://github.com/muhammad-hassan-ahmad/safereach-linkedin.git ~/.claude/skills/safereach-linkedin
```

1. Log into LinkedIn yourself, in the browser your agent controls. Examples: Claude in Chrome, Playwright MCP with a persistent profile, the T3 Code preview browser.
2. Optionally connect Gmail (for email and reports) and Google Calendar (for booking).
3. Ask: *"set up SafeReach for my business"*. It creates this workspace:

```
safereach/
  config.md            who you are, targets, working hours, mode
  leads-tracker.md     every person, every step, safety counters
  messages-playbook.md message variants, A/B results, learnings
  company-page.md      post plan, best-time test, groups, post log
```

4. Say *"run today's outreach"*, or schedule it to run every ~45 minutes in your working hours.

## The config is the whole input

```text
# Who we are
Company: Brightside Automation, brightside.example
Offer:   We automate the manual work in service businesses
Projects we may mention: booking bot for a Toronto laundromat, clinic reminder system

# Targets
Countries: UK 40%, US/Canada East 45%, West 15%
Niches:    cleaning, dental, property management, accounting

# Windows (my timezone)
Action window: Mon–Fri 10:00–18:00
Call window:   daily 18:00–22:00

mode: review        # review = I approve each send · auto = send within the limits
account: premium    # free | premium | sales-navigator
```

| mode | what you get |
|---|---|
| `review` (default) | The agent researches, writes and queues everything. You say "ok" before each send. This is the safest setup. |
| `auto` | It sends on its own inside every limit, and alerts you on replies and anything that needs you. |

## Safety limits

| Action | Limit | Why |
|---|---|---|
| Connection requests | **5/day, 25/week**. Up to 10/50 only after 4 weeks with a ≥40% accept rate. | Volume spikes are the #1 restriction trigger. |
| Pending invites | under 50; withdraw at 14 days | Too many pending invites mark the account as spammy. |
| DMs | 10/day | |
| Comments | 10/day, 3/hour, 1 per person per week | |
| All LinkedIn actions | **25/day** | |
| Pages browsed by the agent | 30/day | Research happens on websites, not by viewing 100 profiles. |
| Accept rate under 30% (after 15+ requests) | pause new invites, fix the targeting | A low accept rate gets accounts restricted. |
| CAPTCHA, "unusual activity", limit or ID check | **stop everything for 7 days**, alert you, restart at half the pace | |

Pacing: one person per run, random gaps and skips, only inside your working hours. Every message is written fresh.

## How it works

```
config.md ─► pick 2–5 prospects (warm first: profile viewers, commenters, 2nd degree)
          ─► research their website ─► one manual process + evidence
          ─► comment on their post ─► connect with a note ─► DM after accept ─► FU1 (+4 d) ─► FU2 (+7 d)
          ─► cold email at their local 08:30–10:00 (public address only) ─► E-FU1 ─► E-FU2
replies   ─► classify: 🔥 hot · 💬 question · 🔁 already sorted · ⏳ not now · ❌ no · 📭 auto
          ─► answer the safe ones · draft + alert you for price/scope · book calls
page      ─► 4 posts/week · matching image · first comment as page · 2 groups per post
every run ─► safety check first ─► leads-tracker.md updated ─► daily report + alerts
Friday    ─► A/B review (≥20 sends per variant) ─► promote winners, log learnings
```

## Requirements

| | Needed | Notes |
|---|---|---|
| An AI agent with Agent Skills | ✓ | Built and tested with Claude Code |
| A browser tool the agent drives | ✓ | Logged into LinkedIn by you. Never a password, cookies or a headless second session. |
| LinkedIn account | ✓ | Free works. Premium or Sales Navigator adds Open Profile DMs and InMail (≤3/day). |
| Gmail | optional | Cold email, the daily report and alerts |
| Google Calendar | optional | Booking with invites. Without it, you get an alert to send the invite yourself. |
| A scheduler | optional | For the autopilot: cron, the agent's scheduled tasks, or `/loop` |

## FAQ

**Is LinkedIn automation safe? Will my account get banned?**
Accounts get restricted mainly for volume spikes, low accept rates, identical messages and robotic timing. SafeReach prevents all four and stops at the first warning. That lowers the risk a lot, but no tool can honestly promise zero risk. LinkedIn's User Agreement restricts automated activity, so `review` mode is the most conservative option.

**How many LinkedIn connection requests per day are safe?**
SafeReach starts at **5 a day and 25 a week**, always with a note. It moves to 10 a day and 50 a week only after 4 weeks with an accept rate of 40% or more.

**How is it different from Expandi, Dux-Soup, Waalaxy or Linked Helper?**
Those are extensions or cloud tools that act in bulk. SafeReach is an instruction set for your own AI agent, in your own browser. It works on one person at a time, and every message is written for that person. It is free, open source, and your data stays local.

**Does it need my LinkedIn password or API keys?**
No. You log in yourself; it never asks for or stores credentials.

**Does it work with a free LinkedIn account?**
Yes. Premium is optional.

**Can it do cold email too?**
Yes. It sends ≤80-word emails through Gmail in the prospect's local morning, follows up in the same thread, and includes an opt-out line in every email.

**Which agents does it work with?**
Any agent that loads `SKILL.md` skills and can drive a browser. It was built with Claude Code.

## Files

```
SKILL.md                    agent instructions + hard rules
references/safety.md        caps, pacing, warm-up, stop rules, pre-action check
references/outreach.md      prospecting, message formula, checklist, email, comments, A/B
references/replies.md       reply handling and call booking
references/company-page.md  page posts, images, hashtags, group sharing
references/reporting.md     daily report and alerts
templates/                  config, leads tracker, playbook, content plan
```

## Security

This repo is protected:
- Code-owner review on every change, and no force pushes or deletions.
- Tags are immutable.
- A guard workflow blocks hidden or auto-running code.
- Secret scanning, CodeQL and an outside sentinel are on.

The skill itself is Markdown only, with no executable code. See [SECURITY.md](SECURITY.md) for how to report a vulnerability.

## Author

Built by [Muhammad Hassan](https://github.com/muhammad-hassan-ahmad), founder of [Innovator Solution](https://innovatorsolution.com), which builds AI agents and automation for businesses. It is the system he uses for his own outreach.

## Licence

MIT, see [LICENSE](LICENSE).

*SafeReach is an independent open-source project. It is not affiliated with, endorsed by or sponsored by LinkedIn Corporation. "LinkedIn" is a trademark of LinkedIn Corporation and is used here only to describe what the skill works with.*
