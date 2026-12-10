# JADX-NO-MCP

## [中文 README](README_zh.md)

JADX-NO-MCP is a desktop and CLI helper for APK reverse engineering. It wraps JADX, optional apktool output, Java call graph extraction, native `.so` symbol analysis, packer detection, and AI-friendly Markdown reports into one workflow.

The project is designed for security researchers who want a compact export directory that can be reviewed manually or sent to an AI assistant without dumping an entire decompiled APK into context.

## Features

- GUI and CLI modes
- **Two switchable engines**: ASC on-demand decompilation (default, fast) / JADX full decompilation (complete)
- ASC queries the compiled artifact as a read-only database instead of inflating everything
- ASC on-demand: locate and decompile a single class in milliseconds, cross-DEX reference search in seconds
- JADX decompilation with bundled `jadx`
- Optional apktool Smali export
- Early APK packer/protector detection before expensive decompilation
- Manifest, permission, deep link, SDK, URL/IP, dangerous API, and hardcoded secret scanning
- Java method index and caller/callee graph
- Native `.so` analysis with ABI de-duplication
- JNI-first native Markdown output
- Lightweight JNI CFG extraction through `llvm-objdump` or `objdump` when available
- AI-focused output files such as `ai_context.md`, `file_index.md`, and compact security reports

## Requirements

- Python 3.9+
- Java JDK 11+
- Windows, Linux, or macOS

Bundled tools:

- `bin/jadx` / `bin/jadx.bat`
- `lib/jadx-1.5.5-all.jar`
- `lib/apktool.jar`

Optional Python packages:

```bash
pip install ttkbootstrap
```

Required by the default ASC engine (falls back to JADX when missing):

```bash
pip install mutf8 axml
```

- `mutf8` - decodes modified UTF-8 in the DEX string table
- `axml` - decodes the binary AndroidManifest.xml (missing only disables manifest parsing; decompilation still works)

The ASC engine source is **not vendored** (it is an upstream project with its own git
repository). Clone it into the project root:

```bash
git clone https://github.com/MG1937/ASC.git ASC
```

> **Note**: the bridge requires ASC **0.1.1.post4 or newer**. That release moved the
> source from `ASC/src/**` to the standard package layout `ASC/droidasc/**`, and
> replaced the external androguard backend with the bundled `ASC/dadguard/**`
> (so `pip install androguard` is no longer needed). Update an older checkout with:

```bash
git -C ASC pull
```

The legacy layout is detected explicitly instead of failing silently.

Without the `ASC/` directory the default engine logs a notice and falls back to JADX;
the analysis still completes.

Optional system tools:

```bash
llvm-objdump --version
objdump --version
```

`llvm-objdump` or `objdump` is only needed for native JNI CFG disassembly. If neither is installed, native reports still include JNI symbols, imports, exports, and risk markers.

## Quick Start

Start the GUI:

```bash
python jadx_ai_analyzer.py
```

Analyze one APK from CLI:

```bash
python jadx_ai_analyzer.py target.apk
```

Analyze a directory of APK files:

```bash
python jadx_ai_analyzer.py apk_dir --batch
```

Specify output directory:

```bash
python jadx_ai_analyzer.py target.apk -o my_output
```

> Without `-o`, results go to `export_for_ai/` **next to the target file**, not to the current
> working directory. `python jadx_ai_analyzer.py D:\samples\a.apk` writes to
> `D:\samples\export_for_ai\a_<timestamp>\`, so results travel with the sample and never scatter
> depending on which shell you ran from. If the target directory is not writable, it falls back
> to the current working directory and says so.

Skip security scan:

```bash
python jadx_ai_analyzer.py target.apk --no-scan
```

Skip native `.so` analysis:

```bash
python jadx_ai_analyzer.py target.apk --no-so
```

Skip Smali export:

```bash
python jadx_ai_analyzer.py target.apk --no-smali
```

Note: Smali export is available through the GUI option. The current CLI flag only controls skipping Smali export.

## CLI Options

```text
apk                  APK file path, or APK directory when --batch is used
-o, --output         Output directory, default: export_for_ai/ next to the target file
--jadx               Custom JADX executable path
--cfr                Path to cfr.jar (default: auto-detect bin/cfr.jar)
--decompiler         auto( jar/class -> CFR, falls back to JADX) / cfr / jadx
--engine             asc (default, on-demand) / jadx (full decompile)
--asc-max-classes    Max classes ASC decompiles per APK, default: 300
--asc-class          Extra class for ASC to decompile, repeatable
--asc-giant-branches Classes with >= this many branch instructions are isolated, default: 8000 (0=off)
--asc-giant-timeout  Per-class timeout for isolated classes, default: 90
--findrefs           ASC cross-reference search value
--findrefs-type      string (default) / type / method / field
--findrefs-class     Restrict method/field search to a class
--findrefs-name      Method or field name for method/field search
--findrefs-fuzzy-class  Treat --findrefs-class as a fuzzy match
--json               Agent mode: logs to stderr, one JSON object on stdout,
                     exit 0=ok / 3=partial (some classes failed) / 1=error
