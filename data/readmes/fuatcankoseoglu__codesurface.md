<!-- mcp-name: io.github.fuatcankoseoglu/codesurface -->

# codesurface

[![PyPI Version](https://img.shields.io/pypi/v/codesurface.svg)](https://pypi.org/project/codesurface/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/codesurface.svg)](https://pypi.org/project/codesurface/)
[![MCP Registry](https://img.shields.io/badge/MCP-Registry-green)](https://registry.modelcontextprotocol.io/?q=codesurface)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.10+](https://img.shields.io/badge/python-3.10+-blue.svg)](https://www.python.org/downloads/)

**CodeSurface is an MCP server that gives coding agents the public API of a codebase.**

An agent asks for a name. CodeSurface returns the signature, the documentation summary, and the file with its line numbers. The agent does not have to read whole files or long search results.

It supports C#, C++ headers, Go, Java, JavaScript, Python, Rust, and TypeScript. The index stays in memory on your machine.

```text
get_signature("get_parsers_for_project")

[METHOD] codesurface.parsers.get_parsers_for_project(Path,PathFilter | None)
  Namespace: codesurface.parsers
  Signature: get_parsers_for_project(project_dir: Path, path_filter: PathFilter | None = None) -> list[BaseParser]
  Summary: Return parser instances for every language detected in *project_dir*.
  File: codesurface/parsers/__init__.py:71-74
```

In the [v0.10.0 benchmark](#benchmarks), CodeSurface returned 76.4% fewer output tokens than `rg -C3` for the same method names.

## Quick start

You need [uv](https://docs.astral.sh/uv/) and Python 3.10 or later.

1. Add the server to `.mcp.json` in your project root.

   ```json
   {
     "mcpServers": {
       "codesurface": {
         "command": "uvx",
         "args": ["codesurface", "--project", "."]
       }
     }
   }
   ```

   For Codex, add it to `.codex/config.toml`.

   ```toml
   [mcp_servers.codesurface]
   command = "uvx"
   args = ["codesurface", "--project", "."]
   ```

2. Restart your agent.
3. Ask a question, for example *"What methods does MyService have?"*
4. Add the [agent instructions](#agent-instructions) to your project.

If you do not use uv, run `pip install codesurface`. Then set `command` to `codesurface` and remove `"codesurface"` from `args`.

`--project` accepts a relative or an absolute path. A smaller directory, such as `src`, makes the index faster and the results more specific.

## Agent instructions

Agents often use grep by habit. Add this text to `CLAUDE.md`, `AGENTS.md`, or the equivalent file.

````markdown
## API lookup (CodeSurface)

Use the CodeSurface MCP tools before Grep, Glob, or Read to find a public declaration. This rule also applies to subagents.

- To find a function or method, use `get_signature("TryMerge")`.
- To list the members of a type, use `get_class("MergeService")`.
- If you do not know the exact name, use `search("merge")`.
- To limit the results to a path, add `file_path="src/services/"`.
- If you need the source, read only the lines in the result.

The index has declarations only. Use Grep or the type checker for usages. Use Grep for function bodies, comments, strings, data files, and tests.
````

## Tools

| Tool | Result |
|---|---|
| `get_signature` | The signature for a name or a full path, such as `Entry.read` or `crate::store::Entry::read` |
| `get_class` | The public members of a class, struct, enum, interface, or trait |
| `search` | Declarations that match keywords, with the best matches first |
| `get_stats` | The number of files and records, and the largest namespaces |
| `reindex` | An index update for new, changed, and deleted files |

`search`, `get_signature`, and `get_class` have two optional filters:

- `file_path` limits the results to a directory or a file.
- `include_tests` adds indexed test files to the results. The default is `false`.

In Claude Code, these three tools load at startup. To defer them, change the [tool search settings](https://code.claude.com/docs/en/mcp#configure-tool-search).

## Supported languages

CodeSurface detects the languages in a project. To use only one parser, set `--language`.

| Language | Files | `--language` | What the index includes |
|---|---|---|---|
| C# | `.cs` | `csharp` | Public types, methods, properties, fields, and events |
| C++ | `.h`, `.hpp`, `.hxx`, `.h++` | `cpp` | Public types and members, free functions, templates, and enum values in headers |
| Go | `.go` | `go` | Exported types, functions, methods, fields, variables, and constants |
| Java | `.java` | `java` | Public types, methods, constructors, and fields |
| JavaScript | `.js`, `.jsx`, `.mjs`, `.cjs` | `typescript` | ES module and CommonJS exports, with their public class members |
| Python | `.py` | `python` | Public classes, functions, methods, properties, fields, and constants |
| Rust | `.rs` | `rust` | `pub` items, enum variants, and members from `impl` blocks |
| TypeScript | `.ts`, `.tsx` | `typescript` | Exported declarations, with their public class members |

For all languages, the summary comes from the documentation comment or docstring.

The parsers read source files and do not run or compile the project. As a result, the index does not include code that a macro or a build step generates.

**Re-exports.** In JavaScript, TypeScript, and Rust, a public name can come from a different file. CodeSurface follows relative `export ... from` paths and local `pub use` paths. This includes aliases and wildcards. It does not follow external packages or crates.

## Benchmarks

The benchmark looked up 200 method names in eight open-source projects, one for each language. Each tool received only the name.

| Compared with | Both found the target | CodeSurface tokens | ripgrep tokens | Tokens saved |
|---|---:|---:|---:|---:|
| `rg -C3` (three context lines) | 160 of 200 | 40,363 | 170,745 | **76.4%** |
| `rg` (matches only) | 145 of 200 | 35,579 | 43,607 | **18.4%** |

![Output tokens saved per project compared with ripgrep with three lines of context, from 42.2% to 87.0%](https://raw.githubusercontent.com/fuatcankoseoglu/codesurface/master/docs/images/benchmark-tokens.png)

- **Targets found:** CodeSurface found 173 of 200. Ripgrep found 187 with context and 172 without context. A common name can have more matches than the ten that `get_signature` shows.
- **Lookup time:** the median was 1.60 ms on an Apple M2 Pro, and the 95th percentile was 2.56 ms.
- **Limits:** the token counts are for one call per tool. They do not measure the cost of a full agent session.

The [benchmark report](https://github.com/fuatcankoseoglu/codesurface/blob/master/workflow-benchmark.md) has the method, the results per language, and the steps to reproduce them.

## Configuration

### Skipped files

CodeSurface skips dependency, build, and version control directories, such as `node_modules`, `vendor`, `dist`, `build`, `target`, and `.git`. It also skips Git worktrees and submodules inside the project.

Some source directories have a name on the [default list](https://github.com/fuatcankoseoglu/codesurface/blob/master/src/codesurface/filters.py), for example `packages`, `examples`, and `generated`. To index one of them, point `--project` at that directory or at a directory inside it.

The parsers also skip some test files, such as `*.test.ts` and `*_test.go`. The `include_tests` filter cannot add these files.

To skip more paths, add a `.codesurfaceignore` file to the directory that `--project` points at. Write one glob on each line.

```
fixtures/**
*.pb.go
```

You can also use `--exclude "fixtures/**,*.pb.go"`.

### Options

| Option | Effect |
|---|---|
| `--project <path>` | The directory to index |
| `--language <name>` | Use one parser |
| `--exclude <globs>` | Skip more paths, with commas between the globs |
| `--include-submodules` | Index Git submodules |

### Worktrees

A relative `--project` path starts from the directory where the agent starts. If you start the agent in a worktree, the index contains that worktree. If you start it in the main checkout, the index does not contain edits in other worktrees.

### More than one project

Each server indexes one directory. For more directories, add one server for each directory and give each server a different name.

```json
{
  "mcpServers": {
    "codesurface-backend": {
      "command": "uvx",
      "args": ["codesurface", "--project", "backend/src"]
    },
    "codesurface-frontend": {
      "command": "uvx",
      "args": ["codesurface", "--project", "frontend/src"]
    }
  }
}
```

## Troubleshooting

- **"No codebase indexed":** make sure that the `--project` directory exists. Then read the server log for `[codesurface] scanning N files...`.
- **The server starts slowly:** the project probably contains large copied or generated directories. Add them to `.codesurfaceignore`.
- **A name is missing:** make sure that the declaration is public and that its directory is not a [skipped directory](#skipped-files).
- **A result is old:** call `reindex`. CodeSurface also updates the index when a query finds nothing.

## Development

```sh
git clone https://github.com/fuatcankoseoglu/codesurface.git
cd codesurface
uv run pytest
```

Each language has one parser in `src/codesurface/parsers/`. To report a problem, open an [issue](https://github.com/fuatcankoseoglu/codesurface/issues).

## License

[MIT](https://github.com/fuatcankoseoglu/codesurface/blob/master/LICENSE)
