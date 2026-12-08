# fathom

[![CI](https://github.com/icyaaaww/fathom/actions/workflows/ci.yml/badge.svg)](https://github.com/icyaaaww/fathom/actions/workflows/ci.yml)
[![Release](https://github.com/icyaaaww/fathom/actions/workflows/release.yml/badge.svg)](https://github.com/icyaaaww/fathom/actions/workflows/release.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
![Rust](https://img.shields.io/badge/Built%20with-Rust%20%2B%20Tree--sitter-orange)

**English** | [简体中文](README.zh-CN.md)

**Deterministic Codebase Context Compiler & Blast-Radius Gatekeeper for Coding Agents.**

> *Not just an AST graph — `fathom` compiles minimal token-budgeted context across code, HTTP/SQL/ENV boundaries, Git history & runtime coverage, and catches missed edits via deterministic Graph-Diff.*

![fathom demo](assets/demo.gif)

---

## Why `fathom`?

Most Code Graph MCP servers stop at parsing a single language's AST and dumping raw graph neighbors back into the LLM. That leaves four major blind spots in real-world engineering:

1. **Cross-Language Boundary Blindness**: Frontend `fetch('/api/orders/${id}')` → Backend `@app.get('/api/orders/{id}')` → `SELECT * FROM orders` → `CREATE TABLE orders` → `STRIPE_KEY` env vars break completely in standard AST/LSP call graphs.
2. **Zero Memory of "Why" & Implicit Coupling**: Static AST doesn't know that changing `api/orders.py` required changing `api/billing.py` in 100% of past commits, or that a file had multiple concurrency bugfixes in recent Git history.
3. **Token Bloat**: Naive graph retrieval dumps entire neighbor files and blows up your context budget.
4. **Agents Ignore Passive MCP Tools**: Models routinely fall back to `grep` + `read_file` unless hooks proactively inject blast-radius hints and catch missed edits on write.

---

## Benchmarks

Measured with `target/release/fathom.exe` on `win32-x64` ([reproduce locally](bench/README.md) · [full report](bench/RESULTS.md)):

| Repository | Files | Symbols | Edges | Cold Index | Warm Re-index | Context Tokens (Compiled / Naive) | Token Savings | Hook `pre-edit` p50 / p95 |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `icyaaaww/fathom` (Rust) | 19 | 165 | 461 | 89 ms | 121 ms | 2023 / 14910 | **86.4%** | 39.95 ms / 42.34 ms |
| `honojs/hono` (TypeScript) | 454 | 1557 | 5422 | 1226 ms | 209 ms | 2019 / 4195 | **51.9%** | 48.85 ms / 53.35 ms |
| `pallets/flask` (Python) | 85 | 1359 | 3083 | 304 ms | 218 ms | 2073 / 6283 | **67.0%** | 46.51 ms / 53.98 ms |
| `gin-gonic/gin` (Go) | 99 | 1510 | 3490 | 294 ms | 151 ms | 2013 / 9954 | **79.8%** | 47.34 ms / 49.69 ms |

Deterministic Guard & Test-Slicing Accuracy Suite:
- **Fault Detection Recall**: **4/4 (100%)** across Missed Git Co-Change, HTTP Contract Drift, SQL Schema Drift, and Tarjan SCC Circular Imports (**0** clean-baseline false positives)
- **Affected Test Slicing**: **2/12** tests selected (**83.3%** test-run reduction)

---

## Architecture

```text
  ┌─────────────────────────────────────────────────────────────────────┐
  │                     fathom (Single Rust Binary)                     │
  ├──────────────────────┬───────────────────────┬──────────────────────┤
  │  Tree-sitter AST     │ Cross-Boundary Miner  │ Git Temporal Miner   │
  │  Rust/TS/JS/Py/Go    │ HTTP / SQL / ENV      │ Co-Change & Fix Risk │
  └──────────┬───────────┴──────────┬────────────┴──────────┬───────────┘
             │                      │                       │
             └──────────────────────▼───────────────────────┘
                         SQLite Incremental Graph
                       (+ Optional LCOV Dynamic Edges)
                                    │
       ┌────────────────────────────┼────────────────────────────┐
       ▼                            ▼                            ▼
 Context Compiler            Graph-Diff Gatekeeper        Proactive Surfaces
 - Personalized PageRank     - Missed Co-Change Check     - MCP STDIO Server
 - Tiered Token Budget       - Contract Drift Check       - Claude Code Hooks
 - Tree-sitter Skeletons     - Tarjan SCC Cycle Check     - Zero-CDN HTML Viz
                             - Affected Test Slicer
```

---

## 30-Second Quickstart

```bash
# Install via Cargo (from GitHub) or run via npx
cargo install --git https://github.com/icyaaaww/fathom
# or: npx @icyaaaww/fathom index .

# 1. Index AST symbols, HTTP/SQL/ENV contracts & Git history
fathom index .

# 2. Compile minimal token-budgeted context for a task
fathom compile get_order --budget 2500

# 3. Inspect full-stack blast radius (AST + HTTP/SQL/ENV + Git Co-Change + Tests)
fathom blast migrations/001_orders.sql

# 4. Run deterministic Graph-Diff gatekeeper before finishing an edit
fathom guard

# 5. Export zero-CDN interactive graph explorer
fathom viz --out .fathom/map.html
```

---

## Interactive Graph Explorer

`fathom viz` exports a zero-CDN, single-file HTML canvas explorer with layer toggles for **AST Imports/Calls**, **Cross-Boundary Contracts**, **Git Co-Change**, and **Test Coverage**:

![fathom interactive graph map](assets/graph-map.png)

---

## Coding Agent Integration

### Claude Code / Cursor MCP (`mcpServers`)

```json
{
  "mcpServers": {
    "fathom": {
      "command": "fathom",
      "args": ["mcp", "--repo", "."]
    }
  }
}
```

Exposed MCP tools:
- `compile_context(query, budget)`
- `blast_radius(target, depth)`
- `guard_diff(base)`
- `search_symbols(query, limit)`
- `repo_map(budget)`
- `affected_tests(base)`

### Proactive Claude Code Hooks (Recommended)

Don't rely on the agent remembering to call MCP tools — install `PreToolUse` & `PostToolUse` hooks in one command:

```bash
fathom hook install --claude --repo .
```

- **Pre-edit**: Injects a compact `< 300` token blast-radius + Git risk hint before modifying sensitive files.
- **Post-edit**: Runs Graph-Diff Guard immediately to flag missed co-change partners, broken HTTP/SQL/ENV contracts, newly introduced circular dependencies, and affected tests to run.

---

## Plan B: Dynamic Coverage & Test Slicing

Fuse runtime execution traces with the static AST graph by ingesting LCOV coverage:

```bash
fathom coverage ingest coverage/lcov.info --test-name unit-suite
fathom affected-tests
```

---

## Roadmap

- **v0.1 (Plan A Complete + Plan B Foundation)**: Multi-language Tree-sitter + Skeletonizer, HTTP/SQL/ENV cross-boundary contract graph, Git co-change & fix-risk mining, Personalized PageRank tiered Context Compiler, Tarjan SCC + Contract Drift Gatekeeper, LCOV test slicing, MCP STDIO server, Claude Code hooks, zero-CDN HTML visualizer, `npx` / Homebrew / GitHub Actions release matrix.
- **v0.2**: Per-test dynamic coverage attribution, SWE-bench / monorepo agent-loop ablation benchmarks, optional LSP semantic fallback.