--batch              Analyze all .apk files in a directory
--no-smali           Skip Smali export
--no-scan            Skip security scanning
--no-so              Skip native .so analysis
```

### Calling it from an AI agent (`--json`)

```bash
python jadx_ai_analyzer.py target.apk --json
```

- **stdout carries exactly one JSON object**; all logs move to stderr and are stripped of
  emoji, so an agent can `json.loads(stdout)` instead of scraping log text.
- **Exit codes are meaningful**: `0` fully ok / `3` completed but some classes failed to
  decompile (results partially usable) / `1` error. Previously a run with failed classes still
  exited 0, so an agent could not tell.
- **Output is line-buffered**, so progress is readable line-by-line even when piped or
  redirected instead of arriving in one block at the end.
- **Long phases emit a heartbeat**: while an isolated slow class decompiles, a line every 5s -
  `[~] still decompiling X (12s / limit 90s)`.

```json
{
  "tool": "jadx-ai-analyzer",
  "status": "ok",
  "package": "me.XuanAo.BaZi",
  "version": "7.6.30",
  "asc": {
    "classes_indexed": 1568,
    "decompiled": 20,
    "failed": 0,
    "failed_classes": [],
    "manifest_decoded": true,
    "isolated_slow_classes": ["Lme/XuanAo/BaZi/CBaZiEx;"]
  },
  "findings": {"high": [], "medium": [], "low": []},
  "counts": {"high": 4, "medium": 0, "low": 1, "urls": 1, "permissions": 1},
  "artifacts": {"output_dir": "...", "sources": "...", "ai_context": "..."}
}
```

Severity lives in the `findings`/`counts` fields - **do not** regex-match the 🔴 symbols in the
log, which degrade to `?` on non-UTF-8 consoles.

> Without `--json`, behaviour is unchanged (human-readable log on stdout).

## Two Engines: ASC vs JADX

They complement each other; switch any time. ASC is the default.

| | ASC (default) | JADX |
|---|---|---|
| Approach | No full inflate; extract target classes and rebuild a minimal DEX | Full inflate and decompile everything |
| Speed | ~4s to index 113k classes; ~100ms per class | Minutes to tens of minutes on large APKs |
| Memory | Only one DEX resident | Scales with APK size, often GBs |
| Coverage | Selected key classes only | Every class |
| Source quality | DAD (bundled dadguard): structurally correct, less readable | JADX/CFR: best readability |
| Best for | Fast triage of large APKs, targeted analysis | Full code audit, complete source |

Measured on an 81 MB APK with 13 DEX files: ASC indexed 113,870 classes in 4.38 seconds.

**How ASC picks classes** (key classes first):

1. Classes you name explicitly with `--asc-class`
2. Components declared in AndroidManifest (Activity/Service/Receiver/Provider/Application)
3. Main-package classes with native methods
4. Other main-package classes (by descending method count)
5. Other non-library classes

Skipped automatically: `R`/`BR` resource indexes, BuildConfig, Dagger/Hilt generated code,
databinding generated classes. They are large, carry no reverse-engineering signal, and DAD
decompilation time grows super-linearly with class size.

**Fallback guarantee**: if ASC is unavailable (missing directory, outdated upstream layout,
missing dependencies, index failure, decompile error), the tool automatically falls back to
JADX full decompilation.

**GUI**: pick the engine from the dropdown; the "ASC On-demand Tools" panel decompiles a class
instantly or searches references across all DEX files, writing to
`<target dir>/export_for_ai/asc_on_demand/`.

## Analysis Flow

1. Early packer/protector detection
2. Decompilation
   - ASC engine: index all classes -> decode manifest -> pick key classes -> parallel on-demand decompile
   - JADX engine: full decompilation (CFR preferred for jar/class)
3. Optional Smali export
4. Native library extraction
5. Metadata extraction
6. Security scan
7. Java call graph extraction
8. Native `.so` analysis
9. AI-focused report export

In GUI mode, if a known packer/protector is detected, a confirmation dialog asks whether to continue. Selecting `No` stops the analysis before expensive decompilation continues.

## Output Structure

Each run creates a timestamped directory under the output path. By default that is
`export_for_ai/` **next to the target file** (override with `-o`):

```text
<directory containing the target>/
  export_for_ai/
    appname_YYYYMMDD_HHMMSS/
      ai_context.md
      file_index.md
      report.json
      sources/
      resources/
      lib/
      methods/
    native_analysis/
    security/
