<div align="center">

# llama.blood

**LLM inference written from scratch in [Blood `0.0.28`](https://github.com/anomalyco/blood), on Apple Metal and NVIDIA CUDA**

Reads GGUF files and raw Inkling 2 Mini checkpoints · A CLI with no network code · An OpenAI and Anthropic API server · Up to **64 agents** on one shared prompt ([Inkling 2 Mini benchmarks](#inkling-2-mini-on-cuda))

<p>
  <a href="https://github.com/Heman10x-NGU/llama.blood/stargazers"><img src="https://img.shields.io/github/stars/Heman10x-NGU/llama.blood?style=flat-square&color=E81728" alt="GitHub stars"></a>
  <img src="https://img.shields.io/badge/Blood-0.0.28-E81728?style=flat-square" alt="Blood 0.0.28">
  <img src="https://img.shields.io/badge/Apple_Silicon-Metal-111111?style=flat-square" alt="Apple Silicon Metal">
  <img src="https://img.shields.io/badge/NVIDIA-CUDA_PTX-111111?style=flat-square" alt="NVIDIA CUDA PTX">
  <img src="https://img.shields.io/badge/Inkling_2_Mini-26.4B_MoE-E81728?style=flat-square" alt="Inkling 2 Mini 26.4B MoE">
  <img src="https://img.shields.io/badge/CLI_binary-1.3_MB-E81728?style=flat-square" alt="1.3 MB CLI binary">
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
  PRs welcome for <b>Vulkan</b>, <b>Gemma</b>, and <b>bigger Macs (M1–M5 Pro/Max/Ultra)</b>.
</p>

</div>

---

**`llama.blood`** is an LLM inference engine written in [Blood `0.0.28`](https://github.com/anomalyco/blood), with its own Metal and CUDA/PTX kernels (zero Python, zero PyTorch). It runs **Llama 3.2, Llama 3.1 8B, Qwen3, and Mistral Nemo 12B** from unmodified GGUFs on Apple Metal and NVIDIA CUDA (up to 16 shared-prefix agents), and **[Inkling 2 Mini](#inkling-2-mini-on-cuda) (26.4B Looped MoE, 128 experts, 163,840 context)** directly from original Hugging Face NVFP4/MXFP8 weights on NVIDIA RTX PRO 6000 Blackwell and H100 (up to **64 concurrent agents**, **`6,722 tok/s`** peak engine, **`3,640 tok/s`** over HTTP on a 32K repo, **`584 tok/s`** single-stream on H100).

- **Two small binaries:** on macOS, the CLI is 1.3 MB (`1,331,718` bytes) with its Metal shaders inside, and the server is 2.0 MB.
- **Unmodified GGUF files** from Hugging Face: Llama 3.2, Llama 3.1, Qwen3, and [Mistral Nemo](#mistral), with `Q4_0`, `Q4_1`, `Q4_K`, `Q6_K`, `Q8_0`, `F16`, and `BF16` weights.
- **A CLI with no network code:** `src/package.blood` leaves out the `.Net` capability, so the Blood compiler rejects network calls in the CLI's Blood code. It does declare `.Process`, for Ctrl-C handling, and the native GPU bridges (Objective-C and C) are outside Blood's capability checker. So `tests/check_seal.sh` also scans the compiled binary: 0 network symbols in `blood_cpp`, and 6 in `llama-blood-server`, which needs them. Those counts are for macOS and Linux. The Windows CLI has four Winsock imports, which come from Blood's runtime and cannot open a connection.
- **Checked against references:** every kernel is compared with NumPy, and greedy tokens with `llama-server b13707`. See [Verification](#verification).

## Quick start
> For WSL2, see the [GPU setup notes](#wsl2-with-an-nvidia-gpu) before running the Linux commands below.

You need [Blood `0.0.28`](https://github.com/anomalyco/blood) and either a Mac with Apple Silicon and macOS 15 or later, or x86-64 Linux or Windows with an NVIDIA GPU and `nvcc`.

```sh
git clone https://github.com/Heman10x-NGU/llama.blood && cd llama.blood
mkdir -p models && curl -L -o models/l32-3b-q4_0.gguf \
  https://huggingface.co/bartowski/Llama-3.2-3B-Instruct-GGUF/resolve/main/Llama-3.2-3B-Instruct-Q4_0.gguf

bash tools/build_cuda.sh   # Linux and Windows: compiles the CUDA kernels
blood pkg fetch            # once per clone: fetches the locked dependencies
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server
```

**Windows x64 with an NVIDIA GPU (experimental)**

1. Install Blood 0.0.28, Git for Windows, Visual Studio C++ Build Tools with Clang and the Windows SDK, and a compatible CUDA Toolkit.
2. Open Git Bash from an x64 Native Tools Command Prompt. Run `which cl.exe clang.exe lld-link.exe nvcc.exe xxd` to check that Bash can find the build tools.
3. Run the commands above with `-o blood_cpp.exe` and `-o llama-blood-server.exe`. Run `./blood_cpp.exe selfcheck` to check the NVIDIA driver and kernels.

Tested on an RTX 4090 with CUDA 13.4. Inkling 2 models do not run on Windows yet. The server can share prompts in memory. It refuses `--kv-cache-dir` on Windows because the current file permission checks cannot confirm that saved prompts are private.

The Windows CLI built with Blood 0.0.28 imports four Winsock functions: `closesocket`, `ioctlsocket`, `setsockopt` and `WSAGetLastError` (`WS2_32.dll` ordinals 3, 10, 21 and 111). A minimal Blood program that reads a local file and prints it imports the same four. The CLI has no direct imports for opening sockets, connecting, sending, or receiving.

**1. Chat in the terminal**

```sh
./blood_cpp generate models/l32-3b-q4_0.gguf --chat --prompt "Name three rivers." -n 200
```

**2. Serve the OpenAI and Anthropic APIs on `127.0.0.1:8080`**

```sh
./llama-blood-server models/l32-3b-q4_0.gguf
```

**3. Keep prompts on the SSD, so that a restart does not read them again** (macOS and Linux)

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

## Inkling 2 Mini on CUDA

`llama.blood` runs [Inkling 2 Mini](https://huggingface.co/thinkingmachines/Inkling-2-Mini) (26.4B Looped MoE, 128 experts, 24 physical layers looped into 48 visits, 163,840 context) directly from its original Hugging Face NVFP4/MXFP8 safetensors files on one **NVIDIA RTX PRO 6000 Blackwell** (`sm_120a`) or **NVIDIA H100 80GB** (`sm_90`). The runtime and adaptive `InkPace` controller are written in Blood (`src/ink_*.blood`); the **80 GPU kernel variants** are written from scratch in CUDA C++ and inline PTX (`src/kernels/cuda/inkling/`). It does not run on Metal.

```sh
BC_INK=1 BC_ARCHS=120a bash tools/build_cuda.sh   # BC_ARCHS=90 for H100
blood pkg fetch
blood build bcpp.main --release -o blood_cpp
blood build llama_blood_server.main --release -o llama-blood-server

# models/Inkling-2-Mini has the model files, and models/Inkling-2-Mini-DFlash2 the 8-bit drafter
./llama-blood-server models/Inkling-2-Mini --ctx 65536 --agents 64 --spec dflash2 --kv-cache-dir ~/.cache/llama-blood-kv
```

With `--spec dflash2`, an 8-bit draft model guesses up to 7 tokens per agent and the 26.4B model checks them in one step. `--ze-mode` chooses how guesses are accepted (using [Zero-Entropy speculative decoding](https://arxiv.org/abs/2612.25280)):

| `--ze-mode` | What it keeps | Tokens |
|---|---|---|
| `ze` (default) | Guesses that match the model's draw at that position | Token-for-token identical to plain `llama.blood` decoding, at every temperature |
| `mze` | Also guesses the model likes at least as much as its own draw | May differ when temperature > 0 |
| `sb` or `sb:NATS` | Soft-Bellman relaxation within `NATS` (0 to 2, default 0.35) | May differ when temperature > 0; CLI reports measured KL drift |

### Coding agents over HTTP (32.7K shared repository, RTX PRO 6000)

All agents share one 32.7K-token repository prompt and generate 512 tokens each (`bench/ink_http.py`). Throughput counts every token from first request to last token with the prompt warm in GPU memory. Median of 3 warm rounds:

| Server | Agents | T=0 | T=1 | First token | Peak memory |
|---|---:|---:|---:|---:|---:|
| vLLM, plain (no drafter) | 16 | 670 tok/s (best 687) | — | — | 81–83 GB (reserved pool) |
| `llama.blood` plain | 16 | **940 tok/s** (1.37× vs vLLM best) | 942 tok/s | 125 ms | 28.5 GiB |
| `llama.blood --spec dflash2` (`ze`) | 16 | **1,722 tok/s** (2.51× vs vLLM plain) | 1,633 tok/s | 121 ms | 30.5 GiB |
| `llama.blood` plain | 32 | 1,442 tok/s | 1,432 tok/s | 188 ms | 34.9 GiB |
| `llama.blood --spec dflash2` (`ze`) | 32 | **2,535 tok/s** | 2,336 tok/s | 211 ms | 37.3 GiB |
| `llama.blood` plain | 64 | 2,262 tok/s | 2,234 tok/s | 283 ms | 47.3 GiB |
| `llama.blood --spec dflash2` (`ze`) | 64 | **3,640 tok/s** | 3,341 tok/s | 318 ms | 50.9 GiB |

vLLM ran with `--max-num-seqs 16 --gpu-memory-utilization 0.85` and no drafter (it accepted 0% of DFlash-2's guesses and its own DSpark drafter did not start within 7 minutes). The apples-to-apples plain comparison is **940 vs 687 tok/s (1.37×)**. vLLM's 81–83 GB figure is its pre-allocated KV pool reservation, not minimum required VRAM.

### Engine throughput (RTX PRO 6000 & H100 80GB)

`blood_cpp jobs`, temperature 0, median of 3 runs (total tokens/s across all streams):

| Workload | Agents | RTX PRO 6000 plain | RTX PRO 6000 `ze` | H100 plain | H100 `ze` |
|---|---:|---:|---:|---:|---:|
| 4K code | 1 | 189 tok/s | 460 tok/s | 167 tok/s | **584 tok/s** (3.50×) |
| 4K code | 16 | 1,080 tok/s | 2,940 tok/s | 1,531 tok/s | 3,240 tok/s |
| 4K code | 32 | 1,693 tok/s | 4,706 tok/s | 2,457 tok/s | 4,054 tok/s |
| 4K code | 64 | 2,850 tok/s | **6,722 tok/s** (2.36×) | 3,602 tok/s | 5,544 tok/s |
| 32K repository | 1 | 164 tok/s | 260 tok/s | 155 tok/s | 334 tok/s |
| 32K repository | 16 | 1,069 tok/s | 1,776 tok/s | 1,460 tok/s | 1,904 tok/s |
| 32K repository | 32 | 1,669 tok/s | 2,909 tok/s | 2,316 tok/s | 2,696 tok/s |
| 32K repository | 64 | 2,688 tok/s | **4,247 tok/s** | 3,264 tok/s | 3,528 tok/s |
| 32K book | 16 | 1,011 tok/s | 1,341 tok/s | 1,434 tok/s | 1,562 tok/s |

- **Prefill (RTX PRO 6000):** Cold 32K prompt takes **1.85 s** (down from 7.8 s in the initial build; vs **2.82 s** on vLLM and **5.4 s** on `llama.cpp` Q4_K_XL). Cold 128K prompt takes **10.3 s**.
- **Cached first token (32K prompt, 16 agents, RTX PRO 6000):** Cold **2,182 ms** → **62 ms** from GPU memory (**35.2×** faster) and **109 ms** across a new process from `--kv-cache-dir` (**20.0×** faster; measured on an earlier build without the drafter, host OS page cache likely warm; ~240 ms estimated on a cold 7 GB/s SSD). With the drafter in the latest build, a 32K snapshot loads in 112 ms and returns first token in **169 ms**.
- **Kernel speedups (32.7K context, 16 agents × 8 rows, RTX PRO 6000):** Total round attention cut `11.5 → 5.1 ms` (**2.3×**), MoE router `ik_router` cut `1.44 → 0.18 ms` (**8×**), single-agent draft step cut `1.47 → 0.91 ms` (**1.6×**).
- `--ctx` defaults to 65,536 (up to 163,840 supported) and `--tail` to 8,192. All agents on one server share one prompt at a time.

### Inkling 2 Mini Verification & Quality

| Check | Result | Hardware |
|---|---|---|
| Exact speculation token parity (`ze` vs plain `llama.blood`) | **60 / 60 pairs** exact token-for-token match (1 to 64 agents) | RTX PRO 6000 & H100 |
| Logit parity vs vLLM | Mean KL **0.902×** vLLM's own prefill-vs-decode self-KL | RTX PRO 6000 & H100 |
| Long-context retrieval (`inkling-verify`, 4K / 32K / 64K / 128K) | **60 / 60 (100%)** — 15/15 at every length, 12/12 at every depth | RTX PRO 6000 |
| GSM8K (first 100, T=0, 16 concurrent) | **96 / 100** vs vLLM **96 / 100** (same 4 misses) | RTX PRO 6000 |
| HumanEval (all 164, T=0, 3,072-token cap) | **142 / 164 (86.6%)** vs vLLM **146 / 164 (89.0%)** (`p = 0.45`; 142/142 and 146/146 finished answers pass; every miss hit the 3,072-token limit) | RTX PRO 6000 |
| Official 20 long-text loop check | **19 / 20** vs vLLM **19 / 20** | RTX PRO 6000 |
| `compute-sanitizer` (`memcheck`, `synccheck`, `initcheck`, `racecheck`) | **0 errors, 0 hazards** across all 77/80 reachable kernels (`sm_120` unsupported by `compute-sanitizer`) | H100 80GB HBM3 |
| Zero-network CLI seal (`tests/check_seal.sh`) | **0** network symbols in `blood_cpp`, **6** in `llama-blood-server` | macOS & Linux |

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

## WSL2 with an NVIDIA GPU

Run the [quick start](#quick-start) inside WSL2 with Linux builds of Blood, Clang, LLD and the CUDA Toolkit. You also need Git, a host C++ compiler and `xxd`. Check that `nvidia-smi -L` lists your GPU and `nvcc --version` reports the Linux toolkit. If the driver utility is outside your path, try `/usr/lib/wsl/lib/nvidia-smi -L`.

If you cloned with Windows Git before the LF rules were added, pulling may leave CRLF in existing files. Run `git ls-files --eol tools/build_cuda.sh src/package.blood tests/expected/info_1b.txt`. If you see `w/crlf`, make a fresh clone in a separate directory and keep your original checkout until you have transferred any local work.

For an RTX 4090 alone, you can use `BC_ARCHS=89 bash tools/build_cuda.sh` in place of the default kernel build. After building both binaries, run `./blood_cpp selfcheck` and `bash tests/check_seal.sh`. Use Linux paths for models, such as `/mnt/c/models/model.gguf` for a file on the Windows C drive.

## Build, test, and more commands

On a Mac, add Blood to your path with `export PATH="$HOME/.blood/bin:$PATH"`. On Linux and Windows, run `bash tools/build_cuda.sh` before each build that follows a kernel change. `bench/modal_cuda.py` has the full list of Linux packages.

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
# --chat-template llama3|chatml|gemma|mistral overrides the template detected from the GGUF file.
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
# Mistral Nemo 12B (downloads 7.5 GB on the first run)
bash tests/verify_v2.sh mistral
# The HTTP server (pr4a)
bash tests/verify_v2.sh pr4a

# Benchmarks on a Mac (on AC power, unlocked, apps closed): the CLI, then the HTTP server
bash tests/py.sh bench/run_bench.py --rounds 5 --rest 15
bash tests/py.sh bench/http_bench.py --out results.json models/l32-3b-q4_k_m.gguf

# Checks and benchmarks on NVIDIA GPUs, on Modal (billed to your account, one GPU at a time)
modal run bench/modal_cuda.py::gpu
modal run bench/modal_bench.py::h100
```

### Mistral

```sh
bash tests/fetch_models_v2.sh mistral   # Mistral Nemo Instruct 2407, 12B, Q4_K_M, Apache 2.0, 7.5 GB
./blood_cpp generate models/nemo-12b-q4_k_m.gguf --chat --prompt "Name three rivers." -n 200
```

The loader goes by the file's metadata, not its name. A Mistral file runs when its architecture is `llama`, its tokenizer is Tekken (`tokenizer.ggml.pre` is `tekken`), and its weights are in a supported format. `--chat` and the server also need a template that writes `[INST]` with no space after it and has no `[SYSTEM_PROMPT]` (or pass `--chat-template mistral`). We checked only Mistral Nemo, on Metal (20/20 greedy parity on M1 Max) and CUDA (RTX 4090, 16/20 greedy parity against `llama-server` on the same quantized file because `llama.cpp`'s CUDA kernels round quantized products; 1,279/1,280 tokens match an exact float32 reference).

These stop with an error: files with a SentencePiece tokenizer (such as Mistral 7B), sliding-window attention, mixtures of experts (Mixtral), the `mistral3` architecture, and requests with tools.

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

Flags: `--ctx 8192` (longest prompt), `--tail 1024` (private tokens per request), `--agents 16` (requests that run at once, up to 64 for Inkling 2), `--prefix-slots 1` (shared prompts kept in GPU memory, below), `--chat-template`, `--no-think`, `--allow-origin URL`, and `--kv-cache-dir DIR` with `--kv-cache-size GB` (below).

**How requests share the GPU.** Requests that arrive within 5 ms of each other and start with the same tokens run together, and read the shared part together, up to 8 requests per read. A later request joins them when it starts with the same shared part and has at most 256 tokens after it. Every other request waits for the running group to end. Two cases to know:

- A request that starts alone shares nearly its whole prompt with nobody, so a request with a different question waits for it, even when both have the same system prompt.
- Agents with long private histories take turns.

**Switching between prompts.** By default the GPU keeps one shared prompt, so requests that alternate between two prompts read each one again every time. `--prefix-slots N` keeps up to `N`. A new group reuses the slot with the longest match, or else replaces the least recently used one. When a match would drop more than 256 tokens of its slot, the group takes an empty slot instead, if there is one. Groups still run one at a time.

- Each slot after the first takes memory for `--ctx` tokens, however short its prompt is: `ctx × layers × KV heads × head size × 4` bytes, which is 448 MiB for Llama 3.2 3B at `--ctx 4096`. The server does not start when the slots do not fit. A smaller `--ctx` makes room for more.
- More prompts in turn than slots gain nothing, because each one is replaced before it comes back.
- It works with `--kv-cache-dir`, and for GGUF models only. A prompt that lost its slot may be read again on the GPU even with `--kv-cache-dir`, because blocks load from disk only when the part still in GPU memory ends at a multiple of 256 tokens.

**Limits**

- The prompt tokens after the shared part and the reply together fit in `--tail`, so a reply has at most 1,024 tokens by default. Longer ones end with `length` or `max_tokens`. A larger `--tail` takes more memory for each agent.
- `tool_choice` `"none"` works. Any other value acts as `"auto"`.
- Text only. A request with an image gets a 400 error.
- A GPU error after the reply has begun arrives as an error in the body, with status 200.
- `/health` can wait for one prefill chunk while a long prompt is read.

**Safety.** The server listens on `127.0.0.1` only and has no option to change that. It refuses a foreign `Host` header, any browser `Origin` that `--allow-origin` does not name, a POST that is not `application/json`, and bodies over 16 MiB. It never logs prompts.

**Prompt cache on the SSD (macOS and Linux).** With `--kv-cache-dir DIR`, the server writes the K and V of each full 256-token block of a prompt to `DIR`, and reads them back when a later prompt, also after a restart, starts with the same tokens. See [the measurements](#prompt-cache-on-the-ssd). `--kv-cache-size 20` caps `DIR` at 20 GB, and the least recently used files go first. A save never leaves less than 10 GB of disk free.

- Each file is tied to the exact bytes of the model file (a BLAKE3 hash of the whole file, made at startup) and to every token before it. A file that is cut short, changed, renamed, or made by another model or version is deleted and its tokens are read again.
- Cached values can reveal the prompts. The server makes `DIR` and its subdirectories with mode `0700` and each file with mode `0600`, and warns when an existing `DIR` is open to other users. Delete `DIR` to forget every cached prompt.

---

## v1 scope and contributing

v1 runs on **Apple Silicon (Metal)** and **x86-64 Linux or Windows with an NVIDIA GPU (CUDA)**. Windows support is experimental. The CUDA build targets the A100, L4, and H100 generations, and we tested it on the L4, H100, and RTX 4090. Checked models are Llama 3.2 (`1B`, `3B`), Llama 3.1 (`8B`), Qwen3 (`0.6B` and `4B`, and `32B` on CUDA), and Mistral Nemo (`12B`). It has an FP16 KV cache, greedy or sampled decoding, Llama 3, Qwen3, and Mistral Nemo chat templates, and up to 16 agents on one prefix.

The code base is small, so it is easy to fork and extend. We welcome PRs for:

- More models, such as Gemma, and Mistral files with a SentencePiece tokenizer.
- Vulkan and CPU backends.
- Faster prompt reading, and an 8-bit KV cache.
- Benchmark reports from bigger Macs (`bench/run_bench.py`).

## Support

If `llama.blood` is useful to you, you can [sponsor development on GitHub](https://github.com/sponsors/Heman10x-NGU). Sponsorships go toward rented H100 and L4 GPU hours for benchmarks, new Metal and CUDA kernels, and ongoing maintenance.

## License

MIT. See [LICENSE](LICENSE) and [THIRD_PARTY.md](THIRD_PARTY.md).
