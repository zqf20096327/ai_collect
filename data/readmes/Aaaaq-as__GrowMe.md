# GrowMe · 0.1.1

English · [简体中文](README.zh-CN.md)

**Give your AI a correction. See whether you need to repeat it next time.**

GrowMe is a lightweight agent skill for learning from feedback. It helps an assistant tell a one-off request from a lasting preference, fix a missed instruction, or practice a skill on a fresh example. If a short reminder works just as well, keep it simple.

## Try it

Copy the entire [growme folder](skills/growme/) into your agent’s skills directory, including its references. Alternatively, ask an assistant with local file access to read [SKILL.md](skills/growme/SKILL.md) and follow it. No scripts, background services or extra dependencies are required.

> $growme Crop out the road sign on this cover only. Keep the full artwork for future covers. Which instruction applies just once? Don't save anything.

> $growme My draft says “Conversion rose from 20% to 25%, an increase of 5%.” Fix the wording, try a new example, and show when the same calculation would fail.

> $growme Review the reporting rule we saved. Limit it to monthly reports and stop applying it to weekly updates. Show me the proposed change before saving it.

The first request should preserve the standing preference. The second should distinguish a rise of **5 percentage points** from a **25% relative increase**. The third needs an existing record or clear context.

## Language

English is the default. Say `$growme 用中文回答` for Chinese in this conversation or `$growme Reply in English` to switch back. Say “for this reply only” to make a temporary change. A language switch does not save a preference. You can request an English explanation while keeping your original document in Chinese.

## What carries over?

Your agent provides file access, search and editing. GrowMe only saves lessons with permission. Use existing project records or a private location. If no location exists, the fallback is a project-local `GrowMe-notes/` folder. Keep private notes out of public repositories and distributed skill packages.

Future sessions need access to the skill and saved records. GrowMe does not change model weights. To check whether a lesson helped, revisit the next real delivery and see whether the same correction was needed. See [record keeping and withdrawal](skills/growme/references/records.md).

## License

[MIT](LICENSE) · Copyright (c) 2026 啊啊啊阿乔
