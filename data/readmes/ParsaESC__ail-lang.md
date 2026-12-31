<div align="center">

# AIL (`ail-lang`) — v2.0.1 (Python-free)

**Agent-Native Compiled Systems & AI Programming Language**

**English** | [فارسی](README.fa.md)

[![Version](https://img.shields.io/badge/version-2.0.1-2563eb.svg)](CHANGELOG.md)
[![CI](https://github.com/ParsaESC/ail-lang/actions/workflows/ci.yml/badge.svg)](https://github.com/ParsaESC/ail-lang/actions/workflows/ci.yml)
[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-green.svg)](LICENSE)
[![Compiler](https://img.shields.io/badge/ailc--rs-zero--dep%20Rust-orange.svg)](ailc-rs/build.sh)
[![Spec Budget](https://img.shields.io/badge/AIL__SPEC__MINI-%3C%20650%20tokens-8b5cf6.svg)](AIL_SPEC_MINI.md)

</div>

> **خلاصه فارسی:** زبان **AIL** یک زبان برنامه‌نویسی کامپایل‌شده و بومی ایجنت‌های هوش مصنوعی است که با کامپایلر مستقل راست (`ailc-rs` بدون وابستگی خارجی)، بازخورد سریع (بررسی ۵ میلی‌ثانیه‌ای در بنچمارک v2)، پیام‌های خطای ۲۵ توکنی، سرور داخلی `MCP` و `LSP 3.17` و خروجی ایمن `ISO C11` طراحی شده است. برای مطالعه مستندات کامل فارسی به [README.fa.md](README.fa.md) مراجعه کنید.

**AIL** is an **Agent-Native compiled systems & AI programming language** engineered for fast feedback loops, compact machine-readable diagnostics, and safe native ISO C11 binaries.

- **Single zero-dependency native compiler (`ailc-rs`)**: ~2.5 MB stripped binary built directly with `rustc` (zero external crates, zero `cargo`), shipping the full frontend, borrow checker, ISO C11 backend, package manager (`ail.toml` / `ail.lock`), stdio MCP server (`ailc-rs mcp`), LSP 3.17 server (`ailc-rs lsp`), and native `test`/`fmt`/`lint`/`verify`/`explain`/`index`/`context`/`query`/`refactor`/`repl`/`doc` commands. **No Python anywhere in the toolchain** (the Python compiler was deleted in v2 Phase 2; LLVM/CUDA/ROCm/WASM backends retired — see [GAPS.md](GAPS.md)). `spawn` runs on real threads; `async`/`await` still run synchronously with a `W0602` warning.
- **Fast checks & `25`-token diagnostics** (agent benchmark v2, see table below): `5 ms` median check latency, `25`-token compact JSON errors (`587` for `rustc` on the same seeded type error), and `10/10` idempotent zero-token auto-fixes (`ailc-rs fix`). Checked effect annotations (`@fs`/`@net`/`@proc`/`@env`/`@unsafe`) are enforced transitively, including through function values: fn types carry effect rows (`@fs fn(T) -> R`), so an effectful handle cannot flow into a pure slot or be called without declaring the effect (see [GAPS.md](GAPS.md)). Contracts `@pre`/`@post` and property tests `@prop` are built in.
- **Memory-safe native output**: Strict ISO C11 (`0` warnings under `gcc -std=c11 -Wall -Wextra -Werror`) with RAII ownership, NLL borrow checking, `Send`/`Sync` concurrency checks, and `0` leaks / `0` UB under ASan/LSan/UBSan.

---

## Try it in your browser

**[AIL Playground](https://parsaesc.github.io/ail-lang/)** — the real ailc frontend (lexer, parser, typeck, borrow, effects) compiled to WebAssembly. No install; checks run locally in your tab. Single file, checks only. Source in [`playground/`](playground/).

## 5-Minute Quickstart

### 1. Install
```sh
# Linux / macOS (builds ailc-rs from source with rustc, zero cargo needed)
./scripts/install.sh --from-source

# Optional: verify release archive checksums first
./scripts/install.sh --verify-sha256 SHA256SUMS --from-source
```

On Windows PowerShell:
```powershell
pwsh -File scripts/install.ps1 -FromSource
```

### 2. Scaffold, Lock, Build & Run a Project
```sh
ailc-rs init hello_ail --template cli
cd hello_ail
ailc-rs lock .
ailc-rs build --locked
ailc-rs run
```

### 3. Connect AI Agents (MCP) or Editors (LSP)
```sh
# Start stdio MCP server for AI coding agents (Claude Desktop, Cursor, Gemini CLI, etc.)
ailc-rs mcp

# Start stdio LSP 3.17 server (diagnostics, hover, completion, go-to-definition, code actions)
ailc-rs lsp
```

See [docs/MCP_SETUP.md](docs/MCP_SETUP.md) for agent client configuration and [docs/PROJECTS.md](docs/PROJECTS.md) for `ail.toml` / `ail.lock` workflows.

---

## 20-Task Multi-Language Evaluation (Honest Benchmark)

> Agent benchmark v2, measured 2026-12-29 on Linux x86_64 (`gcc 13.3.0`,
> `rustc 1.101.0`, `python3 3.12.3`). Reproduce with
> `sh benchmarks/agent_v2/run.sh`; full table and caveats in
> [benchmarks/agent_v2/RESULTS.md](benchmarks/agent_v2/RESULTS.md), raw
> numbers in `benchmarks/agent_v2/results.json`. Token counts are a
> chars/4 proxy, not a real tokenizer.

All **20/20** tasks produced identical, expected outputs in AIL, Rust,
Python, and C11.

| Metric | AIL (v2) | Python 3.12 | Rust 1.101 | C11 (`gcc -O2`) |
| --- | ---: | ---: | ---: | ---: |
| Source tokens (20 tasks, chars/4 proxy) | 1,258 | **834** | 1,330 | 1,769 |
| Spec-injection overhead (`AIL_SPEC_MINI.md`) | ~642 once/session | 0 | 0 | 0 |
| Check latency (median) | **5 ms** | 54 ms (syntax only) | 40 ms | — |
| Diagnostic tokens, seeded type error (proxy) | **25** | 51 (runtime traceback) | 587 | — |
| Fix loop, seeded missing `;` | `fix --all` green in 1 command | — | no JSON suggestion | — |
| Runtime (median, incl. startup) | 4 ms | 29 ms | 4 ms | 4 ms |
| Binary size (median) | 112 KB | interpreted | 4.6 MB | **16 KB** |

### Where Python, Rust & C11 Still Win
- **Pretraining familiarity**: LLMs already know Python, Rust, and C11 with 0 spec tokens. AIL requires injecting [AIL_SPEC_MINI.md](AIL_SPEC_MINI.md) (`< 650` tokens), which pays off over multi-file or multi-turn sessions rather than one-off throwaway scripts.
- **Raw script conciseness**: Dynamically typed Python (834 proxy tokens) stays shorter than statically typed AIL (1,258).
- **Minimal binary size**: Bare C11 binaries (16 KB) are smaller than AIL binaries (112 KB) because AIL links its RAII/JSON/TCP/AD runtime.
- **Package ecosystem**: Rust (`crates.io`) and Python (`PyPI`) have vast third-party ecosystems. AIL now supports path, git, and static-index registry dependencies with SHA-256-pinned `ail.lock`, but no central registry is hosted yet, so the library shelf is still nearly empty.

---

## Documentation & Policies

- [docs/QUICKSTART.md](docs/QUICKSTART.md) — Install, hello-world, diagnostics, MCP/LSP, honest limits
- [examples/gallery/](examples/gallery/README.md) — 8 small verified programs (CLI, file IO, contracts, tests)
- [docs/VERIFY.md](docs/VERIFY.md) — Reproduce the benchmark, release checksums, and test suites yourself
- [AIL_SPEC_MINI.md](AIL_SPEC_MINI.md) — `< 650`-token LLM system-prompt specification
- [docs/SPEC_1_0.md](docs/SPEC_1_0.md) — Frozen AIL 1.0 language specification
- [docs/PROJECTS.md](docs/PROJECTS.md) — Project scaffolding, `ail.toml`, and reproducible `ail.lock`
- [docs/MCP_SETUP.md](docs/MCP_SETUP.md) — Built-in `ailc-rs mcp` stdio server guide
- [docs/INTEROP.md](docs/INTEROP.md) — C ABI interop (`extern "C"`) and Python `ctypes` guide
- [SECURITY.md](SECURITY.md) — Security policy, threat model, and sandboxing guidance
- [GAPS.md](GAPS.md) — Honest ledger of verified capabilities vs. known limitations
- [CHANGELOG.md](CHANGELOG.md) — Release history, including the v2 Python deletion

## License

Dual-licensed under either **MIT** ([LICENSE-MIT](LICENSE-MIT)) or **Apache License, Version 2.0** ([LICENSE-APACHE](LICENSE-APACHE)), at your option. See [LICENSE](LICENSE).
