<p align="center">
  <img src="assets/vmem-hero.svg" alt="Animated overview of VMem: CPU registers, compressed RAM, GPU memory and flash storage" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/baobao1044/VMem/actions/workflows/ci.yml"><img src="https://github.com/baobao1044/VMem/actions/workflows/ci.yml/badge.svg" alt="VMem CI" /></a>
  <a href="https://github.com/baobao1044/VMem/actions/workflows/independent-validation.yml"><img src="https://github.com/baobao1044/VMem/actions/workflows/independent-validation.yml/badge.svg" alt="Comparisons with upstream libraries" /></a>
  <a href="https://github.com/baobao1044/VMem/actions/workflows/benchmark.yml"><img src="https://github.com/baobao1044/VMem/actions/workflows/benchmark.yml/badge.svg" alt="Live Cloud Benchmarks" /></a>
  <a href="https://github.com/baobao1044/VMem/releases/latest"><img src="https://img.shields.io/github/v/release/baobao1044/VMem?color=6366f1" alt="Latest release" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-PolyForm%20NC%201.0%20%2B%20Commercial-ef4444?style=flat" alt="PolyForm Noncommercial 1.0.0 and commercial license" /></a>
  <a href="PAPER.md"><img src="https://img.shields.io/badge/Paper-EN%20%2B%20VI-38bdf8?style=flat" alt="Research paper in English and Vietnamese" /></a>
  <a href="Cargo.toml"><img src="https://img.shields.io/badge/Rust-27%20crates%20%7C%20no%20crates.io%20deps-f97316?style=flat" alt="27 Rust crates with no crates.io dependencies" /></a>
  <img src="https://img.shields.io/badge/OS-Windows%20%2B%20Ubuntu%20x86__64-0ea5e9?style=flat" alt="Windows and Ubuntu on x86-64" />
  <img src="https://img.shields.io/badge/GPU%20experiments-NVIDIA%20%7C%20AMD%20%7C%20Intel-10b981?style=flat" alt="GPU experiments on NVIDIA, AMD and Intel" />
</p>

# VMem — Virtual Memory

[Tiếng Việt](README_VI.md) · [Quickstart](QUICKSTART.md) · [Benchmarks](BENCHMARKS.md) · [Source map](Codebase.md) · [All documentation](docs/README.md)

VMem is a Rust research workspace for **computing on compressed data**.
HyperRAM scans columns on the CPU, HyperDIMM manages arrays inside an application,
FlashStream packs files, and HyperVRAM experiments with GPU kernels. You can
use or test these components separately.

For example, store `8000, 8003, 8005` as a base of `8000` and offsets `0, 3, 5`.
To count readings of at least `8003`, count offsets of at least `3`. The
answer is two, without writing a second, unpacked column. The trade-off is
less data to read versus more work to interpret it. Encoding also costs time.

This does **not** add physical RAM, raise a memory bus's bandwidth, or
automatically speed up arbitrary programs.

## How it works, in four animations

Each animation shows the idea behind one component. The numbers inside them
come from earlier runs on particular machines, not guarantees for your
hardware. [Benchmarks](BENCHMARKS.md) explains how each kind of number was measured.

### A. Decode in registers instead of writing a second copy

<p align="center">
  <img src="assets/dram-vs-vmem-race.svg" alt="Animation: unpacking compressed data back into DRAM versus decoding it directly in CPU or GPU registers" width="100%" />
</p>

Unpacking into a temporary array writes the data to memory and reads it
again. VMem reads the packed bytes and decodes them inside vector registers.
The figure's `GB/s` values divide **uncompressed** bytes by time on an
i5-8250U with DDR4-2400, so they can exceed what the memory bus carries.
They do not show a faster bus.

### B. Skip bytes a filter does not need, and overlap memory waits

<p align="center">
  <img src="assets/splitplane-jit-flow.svg" alt="Animation: a filter reads a small high-bits plane first and fetches low bits only near the threshold; AMAC interleaves several lookups" width="100%" />
</p>

