# llm.rattle

A small Llama inference engine written in [Rattle](https://github.com/anthropics/rattle), Anthropic's Rust-like language whose compiler checks proofs. It is about 1,200 lines, has no `unsafe`, and runs the models of [llama2.c](https://github.com/karpathy/llama2.c) as floats or as INT8.

The whole executable is proved memory safe, and the AVX-512 machine code of its INT8 dot product is proved to compute the exact sum.

This is an experiment and not for production. It is not a project of Anthropic's, and Rattle itself is a research preview with known holes.

```console
$ bazel-bin/llm stories15M.bin -z tokenizer.bin -i "Once upon a time" -t 0 -n 60 -j 4 --q8
```

## What is proved

`bazel build //:llm` fails unless all of this checks, with no axioms:

- **Memory safety of the program.** No run of the executable has undefined behavior, for any model file, prompt or thread schedule. That includes the thread pool, the file parser and the machine code below.
- **The INT8 dot product.** [Its machine code](dot/src/lib.rt) uses `vpdpbusd` on 64 bytes at a time. For rows of up to 65,536 numbers it returns exactly [the sum of the products](dot/specs/Lib.antt) over the integers, without overflow. The proof is in [`dot/proofs`](dot/proofs).

These rest on [what Rattle trusts](https://github.com/anthropics/rattle/blob/main/rattle/docs/THREAT_MODEL.md), such as its proof checker and its models of x86 and Linux.

**The rest is tested and not proved.** That covers the transformer, the tokenizer, the sampler, the float kernels and the rounding to INT8. The program may also panic, run out of memory or fail to end, and nothing is proved about deadlocks or speed.

As a check on the proofs, three bugs were planted in the machine code: swapped operands, a tail loop that reads one byte too many, and a weight that loses its sign. The build refused each one.

## Speed

Tokens per second on an AMD EPYC 9R14 (Zen 4, AWS m7a.8xlarge), with `-t 0`, as the best of three runs. The rustc columns are this repository's source built by rustc nightly-2026-08-15 with `-O` and `target-cpu=native`, with intrinsics for the dot product. llama2.c is built by gcc 13.3 with `-Ofast -march=native`, and with OpenMP for more than one thread.

| Model | Threads | Rattle f32 | rustc f32 | llama2.c `run` | Rattle INT8 | rustc INT8 | llama2.c `runq` |
|---|---:|---:|---:|---:|---:|---:|---:|
| stories15M | 1 | 432 | 371 | 512 | 2168 | 2092 | 490 |
| | 4 | 2338 | 2000 | 2010 | 3344 | 3337 | 1199 |
| | 8 | 2957 | 2799 | 2551 | 3766 | 3651 | 1716 |
| | 16 | 3123 | 2956 | 2584 | 3321 | 3435 | 2010 |
| stories110M | 1 | 58 | 51 | 77 | 220 | 214 | 101 |
| | 4 | 236 | 187 | 248 | 809 | 742 | 304 |
| | 8 | 280 | 265 | 330 | 1024 | 1005 | 481 |
| | 16 | 293 | 279 | 326 | 1040 | 1018 | 651 |

- Rattle's build is about as fast as rustc's. With `target-cpu=x86-64-v3`, rustc's single-threaded f32 gets 454 and 58.
- On one thread, llama2.c is faster with floats.
- The INT8 formats differ, so those columns aren't the same work. This engine has one scale for each row of weights, and `runq` has one for every 32 or 64 weights, which should lose less precision. How much quality `--q8` costs hasn't been measured.
- More than 16 threads are slower on these small models.

## Building

You need x86-64 Linux. `//:llm` needs a processor with AVX-512, including VNNI, VBMI, VBMI2 and VPOPCNTDQ, such as Zen 4 or Ice Lake. The program doesn't check for them, and the proof says nothing about other processors.

There is no official binary of Rattle's compiler, so build it first, next to this repository. This took 2 hours on 32 cores, and Rattle's README says four to six hours on 12 cores. It needs 32 GiB of memory, rustup, gcc and [Bazelisk](https://bazel.build/install/bazelisk) as `bazel`.

```sh
git clone https://github.com/anthropics/rattle
git clone https://github.com/bruce3401/llm.rattle
cd rattle && git checkout 3237c1496bb7566637d2bacf51c67d8c984d4e56
(cd antt && rustup target add x86_64-unknown-linux-musl)
(cd rattle && ./bootstrap.sh)
cd ../llm.rattle
bazel build //:llm            # proves everything, in about 2 minutes on 32 cores
bazel build //:llm.unproved   # skips the proofs, and runs on any x86-64-v3 processor
```

The compiler that gave the results here, built that way, has the SHA-256 `f33002fbf311d44a0c1d4df229dbcbed5bdb06e401a992fb12f615fdc35747e0`.

To try the engine without that, `tools/with-rustc.sh` builds the same files with a nightly rustc, also on ARM. Nothing is proved then.

## Running

```sh
wget https://huggingface.co/karpathy/tinyllamas/resolve/main/stories15M.bin
wget https://github.com/karpathy/llama2.c/raw/master/tokenizer.bin
bazel-bin/llm stories15M.bin -i "Once upon a time" -j 4
```

| Option | Meaning |
|---|---|
| `-z FILE` | The tokenizer, `tokenizer.bin` by default |
| `-i TEXT` | The prompt |
| `-n N` | How many tokens to run, including the prompt |
| `-t T`, `-p P`, `-s SEED` | The temperature (0 always takes the likeliest token), top-p and the random seed |
| `-j N` | The number of threads |
| `--q8` | Round the weights to INT8 while loading |
| `--tokens` | Print token numbers and not text |

It reads llama2.c's float checkpoints (its version 0) into memory. There is no GGUF, `mmap`, batching or GPU, and only stories15M and stories110M have been tried.

## Tests

```sh
tests/compare.sh bazel-bin/llm stories15M.bin tokenizer.bin tests/expected/stories15M -j 4
```

This compares tokens with those that llama2.c gave:

- **Greedy, floats:** the proved build gives the same tokens for all 9 prompts of up to 200 tokens, with 1, 4 and 16 threads. stories110M also agrees on all 9.
- **Sampled:** SIMD adds floats in another order than llama2.c, which can change a sampled token. Built by rustc to add in llama2.c's order (`IN_ORDER=1 tools/with-rustc.sh`, then `STRICT=1`), all 36 cases agree.
- **Damaged files:** 240 runs with corrupted or truncated models and tokenizers each ended normally or with an error message.

`tests/bench.sh` measures the speeds above, and `tests/quantize-for-runq.py` converts a model for `runq`.

## Layout

| Path | Contents |
|---|---|
| [`src/`](src) | The engine, in Rattle's Rust dialect |
| [`dot/`](dot) | The INT8 dot product, with its contract and proof |
| [`tests/`](tests) | Comparisons with llama2.c, and the benchmark |
| [`tools/`](tools) | The build with rustc |

Apache-2.0. [NOTICE](NOTICE) lists what this builds on.
