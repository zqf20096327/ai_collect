# Local LLM Benchmark

Zero-dependency (pure HTML/CSS/JavaScript) web dashboard for benchmarking local models served by LM Studio (`http://127.0.0.1:1234/v1`).

## Features
- Fetch loaded models from `/models`
- Stream chat completions (`/chat/completions`, `stream: true`)
- Measure TTFT (ms), total elapsed time (s), and estimated throughput (`chars/s`)
- Validate JSON output format
- Concurrent batch testing (`Promise.all` with 1 / 2 / 4 threads) and prompt preview
- Compare runs in a history table and export `benchmark-report.md`

## Sample Run (`google/gemma-4-e4b`)
- Summary: TTFT 9250 ms | 10.88 s | 11.9 chars/s
- JSON Output: TTFT 90 ms | 3.27 s | 105.0 chars/s | PASS
- Python Code: TTFT 3660 ms | 24.34 s | 52.5 chars/s

### v2 Concurrency Comparison (`google/gemma-4-e4b`, JSON Output)
- Concurrency 1: TTFT 5495 ms | Elapsed 8.05 s | Speed 32.9 chars/s | PASS
- Concurrency 2 (#1): TTFT 1877 ms | Elapsed 2.38 s | Speed 26.1 chars/s | PASS
- Concurrency 2 (#2): TTFT 188 ms | Elapsed 0.97 s | Speed 64.8 chars/s | PASS

## Usage
1. Start LM Studio Local Server on `http://127.0.0.1:1234` and enable **CORS**.
2. Load a model (e.g. `google/gemma-4-e4b`).
3. Open `index.html` in a browser, click **載入模型清單**, then **開始基準測試**.