High and low bits are stored in separate planes. For `x >= T`, the high bits
decide most rows; only rows near the threshold read their low bits. AMAC
interleaves independent lookups in one thread so their memory stalls overlap.
How much is skipped depends on the data and the threshold.

### C. Smaller GPU caches and fewer small flash writes

<p align="center">
  <img src="assets/vram-ssd-endurance.svg" alt="Animation: an INT4 key/value cache holds more tokens than FP32, and FlashStream groups small writes into 2 MiB superblocks" width="100%" />
</p>

Left: storing the attention key/value cache as 4-bit groups takes about 7×
fewer bytes than FP32, so more tokens fit in the **same cache budget**. Model
weights and workspace are excluded. Right: FlashStream packs small files into
large sequential blocks. Write amplification and erase counts come from a
[NAND simulator](crates/nand-womv/src/ftl.rs), not from a drive's SMART data.

### D. Run a model larger than GPU memory

<p align="center">
  <img src="assets/frontier-llm-overcommit.svg" alt="Animation: a GGUF model split across Tesla T4 memory, locked host RAM and NVMe instead of failing with out-of-memory" width="100%" />
</p>

A [GGUF launcher](crates/vmem-gguf/src/main.rs) splits a model across T4 GPU
memory, locked host RAM for CPU-side expert layers, and NVMe reads, so a file
larger than VRAM can load on one Colab Tesla T4. Tokens per second are single
runs; they change with model, quantization, prompt and settings. See the
[recorded runs](CHANGELOG.md#v500--2026-12-13-first-official-release) and the
[T4 report](docs/VMEM_APEXAI_SM75_ARCHITECTURE.md#34-reported-qwen4-35b-a3b-results-on-tesla-t4).

## Try one CPU benchmark

From the repository root on x86-64 Windows or Ubuntu with stable Rust and a
native linker:

```sh
cargo run -p hyperram-v3 --release -j 2 -- bench-dist-c
```

No GPU, model, Python packages, administrator rights or kernel driver required.
The command generates two synthetic columns and checks five local implementations
against the same sums and counts. Look for `Verified Ground Truth` **twice** and
a successful exit. The first case should count `4517123` values at or above `100020`.

The `GB/s` column counts **uncompressed input bytes per second**, not bytes
measured on the DRAM bus. Compare `SUM ms` or `COUNT ms` at the same thread
count (`T`); lower is faster. In [five runs on one CPU](BENCHMARKS.md#example-measurement),
`VarWidthPfor` reduced the median one-thread sum time on C1 from 6.006 ms
to 2.104 ms versus unpacked integers. It did not lead every query, and these
times exclude encoding.

## Choose a starting point

| I want to… | Start here |
| --- | --- |
| Run a smaller test or try a compressed array in Python or C | [Quickstart and SDK examples](QUICKSTART.md) |
| Compare against installed DuckDB, FAISS or compression libraries | [Validation runbook](validation/README.md) · [Historical results and limitations](validation/RESULTS_REPORT.md) |
| Understand a GPU, memory-saving or SSD endurance claim | [What the measurements cover](BENCHMARKS.md#other-workloads) |
| Change an algorithm or add a benchmark | [Source map](Codebase.md) · [Guidance for coding agents](AGENTS.md) · [Contributing](CONTRIBUTING.md) |
| Read the design and earlier experiments | [Research index](docs/README.md) · [Paper (EN)](PAPER.md) · [Bài nghiên cứu (VI)](PAPER_VI.md) · [Changelog](CHANGELOG.md) |

The [Cargo workspace](Cargo.toml) uses local path dependencies. That does not
include GPU drivers, external inference runtimes, the Python comparison suite
or hardware design tools. Desktop and kernel integrations are separate from
the CPU example.

## License and citation

Copyright © 2026 Bui Gia Bao ([@baobao1044](https://github.com/baobao1044)).
[PolyForm Noncommercial 1.0.0](LICENSE) applies to eligible noncommercial use.
Commercial use requires a [paid license](LICENSE-COMMERCIAL.md).
Retain [NOTICE](NOTICE) and use [CITATION.cff](CITATION.cff) when citing VMem.
[Security policy](SECURITY.md).
