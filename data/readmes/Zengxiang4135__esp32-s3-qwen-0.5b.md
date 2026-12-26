![Qwen2.5-0.5B running on an ESP32-S3](assets/cover.webp)

# esp32-s3-qwen-0.5b

**English** | [简体中文](README.zh-CN.md)

Running **Qwen2.5-0.5B-Instruct** on a single **ESP32-S3** — no cloud, no PC inference.
The weights live on your computer; the board streams them over Wi-Fi, block by block, and does the math itself.

---

## What this is

Most "LLM on an MCU" demos either quantize to 2-bit and produce gibberish, or quietly keep the matmuls on the host.
This project does neither: the PC is only **storage + keyboard + display**. Every layer, every matmul, every
dequantization runs on the two Xtensa cores.

It is a bring-up test, not a product: the question was simply whether this board can really compute a 0.5B model
by itself, and where the seconds go while it does. The per-token timing tables below are a by-product of that test.

## Hardware

| item | spec |
|---|---|
| SoC | ESP32-S3 (N16R8 module) |
| Flash | 16 MB, QIO @80 MHz |
| PSRAM | 8 MB, **octal** @80 MHz |
| CPU | dual-core Xtensa LX7 @240 MHz |
| Wireless | 2.4 GHz Wi-Fi (STA, same LAN as the PC) |
| Storage | **no SD slot** — this is why the weights are streamed over TCP |
| Host | any PC with Python 3.10+ and the ESP-IDF toolchain |

## How it works

```
[ PC ]  .eq8 pack  ──Wi-Fi/TCP──▶  [ ESP32-S3 ]
        (weights + tokenizer)        ├─ blk.c   : 256 KB block reader, CRC32 per block
        host/blockserver.py          ├─ eq8.c   : int8 / 4-bit unpack + per-row scale
                                     ├─ model.c : 24-layer forward pass, dual-core
                                     └─ tok.c   : tokenizer, decode → text back to PC
```

* **One pack, one file.** `prepare_model.py` folds weights, per-row scales and the tokenizer into a single
  `.eq8` container, so the same file works over TCP today and from an SD card later.
* **Blocks, not tensors.** The board requests 256 KB blocks (`blk.c`), each with a CRC32; `TCP_NODELAY` is on.
* **4-slot prefetch.** While layer *n* is being multiplied, the reader is already pulling layer *n+1*'s bytes.
* **Split across both cores.** Inference and the Wi-Fi/lwIP stack end up on different cores; per-core load is
  computed from the IDLE counters inside a 1 s window (`1 - Δidle / window`), not by walking the task list
  (that version crashed the board with `LoadProhibited`).
* **Per-layer timing.** Every layer prints `ln+qkv / attn / o / ffn` milliseconds plus the die temperature.

## Measured results

Single token, same board, same Wi-Fi link, same timer. `wall ≈ I/O + compute`.
`throughput = pack size ÷ wall` — end-to-end effective throughput, **not** link bandwidth.

| version | pack | read / token | wall | wait I/O | compute | throughput | die |
|---|---|---|---|---|---|---|---|
| **W8A8** — int8 weights + int8 activations | 500.5 MB | 496 MB | 376.2 s | 127.8 s | 248.4 s | 1.32 MB/s | — |
| **W4A8** — 4-bit weights + int8 acts, fp16 scale (current) | 282.5 MB | 278 MB | 327.4 s | 45.4 s | 282.1 s | 0.85 MB/s | 44.7 °C |

What the two rows say together:

1. Fixing the **link** was the real win: waiting time dropped 441.1 → 127.8 s across five steps
   (double buffering → TCP window 64 KB + 256 KB chunks → int8 activations). One step was a **negative**
   result (staging 32 KB weights through internal SRAM cost +34 s) and was reverted.
2. Halving the pack (500.5 → 282.5 MB) cut waiting time by 64 %, **but** end-to-end throughput fell from
   1.32 to 0.85 MB/s, so wall clock only dropped 13 %. Compression is not free.
3. Measurement noise is real: the same configuration measured 438.5 s and 376.2 s on two runs (±10 %).
   Treat W8A8 as **380–440 s**, not a single number.

Quality, measured on the PC against an f32 reference (6 Chinese prompts × 4 tokens):

| config | token match | whole sentence identical |
|---|---|---|
| W8 + f32 activations (reference) | 100 % | 6/6 |
| W8 + int8 activations | 87.5 % | 4/6 |
| W4 + int8 activations | 70.8 % | 2/6 |
| W4 + f32 activations | 70.8 % | 2/6 |

