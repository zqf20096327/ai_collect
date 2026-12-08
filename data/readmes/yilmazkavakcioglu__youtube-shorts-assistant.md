# YouTube Shorts Assistant 🎬

**Version 1.2.0** · [Changelog](CHANGELOG.md)

A **YouTube Shorts team lead for Claude**: 4 Claude skills that run your Shorts channels from ideas and scripts to policy checks and weekly reports.

## What's inside

| Skill | What it does |
| --- | --- |
| `youtube-assistant` | The team lead. Runs the weekly production cycle, routes work to the other skills, reports the top 5 / bottom 5. |
| `shorts-channel-strategy` | Niche selection, channel setup, 90-day plan, reading YouTube Studio analytics. |
| `shorts-script` | 3 hook options, second-by-second scripts, titles, descriptions, Reels/TikTok versions. |
| `shorts-policy-check` | Pre-publish risk review against YouTube's monetization policies. |

## Example

> **You:** Write a script about why phone batteries die faster in the cold. Channel: everyday science, English, 30 seconds.
>
> **Claude (with `shorts-script`):**
>
> **Hook options**
> 1. *Visual:* breath fogging in front of a phone at 100%, then it drops to 12%. *Line:* "This phone lost 88% in one minute outside. Here's why." *On-screen:* "100% → 12%"
> 2. *Visual:* phone in a freezer bag next to an ice cube. *Line:* "Never charge your phone like this in winter."
> 3. *Visual:* a hand warming the phone, battery jumps back up. *Line:* "Your battery isn't dead. It's just cold."
>
> **Script (option 1)**
>
> | Sec | Visual | Voice | On-screen text |
> |---|---|---|---|
> | 0-3 | Phone drops from 100% to 12% | "This phone lost 88% in one minute outside. Here's why." | 100% → 12% |
> | 3-9 | Animated cutaway of ions moving | "Inside, lithium ions move through liquid. Cold makes that liquid thick." | Cold = slow ions |
> | 9-17 | Meter dropping under load | "Slow ions can't keep up, so the phone reads the voltage as nearly empty." | Voltage sag |
> | 17-26 | Hand warms phone, % climbs | "Warm it up and the charge comes back. Nothing was lost." | It comes back |
> | 26-30 | Back to the fogging breath | "So keep it in an inside pocket." | Inside pocket |
>
> **Title:** Why Phone Batteries Die in the Cold · **Hashtags:** #phonebattery #science #Shorts
> **Policy flag:** no AI voice or realistic AI visuals, so no AI label needed.

*Illustrative example of the output format, not a recorded session.*

## What it's built on

Research from November 2026:

- The YouTube Partner Program changes taking effect February 1, 2027 (20M Shorts views to join, an ongoing 10M threshold for Shorts ad revenue)
- The "inauthentic / repetitive content" and reused content policies
- How the Shorts algorithm works: viewed vs swiped away, percentage viewed, loops
- What top Shorts creators do: one-second hooks, writing the hook and last line first, foreshadowing, hard endings, content buckets, top 5 / bottom 5 reviews
- Shorts SEO, revenue reality (RPM, country differences), gear priorities

> ⚠️ Numbers and policies change. The assistant is written to check current information before money or policy decisions. Not legal or financial advice.

## Install

**Claude Code (plugin):**

```
/plugin marketplace add yilmazkavakcioglu/youtube-shorts-assistant
/plugin install youtube-shorts-assistant@yilmaz-shorts-tools
```

**Any agent (npx skills):**

```bash
npx skills add yilmazkavakcioglu/youtube-shorts-assistant
```

**Manual copy:**

```bash
git clone https://github.com/yilmazkavakcioglu/youtube-shorts-assistant.git
cp -r youtube-shorts-assistant/skills/* ~/.claude/skills/
```

**Claude app (claude.ai):** Zip each folder inside `skills/` separately and upload them in the Skills section of Claude's settings.

## Usage

Tell Claude:

- "YouTube assistant, I'm starting a new channel"
- "Give me 8 Shorts ideas for this week"
- "Write a script about …"
- "Run a policy check on this Short before I publish it"
- "Here's this week's Studio data: … give me the report"

In the first conversation the assistant asks how many channels you run, in which languages and niches, and at what pace. It replies in your language.

## Contributing

Issues and pull requests are welcome, especially updates when YouTube changes its policies or thresholds.

## Author

Made by **Yılmaz Kavakçıoğlu**: art director and content creator based in Istanbul, working on brand identity, visual systems and AI-powered creative workflows.

- GitHub: [@yilmazkavakcioglu](https://github.com/yilmazkavakcioglu)
- LinkedIn: [yilmazkavakcioglu](https://www.linkedin.com/in/yilmazkavakcioglu/)
- Instagram: [@yilmazcreativee](https://www.instagram.com/yilmazcreativee/)

If this helps you, a ⭐ on the repo helps others find it.

## License

MIT