```

Important files:

- `ai_context.md` - top-level AI-readable summary
- `file_index.md` - compact navigation index
- `asc_class_index.md` - ASC engine only: full class inventory per DEX, native classes, package distribution, decompile status
- `report.json` - structured findings when security results exist
- `methods/*.jsonl` - per-class method graph records
- `native_call_chain.md` - JNI/native summary
- `native_method_index.md` - Java native method declarations and callers
- `native_analysis/*_functions.md` - JNI-first native symbol and CFG summaries
- `security/packer.md` - packer/protector hits grouped by vendor
- `security/permissions.md` - Android permissions
- `security/urls_extracted.md` - extracted URLs and IPs

## Native Analysis

Native analysis is optimized for APKs that ship the same `.so` across multiple ABI folders. The tool selects one copy per library name with this priority:

```text
x86_64 > x86 > arm64-v8a > armeabi-v7a > other
```

For JNI functions, the Markdown report focuses on:

- JNI entry point
- Java class and method mapping
- symbol address and size
- calls and branches parsed from objdump output
- risky imports such as `dlopen`, `dlsym`, `ptrace`, `syscall`, and `system`

Performance guards are applied:

- no whole-library objdump fallback
- max 20 JNI CFG attempts per `.so`
- skip CFG for `.so` files larger than 30 MB
- skip disassembly output larger than 2 MB
- objdump timeout is limited

## Packer Detection

Packer detection is performed before decompilation. It scans APK zip entries and DEX content using rule types adapted from ApkCheckPack:

- exact native path
- native library name
- asset or special file path
- regular expression path match
- DEX string or Java class marker

When a match is found, details are exported to:

```text
security/packer.md
```

## AI Usage

For AI-assisted review, start with:

```text
file_index.md
ai_context.md
security/packer.md
native_call_chain.md
```

Then drill into:

```text
methods/*.jsonl
native_analysis/*_functions.md
security/*.md
```

The reports intentionally avoid large separators and verbose plain text so token usage stays lower.

## Limitations

- Static analysis cannot fully resolve dynamic registration, encrypted DEX, reflection, or runtime-loaded code.
- Native CFG depends on exported JNI symbols and local objdump support.
- Packer detection is signature based and may produce false positives or miss custom protectors.
- Decompiled Java from JADX can be incomplete or inaccurate for heavily obfuscated APKs.
- The ASC engine only decompiles selected key classes, so `sources/` is not complete; use `--engine jadx` for full source.
- ASC decompiles through DAD (bundled as `ASC/dadguard/` since 0.1.1.post4), which recovers complex control flow and types less faithfully than JADX. It is good for locating code, not for line-by-line reading.
- ASC requires `pip install mutf8 axml` (with `axml` needed only for manifest decoding); without them the tool falls back to the JADX engine.

### Pathological class guard

A few classes make DAD degrade to tens of seconds. Measured: `Lme/XuanAo/BaZi/CBaZiEx;`
takes **20.3s** on its own, while the other 207 classes together take 1.7s.

The signal cannot be method count or total instructions - both misjudge:

| Class | Instructions | Branches | Decompile time |
|---|---|---|---|
| `eph1` | 28,472 | 1,959 | 27 ms (straight-line, big but cheap) |
| `CBaZiEx` | 192,319 | 19,546 | 20,311 ms (branch-dense) |

Cost is driven by **branch instruction count**. The default threshold of 8000 sits in a gap in
the measured distribution: the sample APK's next-highest class has only 1119 branches (a 17.5x
drop), and a real 81MB app peaks at 4414 - so normal classes are never misflagged.

Classes above the threshold are queued last and decompiled in a **one-shot isolated worker**;
on timeout (90s default) only that file is dropped, nothing else is affected. Branch profiling is
lazy (only classes with >= 40 methods are measured), costing ~0.8s on an 81MB APK.

Disable with `--asc-giant-branches 0`.

### Output reproducibility (known limitation)

ASC decompiled output is **not byte-for-byte reproducible** across runs. DAD's control-flow
reconstruction has internal non-determinism: the same class comes back semantically equivalent
but textually different between runs.

Measured on the APK in `apks/` (40 largest-method classes, 4 runs per arm):

| | Classes producing differing output across runs |
|---|---|
| Default | 6 / 40 (15%) |
| With `PYTHONHASHSEED=0` | 7 / 40 (18%) |

Pinning the hash seed does **not** fix this. An earlier measurement suggesting it did was a
sampling artifact - a class may happen to come out identical across a few runs and still vary
over more. The residual source is inside DAD: a class is unstable even when decompiled alone in
a fresh worker (identical length, different content), so no environment variable controls it.

Practical consequence: **do not diff ASC output across runs or treat it as a stable baseline.**
Rerun and re-read instead. If you need stable byte-identical output, use `--engine jadx`.

## Legal Notice

Use this tool only on APKs you own, have permission to analyze, or are allowed to inspect under applicable law and policy.

## References

- https://github.com/moyuwa/ApkCheckPack/
- https://github.com/bstee615/tree-climber
- https://github.com/P4nda0s/IDA-NO-MCP
