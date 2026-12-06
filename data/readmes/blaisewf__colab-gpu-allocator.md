# colab-gpu-allocator

A lightweight, dependency-free Bash wrapper around [`colab-cli`](https://github.com/googlecolab/colab-cli) that reliably waits for and allocates a Google Colab GPU runtime without creating duplicate or overlapping sessions.

## Features

- **Priority-ordered GPU fallback:** Cycles through a list of accelerators (e.g. `H100 G4 A100` or `A100 L4 T4`) until one becomes available.
- **Automatic entitlement pruning:** Drops GPUs rejected by your account tier/quota (`Backend rejected accelerator`) so retries only target eligible accelerators.
- **Zero duplicate runtimes:** Uses a lock file to prevent concurrent allocators for the same session, refuses to overlap with other active sessions by default, and re-checks `colab sessions` after timeouts in case a slow request succeeded.
- **Rate-limit backoff:** Exponentially backs off (`120s → 240s → 480s → 600s`) on `429` / `Allocation refused` responses while keeping fast retry intervals for transient capacity gaps (`503` / timeouts).
- **Optional readiness probe (`--probe`):** Verifies the allocated kernel can execute `nvidia-smi` before returning exit code `0`.

## Requirements

- Bash 4+ (Linux or macOS)
- [`colab-cli`](https://github.com/googlecolab/colab-cli) installed and authenticated (`colab` in `PATH`)

## Installation

```bash
git clone https://github.com/blaisewf/colab-gpu-allocator.git
cd colab-gpu-allocator
chmod +x colab-gpu-allocator.sh
```

Or copy it directly into your `PATH`:

```bash
install -m 755 colab-gpu-allocator.sh ~/.local/bin/colab-gpu-allocator
```

## Usage

```bash
# Default priority order (H100 -> G4 -> A100) for session "colab-gpu"
./colab-gpu-allocator.sh

# Named session with custom GPU priority and readiness probe
./colab-gpu-allocator.sh --session train-run --probe A100 G4 L4

# Request high-RAM shape with bounded retry cycles
./colab-gpu-allocator.sh -s big-batch --high-mem --max-attempts 10 A100

# Allow allocating alongside another existing Colab session
./colab-gpu-allocator.sh -s worker-2 --allow-other-sessions L4 T4
```

### Options

| Option | Default | Description |
| --- | --- | --- |
| `-s, --session NAME` | `colab-gpu` (`$COLAB_SESSION`) | Target Colab session name |
| `--high-mem` | off | Request a high-RAM machine shape (`colab new --high-mem`) |
| `--allow-other-sessions` | off | Allow allocation even if another Colab session is active |
| `--probe` | off | Verify kernel + GPU readiness with `nvidia-smi` after allocation |
| `--retry-wait SEC` | `30` (`$COLAB_RETRY_WAIT`) | Wait between full capacity retry cycles |
| `--refusal-wait SEC` | `120` (`$COLAB_REFUSAL_WAIT`) | Initial backoff on `429` / `Allocation refused` (doubles up to `600s`) |
| `--request-timeout SEC` | `45` (`$COLAB_CLI_REQUEST_TIMEOUT`) | Timeout per `colab new` request |
| `--max-attempts N` | `0` (unlimited) | Stop after `N` full retry cycles |
| `--lock-file PATH` | `${XDG_RUNTIME_DIR:-/tmp}/colab-gpu-allocator-<session>.lock` | Lock file path |
| `-q, --quiet` | off | Suppress informational log lines |
| `-v, --version` | — | Print script version |
| `-h, --help` | — | Print usage help |

### Exit Codes

- `0` — Target session allocated (or already active) and passed `--probe` if enabled.
- `1` — All requested GPUs were rejected by entitlement, max attempts reached, conflicting active session detected, or unexpected CLI error.
- `2` — Invalid CLI arguments or missing `colab` binary.

## License

MIT — see [LICENSE](LICENSE).
