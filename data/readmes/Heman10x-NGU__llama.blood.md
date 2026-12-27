<div align="center">

# llama.blood

**LLM inference written from scratch in [Blood `0.0.22`](https://github.com/anomalyco/blood), on Apple Metal and NVIDIA CUDA**

Reads GGUF files · A CLI with no network code · An OpenAI and Anthropic API server · Up to **16 local agents** on one shared prompt, which **8 agents read together**

<p>
  <a href="https://github.com/Heman10x-NGU/llama.blood/stargazers"><img src="https://img.shields.io/github/stars/Heman10x-NGU/llama.blood?style=flat-square&color=E81728" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Blood-0.0.22-E81728?style=flat-square" alt="Blood 0.0.22">
  <img src="https://img.shields.io/badge/Apple_Silicon-Metal-111111?style=flat-square" alt="Apple Silicon Metal">
  <img src="https://img.shields.io/badge/NVIDIA-CUDA-111111?style=flat-square" alt="NVIDIA CUDA">
  <img src="https://img.shields.io/badge/CLI_binary-685_KB-E81728?style=flat-square" alt="685 KB CLI binary">
  <img src="https://img.shields.io/badge/network-zero_.Net_cap-111111?style=flat-square" alt="Zero network capability">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat-square" alt="MIT License"></a>
</p>

<p>
  <a href="https://heman10x-ngu.github.io/llama.blood/"><b>Website &amp; Benchmarks</b></a> ·
  <a href="https://heman10x-ngu.github.io/llama.blood/download.html"><b>Install</b></a> ·
  <a href="https://heman10x-ngu.github.io/llama.blood/vs-llama-cpp.html"><b>vs llama.cpp</b></a> ·
  <a href="https://heman10x-ngu.github.io/llama.blood/docs.html"><b>Docs</b></a> ·
  <a href="https://github.com/sponsors/Heman10x-NGU"><b>Sponsor</b></a>
</p>

<p>
  <b>If you like bare-metal local inference, drop a star ⭐</b><br>
  PRs welcome for <b>Windows</b>, <b>Vulkan</b>, <b>Gemma / Mistral</b>, and <b>bigger Macs (M1–M5 Pro/Max/Ultra)</b>.
</p>

</div>

---

**`llama.blood`** is an LLM inference engine written in [Blood `0.0.22`](https://github.com/anomalyco/blood), with its own Metal and CUDA kernels. It is built to run up to **16 agents that share one long prompt**: one GPU thread group handles up to 8 agents, so 1 to 8 agents read the shared KV cache (the model's memory of the prompt) **once per step**, and 9 to 16 agents read it twice.

- **Two small binaries:** on macOS, the CLI is 685 KB (`701,366` bytes) with its Metal shaders inside, and the server is 1.5 MB.
- **Unmodified GGUF files** from Hugging Face: Llama 3.2, Llama 3.1, and Qwen3, with `Q4_0`, `Q4_1`, `Q4_K`, `Q6_K`, `Q8_0`, `F16`, and `BF16` weights.
- **A CLI with no network code:** `src/package.blood` leaves out the `.Net` capability, so the Blood compiler rejects network calls in the CLI's Blood code. It does declare `.Process`, for Ctrl-C handling, and the native GPU bridges (Objective-C and C) are outside Blood's capability checker. So `tests/check_seal.sh` also scans the compiled binary: 0 network symbols in `blood_cpp`, and 6 in `llama-blood-server`, which needs them.
- **Checked against references:** every kernel is compared with NumPy, and greedy tokens with `llama-server b13707`. See [Verification](#verification).

## Quick start

You need [Blood `0.0.22`](https://github.com/anomalyco/blood) and either a Mac with Apple Silicon and macOS 15 or later, or x86-64 Linux with an NVIDIA GPU and `nvcc`.

```sh
git clone https://github.com/Heman10x-NGU/llama.blood && cd llama.blood
mkdir -p models && curl -L -o models/l32-3b-q4_0.gguf \
  https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_0.gguf

bash tools/build_cuda.sh   # Linux only: compiles the CUDA kernels
blood pkg fetch            # once per clone: fetches the locked dependencies
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
```

**1. Chat in the terminal**

```sh
./blood_cpp generate models/l32-3b-q4_0.gguf --chat --prompt "Name three rivers." -n 200
```

**2. Serve the OpenAI and Anthropic APIs on `127.0.0.1:8080`**

```sh
./llama-blood-server models/l32-3b-q4_0.gguf
```

**3. Keep prompts on the SSD, so that a restart does not read them again**

```sh
./llama-blood-server models/l32-3b-q4_0.gguf --kv-cache-dir ~/.cache/llama-blood-kv
```

With the cache, a 3,106-token prompt reaches its first token in **0.42 s instead of 9.06 s, 21.6 times faster** (Llama 3.2 3B `Q4_K_M`, M4 MacBook Air, after a server restart, with the files still in the memory cache of macOS).

### Use it from your tools

<details open>
<summary><b>OpenAI SDK</b></summary>

```python
from openai import OpenAI

client = OpenAI(base_url="http://127.0.0.1:8080/v1", api_key="local")
for chunk in client.chat.completions.create(
    model="local", stream=True, messages=[{"role": "user", "content": "Name three rivers."}]
):
    print(chunk.choices[0].delta.content or "", end="", flush=True)
```

</details>

<details>
<summary><b>Anthropic SDK</b></summary>

```python
from anthropic import Anthropic

client = Anthropic(base_url="http://127.0.0.1:8080", api_key="local")
reply = client.messages.create(
    model="local", max_tokens=256, messages=[{"role": "user", "content": "Name three rivers."}]
)
print(reply.content[0].text)
```

</details>

<details>
<summary><b>Claude Code</b></summary>

Claude Code sends a system prompt of about 12,000 tokens, more than the default `--ctx 8192`, so raise the limits. The first reply takes about a minute on an M4 MacBook Air.

```sh
bash tests/fetch_models_v2.sh   # Qwen3 and Llama 3.1 8B, about 8.5 GB
./llama-blood-server models/qwen3-4b-q4_k_m.gguf --ctx 40960 --tail 4096 --agents 1 --no-think

# In a second terminal
ANTHROPIC_BASE_URL=http://127.0.0.1:8080 ANTHROPIC_API_KEY=local claude --model local
```

We checked that Claude Code connects and answers. A 4B model is far weaker at coding than the models Claude Code is made for.

</details>

---

## Why shared-prefix decode matters

When several agents share a long prompt, most engines keep one copy of its KV cache in memory. Many still **read** that copy once per agent on every step, and those reads take most of the time.

In `llama.blood`, one GPU thread group handles the query rows of up to 8 agents together. So 1 to 8 agents read the shared cache once per step, and 9 to 16 agents read it twice. For 16 agents, that is 2 reads in place of 16, or 8 times fewer. Qwen3 32B has more query heads for each KV head, so each group of 8 reads it twice there. Each agent's private reply sits in a small cache of its own. The quantized weights are also decoded once per step and used for every row. The kernels are in `src/kernels/` (Metal) and `src/kernels/cuda/` (CUDA tensor cores).

On CUDA, an agent gets the same bits from every attention and matrix kernel whether it runs alone or among 16, except for `Q4_0` and `Q4_1` weights with 2 to 8 agents, whose sums are added in another order.

---

## Benchmarks

The tables come from the files in `bench/results/`, which also hold the exact commands, every round, and the spread. The one exception is marked. We compare with `llama.cpp b13707` and vLLM 0.36.0.

- **HTTP** rows: `bench/http_bench.py` sends the same streaming chat requests to each server: greedy, 128 new tokens, one system prompt for all agents, and a private question for each. The rate counts all tokens from the first request to the last token, so it includes reading the questions. Every number is a median over the rounds, which use new questions.
- **Best setting** means that we ran `llama.cpp` with several flag sets and show the one with the most tokens per second in each row.
- **Engine only** rows have no HTTP: `blood_cpp agents` against `llama-batched-bench -pps`, both with a shared prefix of 3,072 tokens. `llama-batched-bench` feeds random tokens.

**What the numbers say**

- With 16 requests that share a long prompt, `llama.blood` serves more tokens per second than `llama-server` on every model and machine here. With 8, it does so in every row except Qwen3 32B.
- For one user at a time, `llama-server` is faster in every HTTP row.
- On Qwen3 32B, the `llama.cpp` engine is about 1.4 to 1.6 times faster than ours. Large models are our weakest point today.
- On NVIDIA, vLLM is faster than both on Llama 3.1 8B with 8 and 16 requests.

### NVIDIA H100

`NVIDIA H100 80GB HBM3`, driver `620.70.10`, commit `2f75e98`, 5 rounds, system prompt of about 3,072 tokens, raw data in `bench/results/modal-H100.json`. `llama-server` ran with `-ngl 99 -np 16 -c 65536 --jinja` and `-fa on` or `-fa off`.

| Model | Agents | `llama.blood` | `llama.cpp`, best setting | Ratio | First token, `llama.blood` | First token, `llama.cpp` |
|---|---:|---:|---:|---:|---:|---:|
| Llama 3.2 3B `Q4_K_M` | 1 | 322.2 tok/s | 358.4 tok/s | 0.90× | 26 ms | 16 ms |
| Llama 3.2 3B `Q4_K_M` | 8 | 1,531 tok/s | 648.1 tok/s | **2.36×** | 232 ms | 718 ms |
| Llama 3.2 3B `Q4_K_M` | 16 | 2,533 tok/s | 646.3 tok/s | **3.92×** | 275 ms | 1,583 ms |
| Llama 3.1 8B `Q4_K_M` | 1 | 188.0 tok/s | 232.6 tok/s | 0.81× | 47 ms | 23 ms |
| Llama 3.1 8B `Q4_K_M` | 8 | 921.4 tok/s | 557.0 tok/s | **1.65×** | 389 ms | 843 ms |
| Llama 3.1 8B `Q4_K_M` | 16 | 1,506 tok/s | 586.9 tok/s | **2.57×** | 472 ms | 1,829 ms |
| Qwen3 32B `Q4_K_M` | 1 | 46.3 tok/s | 68.3 tok/s | 0.68× | 168 ms | 62 ms |
| Qwen3 32B `Q4_K_M` | 8 | 208.9 tok/s | 239.8 tok/s | 0.87× | 1,790 ms | 1,848 ms |
| Qwen3 32B `Q4_K_M` | 16 | 341.1 tok/s | 91.4 tok/s | **3.73×** | 2,189 ms | 19,008 ms |

Read the Qwen3 32B row with 16 agents with care. `llama-server` took 18 to 27 seconds to its first token in every round, which suggests that it read the shared prompt again for most requests. We did not find out why, and other flags may avoid it. The engine-only rows are the fair comparison of the two engines on that model.

Engine only:

| Model | Agents | `blood_cpp agents` | `llama-batched-bench`, best setting | Ratio |
|---|---:|---:|---:|---:|
| Llama 3.2 3B `Q4_K_M` | 1 | 351.2 tok/s | 369.5 tok/s | 0.95× |
| Llama 3.2 3B `Q4_K_M` | 8 | 2,491 tok/s | 2,184 tok/s | **1.14×** |
| Llama 3.2 3B `Q4_K_M` | 16 | 4,226 tok/s | 3,221 tok/s | **1.31×** |
| Llama 3.1 8B `Q4_K_M` | 1 | 208.1 tok/s | 240.6 tok/s | 0.86× |
| Llama 3.1 8B `Q4_K_M` | 8 | 1,472 tok/s | 1,583 tok/s | 0.93× |
| Llama 3.1 8B `Q4_K_M` | 16 | 2,426 tok/s | 2,391 tok/s | **1.01×** |
| Qwen3 32B `Q4_K_M` | 1 | 49.7 tok/s | 70.7 tok/s | 0.70× |
| Qwen3 32B `Q4_K_M` | 8 | 329.7 tok/s | 533.4 tok/s | 0.62× |
| Qwen3 32B `Q4_K_M` | 16 | 546.7 tok/s | 843.0 tok/s | 0.65× |

### NVIDIA L4

24 GB, 72 W, 5 rounds, raw data in `bench/results/modal-L4.json`. `llama-server` ran with the same flags, and for the 3B `Q4_K_M` also with `-kvu`. These rows were measured shortly before the last two changes to the CUDA kernels. A repeat of the engine-only run on the final kernels, for the 3B and 8B `Q4_K_M`, differed by -4% to +5%.

| Model | Agents | `llama.blood` | `llama.cpp`, best setting | Ratio | First token, `llama.blood` | First token, `llama.cpp` |
|---|---:|---:|---:|---:|---:|---:|
| Llama 3.2 3B `Q4_K_M` | 1 | 82.0 tok/s | 87.9 tok/s | 0.93× | 53 ms | 31 ms |
| Llama 3.2 3B `Q4_K_M` | 8 | 365.7 tok/s | 227.2 tok/s | **1.61×** | 967 ms | 957 ms |
| Llama 3.2 3B `Q4_K_M` | 16 | 624.1 tok/s | 254.5 tok/s | **2.45×** | 1,130 ms | 2,102 ms |
| Llama 3.2 3B `Q4_0` | 1 | 82.7 tok/s | 93.8 tok/s | 0.88× | 51 ms | 28 ms |
| Llama 3.2 3B `Q4_0` | 8 | 358.7 tok/s | 235.3 tok/s | **1.52×** | 986 ms | 958 ms |
| Llama 3.2 3B `Q4_0` | 16 | 619.8 tok/s | 256.1 tok/s | **2.42×** | 1,125 ms | 2,084 ms |
| Llama 3.1 8B `Q4_K_M` | 1 | 39.3 tok/s | 45.1 tok/s | 0.87× | 110 ms | 48 ms |
| Llama 3.1 8B `Q4_K_M` | 8 | 167.9 tok/s | 160.2 tok/s | **1.05×** | 2,139 ms | 1,218 ms |
| Llama 3.1 8B `Q4_K_M` | 16 | 285.9 tok/s | 195.7 tok/s | **1.46×** | 2,501 ms | 2,560 ms |
| Qwen3 4B `Q4_K_M` | 1 | 64.1 tok/s | 68.0 tok/s | 0.94× | 69 ms | 39 ms |
| Qwen3 4B `Q4_K_M` | 8 | 282.8 tok/s | 175.0 tok/s | **1.62×** | 1,296 ms | 1,309 ms |
| Qwen3 4B `Q4_K_M` | 16 | 474.0 tok/s | 195.5 tok/s | **2.42×** | 1,543 ms | 2,757 ms |

Engine only:

| Model | Agents | `blood_cpp agents` | `llama-batched-bench`, best setting | Ratio |
|---|---:|---:|---:|---:|
| Llama 3.2 3B `Q4_K_M` | 1 | 85.8 tok/s | 93.1 tok/s | 0.92× |
| Llama 3.2 3B `Q4_K_M` | 8 | 572.9 tok/s | 579.5 tok/s | 0.99× |
| Llama 3.2 3B `Q4_K_M` | 16 | 964.4 tok/s | 945.2 tok/s | **1.02×** |
| Llama 3.2 3B `Q4_0` | 1 | 86.5 tok/s | 96.5 tok/s | 0.90× |
| Llama 3.2 3B `Q4_0` | 8 | 564.7 tok/s | 569.7 tok/s | 0.99× |
| Llama 3.2 3B `Q4_0` | 16 | 954.8 tok/s | 928.6 tok/s | **1.03×** |
| Llama 3.1 8B `Q4_K_M` | 1 | 40.8 tok/s | 47.1 tok/s | 0.87× |
| Llama 3.1 8B `Q4_K_M` | 8 | 256.6 tok/s | 309.2 tok/s | 0.83× |
| Llama 3.1 8B `Q4_K_M` | 16 | 452.4 tok/s | 498.8 tok/s | 0.91× |
| Qwen3 4B `Q4_K_M` | 1 | 67.4 tok/s | 72.3 tok/s | 0.93× |
| Qwen3 4B `Q4_K_M` | 8 | 455.3 tok/s | 457.0 tok/s | 1.00× |
| Qwen3 4B `Q4_K_M` | 16 | 766.6 tok/s | 713.6 tok/s | **1.07×** |

### vLLM on Llama 3.1 8B

vLLM 0.36.0 did not load our `Q4_K_M` file, so it runs **other weights**: AWQ INT4 (`hugging-quants/Meta-Llama-3.1-8B-Instruct-AWQ-INT4`), and unquantized BF16, which reads about three times as many bytes for each token. The comparison is about speed on the same requests, and says nothing about the quality of the answers. vLLM ran with `--max-model-len 4096 --max-num-seqs 16 --enable-prefix-caching --gpu-memory-utilization 0.9`.

H100:

| Agents | `llama.blood` `Q4_K_M` | vLLM AWQ INT4 (other weights) | vLLM BF16 (unquantized) |
|---:|---:|---:|---:|
| 1 | 188.0 tok/s, first token 47 ms | 234.7 tok/s, first token 23 ms | 152.6 tok/s, first token 23 ms |
| 8 | 921.4 tok/s, first token 389 ms | 1,637 tok/s, first token 55 ms | 1,096 tok/s, first token 55 ms |
| 16 | 1,506 tok/s, first token 472 ms | 2,844 tok/s, first token 77 ms | 1,975 tok/s, first token 79 ms |

L4:

| Agents | `llama.blood` `Q4_K_M` | vLLM AWQ INT4 (other weights) |
|---:|---:|---:|
| 1 | 39.3 tok/s, first token 110 ms | 46.7 tok/s, first token 62 ms |
| 8 | 167.9 tok/s, first token 2,139 ms | 295.7 tok/s, first token 293 ms |
| 16 | 285.9 tok/s, first token 2,501 ms | 470.8 tok/s, first token 425 ms |

### MacBook Air M4, HTTP server

16 GB, no fan, 3 rounds, system prompt of about 2,048 tokens so that 16 slots of `llama-server` fit in memory, raw data in `bench/results/mac-m4-server.json`. A Mac without a fan slows down as it gets hot, so `llama.blood` ran first and again last, after every `llama.cpp` run. The first tokens are from the first run.

| Model | Agents | `llama.blood`, run first | `llama.blood`, run last | `llama.cpp`, best setting | First token, `llama.blood` | First token, `llama.cpp` |
|---|---:|---:|---:|---:|---:|---:|
| Llama 3.2 3B `Q4_K_M` | 1 | 35.6 tok/s | 30.6 tok/s | 37.5 tok/s | 363 ms | 234 ms |
| Llama 3.2 3B `Q4_K_M` | 4 | 80.0 tok/s | 60.5 tok/s | 76.5 tok/s | 2,244 ms | 929 ms |
| Llama 3.2 3B `Q4_K_M` | 8 | 150.3 tok/s | 114.7 tok/s | 99.9 tok/s | 2,360 ms | 2,740 ms |
| Llama 3.2 3B `Q4_K_M` | 16 | 155.4 tok/s | 115.4 tok/s | 104.9 tok/s | 4,559 ms | 4,966 ms |
| Qwen3 4B `Q4_K_M` | 1 | 24.8 tok/s | 22.7 tok/s | 27.1 tok/s | 669 ms | 473 ms |
| Qwen3 4B `Q4_K_M` | 4 | 46.9 tok/s | 41.7 tok/s | 46.3 tok/s | 3,975 ms | 1,916 ms |
| Qwen3 4B `Q4_K_M` | 8 | 84.5 tok/s | 77.5 tok/s | 52.0 tok/s | 4,356 ms | 6,346 ms |
| Qwen3 4B `Q4_K_M` | 16 | 85.2 tok/s | 80.1 tok/s | 58.7 tok/s | 8,583 ms | 9,310 ms |

### Prompt cache on the SSD

| Run, Llama 3.2 3B `Q4_K_M`, M4 | Prompt | First token, no cache | First token, restored | Speedup |
|---|---:|---:|---:|---:|
| `tests/check_kvstore.py`, cool Mac ([PR #14](https://github.com/Heman10x-NGU/llama.blood/pull/14), not in `bench/results/`) | 3,106 tokens | 9.06 s | 0.42 s | **21.6×** |
| End of the benchmark above, hot Mac | 3,175 tokens | 12.0 s | 0.64 s | **18.7×** |

Each restored run starts a new server process. The files are still in the memory cache of macOS, so a first read after a reboot takes longer.

### Earlier: the CLI on the M4 (v0.1)

`blood_cpp agents` against `llama-batched-bench` on Llama 3.2 3B `Q4_0`, from `bench/results/m4_3b_full.json` (`bench/run_bench.py`, `-ngl 99 -fa on -kvu -pps`). `LLAMA_KV_ROWS_DISABLE=1` turns off row batching in `llama.cpp`. The file keeps one round, because the Mac was too hot in the others.

| Workload | `llama.blood` | `llama.cpp` default | `LLAMA_KV_ROWS_DISABLE=1` | Against the faster one |
|---|---:|---:|---:|---:|
| 16 agents, 3,072 shared | 304.8 tok/s | 112.1 tok/s | 175.0 tok/s | **1.74×** |
| 8 agents, 4,096 shared | 236.7 tok/s | 91.5 tok/s | 150.9 tok/s | **1.57×** |
| 8 agents, 3,072 shared | 259.9 tok/s | 109.9 tok/s | 159.1 tok/s | **1.63×** |
| 8 agents, 1,024 shared | 281.1 tok/s | 189.3 tok/s | 177.7 tok/s | **1.48×** |
| 1 user, short prompt | 42.2 tok/s | 40.8 tok/s | 40.0 tok/s | **1.04×** |
| Start to first token, warm | 254 ms | 1,429 ms | 1,364 ms | **5.4×** |

`llama.cpp` reads a 3,072-token prompt faster on the M4: 336.4 tok/s against 276.6 tok/s. We did not measure energy. In the last row, `llama-completion` ran with its default warmup, because the benchmark does not pass `--no-warmup`.

---

## Verification

| Check | Metal (M4) | CUDA |
|---|---|---|
| Kernels against NumPy, error limit 1e-3 | 269 of 269, and 136 of 136 on real weights | 269 of 269, and 144 of 144 attention shapes, on L4 and H100 |
| Greedy tokens against `llama-server`, 20 prompts of 64 tokens | Llama 3.2 1B and 3B, Llama 3.1 8B, Qwen3 0.6B and 4B: at most 1 tie each | Llama 3.2 1B and 3B, Llama 3.1 8B, Qwen3 4B: at most 2 ties each |
| 8 and 16 agents against the same agents alone | Llama 3.2 3B, Qwen3 4B | Llama 3.2 3B, Qwen3 4B, Qwen3 32B |
| Tokenizer against `llama-tokenize` | 537 of 537 texts | Same code |
| CUDA tokens against Metal tokens, 20 prompts | | Llama 3.2 1B: 20 equal. Llama 3.1 8B: 19 equal, 1 tie |
| Memory errors (`compute-sanitizer`) | | 0 in 71 kernel cases, and 0 with 1, 8, and 16 agents |
| Same bits alone as in a group | | All 8 attention shapes, and all 7 weight formats, except 2 to 8 agents with `Q4_0` and `Q4_1` |

On CUDA, the tensor cores take 16-bit inputs, so 50 of the 136 cases on real weights miss that absolute limit, by up to 0.008. The other 86 pass.

Greedy tokens on CUDA are compared with `llama-server` on the same weights stored as F32 or F16, because the CUDA kernels of `llama.cpp` round the input of each quantized product to 8 bits. A tie means that the two best tokens are within 0.03 in log-probability, and at most 2 of 20 prompts may pass that way.

---

## Build, test, and more commands

On a Mac, add Blood to your path with `export PATH="$HOME/.blood/bin:$PATH"`. On Linux, run `bash tools/build_cuda.sh` before each build that follows a kernel change. `bench/modal_cuda.py` has the full list of Linux packages.

```sh
# More models. `blood test` needs this 1B file and the 3B file from the quick start.
curl -L -o models/l32-1b-q4_0.gguf \
  https://huggingface.co/bartowski/Llama-3.2-1B-Instruct-GGUF/resolve/main/Llama-3.2-1B-Instruct-Q4_0.gguf
# Qwen3 0.6B, Qwen3 4B, and Llama 3.1 8B (about 8.5 GB, checksums verified)
bash tests/fetch_models_v2.sh

# Type-check, unit tests, and checks of the built binaries
blood pkg fetch   # once per clone, before the first check or build
blood check
blood test src
blood test server
./blood_cpp selfcheck
bash tests/check_cli.sh
```

### Usage

```sh
# Inspect a GGUF model
./blood_cpp info models/l32-3b-q4_0.gguf

# Tokenize a UTF-8 file (matches llama-tokenize --no-escape)
./blood_cpp tokenize models/l32-3b-q4_0.gguf prompt.txt

# Single-user greedy generation (text streams as it is generated)
./blood_cpp generate models/l32-3b-q4_0.gguf --file prompt.txt -n 64

# Chat: the model's chat template, llama.cpp's default sampling, stops at the end of the turn
./blood_cpp generate models/l32-3b-q4_0.gguf --chat --system "Be brief." --prompt "Name three rivers." -n 200

# Qwen3 thinks before it answers. --no-think turns that off.
./blood_cpp generate models/qwen3-4b-q4_k_m.gguf --chat --no-think --prompt "Name three rivers." -n 200

# Sampling flags (any of them turns sampling on; --chat uses the llama.cpp defaults shown here)
#   --temp 0.8 --top-k 40 --top-p 0.95 --min-p 0.05 --repeat-penalty 1.0 --repeat-last-n 64 --seed 42
# --temp 0 is greedy. Without --seed the seed comes from the clock and is printed to stderr.
# --top-k 0 keeps the whole vocabulary and costs about 13 ms per token.
# --chat-template llama3|chatml|gemma overrides the template detected from the GGUF file.
./blood_cpp generate models/l32-3b-q4_0.gguf --prompt "Once upon a time" -n 100 --temp 0.9 --seed 42

# 8 (or up to 16) concurrent agents sharing one prompt (live ANSI terminal demo)
./blood_cpp agents models/l32-3b-q4_0.gguf \
  --prefix tests/prompts/shared_3072.txt \
  --suffixes tests/prompts/suffixes.json \
  -n 64 --demo
# The sampling flags work here too; agent i uses seed + i.

# Run the full verification suite (M1 through M6)
bash tests/verify.sh m6

# v2 checks: the frozen m5 stage, the zero-network seal, then sampling, chat, parity, and CLI checks
bash tests/verify_v2.sh pr1
# Weight formats (pr2), then Qwen3 and Llama 3.1 8B (pr3a, downloads about 8.5 GB on the first run)
bash tests/verify_v2.sh pr2
bash tests/verify_v2.sh pr3a
# The HTTP server (pr4a)
bash tests/verify_v2.sh pr4a

# Benchmarks on a Mac (on AC power, unlocked, apps closed): the CLI, then the HTTP server
bash tests/py.sh bench/run_bench.py --rounds 5 --rest 15
bash tests/py.sh bench/http_bench.py --out results.json models/l32-3b-q4_k_m.gguf

# Checks and benchmarks on NVIDIA GPUs, on Modal (billed to your account, one GPU at a time)
modal run bench/modal_cuda.py::gpu
modal run bench/modal_bench.py::h100
```

### HTTP server

`llama-blood-server` is a second binary with the OpenAI and Anthropic chat APIs. `blood_cpp` has no network code.

```sh
curl http://127.0.0.1:8080/v1/chat/completions -H 'Content-Type: application/json' \
  -d '{"messages": [{"role": "user", "content": "Name three rivers."}], "stream": true}'
```

Any API key works. [Use it from your tools](#use-it-from-your-tools) has the settings for the official packages and Claude Code.

| Route | What it does |
|---|---|
| `POST /v1/chat/completions` | OpenAI chat, streaming or whole, with tools |
| `POST /v1/messages` | Anthropic messages, streaming or whole, with tools |
| `POST /v1/messages/count_tokens` | Prompt size in tokens |
| `GET /v1/models`, `GET /health` | The loaded model, and the number of running and waiting requests |

Flags: `--ctx 8192` (longest prompt), `--tail 1024` (private tokens per request), `--agents 16` (requests that run at once), `--chat-template`, `--no-think`, `--allow-origin URL`, and `--kv-cache-dir DIR` with `--kv-cache-size GB` (below).

**How requests share the GPU.** Requests that arrive within 5 ms of each other and start with the same tokens run together, and read the shared part together, up to 8 requests per read. A later request joins them when it starts with the same shared part and has at most 256 tokens after it. Every other request waits for the running group to end. Two cases to know:

- A request that starts alone shares nearly its whole prompt with nobody, so a request with a different question waits for it, even when both have the same system prompt.
- Agents with long private histories take turns.

**Limits**

- The prompt tokens after the shared part and the reply together fit in `--tail`, so a reply has at most 1,024 tokens by default. Longer ones end with `length` or `max_tokens`. A larger `--tail` takes more memory for each agent.
- `tool_choice` `"none"` works. Any other value acts as `"auto"`.
- Text only. A request with an image gets a 400 error.
- A GPU error after the reply has begun arrives as an error in the body, with status 200.
- `/health` can wait for one prefill chunk while a long prompt is read.

**Safety.** The server listens on `127.0.0.1` only and has no option to change that. It refuses a foreign `Host` header, any browser `Origin` that `--allow-origin` does not name, a POST that is not `application/json`, and bodies over 16 MiB. It never logs prompts.

**Prompt cache on the SSD.** With `--kv-cache-dir DIR`, the server writes the K and V of each full 256-token block of a prompt to `DIR`, and reads them back when a later prompt, also after a restart, starts with the same tokens. See [the measurements](#prompt-cache-on-the-ssd). `--kv-cache-size 20` caps `DIR` at 20 GB, and the least recently used files go first. A save never leaves less than 10 GB of disk free.

- Each file is tied to the exact bytes of the model file (a BLAKE3 hash of the whole file, made at startup) and to every token before it. A file that is cut short, changed, renamed, or made by another model or version is deleted and its tokens are read again.
- Cached values can reveal the prompts. The server makes `DIR` and its subdirectories with mode `0700` and each file with mode `0600`, and warns when an existing `DIR` is open to other users. Delete `DIR` to forget every cached prompt.

---

## v1 scope and contributing

v1 runs on **Apple Silicon (Metal)** and **x86-64 Linux with an NVIDIA GPU (CUDA)**. The CUDA build targets the A100, L4, and H100 generations, and we tested it on the L4 and H100. Checked models are Llama 3.2 (`1B`, `3B`), Llama 3.1 (`8B`), and Qwen3 (`0.6B` and `4B`, and `32B` on CUDA). It has an FP16 KV cache, greedy or sampled decoding, Llama 3 and Qwen3 chat templates, and up to 16 agents on one prefix.

The code base is small, so it is easy to fork and extend. We welcome PRs for:

- More models, such as Gemma and Mistral.
- Windows, Vulkan, and CPU backends.
- Faster prompt reading, and an 8-bit KV cache.
- Benchmark reports from bigger Macs (`bench/run_bench.py`).

## Support

If `llama.blood` is useful to you, you can [sponsor development on GitHub](https://github.com/sponsors/Heman10x-NGU). Sponsorships go toward rented H100 and L4 GPU hours for benchmarks, new Metal and CUDA kernels, and ongoing maintenance.

## License

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md).
