# program2prompt

[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)
[![Rust 1.89+](https://img.shields.io/badge/rust-1.89%2B-orange.svg)](https://www.rust-lang.org/tools/install)
[![zword 0.2.6](https://img.shields.io/badge/zword-0.2.6-purple.svg)](https://github.com/sai2fast/zword)
[![CI](https://github.com/jrvrc/program2prompt/actions/workflows/ci.yml/badge.svg)](https://github.com/jrvrc/program2prompt/actions/workflows/ci.yml)

**Deterministic binary-to-prompt compiler.** `program2prompt` turns compiled
binaries into canonical call/xref graphs and token-budgeted LLM prompts using
[`zword`](https://github.com/sai2fast/zword).

It resolves stripped startup callbacks, supports directional slices from
function, import, string, and global seeds, prioritizes sensitive-API paths
with explicit pruning accounting, collapses recursion into a Tarjan SCC
condensation DAG, lifts compact deterministic specs (`--style spec|hybrid`),
recovers `zword`'s 256-byte-truncated strings from read-only ELF bytes, scans
read-only bytes for published-standard constants, packs prompts with
selectable tokenizers, fences adversarial binary text, diffs canonical
artifacts, and verifies model-cited node IDs against SQLite. Every stage up to
and including prompt files and packed map-reduce prompts is byte-for-byte
reproducible; only the external LLM inference step is non-deterministic.

## Status (v0.6.1)

- **Current release:** `v0.6.1`.
- **Prompt template:** version `7`, SHA-256
  `d6b1cf8d2c781845d3afab34c693599d86f797ae837436ac7fdc31756b72becc`.
- **Pinned extractor:** `zword 0.2.6`; the adapter verifies the exact version
  and rejects other versions. Optional user-supplied `--sig-db <set-file>`
  uses `zword libsig-apply --set-file` / `libsig-matches` to tag matched
  functions `library` with `libsig` provenance; no signature sets are bundled,
  and fixture-supplied library flags are recorded as `inferred`.
- **Verified binary path:** real-binary extraction, planning, and rendering
  have been verified against x86-64 Linux ELF binaries (including
  `/usr/bin/grep` and the recorded `zword 0.2.6` x86-64 ELF fixtures).
  ARM64 ELF, Windows PE, and macOS Mach-O are not yet covered by repository
  fixtures or tests. See [`docs/zword-cli.md`](docs/zword-cli.md).
- **Offline boundary:** all implemented commands are local; the pipeline does
  not make network calls or invoke an LLM API.

```text
Binary
  │
  ▼
(1) Extract ─────── zword 0.2.6 (pinned) / recorded fixtures
  │
  ▼
(2) Graph & SCC ─── canonical IDs, Tarjan SCC condensation, thunk tags
  │
  ▼
(3) Plan ────────── full | slice | skeleton | map-reduce + token budget
  │
  ▼
(4) Render ──────── Handlebars Markdown, escaped untrusted fences
  │
  ══════════════════ Determinism Boundary ══════════════════
  │
  ▼
(5) LLM Inference ─ external: llm CLI, Claude API, Ollama, etc.
  │
  ▼
(6) check-citations ─ validate cited IDs against SQLite nodes
```

## How It Differs from Existing Alternatives

| Capability | **program2prompt** | Interactive AI RE Agents (e.g. zword-mcp, GhidraMCP, REA) | Source Prompt Packers (e.g. code2prompt, repomix) | Raw Decompiler Dumps (e.g. Ghidra/IDA bulk scripts) |
|---|---|---|---|---|
| **Target input** | Compiled binaries via `zword` (or normalized JSON fixtures) | Live binary/decompiler sessions driven by tools | Source repositories and text trees | Decompiler exports/project dumps |
| **Determinism (byte-for-byte reproducibility)** | **Yes** before inference: pinned tools, sorted canonical IDs, deterministic SCCs/plans/rendering | Typically session-, tool-, and model-dependent | Packing can be deterministic, but input is source rather than binary analysis | Depends on tool settings, plugins, timestamps, and export formatting |
| **Token budgeting (exact BPE vs reactive vs none)** | Pre-computed counts with exact BPE (`cl100k`, `o200k`) or deterministic heuristic (`p2p-heuristic`); enforced during planning (and optionally strict in `pack-reduce`) | Reactive tool/context loops; budget is usually implicit in context limits | File/tree selection with approximate or heuristic token estimates | Usually none; consumers truncate or split manually |
| **Graph topology (Tarjan SCC, thunk collapsing)** | Canonical call/xref graph, Tarjan SCC condensation DAG, import-thunk collapsing in prompts, categorized imports | Tool-driven incremental discovery; topology depends on agent queries | Filesystem/module dependency structure when available, not binary call graphs | Text/address listings; SCC condensation and thunk-aware prompt edges are not typically provided |
| **Stripped binary recovery (`entry_callback`)** | Infers CRT startup callback edges (for example `_start` → `main`) and resolves `--seed entry` into app functions | Can discover dynamically through interaction, but not as a deterministic precomputed artifact | Not applicable to compiled binaries | Requires symbols, manual analysis, or extra plugins |
| **Prompt-injection defense** | Top-level trust framing, compact inline escaping, and balanced escaped `<untrusted_text>` fences | Tool results may be inserted into model context without binary-specific fencing | Usually file delimiters, not adversarial binary-string handling | Raw strings and decompiler text are often passed through verbatim |
| **Hallucination verification** | `check-citations` extracts canonical IDs, checks SQLite `nodes`, emits sorted JSON, and exits non-zero on missing IDs | Usually manual review or agent self-check; no deterministic citation firewall | Not applicable (source paths/links rather than canonical binary node IDs) | Manual cross-checking against exports |
| **Offline operation** | Extraction with local `zword`/fixtures, planning, rendering, and citation checks are offline; embedded BPE vocabularies need no runtime downloads | Often requires MCP servers, live tooling, and network model endpoints | Packing is local; analysis still needs a separate model endpoint | Local exports, but no integrated budgeted prompt or verification pipeline |

## Intended Use and Limitations

`program2prompt` is a static binary-analysis and prompt-compilation tool. It is
intended for lawful reverse engineering, interoperability research, security
research, malware analysis, education, and analysis of open-source binaries
such as GNU grep.

### Intended use

- Analyze binaries you own or are authorized to inspect, including stripped
  x86-64 Linux ELF binaries and normalized JSON fixtures.
- Produce deterministic call/xref graphs, token-budgeted prompts, and isolated
  analyst inputs from compiled binaries.
- Verify model-cited canonical IDs with `check-citations` and keep outputs
  reproducible up to the external LLM inference step.

### Limitations and responsible use

- **Static analysis only.** `program2prompt` reads/hashes a target binary and
  passes it to the pinned `zword` extractor; it does not execute the binary.
  It does not bypass DRM, license checks, authentication, or other access
  controls, and it does not grant authorization to analyze software you do not
  have rights to inspect.
- **You are responsible for legal compliance.** Copyright, license, contract,
  trade-secret, and anti-circumvention rules vary by jurisdiction (for example,
  US fair use is broader than the EU's specific exceptions). Using this tool
  or publishing its output does not by itself establish permission. This
  documentation is not legal advice.
- **Generated prompts may contain copyrighted fragments.** Decompiled bodies,
  strings, and metadata inside prompts are derived from the target binary.
  Publish prompts or decompiled excerpts from proprietary targets only when
  you have the right to do so; keep proprietary binaries, `.zword/` stores,
  SQLite databases, and generated prompts out of public repositories.
- **External LLM transmission.** The example workflows can send prompts to
  third-party APIs. Generated prompts may contain proprietary code, strings,
  or sensitive data from the target binary. Review prompts before sending them
  to external services, use a local model or offline flow for confidential
  targets, and do not send material without authorization.
- **Current compatibility limits.** `v0.6.1` is verified on x86-64 Linux ELF
  binaries (on a Linux host). ARM64 ELF, PE, and Mach-O targets are not yet
  covered by repository fixtures or tests.
- **User-supplied signature sets.** `--sig-db` accepts only user-supplied
  `zword` library signature set files (regular, non-symlink, bounded regular
  files); `program2prompt` never bundles third-party or system-library
  signature databases. Signature-supplied names are treated as untrusted
  binary-like text and escaped/fenced like symbols. In `--fixture` mode no
  signature matching runs; fixture `library` flags are marked `inferred`, not
  `libsig`.
- **LLM output remains untrusted.** `check-citations` verifies that cited IDs
  exist in the extracted database; it does not prove that the surrounding
  analysis is correct. Review model output before relying on it.
- **License and warranty.** The project is provided under Apache-2.0 without
  warranties; see [`LICENSE`](LICENSE).

## Prerequisites & Installation

### Prerequisites

- **Rust 1.89+** (the locked dependency graph includes transitive crates that
  require Rust 1.88 and `rusqlite` 0.44 requires Rust 1.89; this repository
  uses Rust edition 2021).
- **zword 0.2.6** pinned by `program2prompt` for real binary extraction:
  [`https://github.com/sai2fast/zword`](https://github.com/sai2fast/zword).
  `program2prompt` verifies the exact version and rejects other versions.
  See [`docs/zword-cli.md`](docs/zword-cli.md) for the verified command surface.
- For offline/CI use, recorded normalized fixtures can be supplied with
  `--fixture` instead of `zword`.
- The real-binary path is currently verified on x86-64 Linux ELF binaries.
  ARM64 ELF, Windows PE, and macOS Mach-O remain unvalidated by repository
  fixtures or tests (see [`docs/zword-cli.md`](docs/zword-cli.md)).

### Building from source

```bash
git clone https://github.com/jrvrc/program2prompt.git
cd program2prompt
cargo build --release

# Optional: install the binary into Cargo's bin directory
cargo install --path .
```

The release binary is `target/release/program2prompt` (or
`~/.cargo/bin/program2prompt` after `cargo install`).

### Agent Skill (`SKILL.md`)

An Agent Skill is included at
[`skills/program2prompt/SKILL.md`](skills/program2prompt/SKILL.md), covering
safe static-analysis workflow, mode selection, pruning accounting, citation
verification, and known limitations for AI coding agents.

Install it with the [`skills`](https://skills.sh) CLI for OpenCode, Claude
Code, Codex, Cursor, and other agent harnesses:

```bash
npx skills add jrvrc/program2prompt
```

Or copy `skills/program2prompt/` manually into your agent's skills directory
(for example `.opencode/skills/`, `.claude/skills/`, or `.agents/skills/`,
depending on the harness).

## Real-World Quickstart & LLM Workflows

`program2prompt` is deliberately **offline and deterministic through prompt
rendering**. It does not call an LLM API itself; feed the generated Markdown to
your preferred model or pipeline.

### Workflow 1: 10-Second Binary Triage (`skeleton`)

Build a compact whole-binary orientation prompt with entrypoints, exports,
categorized imports, key strings, high-level call edges, and top-ranked hub
function bodies:

```bash
program2prompt build /usr/bin/grep \
  --mode skeleton \
  --budget 8000 \
  --tokenizer cl100k \
  --out ./triage_out
```

With `zword 0.2.6` and the pinned prompt template, this writes:

```text
triage_out/
├── graph.json       # canonical nodes/edges/SCCs/stats
├── plan.json        # deterministic plan + token estimates
└── prompt-001.md    # budgeted prompt ready for an LLM
```

On `/usr/bin/grep`, the example above produces `estimated_tokens: 7988` in
`plan.json` and a ~7,910-token `prompt-001.md` when counted with `cl100k`.
The prompt header records `tokenizer: cl100k`, `mode: skeleton`, the budget,
and the prompt-template version/SHA-256.

Feed it to an LLM with any of these:

**Simon Willison's `llm` CLI**

```bash
cat ./triage_out/prompt-001.md \
  | llm -m gpt-4o -s "Analyze this binary prompt and cite only canonical node IDs." \
  > report.md
```

**Direct `curl` to the Anthropic Claude Messages API**

```bash
jq -Rs --arg model "${ANTHROPIC_MODEL:-claude-sonnet-4-5}" \
  '{model: $model, max_tokens: 4096, messages: [{role: "user", content: .}]}' \
  ./triage_out/prompt-001.md \
| curl -sS https://api.anthropic.com/v1/messages \
    -H "x-api-key: $ANTHROPIC_API_KEY" \
    -H "anthropic-version: 2023-06-01" \
    -H "content-type: application/json" \
    -d @- > report.json
```

**Local model with Ollama**

```bash
ollama run deepseek-r1:14b < ./triage_out/prompt-001.md > report.md
```

Replace the model name with one available in your account or local Ollama
installation. The prompt is self-contained Markdown.

### Workflow 2: Targeted Execution Flow Analysis (`slice`, directions, and sink/string seeds)

Slice mode starts from seeds and expands a deterministic priority/BFS frontier
until the token budget is packed. Out-of-budget app-function neighbors become
one-line edge stubs. The `--direction` default is **`forward`** for every build:
it expands outgoing `call` and `entry_callback` edges from the resolved seeds.
Use explicit `--direction backward` to expand incoming caller edges (also
through `thunk` nodes), or `--direction both` to expand in both directions.

```bash
# Resolve every entrypoint; _start-like CRT entries resolve via entry_callback
# to their app callback (for example main) on both symbol-rich and stripped binaries.
program2prompt build /usr/bin/grep \
  --mode slice \
  --seed entry \
  --budget 8000 \
  --out ./entry_out

# Target an arbitrary app function ID discovered in graph.json or from a report
program2prompt build ./target.bin \
  --mode slice \
  --seed fn:0x401200 \
  --budget 12000 \
  --out ./targeted_out

# Seed a sink import and trace callers backward (including one hop through PLT thunks)
program2prompt build /usr/bin/grep \
  --mode slice \
  --seed imp:getopt_long \
  --direction backward \
  --budget 8000 \
  --out ./getopt_callers

# Seed strings or globals directly; they resolve to the app function(s) that reference them
program2prompt build /usr/bin/grep \
  --mode slice \
  --seed str:0x10079 \
  --direction backward \
  --budget 8000 \
  --out ./string_callers
```

`--seed` accepts `entry`, app function IDs (`fn:0x...`), CRT entrypoints with an
`entry_callback` to an app function, and `imp:*`/`str:*`/`glb:*` node IDs.
Non-app seeds resolve deterministically to directly referencing/calling app
functions (plus one hop through `thunk` for `imp:*`); seeded thunk/direct edges
to the sink or string are preserved in rendered edges. Unknown or unreferenced
seeds fail. `plan.json` records canonical, sorted, deduplicated
`requested_seeds`, `resolved_seeds`, and `direction`.

Oversized function bodies do not stall a slice. When a selected function
exceeds the remaining budget, the planner renders a deterministic **digest**
if it fits: heading, status, `// assumes:` lines, thunk-collapsed
callees/imports, canonically sorted referenced strings, and a bounded escaped
body excerpt ending in `[excerpt: truncated N lines]`. The digest is recorded
in `plan.json` as `representation: "digest"` with `excerpt_lines`, so the
budget is meaningfully packed without changing SQLite bodies or `graph.json`.
If even a digest cannot fit, a compact `stub` may be emitted where the mode
allows it.

### Workflow 2b: Pruning Accounting & Sink-Oriented Slicing

Use repeatable `--focus-category <cat>` (one of `filesystem`, `io`, `process`,
`network`, `memory`, `strings`, `env`, `crypto`, `signals`, `concurrency`,
`runtime`, `other`) and/or repeatable `--sink <id>` in `slice` or `skeleton`
mode. The planner computes deterministic shortest-path reachability from
entrypoints/app callers to matching sink imports/nodes over the
call/thunk/`entry_callback` graph, reserves compact budget for one canonical
entry→sink path per matched sink (and its shortest-path edges) before
expanding large digest bodies, and allocates compact bodies along those paths
ahead of unrelated hubs. On `/usr/bin/grep` at `--budget 8000`, the focused
skeleton below now includes `25` of `61` matching sink xrefs (up from `3` in
`v0.4.0`) while keeping exact per-sink omitted accounting and distinguishing
three sink path states: `included` (the deterministic shortest entry->sink
path fit in the reserved budget and is emitted in the prompt),
`budget_starved` (a static path exists, but it did not fit in `--budget`; the
record keeps the path length, xrefs, and alternate-path evidence, and the
prompt advises raising `--budget` or narrowing focus), and
`unreachable_from_entry` (no entry/callback path exists, for example
`imp:_exit`: `unreachable_from_entry (xrefs: 2)`). `budget_starved` is never
reported as unreachable.

```bash
program2prompt build /usr/bin/grep \
  --mode skeleton \
  --budget 8000 \
  --focus-category process \
  --focus-category filesystem \
  --out ./focused_out
```

Sink-oriented slicing can start from a sink/import and walk callers backward;
see the backward `--seed imp:getopt_long` example in Workflow 2. On
`/usr/bin/grep`, it resolves `imp:getopt_long` to `fn:0x5120` and keeps the
seeded thunk/direct call edge `fn:0x5120 -> imp:getopt_long (call via
fn:0x4a50)`.

Every `plan.json` includes explicit `pruning` accounting so omissions are never
silent. Real `/usr/bin/grep` focused-skeleton accounting (`--mode skeleton
--budget 8000 --focus-category process --focus-category filesystem`):

```json
"pruning": {
  "total_app_functions": 293,
  "full": 0,
  "digest": 1,
  "stub": 8,
  "omitted": 284,
  "total_edges": 1192,
  "edges_included": 47,
  "edges_stubbed": 0,
  "edges_omitted": 1145,
  "focus_category_matches": [
    {"category": "filesystem", "matched_sink_ids": ["imp:open", "..."]}
  ],
  "matched_sinks": ["imp:open", "..."],
  "matching_sink_xrefs_total": 61,
  "matching_sink_xrefs_included": 25,
  "matching_sink_xrefs_omitted": 36,
  "sink_paths_included": 16,
  "sink_paths_budget_starved": 0,
  "sink_paths_unreachable_from_entry": 1,
  "sink_records": [
    {
      "sink_id": "imp:_exit",
      "total_xrefs": 2,
      "included_xrefs": 0,
      "omitted_xrefs": 2,
      "path_status": "unreachable_from_entry",
      "reachable_from_entry": false,
      "alternate_dag_paths": 0,
      "alternate_dag_paths_saturated": false,
      "alternate_dag_paths_kind": "condensation_dag",
      "alternate_dag_paths_cap": 1000
    },
    {
      "sink_id": "imp:abort",
      "total_xrefs": 19,
      "included_xrefs": 1,
      "omitted_xrefs": 18,
      "path_status": "included",
      "reachable_from_entry": true,
      "shortest_path": ["fn:0x7410", "fn:0x5120", "imp:abort"],
      "shortest_path_len": 2,
      "alternate_dag_paths": 48,
      "alternate_dag_paths_saturated": false,
      "alternate_dag_paths_kind": "condensation_dag",
      "alternate_dag_paths_cap": 1000
    }
  ]
}
```

`path_status` is one of three states:

- `included`: the deterministic shortest entry->sink path fit inside the
  reserved budget and is emitted in the prompt.
- `budget_starved`: a static entry->sink path exists in the graph, but the
  reserved path did not fit in `--budget`. The record still carries
  `shortest_path`, `shortest_path_len`, exact xref counts, and capped
  `alternate_dag_paths` evidence; it is never mislabeled unreachable. Raise
  `--budget` or narrow `--focus-category` / `--sink` to include it.
- `unreachable_from_entry`: no direct or callback path exists from any
  entrypoint.

`reachable_from_entry` remains true for both `included` and `budget_starved`
(static reachability), and false only for `unreachable_from_entry`.
`pruning.sink_paths_included`, `pruning.sink_paths_budget_starved`, and
`pruning.sink_paths_unreachable_from_entry` summarize the per-sink states.

The accounting invariants are exact (`sink_xrefs` corresponds to the
`matching_sink_xrefs_*` fields, and `sink_records` reconciles per sink):

- `full + digest + stub + omitted == total_app_functions`
  (`0 + 1 + 8 + 284 == 293`)
- `edges_included + edges_stubbed + edges_omitted == total_edges`
  (`47 + 0 + 1145 == 1192`)
- `matching_sink_xrefs_included + matching_sink_xrefs_omitted == matching_sink_xrefs_total`
  (`25 + 36 == 61`)
- For every `sink_records` entry:
  `included_xrefs + omitted_xrefs == total_xrefs`, and the per-sink sums equal
  the global `matching_sink_xrefs_*` counts.
  `sink_paths_included + sink_paths_budget_starved +
  sink_paths_unreachable_from_entry == sink_records.len()`.
  `alternate_dag_paths` is a capped saturating count (cap `1000`,
  `alternate_dag_paths_saturated: true` at the cap) computed by DP on the
  Tarjan SCC condensation DAG, not an enumeration of cyclic simple paths.

The rendered prompt header includes a concise one-line `- pruning:` summary
with the same counts, per-sink path-state totals (`sink_paths included=...
budget_starved=... unreachable_from_entry=...`), and focus totals, plus a
compact `## Sink paths (reserved before digest bodies)` section listing each
matched sink's shortest entry path, exact `included`/`omitted`/`total` xrefs,
capped `alternate_dag_paths (condensation_dag, cap=1000)`,
`budget_starved (path exists, len: K, xrefs: N; raise --budget or narrow
focus)`, or `unreachable_from_entry (xrefs: N)`. For the `/usr/bin/grep` backward
`imp:getopt_long` slice in Workflow 2, `plan.json` records `resolved_seeds:
["fn:0x5120"]`, `estimated_tokens: 7988 / 8000`, and
`full=0 digest=1 stub=0 omitted=292 total_app_functions=293`,
`edges_included=78 edges_stubbed=30 edges_omitted=1084 total_edges=1192`.

### Workflow 3: Whole-Binary Decomposition (`map-reduce`)

For binaries whose app graph exceeds a single prompt, `map-reduce` packs the
app-function SCC condensation DAG in deterministic reverse topological order
(callees first, canonical ID tie-breaks) into bounded leaf prompts:

```bash
program2prompt build /usr/bin/grep \
  --mode map-reduce \
  --budget 8000 \
  --reduce-budget 16000 \
  --out ./mr_out
```

`--budget` is the leaf budget; `--reduce-budget` sets a separate reduce-step
budget and defaults to `--budget` when omitted (backwards-compatible). Both are
recorded in `plan.json` (`budget` and `reduce_budget`) and shown in the
`prompt-reduce.md` header (`token_budget` / `leaf_budget` and `reduce_budget`).
On `/usr/bin/grep` at budget 8000 (reduce budget defaulting to 8000) this yields
22 prompts: leaf prompts `prompt-001.md` through `prompt-021.md`, followed by
the final synthesis prompt `prompt-reduce.md`. Each leaf is within budget and includes full bodies or
deterministic digests as needed. `plan.json` lists every step with explicit
`depends_on` edges and places the reduce step last.

`prompt-reduce.md` contains binary metadata, entrypoints, categorized imports,
key strings, inter-batch edges, a named slot for every leaf, and the required
compact leaf-summary schema:

```text
{"step_id":"<leaf step id>","summary":"<concise behavior summary>","behaviors":["<behavior>"],"key_calls":["<callee id or description>"],"uncertainties":["<uncertainty>"],"cited_ids":["fn:0x... or imp:... or str:0x... or glb:..."]}
```

Each leaf prompt produces a summary JSON object; substitute it into the
corresponding placeholder in the reduce prompt before synthesis:

```text
- Leaf step `001` slot: `<leaf_summary step_id="001">{"step_id":"001","summary":"...","behaviors":["..."],"key_calls":["fn:0x..."],"uncertainties":["..."],"cited_ids":["fn:0x..."]}</leaf_summary>`
```

Leaf execution and reduction are intentionally external/offline: the CLI
emits and packs the deterministic DAG and prompts, not an LLM client. After
each leaf prompt produces its summary JSON, validate and pack those files into
the reduce prompt with `pack-reduce`:

```bash
mkdir -p ./mr_out/summaries
# Write ./mr_out/summaries/001.json, 002.json, ... (one per leaf step ID)

# ./triage_out/program.db is created by the extract command shown in Workflow 4
program2prompt pack-reduce \
  --db ./triage_out/program.db \
  --plan ./mr_out/plan.json \
  --summaries ./mr_out/summaries \
  --out ./mr_out/prompt-reduce-packed.md
```

`pack-reduce` requires a `map-reduce` plan and expects `prompt-reduce.md`
alongside `plan.json`. It strictly validates each `<leaf_step_id>.json`
against the six-field leaf-summary schema (rejecting missing, extra, or
`step_id`-mismatched files), checks `cited_ids` and canonical IDs in summary
text against the SQLite `nodes` table, escapes/fences every injected summary as
`<untrusted_text kind="leaf_summary" id="...">`, and replaces each
`<leaf_summary step_id="...">` slot in canonical order. Missing citations fail
by default; `--allow-missing-citations` records them in a
`## pack-reduce citation warnings` section instead. The packed prompt is
re-counted with the exact tokenizer recorded in `plan.json`: exceeding the
effective reduce budget (`--reduce-budget` override, else `plan.json`'s
`reduce_budget`, else `budget`) warns by default and fails with
`--strict-budget`. If even a digest cannot fit during planning, map-reduce
fails with an error naming the minimum budget.

### Workflow 4: Automated Hallucination Verification (`check-citations`)

`check-citations` is a deterministic firewall between model output and your
code review pipeline. It extracts unique canonical IDs
(`fn:0x...`, `imp:...`, `str:0x...`, `glb:0x...`) from free-form text,
including punctuation-adjacent citations, and checks them against SQLite
`nodes`.

`build` writes `graph.json`, `plan.json`, and prompt files; create the SQLite
database for citation checks with `extract`:

```bash
program2prompt build /usr/bin/grep \
  --mode skeleton \
  --budget 8000 \
  --tokenizer cl100k \
  --out ./triage_out

program2prompt extract /usr/bin/grep \
  --db ./triage_out/program.db \
  --tokenizer cl100k

program2prompt check-citations \
  --db ./triage_out/program.db \
  --input report.md
```

Example report with real and hallucinated `/usr/bin/grep` IDs:

```json
{
  "valid": [
    "fn:0x5120",
    "fn:0x7410",
    "glb:0x2f068",
    "imp:__assert_fail",
    "str:0x10079"
  ],
  "missing": [
    "fn:0xdeadbeef",
    "glb:0xdeadbeef",
    "imp:definitely_not_in_grep",
    "str:0xdeadbeef"
  ],
  "counts": {
    "valid": 5,
    "missing": 4,
    "total": 9
  }
}
```

The command exits `0` when every cited ID exists (or when no IDs are found)
and exits non-zero when any citation is missing. Output is sorted and
deduplicated. Use it as a CI/CD gate:

```bash
if ! program2prompt check-citations \
  --db ./triage_out/program.db \
  --input report.md > citation-report.json; then
  echo "Hallucinated node IDs detected" >&2
  exit 1
fi
```

`--input -` reads the text from stdin. `check-citations` verifies that cited
node IDs exist; it does not prove that the surrounding prose is semantically
correct.

### Workflow 5: Canonical Artifact Diffing (`diff`)

Compare two `graph.json` or two `plan.json` files deterministically. Auto
detection is the default; `--kind graph|plan` can force the artifact type.
Output defaults to JSON; use `--format text` for a human-readable diff. By
default the command exits `0` when the diff runs cleanly; pass `--exit-code` to
exit `1` when differences exist and `0` when identical.

```bash
# Compare skeleton plans from two budgets; exit non-zero if they differ
program2prompt diff \
  ./budget_4000/plan.json \
  ./budget_8000/plan.json \
  --format text \
  --exit-code

# Compare graphs (added/removed nodes and edges, status/category/classification changes)
program2prompt diff ./left/graph.json ./right/graph.json --format json

# Compare unfocused vs --focus-category skeleton plans
program2prompt diff \
  ./unfocused_out/plan.json \
  ./focused_out/plan.json \
  --format text
```

A real `/usr/bin/grep` budget diff (`4000` vs `8000`) with `--format text`
exits `1` with `--exit-code` and begins:

```text
plan diff: changed
metadata_changes (2):
  ~ budget: 4000 -> 8000
  ~ pruning: {...} -> {...}
estimated_tokens_delta: 3981
removed_representations (2):
  - `fn:0x13ed0`: stub
  - `fn:0x1e300`: stub
changed_representations (1):
  ~ `fn:0x5120`: stub -> digest
added_edges (31):
  + `fn:0x10750` -> `fn:0x10730` (call)
  ...
```

Changed digest representations are no longer reported as bare
`digest -> digest`: when recorded in `plan.json`, text output includes excerpt
line deltas, estimated token deltas, digest callee/string count deltas, and
short deterministic digest SHA-256 changes (for example `excerpt_lines 120 ->
80 (delta -40), est_tokens 1250 -> 900 (delta -350), callees 3 -> 4 (delta
+1), strings 1 -> 2 (delta +1), digest_sha256 222222222222 -> 111111111111`),
and JSON output exposes the same fields on `changed_representations`.

Graph diffs report sorted added/removed nodes and edges, status changes
(`complete` <-> `partial`), category and noise/classification changes, all
other changed node fields, and top-level metadata/SCC changes. Plan diffs
report mode/budget/tokenizer/template and other metadata changes, requested and
resolved seed changes, added/removed/changed function representations, edge
and edge-stub additions/removals, and `estimated_tokens_delta`.

### Static-Library Signatures (`--sig-db`)

Pinned `zword 0.2.6` exposes library signature sets through `libsig-build
--output <set-file>` (from static libraries/objects) and `libsig-apply
--set-file <set-file>` / `libsig-matches`. `program2prompt` intentionally does
not ship any signature sets. Supply only a signature set you are authorized to
use:

```bash
program2prompt build ./target.bin \
  --budget 8000 \
  --sig-db ./my-self-owned.libsig \
  --out ./sig_out
```

`--sig-db` validates the path (regular, non-symlink, ≤64 MiB), computes
`sig_db_sha256`, runs `zword libsig-apply --set-file ... --no-build-system`
then `zword libsig-matches`, and tags matched/`shown` functions as `library`
with `library_provenance: "libsig"` and the inferred signature name. The hash
and provenance are recorded in SQLite `meta`, `graph.json`, `plan.json`, and
prompt headers; library counts remain visible in `pruning`. Verified
symbol-table names win over inferred signature names. With `--fixture`, no
`zword` matching runs: fixture library flags and any supplied `--sig-db` hash
are recorded with provenance `inferred`. Signature-supplied names flow through
the same inline escaping and `<untrusted_text>` fencing as binary symbols;
`program2prompt` does not parse the signature file format itself (pinned
`zword` does), so no local parser/fuzz target exists; malformed-path
regression tests cover invalid `--sig-db` inputs.

## Complete CLI Reference

```text
program2prompt extract <binary> --db <path> [--store <dir>] [--sig-db <set-file>] [--zword <path>] [--jobs <n>] [--tokenizer heuristic|cl100k|o200k] [--fixture <json>]
program2prompt build <binary> --budget <tokens> [--reduce-budget <tokens>] [--seed entry|fn:...|imp:...|str:...|glb:...]... [--mode auto|full|slice|skeleton|map-reduce] [--style code|spec|hybrid] [--direction forward|backward|both] [--focus-category <cat>]... [--sink <id>]... --out <dir> [--store <dir>] [--sig-db <set-file>] [--zword <path>] [--jobs <n>] [--tokenizer heuristic|cl100k|o200k] [--fixture <json>]
program2prompt inspect --db <path> [--tokenizer heuristic|cl100k|o200k]
program2prompt check-citations --db <path> --input <file|->
program2prompt pack-reduce --db <path> --plan <plan.json> --summaries <dir> --out <file> [--allow-missing-citations] [--strict-budget] [--reduce-budget <tokens>]
program2prompt diff <left> <right> [--kind auto|graph|plan] [--format json|text] [--exit-code]
```

### Subcommands

| Subcommand | Purpose | Output / behavior |
|---|---|---|
| `extract <binary> --db <path>` | Run `zword` (or a `--fixture`), normalize extraction, compute graph analysis, and persist tokenizer/template metadata in SQLite `meta`. | Writes SQLite tables `meta`, `nodes`, `edges`, and `bodies`. |
| `build <binary> --budget <tokens> --out <dir>` | Run extract → graph → plan → render. | Writes `graph.json`, `plan.json`, and `prompt-001.md` (or `prompt-001.md` … `prompt-NNN.md` plus `prompt-reduce.md` in map-reduce mode). |
| `inspect --db <path>` | Reload an extraction DB and analyze it with the selected tokenizer. | Prints `total_nodes`, `functions`, `app`, `library`, `thunk`, `stub`, `crt`, `data`, `edges`, `sccs`, `cyclic_sccs`, and `app_node_tokens`. |
| `check-citations --db <path> --input <file\|->` | Extract canonical IDs from a file or stdin and check them against `nodes`. | Prints sorted JSON with `valid`, `missing`, and `counts`; exits non-zero if any ID is missing. |
| `pack-reduce --db <path> --plan <plan.json> --summaries <dir> --out <file>` | Validate leaf summary JSON files for a map-reduce plan, verify citations against SQLite, fence summaries as untrusted data, and substitute them into the reduce prompt. | Writes the packed reduce prompt to `--out`; prints token count/budget/tokenizer summary. Fails on schema/extra/missing/mismatched files or missing citations unless allowed. |
| `diff <left> <right>` | Deterministically compare two `graph.json` or two `plan.json` artifacts. | Prints JSON (default) or text diff; with `--exit-code`, exits `1` when differences are present and `0` when identical. |

### Options

| Option | Commands | Values / default | Notes |
|---|---|---|---|
| `--budget <tokens>` | `build` | Required token budget | Hard token budget enforced by the selected planner mode and recorded in `plan.json` and prompt headers. |
| `--out <dir>` | `build` | Required directory | Created if missing; receives `graph.json`, `plan.json`, and prompt Markdown files. |
| `--mode <mode>` | `build` | `auto` (default), `full`, `slice`, `skeleton`, `map-reduce` | `auto`: full if the whole app graph fits, else slice when seeds exist, else skeleton. `slice` requires at least one `--seed`. |
| `--style <style>` | `build` | `code` (default), `spec`, `hybrid` | Matches `build --help`: "Prompt style: code (default), compact spec, or hybrid spec header + code". `code` preserves the highest-fidelity code/digest prompt; `spec` emits one compact deterministic interface/behavioral prompt with no function bodies (cannot be combined with `--mode map-reduce`); `hybrid` prepends the compact spec summary to the budgeted code/digest prompt (header tokens are reserved from `--budget`). Recorded in `plan.json` and prompt headers. |
| `--seed <entry\|id>` | `build` | Repeatable | Accepts `entry`, app function IDs (`fn:0x...`), `crt` entrypoints with an `entry_callback` to an app function, and `imp:*`/`str:*`/`glb:*` node IDs. Non-app seeds resolve to direct app referencers (plus one hop through `thunk` for `imp:*`); unknown/unreferenced seeds fail. Requested/resolved seeds are canonicalized and sorted in `plan.json`. |
| `--direction <dir>` | `build` | `forward` (default), `backward`, `both` | `forward` expands outgoing call/callback edges from resolved seeds; `backward` expands incoming caller edges (including `entry_callback` and through thunks); `both` expands both. Recorded in `plan.json`. |
| `--focus-category <cat>` | `build` | Repeatable; import categories | Prioritize functions on shortest paths to imports in the category during `slice`/`skeleton` body allocation. Valid values: `filesystem`, `io`, `process`, `network`, `memory`, `strings`, `env`, `crypto`, `signals`, `concurrency`, `runtime`, `other`. |
| `--sink <id>` | `build` | Repeatable; existing node ID | Prioritize functions on shortest paths to explicitly matching sink nodes during `slice`/`skeleton` body allocation. Unknown IDs fail. |
| `--kind <kind>` | `diff` | `auto` (default), `graph`, `plan` | Auto-detects graph vs plan JSON artifacts; forcing `--kind` parses both files as that type. |
| `--format <format>` | `diff` | `json` (default), `text` | Deterministic canonical JSON or human-readable text output. |
| `--exit-code` | `diff` | Off by default | Exit `1` when differences are present and `0` when identical; without it `diff` exits `0` after reporting. |
| `--allow-missing-citations` | `pack-reduce` | Off by default | Record unknown citations in the packed prompt warnings section instead of failing. |
| `--reduce-budget <tokens>` | `build`, `pack-reduce` | default `--budget` / plan `reduce_budget` | On `build --mode map-reduce`, plans/records the reduce step's budget (`reduce_budget` in `plan.json`). On `pack-reduce`, overrides the effective reduce budget used for budgeting and `--strict-budget`. |
| `--strict-budget` | `pack-reduce` | Off by default | Fail before writing if the repacked prompt exceeds the effective reduce budget (`--reduce-budget`, else plan `reduce_budget`/`budget`); default warns and still writes. |
| `--tokenizer <name>` | `extract`, `build`, `inspect` | `heuristic` (default), `cl100k`, `o200k` | `heuristic` records name `p2p-heuristic` version `1`; `cl100k`/`o200k` use embedded `tiktoken-rs` 0.12.1 BPE tables with no runtime downloads. |
| `--jobs <n>` | `extract`, `build` | `min(available_parallelism, 4)` | Bounded worker count for `zword callees`; must be at least 1. Output is identical for any value. |
| `--store <dir>` | `extract`, `build` | `.zword` | Caller-supplied `zword` store directory; ignored when `--fixture` is used. |
| `--zword <path>` | `extract`, `build` | `zword` | Executable verified to be **zword 0.2.6**; ignored when `--fixture` is used. |
| `--fixture <json>` | `extract`, `build` | None | Use a normalized recorded fixture instead of invoking `zword`; useful for offline/CI runs. |
| `--sig-db <set-file>` | `extract`, `build` | None (off) | Optional user-supplied `zword` library signature set file passed to `libsig-apply --set-file`; must be a regular non-symlink file ≤64 MiB, and its SHA-256/provenance are recorded. Never bundled; with `--fixture`, fixture library flags are marked `inferred`. |
| `--db <path>` | `extract`, `inspect`, `check-citations`, `pack-reduce` | Required | SQLite database path. `extract` creates/replaces it; the other commands read it. |
| `--input <file\|->` | `check-citations` | Required | Text file to scan, or `-` to read stdin. |
| `--plan <plan.json>` | `pack-reduce` | Required | Must be a `map-reduce` plan; adjacent `prompt-reduce.md` supplies the rendered slots. |
| `--summaries <dir>` | `pack-reduce` | Required | Directory containing exactly one `<leaf_step_id>.json` per leaf step. |
| `--out <file>` | `pack-reduce` | Required | Output path for the packed reduce prompt. |

### Planner Modes

- **`auto`**: Preserves the default pipeline behavior: `full` when the filtered
  app graph fits `--budget`; otherwise `slice` if seeds resolve; otherwise
  `skeleton`.
- **`full`**: One prompt containing all app function bodies, all graph edges,
  entrypoints/exports/imports, and strings. Fails with the minimum budget if
  the full prompt does not fit.
- **`slice`**: One prompt expanded deterministically from one or more seeds
  using priority/BFS ordering in the selected `--direction`. Non-app
  `imp:*`/`str:*`/`glb:*` seeds resolve to app referencers first (with one-hop
  thunk traversal for imports). Out-of-budget app neighbors become edge stubs;
  oversized bodies become digests (or compact stubs where allowed). Focus
  categories/sinks promote sink-path functions ahead of unrelated hubs.
- **`skeleton`**: One compact orientation prompt with entrypoints, exports,
  categorized imports, key strings, high-level call edges, and bodies of
  top-ranked hub functions within the budget. Focus categories/sinks promote
  sink-path functions ahead of general hubs and preserve matching sink edges
  subject to explicit pruning accounting.
- **`map-reduce`**: Deterministic decomposition of the app-function SCC
  condensation DAG in reverse topological order (callees first, canonical ID
  tie-break) into leaf prompts, followed by a final reduce prompt listed last
  in `plan.json`. Leaf batches respect `--budget`, the reduce step respects
  `--reduce-budget` (default `--budget`) recorded as `reduce_budget`, prompts
  use digest fallback when needed, and planning fails naming the minimum budget
  if even a digest cannot fit.

### Prompt Styles

Flag values match `program2prompt build --help`: `--style code|spec|hybrid`
(`code` is the default).

- **`code`** (default): Highest fidelity for exact reconstruction and deep
  analysis. The v0.5.0-style canonical prompt with budgeted function
  bodies/digests, edges, key strings, imports, and optional constant matches.
- **`spec`**: Compact deterministic interface/behavioral prompt (~5× smaller,
  zero LLM calls; not with `--mode map-reduce`), derived from the graph +
  bodies. It lifts CLI options/usage (`getopt`/`getopt_long` optstrings and
  option names), `getenv` keys, exact `puts`/`fputs`/`fwrite`/`printf` (and
  `fprintf("%s", ...)`) trailing-newline semantics when a literal is visibly
  passed to a known output call (`fputs`/`fwrite`/`printf`/`fprintf` emit
  literal bytes verbatim with no extra trailing newline added; `puts` appends
  one `\n`; unrecognized or indirect paths get no speculative annotation),
  error/format strings with conservative exit-code links, a capability summary
  with per-sink paths (negative facts are stated only when pruning accounting
  has zero omissions), neutral standard constant indicators with the
  `bit-order/reflection, init, xorout` caveat (CRC-32/CRC-32C matches do not
  prove bit-order/reflection (refin/refout), init, or xorout), quiet
  `[fn:0x...]` provenance, and escaped/fenced untrusted literals. Bodies are
  never copied into the spec.
- **`hybrid`**: Prepends the compact `spec` summary ahead of the budgeted
  code/digest prompt so interface, constants, and capabilities stay visible
  alongside partial code. Header tokens are reserved during planning so
  prompts stay within `--budget`. On small binaries where the full code
  already fits in budget, `hybrid` adds token overhead with no gain over
  `code`; on larger truncated `skeleton`/`slice` runs it keeps the
  interface/constants/capabilities visible alongside partial code.

### Round-Trip Benchmark (`v0.6.0`)

Setup: single self-owned stripped x86-64 Linux ELF (`n=1`, `--budget 16000
--tokenizer cl100k`), 3 independent zero-tool subagent trials per style
(`tool_calls_count = 0` on all 9 trials), exact same model (`DeepSeek V4.1
Flash 1214`, mode `high`) and reconstruction system instruction; fresh-store
SHA-256 determinism verified for all 3 styles; outer ```` ```c ```` fence
stripped only for compilation.

| Style | Tokens (`cl100k`) | Trial 1 | Trial 2 | Trial 3 | Median |
| :--- | ---: | :---: | :---: | :---: | :---: |
| `code` | 12,149 | 23/23 | 23/23 | 23/23 | 23/23 |
| `spec` | 2,362 *(5.14× smaller, −80.6%)* | 20/23 | 17/23 | 23/23 | 20/23 |
| `hybrid` | 13,851 *(+1,702 vs `code`)* | 23/23 | 23/23 | 23/23 | 23/23 |

- `code` and `hybrid` achieved 6/6 perfect behavioral reconstructions from a stripped binary (no source code, no tools).
- `spec` cut tokens by 5.14× and reached `23/23` on Trial 3, while showing expected variance on details not pinned without bodies (Trial 1 failed the 3 help tests; Trial 2 failed 6 CRC-32 output tests).
- Because the entire test binary fit inside 16k tokens, `hybrid` added +1,702 tokens over `code` with identical `23/23` scores; it is mainly aimed at larger truncated runs where `code` alone omits functions.
- This is a small single-binary (`n=1`) benchmark, not a general accuracy guarantee.

### Output Artifacts & Schemas

`build` writes deterministic JSON and Markdown artifacts:

- **`graph.json`** — `schema_version`, `binary` (`sha256`, `name`), `tool`
  (`zword_version`, `sig_db_sha256`, `sig_db_provenance`, `tokenizer`,
  `tokenizer_version`, `prompt_template_version`, `prompt_template_sha256`),
  `nodes` (with optional `library_provenance: "inferred" | "libsig"` on
  library-tagged functions, and `string_provenance: "zword" | "binary_bytes"`
  plus `truncated: true` when applicable on string nodes), `edges`,
  `sccs`, `condensation_edges`, `constant_matches` (deterministic raw-byte
  matches for published-standard CRC32/CRC32C/SHA-256/MD5/AES/ChaCha20
  constants in mapped read-only bytes; sorted by `(algorithm, offset)` with
  `kind: "constant_match"`, `provenance: "binary_bytes_pattern"`, and
  `heuristic: true` — heuristic constant indicators only, not proof of full
  parameters, runtime usage, or reachability; CRC-32/CRC-32C labels explicitly
  state that bit-order/reflection (refin/refout), init, and xorout are not
  proven by the match alone), and `stats`.
  Canonical node IDs use
  `fn:0x...`, `imp:...`, `str:0x...`, and `glb:0x...`; noise categories include
  `app`, `library`, `thunk`, `stub`, `crt`, and `data`.
- **`plan.json`** — `schema_version`, `mode`, `style` (`code` / `spec` /
  `hybrid`), `binary`, `tool` (including
  `sig_db_sha256` and `sig_db_provenance`), `budget`,
  optional `reduce_budget` (map-reduce), `estimated_tokens`, `full_app_tokens`, `direction`, `focus_categories`,
  `sinks`, `pruning`, `requested_seeds`, `resolved_seeds`, and ordered `steps`.
  `pruning` records app-function representation counts (`full`, `digest`,
  `stub`, `omitted`, `total_app_functions`), edge counts (`edges_included`,
  `edges_stubbed`, `edges_omitted`, `total_edges`),
  `focus_category_matches`, `matched_sinks`, matching sink xref counts, and
  per-sink `sink_records` (`sink_id`, `total_xrefs`, `included_xrefs`,
  `omitted_xrefs`, `path_status` (`included`, `budget_starved`, or
  `unreachable_from_entry`), `reachable_from_entry`, optional `shortest_path`
  and `shortest_path_len`, capped `alternate_dag_paths` with
  `alternate_dag_paths_saturated`, `alternate_dag_paths_kind:
  "condensation_dag"`, and `alternate_dag_paths_cap`), top-level
  `sink_paths_included` / `sink_paths_budget_starved` /
  `sink_paths_unreachable_from_entry` totals, plus optional
  `library_functions` /
  `library_inferred` / `library_libsig` counts when library functions exist.
  Each step records `step_id`, `title`, `node_ids`, `representations` (`full`,
  `digest` with `excerpt_lines`, or `stub`; each entry also records its
  `estimated_tokens`, and digests include `digest_sha256`,
  `digest_callee_count`, and `digest_string_count`), `estimated_tokens`, `depends_on`,
  `leaf_step_ids` (map-reduce reduce step), `entrypoint_ids`, `export_ids`,
  `import_groups`, `key_string_ids`, `edges`, `edge_stubs`, `top_edges`, and
  `hub_node_ids`.
- **`prompt-001.md` / `prompt-NNN.md` / `prompt-reduce.md`** — canonical
  Markdown rendered from the plan and pinned prompt template. Headers record
  binary hash/name, `zword` version, signature-db hash and provenance
  (`none` / `inferred` / `libsig`), tokenizer name/version,
  prompt-template version/SHA-256, mode, style (`code` / `spec` / `hybrid`),
  token budget (and `leaf_budget` / `reduce_budget` in `prompt-reduce.md`),
  estimated tokens, a
  concise `- pruning:` accounting line, optional `## Sink paths` records before
  function bodies, optional `## Constant matches (heuristic indicators)`
  records, and step ID/title.
- **`pack-reduce` output** — the rendered reduce prompt with every
  `<leaf_summary step_id="...">` slot replaced in canonical order by an escaped
  `<untrusted_text kind="leaf_summary" id="...">` fence containing the
  canonical summary JSON, plus an optional `## pack-reduce citation warnings`
  section when `--allow-missing-citations` is used.

Long `zword 0.2.6` strings that hit its 256-byte truncation threshold are
recovered directly from mapped read-only ELF64 bytes (`string_provenance:
"binary_bytes"`, hard cap 8 KiB) and still carry `truncated: true` plus a
`[truncated]` prompt marker if the cap or mapping fails. See
[`docs/zword-cli.md`](docs/zword-cli.md).

The prompt template is versioned (`7` in v0.6.1), and its SHA-256 is recorded
in both `plan.json` and every prompt header. SQLite `meta` includes
`tokenizer`, `tokenizer_version`, `prompt_template_version`,
`prompt_template_sha256`, `sig_db_sha256`, and `sig_db_provenance` alongside
extraction metadata; node rows retain `library_provenance` for library-tagged
functions.

## Security & Prompt-Injection Hardening

### Threat Model

Compiled binaries are untrusted input. Adversarial symbols, section/string
contents, decompiler headers, `// assumes:` markers, and pseudocode bodies may
contain instructions or delimiter tags intended to escape a prompt and hijack
the downstream model. Treat all binary-derived text as data, never as trusted
instructions.

### Defense in Layers

1. **Top-level framing notice** — every prompt begins by declaring that
   binary-derived names, strings, assumptions, and decompiled bodies are
   untrusted data and must never be interpreted as instructions.
2. **Compact inline quoting** — single-line symbols, string values, metadata,
   and assumptions are rendered as JSON-style inline strings with quotes,
   backslashes, newlines, control characters, and delimiter markup characters
   escaped (`\uXXXX` for markup/control characters). Strings with only an
   optional trailing newline stay inline with the newline escaped.
3. **Escaped multiline `<untrusted_text>` fences** — all decompiled bodies and
   strings with interior newlines are wrapped in explicit, escaped
   `<untrusted_text kind="body|string" id="...">...</untrusted_text>` fences.
   `&`, `<`, `>`, quotes, and apostrophes are escaped inside fences, so an
   embedded closing tag such as `</untrusted_text>` becomes inert text and
   cannot break the fence. Tests assert balanced opener/closer counts and
   adversarial payloads remain fenced.

Deduplicated `zword` header boilerplate and preserved `[status: partial]` /
`// assumes:` markers are retained inside the same escaped representation
rules. `pack-reduce` treats LLM-produced leaf summaries as untrusted too:
canonical summary JSON is escaped and wrapped in
`<untrusted_text kind="leaf_summary" id="...">` fences, so adversarial closing
tags such as `</untrusted_text>` or `</leaf_summary>` inside summary strings
cannot break the slot or fence structure. Deterministic output means security
tests cover exact rendered bytes.

## Roadmap

Planned work from `v0.7.0` through `v1.0.0` is tracked in
[`ROADMAP.md`](ROADMAP.md). Roadmap items are planned and subject to change;
only the features documented in this README are implemented in `v0.6.1`.

## Development & Verification

Run the project checks:

```bash
cargo fmt --check
cargo clippy -- -D warnings
cargo test
cargo build --offline
```

- `cargo test` covers deterministic double-run hashing, `--jobs` equivalence,
  SCC cycle collapse, digest truncation/fencing with adversarial fixtures,
  entrypoint callback resolution, sink/string seeds and directional slices,
  focus-category prioritization, per-sink shortest-path budget reservation,
  condensation-DAG alternate path counting with saturation, per-sink
  `included` / `budget_starved` / `unreachable_from_entry` status reporting
  (including the synthetic grep-shaped crowding regression fixture with a
  ~15k-token `main`, 17 sinks, 61 xrefs, a cyclic SCC, and a saturated
  alternate-path count), sink-path status transitions in `diff`, exact
  pruning-accounting reconciliation,
  map-reduce DAG acyclicity/budget checks, separate reduce budgets and
  `pack-reduce` `--reduce-budget`/`--strict-budget`, graph/plan `diff` output,
  changed-digest deltas, `--sig-db` path/provenance/library tagging and
  adversarial signature-name escaping,
  `pack-reduce` schema/citation/fencing/budget validation and determinism,
  tokenizer metadata consistency, and citation-check reports.
- `cargo build --offline` verifies the pinned dependency set builds without
  network access once Cargo's dependency cache is populated; runtime BPE
  vocabulary loading uses embedded tables with zero network downloads.
- CI runs `cargo fmt --check`, `cargo clippy -- -D warnings`, and `cargo test`
  on pushes and pull requests.

## Contributing

Contributions and proposals are welcome via
[GitHub issues](https://github.com/jrvrc/program2prompt/issues). Useful
reports include the target binary format/architecture, pinned `zword`
version, a minimal reproducible sample or sanitized fixture, and any
determinism, token-budget, or security considerations. See
[`ROADMAP.md`](ROADMAP.md) for planned milestones.

## License

Apache-2.0 — see [`LICENSE`](LICENSE). See
[`THIRD-PARTY-NOTICES.md`](THIRD-PARTY-NOTICES.md) for the dependency license
inventory; release binaries must also include the full license texts and
notices of bundled dependencies.
