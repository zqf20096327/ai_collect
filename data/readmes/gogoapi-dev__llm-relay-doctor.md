# llm-relay-doctor

> Zero-dependency deterministic health & protocol auditor for third-party **OpenAI / Anthropic / Gemini** API relays used with AI coding agents (Claude Code, Codex CLI, Cursor, Windsurf, Cline, etc.).

English | [简体中文](./README.zh-CN.md)

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Node.js >= 18](https://img.shields.io/badge/node-%3E%3D18.0.0-brightgreen.svg)](https://nodejs.org)
[![Dependencies: 0](https://img.shields.io/badge/dependencies-0-success.svg)](./package.json)

---

## Design Philosophy (Honest Scope)

Most "relay verification" scripts try to guess model identities with trick riddles or offline fingerprint classifiers. Those heuristics produce high false-positive rates across minor model revisions and are easily gamed.

**`llm-relay-doctor` does NOT do black-box model-fingerprint guessing.**

Instead, it audits **five 100% deterministic, wire-level engineering signals** that directly affect whether your coding agent works reliably and whether you are being silently overcharged:

1. **Zero-Injection Accounting**: Sends a minimal 4-word prompt and checks exact reported input tokens (including hidden cached system prompts on Anthropic and unexpected `instructions` on OpenAI Responses).
2. **Prompt Cache Truth**: Runs a cold-vs-warm 2-turn fixed prefix (~4,800 tokens, salted per run so Turn 1 is guaranteed cold) and measures real `cache_read_input_tokens` / `cached_tokens`, Turn 1 cache write vs Turn 2 cache read, TTFT delta, and a transparent 100-turn agent bill multiplier.
3. **Native Protocol, Thinking Signature & Tool Calling**:
   - **Anthropic `/v1/messages`**: Checks whether thinking-capable models return a thinking block with a valid Base64 `thinking.signature` (length `>= 100` PASS, `20–99` WARN, missing/invalid FAIL). **Important**: this validates wire-level format integrity required for multi-turn tool loops, **NOT cryptographic proof of origin**.
   - **OpenAI `/v1/responses`**: Verifies real native SSE events (`response.output_text.delta`, `response.completed`) and catches relays pretending to support Responses by wrapping `/v1/chat/completions`.
   - **Nested JSON Schema Tool Calling**: Verifies native tool emission, exact tool name preservation, and nested array/boolean parameter types.
4. **True Streaming & Speed**: Measures TTFT (first non-empty delta, never `message_start`), first visible text latency, sustained `tok/s`, and catches buffered/fake streams (guarded by `output_tokens >= 150` or `>= 600` chars to avoid false alarms on short replies).
5. **Opt-in Long-Context Needle (`--long 64k|128k`)**: Disabled by default so routine checks cost only a few cents. When enabled (with mandatory cost confirmation unless `--yes`), embeds a random port + deploy hash at 15%–35% depth and verifies both exact recall and reported `prompt_tokens`.

---

## Quick Start (Zero Install)

Requires **Node.js >= 18** (uses built-in `fetch`, `node:crypto`, `node:perf_hooks`; zero npm dependencies).

```bash
# Anthropic /v1/messages (Claude Code relay)
RELAY_API_KEY="sk-ant-xxx" npx github:gogoapi-dev/llm-relay-doctor \
  --base-url https://api.example.com \
  --model claude-sonnet-4-5 \
  --protocol anthropic

# OpenAI /v1/responses (Codex CLI relay)
RELAY_API_KEY="sk-xxx" npx github:gogoapi-dev/llm-relay-doctor \
  --base-url https://api.example.com/v1 \
  --model gpt-5.3-codex \
  --protocol responses

# OpenAI-compatible /v1/chat/completions
RELAY_API_KEY="sk-xxx" npx github:gogoapi-dev/llm-relay-doctor \
  --base-url https://api.example.com/v1 \
  --model deepseek-chat

# Gemini native /v1beta (API key sent via x-goog-api-key header, never in URL query)
RELAY_API_KEY="AIza..." npx github:gogoapi-dev/llm-relay-doctor \
  --base-url https://generativelanguage.googleapis.com \
  --model gemini-2.5-pro \
  --protocol gemini
```

Or clone and run directly without `npm install`:

```bash
git clone https://github.com/gogoapi-dev/llm-relay-doctor.git
cd llm-relay-doctor
RELAY_API_KEY="sk-xxx" node bin/relay-doctor.mjs --base-url https://api.example.com --model claude-sonnet-4-5
```

---

## Sample Output (Anonymized Real-World Comparison)

### Healthy Native Relay

```text
════════════════════════════════════════════════════════════════════════
  llm-relay-doctor v0.1.0 · Deterministic LLM Relay Audit Report
════════════════════════════════════════════════════════════════════════
  Endpoint:  https://relay-a.example/v1/messages
  Target:    claude-sonnet-5-6  (anthropic)
  API Key:   sk-g***9f2a  |  Checked: 2026-12-26T02:10:15.000Z
────────────────────────────────────────────────────────────────────────
  [PASS]  1. Zero-Injection Check
          Clean prompt (18 tok, baseline <=35)
  [PASS]  2. Prompt Cache Truth
          Hit 96.2% (T1 write=4816, T2 read=4816/5006) | TTFT 1920ms -> 640ms | 100-turn ~1.2x
  [PASS]  3. Protocol & Signature
          thinking.signature valid Base64 (len=412, mode=adaptive; wire format only, non-cryptographic) | Tool: Nested JSON Schema tool call intact
  [PASS]  4. Streaming & Speed
          TTFT 612ms | First-text 612ms | 88.4 tok/s | True streaming
  [SKIP]  5. Long-Context Needle
          Skipped by default (enable with --long 64k or --long 128k)
────────────────────────────────────────────────────────────────────────
  Verdict:  ALL DETERMINISTIC CHECKS PASSED (PASS)
  Counts:   PASS=4  WARN=0  FAIL=0  UNKNOWN=0  SKIP=1
════════════════════════════════════════════════════════════════════════
```

### Problematic Relay (Hidden Prompt + Stripped Cache + Buffered Stream)

```text
  [FAIL]  1. Zero-Injection Check
          Hidden prompt injection likely: 1,420 tok (+1402 over ~18 baseline; FAIL >120)
  [FAIL]  2. Prompt Cache Truth
          Cache miss 0% (T1 write=0, T2 read=0/6236) | TTFT 2850ms -> 2910ms | 100-turn ~6.4x bill
  [FAIL]  3. Protocol & Signature
          thinking.signature missing/empty (breaks multi-turn Claude Code tool loops; format check only, non-cryptographic) | Tool: Tool called with schema mismatch (dry_run="true" (string))
  [FAIL]  4. Streaming & Speed
          TTFT 5420ms | First-text 5420ms | 112.0 tok/s | Buffered/fake stream suspected (1 chunks, maxChunk=100%)
```

---

## CLI Options

| Flag | Default | Description |
| --- | --- | --- |
| `--base-url, -u <url>` | `$RELAY_BASE_URL` | Target relay URL (`http://` or `https://` only) |
| `--api-key, -k <key>` | `$RELAY_API_KEY` | API key (prefer env var or hidden TTY prompt to avoid shell history) |
| `--model, -m <id>` | `$RELAY_MODEL` | Model ID to audit |
| `--protocol, -p <type>` | auto-inferred | `anthropic`, `openai`, `responses`, or `gemini` |
| `--cache-tokens <n>` | `4800` | Static prefix size for Prompt Cache test (`>= 1200`) |
| `--long <size>` | off | Opt-in long-context needle test (e.g. `64k`, `128k`); prompts for cost confirmation |
| `--yes, -y` | `false` | Confirm `--long` cost automatically in non-interactive shells |
| `--json` | `false` | Emit redacted structured JSON report (safe to paste in forums/issues) |
| `--lang <en\|zh>` | auto | Terminal report language |
| `--strict` | `false` | Return exit code `2` if any check is `WARN` |
| `--no-color` | `$NO_COLOR` | Disable ANSI colors |
| `--timeout <ms>` | `45000` | Per-request timeout in ms |

### Threshold Reference

- **Zero-Injection**:
  - OpenAI / Responses / Anthropic: `<= 35` PASS, `36–120` WARN, `> 120` FAIL
  - Gemini Native: `<= 65` PASS, `66–150` WARN, `> 150` FAIL
- **Prompt Cache**:
  - If upstream omits `cached_tokens` / `cache_read_input_tokens` / `cachedContentTokenCount`: always `UNKNOWN` (never false `FAIL`).
  - Gemini Native at ~4.8k prefix without hit: `WARN` (or `UNKNOWN` if omitted), never `FAIL`.
  - 100-turn bill multiplier assumes a typical 100-turn coding session with 95% cacheable static prefix and standard 0.1x cache-read pricing.
- **Security & Privacy**:
  - API keys live strictly in memory, never written to disk, never sent anywhere except `--base-url`.
  - All HTTP requests use `redirect: "manual"` to block 301/302/307/308 credential leaks.
  - Gemini Native always transmits keys via `x-goog-api-key` header (never URL query parameters).
  - Terminal output, `--json`, and error snippets run through `redactSecrets()` scrubbing raw keys, URL-encoded keys, auth headers, and query tokens.

---

## Development & Tests

```bash
npm run check
npm test
```

All 19 built-in unit and security tests run offline against a local mock relay (`node --test`).

---

## License & Maintainer

MIT License. Free to use against any OpenAI, Anthropic, or Gemini compatible endpoint.

Maintained by [gogoapi.dev](https://gogoapi.dev) · Public 24h status & telemetry: [gogoapi.dev/status](https://gogoapi.dev/status)
