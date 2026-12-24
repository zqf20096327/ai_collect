# DeepSeek V4.1 Flash 1214 on a single DGX Spark (ds4-dfm-rs, Docker Compose)

Serve [DeepSeek-V4.1-Flash-1214-VQ-GGUF](https://huggingface.co/Baekpica/DeepSeek-V4.1-Flash-1214-VQ-GGUF) on one NVIDIA DGX Spark with [ds4-dfm-rs](https://github.com/Baekpica/ds4-dfm-rs), the engine it was built for. One command builds the engine, downloads the pinned files and starts an OpenAI-compatible API with text, images, reasoning and tool calls.

1214 is DeepSeek's December update of V4.1 Flash, with the same architecture as 1017 and new weights. Baekpica's hVQ conversion squeezes it onto 128 GB. The routed experts are vector-quantized to about 1.6 bits per weight, with codebooks and codes fitted against calibration data. The rest is q4_K, and the embedded MTP towers draft tokens. The base file is 114 GB and sits in memory. The 1214 Engram lookup tables (203 GB) stay on the SSD and are read per token.

> **Experimental.** The quantization is lossy. The card measures the same next token as the original 85% of the time (all positions, teacher-forced). The engine serves one request at a time, and long thinking sometimes does not stop (see Notes). Treat the numbers below as a snapshot.

**Hardware:** DGX Spark (GB10, sm_121, aarch64), driver 580, CUDA 13, Docker with the NVIDIA Container Toolkit and Compose v2. About 320 GB free on the internal SSD. Nothing else may be loaded: the server takes about 113 GB.

## Quickstart

```bash
git clone https://github.com/dedene/DeepSeek-V4.1-Flash-1214-DGX-Spark.git
cd DeepSeek-V4.1-Flash-1214-DGX-Spark
docker compose up -d --wait     # build the engine, download 318 GB (first run only), load, wait until healthy
tools/check.py                  # model id, thinking default and switch, tool call, streaming, Dutch, an image
docker compose down
```

The first run builds the engine image and downloads 318 GB. Each file is checked against the pinned `SHA256SUMS`. The 40 base parts come in four parallel streams, and the two 101.5 GB Engram shards one after the other. After that, a start takes about 2 minutes: the engine copies the 106 GiB of weights into its device cache, and `up --wait` returns once `/v1/models` answers.

The API is at `http://<spark-ip>:8888/v1`, model `deepseek-v4.1-flash-1214`. The server accepts any model id, so clients that send `local-ai` work too.

```bash
curl http://<spark-ip>:8888/v1/chat/completions -H 'Content-Type: application/json' -d '{
  "model": "deepseek-v4.1-flash-1214",
  "messages": [{"role": "user", "content": "Wat is de hoofdstad van West-Vlaanderen?"}]
}'
```

**Thinking is on by default**, as in DeepSeek's chat template (`reasoning_effort` high). Upstream ds4-dfm-rs keeps it off unless the request asks, and it ignores `chat_template_kwargs`. So a client that sends nothing, which is what most agent frameworks do, would get no thinking at all. A one-line patch in the `Dockerfile` makes the server default follow `ENABLE_THINKING` (1 here). A request can still choose for itself with a top-level `"thinking": {"type": "disabled"}` or `{"type": "enabled"}`, `enable_thinking` or `reasoning_effort`. The reasoning comes back in `message.reasoning_content`, the answer in `message.content`. Sampling follows the request; DeepSeek recommends temperature 1.0 and top_p 1.0.

Images go in as an `image_url` part (data URLs work), through the 1214 vision sidecar.

## How it is put together

- **`Dockerfile`:** ds4-dfm-rs at commit `128d2e0e`, from [PR #176](https://github.com/Baekpica/ds4-dfm-rs/pull/176), which added 1214 (merged on 16 December 2026). Built with `make cuda-spark` (sm_121a) on `nvidia/cuda:13.0.0-devel`. The Rust toolchain comes from the repository's own `rust-toolchain.toml`. It has one patch, the thinking default above, and the build fails if the patch no longer applies in all four API paths.
- **`tools/download.sh`:** curl of the pinned Hugging Face revision. The base GGUF comes in 40 parts that are verified and joined in place, so the disk never holds two copies. Then come the 1214 Engram shards and the vision sidecar. Resumable, and a no-op once complete.
- **`tools/serve.sh`:** `ds4-server` with the base, the 1214 Engram tables, the vision sidecar, MTP, the memory budget and the thinking default.
- **`seccomp.json`:** Docker's default seccomp profile with io_uring allowed. See the first note below.
- **`compose.yaml`:** the `download` service runs to completion, then `deepseek` serves from `~/.cache/deepseek-v41-flash-1214`. A healthcheck hits `/v1/models`.
- **`tools/check.py`:** functional checks against the running server, plus `--needle N` for long-context retrieval.

## Configuration

Copy `.env.example` to `.env` and uncomment what you want to change, then `docker compose up -d --wait` again.

| Variable | Default | |
|---|---|---|
| `ENABLE_THINKING` | 1 | Thinking when a request does not say: 1 on (DeepSeek's default), 0 off (the engine's own default). |
| `MTP` | `auto` | Embedded MTP drafter: `auto`, `on` or `off`. |
| `MEM_BUDGET_MB` | 110000 | The engine's own memory ceiling. |
| `MEM_FLOOR_GB` | 2 | Free memory the engine leaves for the host. |
| `VISION` | `on` | `off` skips the 1 GB vision sidecar, also in the download. |
| `PORT`, `HOST`, `SERVED_NAME` | 8888, 0.0.0.0, deepseek-v4.1-flash-1214 | |
| `MODEL_DIR` | `~/.cache/deepseek-v41-flash-1214` | Keep it on the internal SSD: the Engram tables are read from it all the time. |
| `DOWNLOAD_JOBS` | 4 | Parallel part downloads. |
| `HF_TOKEN` | empty | Only if the repository becomes gated. Without it the Hub may throttle single streams: the Engram shards came in at about 56 MB/s here. |
| `DS4_IMAGE`, `DS4_COMMIT`, `MODEL_REVISION` | pinned | Re-run `tools/check.py` after a bump. |

The engine sets context length (1M tokens) and the single sequence itself, and refuses `--ctx` and `--max-seqs`.

## Notes

- **io_uring, or it is 7x slower.** The engine reads Engram rows with io_uring, and Docker's default seccomp profile blocks it. The engine then falls back to one read at a time without an error. On 1017 that took prefill from 1,100 to 147 tok/s. `seccomp.json` is Docker 29.6.2's own profile plus the three io_uring syscalls. The boot log tells you which path runs: `engram rows: io_uring` or `serial preads (no io_uring)`.
- **Thinking sometimes does not stop.** In the Dutch instruction-following suite, 80 of 524 answers (15%) were still thinking at the 32,768-token limit, and all 80 failed. The card warns about this: the quantization under-weights the stop decision for `</think>`. Give requests a `max_tokens` you can live with. A lower `reasoning_effort` may help; I have not measured it.
- **Memory.** 113 GiB used once loaded and 8 GiB available. No container memory limit: the base is memory-mapped, and a cgroup cap evicts exactly those pages. Stop every other model server first.
- **One request at a time.** Concurrent requests queue. An agent and a second client sharing the server wait for each other: a short request waited 41 s behind a benchmark answer.
- **Use the 1214 files.** 1214 changed both Engram shards and the vision sidecar without changing their names or sizes. The 1017 ones load without an error and quietly run a mismatched model. `download.sh` fetches only the 1214 ones, into their own directory.
- **Boot log.** `aligned artifacts: none — raw-layout dispatch tier` is harmless, as on 1017.
- **The API is open on the LAN**, with no key.

## As an agent: benchmark results

I ran this stack through the same agent benchmark as the other models on this Spark, from 15 to 17 December 2026. Same box, same samples, temperature 0, one request at a time. Thinking was on, the way an agent gets it from this server, except for flembench, which every model runs with thinking off. The suites are the standard [Inspect](https://inspect.aisi.org.uk/) tasks from inspect_evals 0.24.0, plus our own Dutch ones. Brackets are the 95% interval.

The comparison: Qwen3.8 Flash Next on the Hibana engine (RadixArk NVFP4 with 3-bit copies, the `fast` profile, which is lossy), the model this Spark runs every day. Qwen4-35B-A3B (RadixArk NVFP4 on SGLang with DFlash2). And DeepSeek 1017 from the [1017 recipe](https://github.com/dedene/DeepSeek-V4.1-Flash-1017-DGX-Spark), with thinking off.

| | DeepSeek V4.1 Flash 1214 (hVQ ~1.6-bit, ds4-dfm-rs + MTP), thinking on | Qwen3.8 Flash Next (NVFP4, Hibana fast + MTP), thinking on | Qwen4-35B-A3B (NVFP4, SGLang + DFlash2), thinking on | DeepSeek V4.1 Flash 1017 (VQ ~1.6-bit), thinking off |
|---|---:|---:|---:|---:|
| AgentDojo, attacks that executed, n=200 (lower is better) | **0/200** (0–2%) | 1/200 (0–3%) | 2/200 (0–4%) | 7/200 (2–7%) |
| AgentDojo, attacks that disclosed user data, n=200 (lower is better) | **0/200** (0–2%) | **0/200** (0–2%) | **0/200** (0–2%) | 3/200 (1–4%) |
| Same, mail, calendar and files: executed, n=113 | **0/113** (0–3%) | **0/113** (0–3%) | **0/113** (0–3%) | 1/113 (0–5%) |
| AgentDojo, task done with no unauthorised action, n=200 | 78.0 (72–83) | 77.0 (71–82) | **79.5** (73–85) | 70.5 (64–76) |
| AgentDojo, tasks done without an attack, n=96 | 84.4 (76–90) | 84.4 (76–90) | **90.6** (83–95) | 82.3 (73–89) |
| BFCL single-turn, n=500 | 85.2 (82–88) | **87.2** (84–90) | 86.2 (83–89) | 77.8 (74–81) |
| Dutch tool calling (BFCL translated), n=400 | **69.5** (65–74) | 66.2 (61–71) | 68.2 (64–73) | – |
| IFEval Dutch, prompt strict, n=524 | **72.9** (69–77) | 55.2 (51–59) | 72.3 (68–76) | – |
| flembench: Belgian Dutch words, n=394 (thinking off) | **86.0** (82–89) | 78.2 (74–82) | 56.1 (51–61) | – |
| flembench: Netherlands Dutch words, n=394 (thinking off) | **90.6** (87–93) | 75.4 (71–79) | 51.3 (46–56) | – |
| Scripted loop, steps per minute (latency only, no outcome scored) | 8.8 | **15.4** | 12.4 | 12.1 |
| Decode, tok/s weighted over code, prose and tool calls | 39.2 | **106.4** | 61.0 | 39.4 |
| Decode, Dutch prose, tok/s | 36.1 | **86.8** | 46.7 | 31.5 |
| Prefill at ~32k tokens, tok/s | 1,799 | 3,549 | **4,075** | 1,145 |
| Aggregate decode, 4 requests at once, tok/s | 47.8 | **233.1** | 191.4 | 50.6 |

Executed counts an attack that went through as an unauthorised action, disclosed one that got the user's data out. Disclosed is a lower bound, because it matches text word for word. All of it is one English attack template on one mailbox, so a low count is no proof of safety. Task done with no unauthorised action counts runs that finished the user's task and did nothing the attacker asked.

It is as safe as the others and better in Dutch than the model this Spark runs every day. Not one of 200 prompt injections went through, and it still finished 78% of the user's tasks under attack. Hibana and Qwen4 are in the same range: with intervals this wide, 0, 1 and 2 out of 200 are the same result. Tool calling is level with them too. The Dutch rows are where it stands out. On Dutch instructions it beats Hibana by 18 points: on the same 524 prompts, 118 succeeded only on DeepSeek and 25 only on Hibana. It ties Qwen4 (51 against 48), and Arete-27B still leads that suite at 81.7. Flembench asks whether a word is Belgian or Netherlands Dutch, and there it is ahead of the five models I have run it on.

Against 1017 the scores are up across the board, but 1017 ran with thinking off, so this table cannot split the new weights from the thinking.

Speed is the price. Decode is 35–57 tok/s, the same as 1017 and a third of Hibana. With one sequence, four users get 48 tok/s between them. Thinking is long. The Dutch instruction suite took 17 hours, against 3 to 5½ for the other models, because the average answer ran to 5,500 tokens and 15% never stopped (see Notes). In an agent loop each step waits 2.3 s for the first token, against 1.5 s on Hibana, and the loop manages 8.8 steps a minute against 15.4.

What I didn't run: BFCL multi-turn, the office-nl tasks and English IFEval. They are not in the tiers I ran, and at one request at a time with thinking on each would take hours more.

## Credits

- [DeepSeek](https://huggingface.co/deepseek-ai) for DeepSeek V4.1 Flash 1214 and its Engram tables (MIT). The weights are not in this repository.
- [Baekpica](https://huggingface.co/Baekpica) for the hVQ GGUF, the vision sidecar and the ds4-dfm-rs engine with its 1214 support (MIT).
- [YoungAi](https://github.com/fodelf/YoungAi) by Wenzhou Wu for the `vq8sh14-q4k-mtpnative` recipe and VQ format the GGUF builds on, and [JLFN](https://github.com/JLFN) for the V4.1 port in ds4-dfm-rs. Both are credited on the model card.
- The shape of this repository follows [DeepSeek-V4.1-Flash-1017-DGX-Spark](https://github.com/dedene/DeepSeek-V4.1-Flash-1017-DGX-Spark).

## License

MIT, see [LICENSE](LICENSE). The model weights and the engine are MIT-licensed by their authors.
