<!-- mcp-name: io.github.fuatcankoseoglu/codesurface -->

# codesurface

[![PyPI Version](https://img.shields.io/pypi/v/codesurface.svg)](https://pypi.org/project/codesurface/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/codesurface.svg)](https://pypi.org/project/codesurface/)
[![MCP Registry](https://img.shields.io/badge/MCP-Registry-green)](https://registry.modelcontextprotocol.io/?q=codesurface)
[![GitHub Stars](https://img.shields.io/github/stars/fuatcankoseoglu/codesurface)](https://github.com/fuatcankoseoglu/codesurface)
[![GitHub Last Commit](https://img.shields.io/github/last-commit/fuatcankoseoglu/codesurface)](https://github.com/fuatcankoseoglu/codesurface)
[![Release workflow](https://github.com/fuatcankoseoglu/codesurface/actions/workflows/publish.yml/badge.svg)](https://github.com/fuatcankoseoglu/codesurface/actions/workflows/publish.yml)
[![Languages: C#, C++, Go, Java, JavaScript, Python, Rust, TypeScript](https://img.shields.io/badge/languages-C%23%20%7C%20C%2B%2B%20%7C%20Go%20%7C%20Java%20%7C%20JS%20%7C%20Python%20%7C%20Rust%20%7C%20TS-blueviolet)](#supported-languages)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)
[![Blog Post](https://img.shields.io/badge/Blog-Benchmark%20Write--up-blue)](https://fuatcankoseoglu.com/blog/reducing-llm-agent-hallucinations-through-constrained-api-retrieval)

**CodeSurface indexes the public API of a codebase and serves it through five MCP tools.**

An MCP client can look up a signature, list the members of a type, or find a declaration by keyword. Results include source paths and line numbers.

## Supported languages

CodeSurface detects all supported languages in a project. The optional `--language` flag selects one parser.

| Language | File extensions | `--language` |
|---|---|---|
| C# | `.cs` | `csharp` |
| C++ headers | `.h`, `.hpp`, `.hxx`, `.h++` | `cpp` |
| Go | `.go` | `go` |
| Java | `.java` | `java` |
| [JavaScript](#javascript-and-typescript) | `.js`, `.jsx`, `.mjs`, `.cjs` | `typescript` |
| Python | `.py` | `python` |
| [Rust](#rust) | `.rs` | `rust` |
| [TypeScript](#javascript-and-typescript) | `.ts`, `.tsx` | `typescript` |

## Quick Start

Add to your `.mcp.json`:

```json
{
  "mcpServers": {
    "codesurface": {
      "command": "uvx",
      "args": ["codesurface", "--project", "/path/to/your/src"]
    }
  }
}
```

Set `--project` to the project root or a source directory.

Restart your AI tool and ask: *"What methods does MyService have?"*

## CLAUDE.md Snippet

Add this to your project's `CLAUDE.md` (or equivalent instructions file). **This step is important.** Without it, the AI has the tools but won't know when to reach for them.

````markdown
## Codebase API Lookup (codesurface MCP)

Use codesurface MCP tools BEFORE Grep, Glob, Read, or Task (subagents) for any class/method/field lookup. This applies to you AND any subagents you spawn.

| Tool | Use when | Example |
|------|----------|---------|
| `search` | Find APIs by keyword | `search("MergeService")` |
| `get_signature` | Need exact signature | `get_signature("TryMerge")` |
| `get_class` | List the public members of a type | `get_class("crate::store::Entry")` |
| `get_stats` | Codebase overview | `get_stats()` |

Every result includes file path + line numbers. Use them for targeted reads:
- `File: Service.cs:32` → `Read("Service.cs", offset=32, limit=15)`
- `File: Converter.java:504-506` → `Read("Converter.java", offset=504, limit=10)`

Never read a full file when you have a line number. Only fall back to Grep/Read for implementation details (method bodies, control flow).
````

## Tools

| Tool | Purpose | Example |
|------|---------|---------|
| `search` | Find APIs by keyword | "MergeService", "BlastBoard", "GridCoord" |
| `get_signature` | Signature by name or fully qualified path | `get_signature("crate::store::Entry::read")` |
| `get_class` | Public members of a class, struct, enum, interface, or trait | `get_class("BlastBoardModel")` |
| `get_stats` | Overview of indexed codebase | File count, record counts, namespace breakdown |
| `reindex` | Incremental index update (mtime-based) | Updates changed files and their re-exports. A query miss can also trigger an update. |

`search`, `get_signature`, and `get_class` accept two optional filters:

- `file_path`: scope results to a directory prefix or exact file (e.g. `"src/services/"` or `"src/services/MergeService.ts"`)
- `include_tests`: include test files in results (default `false`). Detects `__tests__/`, `tests/`, `test/`, `*.test.*`, `*.spec.*`, `*_test.*`, `test_*`

## Rust

CodeSurface reads Rust source files with Tree-sitter. It requires neither Cargo nor `rustc`. It skips the `target/` directory by default.

- The index includes public functions, structs, enums, traits, type aliases, constants, and static variables.
- Type lookups include public fields, enum variants, and associated items from `impl` blocks.
- Signatures retain generics, return types, and `where` clauses. The first Rustdoc paragraph supplies the summary.
- Local `pub use` paths support aliases, groups, and wildcards. A re-export points to the line of its `pub use` declaration.

For example, a crate can define this type in `src/lib.rs`.

```rust
pub mod store {
    pub struct Entry {
        pub id: u32,
    }

    impl Entry {
        /// Return the entry ID.
        pub fn read(&self) -> u32 {
            self.id
        }
    }
}
```

`get_class("crate::store::Entry")` lists the field and the method. `get_signature("crate::store::Entry::read")` returns `pub fn read(&self) -> u32` and its Rustdoc summary.

The parser follows standard Rust module paths. It excludes restricted items such as `pub(crate)`. It does not expand macros, evaluate `cfg` conditions, or resolve external crates.

## JavaScript and TypeScript

The `typescript` parser handles both languages. It reads static exports without JavaScript execution.

- It indexes ES module exports, default exports, and aliases such as `export { add as sum }`.
- It reads CommonJS assignments to `module.exports` and `exports.name`, including object literals.
- It treats `x => x * 2` as a function. JSDoc `@param` and `@returns` types fill gaps in signatures. Explicit TypeScript types take precedence.

Barrel files re-export names from other files. CodeSurface follows relative paths to indexed files for named re-exports and `export *`. It skips package imports and dynamic export names.

For example, `index.js` can contain `export { add as sum } from './math.js'`. The query `get_signature("sum", file_path="index.js")` returns the signature under the alias and the line of the re-export.

## Tested On

| Project | Language | Files | Records | Time |
|---------|----------|-------|---------|------|
| [vscode](https://github.com/microsoft/vscode) | TypeScript | 6,611 | 88,293 | 9.3s |
| [Paper](https://github.com/PaperMC/Paper) | Java | 2,909 | 33,973 | 2.3s |
| [client-go](https://github.com/kubernetes/client-go) | Go | 219 | 2,760 | 0.4s |
| [langchain](https://github.com/langchain-ai/langchain) | Python | 1,880 | 12,418 | 1.1s |
| [pydantic](https://github.com/pydantic/pydantic) | Python | 365 | 9,648 | 0.3s |
| [guava](https://github.com/google/guava) | Java | 891 | 8,377 | 2.4s |
| [immich](https://github.com/immich-app/immich) | TypeScript | 919 | 7,957 | 0.6s |
| [fastapi](https://github.com/tiangolo/fastapi) | Python | 881 | 5,713 | 0.5s |
| [ant-design](https://github.com/ant-design/ant-design) | TypeScript | 2,947 | 5,452 | 0.9s |
| [dify](https://github.com/langgenius/dify) | TypeScript | 4,903 | 5,038 | 1.9s |
| [crawlee-python](https://github.com/apify/crawlee-python) | Python | 386 | 2,473 | 0.3s |
| [flask](https://github.com/pallets/flask) | Python | 63 | 872 | <0.1s |
| [cobra](https://github.com/spf13/cobra) | Go | 15 | 249 | <0.1s |
| [gin](https://github.com/gin-gonic/gin) | Go | 41 | 574 | <0.1s |
| [memchr 2.8.3](https://github.com/BurntSushi/memchr) | Rust | 24 | 379 | <0.1s |
| Unity game (private) | C# | 129 | 1,018 | 0.1s |

## Line Numbers for Targeted Reads

Every record includes `line_start` and `line_end` (1-indexed). Multi-line declarations span the full signature:

```
[METHOD] com.google.common.base.Converter.from
  Signature: static Converter<A, B> from(Function<...> forward, Function<...> backward)
  File: Converter.java:504-506          ← multi-line signature

[METHOD] server.AlbumController.createAlbum
  Signature: createAlbum(@Auth() auth: AuthDto, @Body() dto: CreateAlbumDto)
  File: album.controller.ts:46          ← single-line
```

This lets AI agents do **targeted reads** instead of reading full files:

```python
# Instead of reading the entire 600-line file:
Read("Converter.java")                     # 600 lines, ~12k tokens

# Read just the method + context:
Read("Converter.java", offset=504, limit=10)  # 10 lines, ~200 tokens
```

## Benchmarks

Measured across 5 real-world projects in 5 languages, each using a 10-step cross-cutting research workflow.

![Total Tokens, Cross-Language Comparison](https://raw.githubusercontent.com/fuatcankoseoglu/codesurface/master/docs/images/01-total-tokens.png)

| Language | Project | Files | Records | MCP | Skilled | Naive | MCP vs Skilled |
|----------|---------|------:|--------:|----:|--------:|------:|---------------:|
| C# | Unity game | 129 | 1,034 | **1,021** | 4,453 | 11,825 | 77% fewer |
| TypeScript | immich | 694 | 8,344 | **1,451** | 4,500 | 14,550 | 68% fewer |
| Java | guava | 891 | 8,377 | **1,851** | 4,200 | 26,700 | 56% fewer |
| Go | gin | 38 | 534 | **1,791** | 2,770 | 15,300 | 35% fewer |
| Python | codesurface | 9 | 40 | **753** | 2,000 | 10,400 | 62% fewer |

![Hallucination Risk](https://raw.githubusercontent.com/fuatcankoseoglu/codesurface/master/docs/images/04-hallucination.png)

Even with follow-up reads for implementation detail, the hybrid MCP + targeted Read approach uses **44% fewer tokens** than a skilled Grep+Read agent and **87% fewer** than a naive agent:

![Hybrid Workflow](https://raw.githubusercontent.com/fuatcankoseoglu/codesurface/master/docs/images/03-hybrid.png)

### Per-question breakdown

![Per Question](https://raw.githubusercontent.com/fuatcankoseoglu/codesurface/master/docs/images/02-per-step.png)

See [workflow-benchmark.md](workflow-benchmark.md) for the full step-by-step analysis across all languages.

## Filtering What Gets Indexed

By default, codesurface skips common vendored, build, and VCS directories: `node_modules`, `vendor`, `bin`, `obj`, `dist`, `build`, `target`, `.git`, `.venv`, `__pycache__`, and a few dozen others. Git worktrees and submodules are also skipped.

To exclude additional paths:

**Project-level (committed):** create a `.codesurfaceignore` file at your project root with one glob per line.

```
generated/**
docs/**
**/*.pb.go
```

**Per-instance (CLI):** pass `--exclude` with comma-separated globs.

```json
{
  "command": "uvx",
  "args": ["codesurface", "--project", "src", "--exclude", "generated/**,vendor/**"]
}
```

Other indexing flags:

- `--include-submodules`: index git submodules (skipped by default)
- `--language <name>`: pin to a single parser (e.g. `--language cpp`) instead of auto-detecting

## Multiple Projects

Each `--project` flag indexes one directory. To index multiple codebases, run separate instances with different server names:

```json
{
  "mcpServers": {
    "codesurface-backend": {
      "command": "uvx",
      "args": ["codesurface", "--project", "/path/to/backend/src"]
    },
    "codesurface-frontend": {
      "command": "uvx",
      "args": ["codesurface", "--project", "/path/to/frontend/src"]
    }
  }
}
```

Each instance gets its own in-memory index and tools. The AI agent sees both and can query across projects.

## Setup Details

<details>
<summary>Alternative installation methods</summary>

**Using pip install:**
```bash
pip install codesurface
```
```json
{
  "mcpServers": {
    "codesurface": {
      "command": "codesurface",
      "args": ["--project", "/path/to/your/src"]
    }
  }
}
```

</details>

<details>
<summary>Project structure</summary>

```
codesurface/
├── src/codesurface/
│   ├── server.py           # MCP server with 5 tools
│   ├── db.py               # SQLite + FTS5 database layer
│   ├── filters.py          # PathFilter (default exclusions, .codesurfaceignore, --exclude)
│   └── parsers/
│       ├── base.py         # BaseParser ABC
│       ├── cpp.py          # C++ header parser
│       ├── csharp.py       # C# parser
│       ├── exports.py      # Shared logic for named and wildcard exports
│       ├── go.py           # Go parser
│       ├── java.py         # Java parser
│       ├── js_exports.py   # JavaScript and TypeScript re-exports
│       ├── python_parser.py # Python parser
│       ├── rust.py         # Rust parser
│       └── typescript.py   # TypeScript/JavaScript parser
├── pyproject.toml
└── README.md
```

</details>

<details>
<summary>Troubleshooting</summary>

**"No codebase indexed"**
- Check that the `--project` directory contains [supported source files](#supported-languages).
- The server indexes at startup. Check stderr for `[codesurface] scanning N files...` and `[codesurface] done:` lines

**Server won't start**
- Check Python version: `python --version` (needs 3.10+)
- Check `mcp[cli]` is installed: `pip install mcp[cli]`

**Stale results after editing source files**
- The index auto-refreshes on query misses. If you add a new class and query it, the server reindexes and retries automatically
- You can also call `reindex()` manually to force an incremental update

</details>

---

## Contact

fuatcankoseoglu@gmail.com

## License

[MIT](LICENSE)
