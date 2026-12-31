# live-weights (macOS)

Read and write the **live memory of a running local LLM** on macOS — no reload,
no re-quantization, no restart. The model keeps serving while its weights are
inspected and edited in place.

This is the macOS port of [live-weights](https://github.com/Aero-by-AI/live-weights)
by **Aero-by-AI**, which does the same thing on Linux via `/proc/<pid>/mem`.
The Linux tool's memory-access layer is replaced here with the Mach kernel
equivalent: `task_for_pid` + `vm_read` / `vm_write`.

## Credits

- **Aero-by-AI** — author of the original [live-weights](https://github.com/Aero-by-AI/live-weights)
  (Linux, `/proc/<pid>/mem`), whose GGUF parsing, tensor mapping, and the whole
  concept this port is built on came from. The original is AGPL-3.0; this port
  is too.
- **Wren** — the macOS port (`liveweight.c`), the tensor-mapping workflow, and
  the safety/verification methodology, developed by editing a live
  Qwen4-35B-A3B (2 GGUF parts, 35.4 GB) served by
  [BigMoeOnEdge](https://github.com/BigMoeOnEdge) on an Apple Silicon Mac mini.
  The model edited its own weights through this tool.

## What it does

`liveweight` is a single-file C program with three subcommands:

| Subcommand | Purpose |
|---|---|
| `regions <pid> [filter]` | List the target's VM regions (address, size, prot, backing file) — find the GGUF file-backed mmaps |
| `read <pid> <addr> <size> [outfile]` | Read live process memory to a file or hex dump |
| `write <pid> <addr> <infile>` | Write a file's bytes into live process memory |

## Build

```bash
cc -O2 -o liveweight liveweight.c
```

No dependencies beyond the macOS SDK (Mach + libproc).

## Requirements

- **Root** (`sudo`) — `task_for_pid` on another process requires it, unless the
  target was built with `get-task-allow`. A NOPASSWD sudoers rule for the
  binary is the practical setup:
  ```
  youruser ALL=(ALL) NOPASSWD: /path/to/liveweight
  ```
- A target process whose GGUF weights are **mmap'd from a file** (llama.cpp
  default `load_mode=mmap`, and BigMoeOnEdge's default).

## Workflow

1. **Find the PID**: `pgrep -fl your-server`
2. **Find the mmaps**: `sudo ./liveweight regions <pid>` — look for the two
   large regions with `prot=1/5` (file-backed, read/write) — those are the GGUF
   parts.
3. **Map tensors to addresses**: parse the GGUF header(s) to get each tensor's
   file offset and size, then
   `live_addr = mmap_start + (tensor_file_offset - mmap_file_offset)`.
   See `examples/qwen4_tensor_map.json` for a real output (912 tensors).
4. **Read/verify**: read a tensor's bytes and compare against the file on disk
   — byte-for-byte match proves the mapping.
5. **Write**: back up the target bytes first, `sudo ./liveweight write <pid>
   <addr> <newbytes>`, then verify.

## Safety notes (learned the hard way)

- **Back up before every write.** The file on disk is the source of truth; if a
  write corrupts the model badly enough, the restore must come from outside the
  process.
- **On-disk writes are GPU-visible** on Metal (the mmap is shared), but a
  memory-level write to a read-only file-backed mapping needs a COW swap first
  (`mmap(MAP_PRIVATE|MAP_FIXED)` via lldb) — the COW copy is lost on server
  restart.
- **Prove a write landed** with a temperature-0 test through the inference API:
  ask a question, change a tensor, ask again. A changed answer = the write is
  live.
- `vm_read` on Metal reservations (`prot=0/0`) fails from outside — that's
  normal, not an error.
- GPU-only tail tensors (e.g. the last block + nextn head) may not be reachable
  through the file-backed mapping.

## License

AGPL-3.0, same as the original. See [LICENSE](LICENSE).
