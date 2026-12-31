# RapidTT

[日本語](README.ja.md)

LLM inference runtime, host compute library, and Tenstorrent Blackhole P150A device kernels rewritten in **Rust, C11, and assembly** (x86-64 AVX2/FMA/F16C + bare-metal RISC-V RV32IM/Tensix), based on [Drednauts-Engineering/RapidTT](https://github.com/Drednauts-Engineering/RapidTT). Builds and tests with zero Python and zero C++.

## Layout

| Directory | Language | What it contains |
|---|---|---|
| `asm/` | x86-64 GAS (AVX2, FMA, F16C) | 11 `.hidden` host hot-path kernels (head rotation, expert combine/residual, top-6, 4x4 Sinkhorn, draft dot, FP16/BF16 conversion, TB1920 packet unpacking). |
| `csrc/` | C11 + OpenMP | Complete host compute library (`librapidtt_c.so` / `librapidtt_c_static.a`, 54 `rapid_*` exports, 16-byte TLS): sampling, Engram cache, `io_uring`/pread n-gram I/O, LDLQ/tile quantization, vision patch packing, attention scheduling, trace placement, and the pure C11 parity suite (`csrc/tests/parity_test.c`, 24 test groups). |
| `device/` | Freestanding C11 + RV32IM/Tensix ASM | TT-Metal-free Blackhole P150A HAL (`device/hal/`: Tensix instruction emitters, NOC, circular buffers, FPU/SFPU, DRAM, fabric, ring, `bh_crt0.S`, `bh_l1.ld`) and 27 device kernel units (`device/kernels/nn_*.c`, `v41_*.c`) cross-compiled to `elf32-littleriscv`. |
| `rust/` | Rust workspace (6 crates) | `rapidtt-sys` (FFI + CMake build), `rapidtt-core` (ops, NumPy-compatible PCG64 sampler, batch scheduler, paged/radix KV, prefix cache, host pool, think guard), `rapidtt-formats` (BPE/Tekken/Tiktoken tokenizer, vision preprocessor, DeepSeek V4.1 / Glimmer 1.5 / Mistral 5 / Qwen4 parsers), `rapidtt-hw` (machine/model/room specs, `/dev/tenstorrent` DMA, multi-host transport, RV32 ELF loader, L1 launch ABI, 5-model dispatch graphs), `rapidtt-server` (OpenAI + Anthropic HTTP/SSE), and `rapidtt-cli`. |

## Requirements

- Linux on x86-64 with AVX2, FMA, and F16C (`x86-64-v3`)
- GCC (C11, OpenMP) and CMake 3.22+ for host `csrc/` + `asm/`
- Clang + LLD (`clang`, `lld`, `llvm-ar`) for bare-metal `riscv32-unknown-none-elf` `device/` builds
- Rust (`cargo`) for `rust/`

## Build and Test

Host C11 + x86-64 ASM library and C11 test suite:

```sh
cmake -S . -B build/host -DCMAKE_BUILD_TYPE=Release
cmake --build build/host -j"$(nproc)"
ctest --test-dir build/host --output-on-failure
```

Blackhole P150A bare-metal RISC-V C11 + Tensix ASM HAL and device kernels:

```sh
make -C device check
make -C device -j"$(nproc)"
make -C device link-check
```

Rust workspace (`rapidtt-sys` builds and links `csrc/` and `asm/` automatically):

```sh
cargo test --manifest-path rust/Cargo.toml --workspace
```

## CLI

`bin/rapidtt` builds `rust/target/release/rapidtt` on first run and executes it.

```sh
# Precision levels that fit the current host (estimates 32 GiB/card when no cards are present)
bin/rapidtt levels qwen4-35b-a3b

# Validate Blackhole P150A dispatch graph, GDDR/RAM/L1 budget, and kernel ring placement
bin/rapidtt plan deepseek-v4.1-flash --cards 4

# Host C11 + ASM kernel checks and timing
bin/rapidtt bench --iters 20

# OpenAI / Anthropic HTTP+SSE server (CPU mock engine; optional --thinking-budget / --loop-guard)
bin/rapidtt serve qwen4-35b-a3b --host 127.0.0.1 --port 8001
```

Supported models: `deepseek-v4.1-flash`, `muse-glimmer-1.5`, `qwen4-35b-a3b`, `mistral-5-nano`, `mistral-5-flash`.

HTTP endpoints: `GET /health`, `GET /v1/models`, `POST /v1/chat/completions`, `POST /v1/messages`.

## Current Status and Limits

- **Not tested on physical Blackhole P150A hardware:** all `device/` kernels cross-compile cleanly to `elf32-littleriscv` and link with `bh_crt0.S` + `bh_l1.ld` (and the HAL compute sequences were checked in an RV32IM simulator), but neither the device kernels nor `/dev/tenstorrent/*` KMD submission have been run on silicon.
- **Server backend:** `bin/rapidtt serve` currently runs the CPU mock engine.
- **Unimplemented endpoint:** `/v1/messages/count_tokens` returns an Anthropic-formatted 404.

## License

[Apache License 2.0](LICENSE). Copyright 2026 Drednauts ([NOTICE](NOTICE)). Third-party notices are in [THIRD_PARTY.md](THIRD_PARTY.md). No model weights are included.
