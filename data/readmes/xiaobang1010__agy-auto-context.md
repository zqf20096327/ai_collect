# Dynamic Context

[![CI](https://github.com/xiaobang1010/agy-auto-context/actions/workflows/test.yml/badge.svg)](https://github.com/xiaobang1010/agy-auto-context/actions/workflows/test.yml)
[![Node](https://img.shields.io/badge/node-%3E%3D20-339933)](https://nodejs.org/)
[![Dependencies](https://img.shields.io/badge/dependencies-0-2563eb)](#quick-install)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

English | [简体中文](./README.zh-CN.md)

**Dynamic Context** is a zero-dependency, 100% local plugin for Antigravity App that prevents bloated threads and cold-cache spikes from draining your 5-hour and weekly quota: it runs native in-place `/compact` at turn end on hot limits, performs zero-token `@conversation` handoffs on cold idle, and reports **per-step actual cache hit rates** and your **full-cost weekly quota multiplier** live in the toolbar panel.

![Dynamic Context Preview](./assets/preview-en.svg)

## Benchmarks

Before vs. after on real multi-session coding workflows (44 sessions / 2,562 steps, Gemini 4 Neon & Helium):

| Metric | Before (`839` steps) | After (`1,723` steps) | Delta |
| :--- | :---: | :---: | :--- |
| **Cache hit rate** | `90.5%` | **`94.8%`** (`95.4%` managed) | **`+4.3 pp`** (per-step actual, reset-aware) |
| **Weighted cost / step** | `42.9K` | **`25.3K`** | **`-41.0%`** (incl. output & compaction cost) |
| **Weekly quota multiplier** | `1.00×` | **`1.70×`** (up to `2.02×` same-model) | **~70% more work per weekly quota** |

> **Methodology**: Cache hit rate is computed per step from actual `cache_read / (input + cache_read)` without carrying over stale cache. Weighted cost and weekly multiplier include both output tokens (`input : cache_read : output = 1 : 0.05 : 6`) and compaction summary overhead rather than input-only estimates.

## When It Triggers

All thresholds and toggles are configurable in the panel or via chat.

| State | Default Condition | Action |
| :--- | :--- | :--- |
| Small / healthy | Context `< 100K`, or `100K–300K` with idle `< 45 min` | Pass through untouched |
| Cold cache | Idle `>= 45 min` and context `>= 100K` | Zero-token new-session handoff with native `@conversation` references |
| Hot cache limit | Context `>= 300K` | Native in-place `/compact` at turn end via optional Windows helper (falls back to handoff when off/unavailable) |

## Core Features

- **Per-step cache hit rate & reset alerts**: Calculated directly from session logs (`cache_read_tokens / (input_tokens + cache_read_tokens)`) with instant cache-reset and sudden-drop indicators in the panel.
- **Full-cost weekly quota multiplier & session savings**: Accounts for both model output tokens and compaction summary output, displaying **Session saved** and **Weekly multiplier (`N.NN×`)** side by side.
- **Hot-cache in-place `/compact` (toggleable)**: On Windows, a local UI Automation helper triggers native `/compact` right after a turn finishes above the hot limit—keeping the same window, live background tasks, and zero clipboard touch (yields automatically if you are typing).
- **Cold-cache `@conversation` handoff & stitched history**: Intercepts expired-cache turns with `0` old-window tokens and `0` extra summarizer calls, archives or cleans up old shells after backing up session records and artifacts, and lets you browse/search the full stitched history chain in the side panel.
- **Per-`(account, model)` isolation, 30 languages, zero dependencies**: Tracks cache clocks independently per account and model (with instance-fingerprint checks across restarts); pure Node.js ESM (`>= 20`), 100% local, skips subagents/mid-turn steps/slash commands, and fails open on errors.

## Platform Support

| Platform | Cache Hit / Weekly Multiplier Panel, Cold `@conversation` Handoff & Stitched History | Hot-Cache Native In-Place `/compact` |
| :--- | :--- | :--- |
| Windows | Supported | Supported (optional toggle) |
| macOS / Linux | Supported | Automatic fallback to plugin handoff |

## Quick Install

Requires Antigravity App and `Node.js >= 20`:

**Option 1 (easiest): Paste this prompt directly to Antigravity**

> Clone and install `https://github.com/xiaobang1010/agy-auto-context` by running `node ./scripts/install-local.mjs`

**Option 2: Install from terminal**

```bash
git clone https://github.com/xiaobang1010/agy-auto-context.git
cd agy-auto-context && node ./scripts/install-local.mjs
```

Syncs cleanly to `~/.gemini/config/plugins/agy-auto-context/` without touching `~/.gemini/config/config.json`. Restart or reload plugins in Antigravity App to pin the **Dynamic Context** icon to the top-right toolbar.

- **Update**: When a new stable GitHub Release is published, the bottom Version row in the side panel quietly surfaces a one-click SHA-256 verified update button (checks read-only once every 24h, can be disabled via `cli.mjs config --check-updates false`, never uploads local data); you can also ask the assistant to update or run `git pull && node ./scripts/install-local.mjs`, then reload plugins.
- **Uninstall**: Remove `~/.gemini/config/plugins/agy-auto-context` and reload plugins.

## Usage & Tests

- **Side panel**: Click the toolbar ring icon to inspect cache hit rate, session savings, weekly quota multiplier, and stitched history, or adjust toggles and thresholds.
- **Chat skill**: Ask the assistant to inspect status, update thresholds/toggles/language, or run a manual handoff (`auto-context` skill).
- **Tests**: `npm test`
