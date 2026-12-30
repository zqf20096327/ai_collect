# Hy4.1 Flash and Hy4 Flash for Gufo

A [Gufo](https://github.com/gufo-org/gufo) extension that runs Tencent's
[Hy4.1 Flash](https://huggingface.co/tencent/Hy4.1-flash) and
[Hy4 Flash](https://huggingface.co/tencent/Hy4-flash) (`hy_v4_flash`) on AMD
Strix Halo (`gfx1151`), Linux x86-64.

It serves chat, reasoning, tool calls and images, keeps a prompt cache in RAM
and on disk, decodes concurrent requests together, and drafts with DFly2 and
DFly2.1. It is experimental.

- [Install](#install)
- [Hy4.1 Flash](#hy41-flash): [models](#models), [download](#download), [serve](#serve)
- [Options](#options)
- [Hy4 Flash](#hy4-flash)
- [Build with Gufo](#build-with-gufo)

More: [benchmarks](docs/BENCHMARKS.md), [quality](docs/QUALITY.md),
[experiments](docs/EXPERIMENTS.md), [design](docs/PLAN.md) and
[changelog](CHANGELOG.md).

Maintainer: Francesco Moca ([@franzmoca](https://github.com/franzmoca)).

## Install

```sh
gufo extension install hy4flash        # the newest release in Gufo's registry
gufo extension install https://github.com/franzmoca/hy4-gufo-extension@v0.7.0 --yes
```

This builds the extension against the Gufo you run, which must offer extension
API 0.3.93 or a later 0.3 revision; Gufo v0.44.0 (0.3.122) and v0.45.0 do. A
module loads only into the exact build it was compiled for: after a Gufo or
container update, run `gufo extension update`.

In a container, mount a volume at `/home/gufo/.local/share/gufo/extensions` so
installed modules survive restarts.

## Hy4.1 Flash

### Models

| Format | Repository | In memory | Download |
| --- | --- | ---: | ---: |
| [HaloTQ](https://github.com/franzmoca/HaloTQ) 4.0bpw (needs extension 0.7.0) | [Tsuru93/Hy4.1-flash-HaloTQ-v4](https://huggingface.co/Tsuru93/Hy4.1-flash-HaloTQ-v4) | 75.4 GiB | 137 GiB, with drafter and vision |
| EXL3 4.0bpw | [Xylolabs/Hy4.1-flash-EXL3-4.0bpw](https://huggingface.co/Xylolabs/Hy4.1-flash-EXL3-4.0bpw) | 74.9 GiB | 107 GiB |
| GGUF `Q4_K_M` | [AngelSlim/Hy4.1-flash-GGUF](https://huggingface.co/AngelSlim/Hy4.1-flash-GGUF) | 90.9 GiB | 157 GiB |

[HaloTQ](https://github.com/franzmoca/HaloTQ) is a weight format made for Strix
Halo, and the fastest of the three. It is closer to the original model than
`Q4_K_M` and about level with EXL3
([quality comparison](https://github.com/franzmoca/HaloTQ/blob/main/benchmarks/hy4.1-flash.md)).
In tok/s after 4,096 tokens of context
([all results](docs/hy4.1-flash/BENCHMARKS.md)):

| Format | Prefill | Decode | With DFly2.1, prose | With DFly2.1, copying text |
| --- | ---: | ---: | ---: | ---: |
| HaloTQ 4.0bpw | 926 | 25.2 | 34.5 | 111.4 |
| EXL3 4.0bpw | 804 | 23.8 | 32.4 | 95.4 |
| `Q4_K_M` | 889 | 20.6 | 28.7 | 91.2 |

Each download includes the Engram table (31 to 59 GiB), which stays on disk and
is read while serving, so keep the model on a fast SSD.

Two optional files work with every format:

| File | Repository | For |
| --- | --- | --- |
| DFly2.1 drafter, `model-00132-of-00132.safetensors` | [tencent/Hy4.1-flash](https://huggingface.co/tencent/Hy4.1-flash) | faster replies, about 0.7 GiB in memory |
| Vision sidecar, `mmproj-Hy4.1-flash-BF16.gguf` | [Xylolabs/Hy4.1-flash-GGUF](https://huggingface.co/Xylolabs/Hy4.1-flash-GGUF) | images |

### Download

`hf` comes with `pip install -U huggingface_hub`.

**HaloTQ**, with its drafter and vision sidecar:

```sh
hf download Tsuru93/Hy4.1-flash-HaloTQ-v4 --local-dir Hy4.1-flash-HaloTQ-v4
```

Keep the folders as they are: the model in `4.0bpw/` looks for the Engram table
in `engram/` beside it. That table (59 GiB) is the second shard of AngelSlim's
`Q4_K_M`. If you already have it, add `--exclude "engram/*"` and set
`engram_gguf` in `4.0bpw/halotq.json` to the shard's path.

**EXL3** or **`Q4_K_M`**, then the drafter and the vision sidecar:

```sh
hf download Xylolabs/Hy4.1-flash-EXL3-4.0bpw --local-dir Hy4.1-flash-EXL3-4.0bpw
hf download AngelSlim/Hy4.1-flash-GGUF --include "Hy4.1-flash-Q4_K_M-*" --local-dir Hy4.1-flash-GGUF

hf download tencent/Hy4.1-flash model-00132-of-00132.safetensors --local-dir Hy4.1-flash-DFly2.1
hf download Xylolabs/Hy4.1-flash-GGUF mmproj-Hy4.1-flash-BF16.gguf --local-dir Hy4.1-flash-vision
```

Keep both `Q4_K_M` shards in one directory; the second is the Engram table.

### Serve

```sh
# HaloTQ
gufo serve llm -m Hy4.1-flash-HaloTQ-v4/4.0bpw \
  --mmproj Hy4.1-flash-HaloTQ-v4/vision/mmproj-Hy4.1-flash-BF16.gguf \
  --dfly-model Hy4.1-flash-HaloTQ-v4/drafter/Hy4.1-flash-DFly2.1.safetensors

# EXL3
gufo serve llm -m Hy4.1-flash-EXL3-4.0bpw \
  --mmproj Hy4.1-flash-vision/mmproj-Hy4.1-flash-BF16.gguf \
  --dfly-model Hy4.1-flash-DFly2.1/model-00132-of-00132.safetensors

# Q4_K_M
gufo serve llm -m Hy4.1-flash-GGUF/Hy4.1-flash-Q4_K_M-00001-of-00002.gguf \
  --mmproj Hy4.1-flash-vision/mmproj-Hy4.1-flash-BF16.gguf \
  --dfly-model Hy4.1-flash-DFly2.1/model-00132-of-00132.safetensors
```

## Options

- **Context:** 32,768 tokens per session unless `--context` says otherwise. The
  model's full 1,048,576 tokens fit on a 128 GB Strix Halo beside the drafter
  and vision.
- **Drafter:** `--dfly-model` takes the safetensors file or its directory.
  DFly2 and DFly2.1 draft up to 7 tokens and stop when their confidence head
  expects a rejection. `--dfly-draft-tokens` lowers the limit.
- **Images:** without `--mmproj`, a single `mmproj*.gguf` beside the model is
  used. An image takes (h/32)·(w/32 + 1) tokens after resizing to 4K to 4M
  pixels (`detail: low`: at most 512²), so a 2048² image takes 4,160.
- **Seeds:** with a BF16 LM head (HaloTQ and the AngelSlim GGUFs), decoding
  computes only the head rows that can win. A fixed `seed` is repeatable but
  gives another reply than the full head; `HY4_HEAD_SCREEN=0` restores that
  one, about 2 to 5% slower.
- **EXL3:** trellis widths of 2 to 8 bits load.

## Hy4 Flash

The previous model has the same architecture. Its drafters and vision sidecar
don't work with Hy4.1 Flash, nor the other way round.

| Format | Repository | In memory | Engram table |
| --- | --- | ---: | --- |
| EXL3 `sc_4.00bpw` | [turboderp/Hy4-flash-exl3](https://huggingface.co/turboderp/Hy4-flash-exl3) | 76.1 GiB | 8-bit EXL3 |

| Drafter | Repository | In memory |
| --- | --- | ---: |
| `DFly2-B6` | [AngelSlim/Hy4-flash-DFly2-B6](https://huggingface.co/AngelSlim/Hy4-flash-DFly2-B6) | 2.0 GiB |
| DFly2, `model-00148-of-00148.safetensors` | [tencent/Hy4-flash](https://huggingface.co/tencent/Hy4-flash) | 0.85 GiB |

Images need `mmproj-Hy4-flash-BF16.gguf` from
[Xylolabs/Hy4-flash-GGUF](https://huggingface.co/Xylolabs/Hy4-flash-GGUF).

```sh
gufo serve llm -m /path/to/hy4-flash-exl3-4bpw \
  --mmproj mmproj-Hy4-flash-BF16.gguf \
  --dfly-model /path/to/dfly2-b6
```

`DFly2-B6` adapts its draft length, up to 5, to recent acceptance. On EXL3 with
3 or more simultaneous users, leave it out: it was
[slower than decoding without it](docs/hy4-flash/BENCHMARKS.md#multiple-users-dfly2-b6)
in 0.6.0 and has not been measured since.

### Earlier tested builds

These GGUFs were tested with earlier releases and are still supported, but have
not been tested again since. Their speeds are from the 0.4.0 comparison, for one
user without a drafter.

| Build | In memory | Prefill `pp2048` | Decode | Notes |
| --- | ---: | ---: | ---: | --- |
| [Xylolabs `Q4_K_M`](https://huggingface.co/Xylolabs/Hy4-flash-GGUF) | 91.1 GiB | 909 tok/s | 18.7 tok/s | the first target build; FP8 Engram |
| [AngelSlim `Q4_K_M`](https://huggingface.co/AngelSlim/Hy4-flash-GGUF) | 90.8 GiB | not measured | not measured | BF16 LM head; its extra draft layer stays on disk |
| [bartowski `Q4_K_L`](https://huggingface.co/bartowski/Hy4-flash-GGUF) | 98.7 GiB | 911 tok/s | 18.8 tok/s | imatrix, `Q5_0` Engram |

[Benchmarks](docs/BENCHMARKS.md) compares them with EXL3 and the drafters, and
[quality](docs/QUALITY.md) has their perplexity. bartowski's `Q5_0` Engram table
costs 1 to 7% perplexity. To use Xylolabs' FP8 table instead, for no extra
memory:

```sh
python3 tools/engram_split.py Hy4-flash-Q4_K_M-00002-of-00002.gguf \
  Hy4-flash-Q4_K_L-00002-of-00005.gguf --shard 2 --of 5
```

## Build with Gufo

```sh
nix build                    # Gufo with this extension: ./result/bin/gufo
./result/bin/gufo diagnose --section extensions
```

Without Nix, from a Gufo checkout at the revision pinned in `flake.lock`:

```sh
cmake --preset release -DGUFO_EXTENSION_DIRS=/path/to/hy4-gufo-extension
cmake --build --preset release --parallel 4
```