The last two rows are **token-for-token identical**: at 4-bit, the activation format buys nothing.
This build therefore keeps int8 activations. Details and per-step numbers: [`docs/RESULTS.md`](docs/RESULTS.md).

> Note on numbers: an earlier firmware build measured **164.4 s / token** (I/O 83.2 + compute 81.2) with the
> same 282.5 MB pack. The paths changed since; both datasets are kept in `docs/RESULTS.md`. When quoting a
> figure, quote the build it came from.

## Repo layout

```
firmware/            ESP-IDF project (ESP32-S3)
  main/app_main.c    boot, Wi-Fi, self-test, one round per boot
  main/blk.c         TCP block reader, CRC32, 4-slot prefetch
  main/eq8.c         .eq8 unpack, int8 / 4-bit dequant
  main/model.c       24-layer forward pass on both cores
  main/tok.c         tokenizer (BPE) + decode
  main/tp.c          die temperature / per-core load
  main/wifi_config.example.h   ← copy to wifi_config.h, fill in your own
host/                PC-side tools (Python)
  blockserver.py     serves the .eq8 pack over TCP
  prepare_model.py   safetensors → .eq8 (int8 / int4), embeds tokenizer
  qwen_ref.py        f32 reference implementation (for quality A/B)
  quality_ab.py      token-match comparison
  chat.py            minimal CLI client
host/terminal/       one-window dashboard + interactive chat
models/              config, tensor layouts, tokenizer refs (no weights)
docs/RESULTS.md      the three measurement tables, in full
```

## Quick start

**1. Get the base model** (any mirror works; ~1 GB)

```bash
huggingface-cli download Qwen/Qwen2.5-0.5B-Instruct \
  --local-dir models/qwen2.5-0.5b
```

**2. Build a pack** (needs `numpy`)

```bash
pip install numpy
python host/prepare_model.py \
  --safetensors models/qwen2.5-0.5b/model.safetensors \
  --tokenizer   models/qwen2.5-0.5b/tokenizer.json \
  --config      models/qwen2.5-0.5b/config.json \
  --quant int4 \
  --layout models/qwen2.5-0.5b.w4h.layout.json \
  -o models/qwen2.5-0.5b.w4h.eq8
```

`--quant int8` gives the 500 MB pack, `--quant int4` the 282 MB one.

**3. Configure and flash the firmware**

```bash
cp firmware/main/wifi_config.example.h firmware/main/wifi_config.h   # then edit SSID / password / PC IP
cd firmware && idf.py set-target esp32s3 && idf.py build flash monitor
```

**4. Serve the pack and talk to it**

```bash
python host/blockserver.py --host <board-ip> --gguf models/qwen2.5-0.5b.w4h.eq8
python host/terminal/terminal.py --port COM4 --host <board-ip> --pack models/qwen2.5-0.5b.w4h.eq8 --ui
```

`terminal.py --once "你好"` runs one round headless and prints the whole timing trail.

## Wire protocol

The PC dials the board (Windows firewall blocks inbound, not outbound); TCP is bidirectional, so the board
still issues read requests on that socket.

```
PC → board : "SZ" + u64 file_size
board → PC : "PQ"                         ask for a prompt
PC → board : "PR" + u32 len + u32 max_tokens + utf8 prompt
board → PC : "RB" + u32 off + u32 len     request bytes [off, off+len)
PC → board : "RD" + u32 len + payload + u32 crc32
board → PC : "TZ" + u32 len + utf8        one token
board → PC : "TX" + u32 len + utf8        whole answer
```

## Limits

* **Slow.** 8 tokens ≈ 20–45 min depending on build; this is a bring-up test, not a chatbot.
* **No SD slot** on the N16R8 module. An SD path (SDMMC 4-line) is planned — SPI-attached cards only reach 1–2 MB/s.
* **One round per boot**: the firmware idles after one answer; `terminal.py` pulses EN to reset before each round.
* **Do not touch** `TCP_WND = 131072` (throughput collapses to 0.30 MB/s) or `TCP_SND_BUF = 131072` (lwIP assert).
* Quality figures come from 6 prompts × 4 tokens — enough to rank configs, not enough to claim general quality.

## License

MIT — see [`LICENSE`](LICENSE). Model weights remain under the Qwen2.5 license; this repo ships **no weights**.
