# CCL-D · Diagnosing slow and stalled collectives

**ACM PPoPP 2026 · [Best Paper Nominee](https://ppopp26.sigplan.org/details/PPoPP-2026-papers/19/CCL-D-A-High-Precision-Diagnostic-System-for-Slow-and-Hang-Anomalies-in-Large-Scale-)**  
[Paper](https://doi.org/10.1145/3774934.3786429) · [RCCL branch](https://github.com/hpdss-group/CCL-D/tree/rccl) · [Validation results](RESULTS.md) · [Citation](#citation)

When a collective slows down or hangs, many GPU ranks can appear to be waiting. CCL-D tracks progress on each rank so that an operator can distinguish a rank that entered late from a slowdown inside the collective. The analyzer reports the evidence and identifies the responsible ranks when the observations support that conclusion.

This repository is an experimental reproduction of the diagnostic system described in the paper. The default branch instruments NVIDIA NCCL **v2.24.3-1**. For the RCCL implementation, use the [`rccl` branch](https://github.com/hpdss-group/CCL-D/tree/rccl) and its build instructions.

## How it works

GPU kernels write progress counters to mapped host memory. A monitor on each rank samples those counters, and one agent per training node buffers the records in memory. An analyzer on a separate CPU allocation pulls records from the agents and compares progress across ranks.

In a controlled two-node H100 test, rank 12 was deliberately delayed by 12 seconds before the final AllReduce. The analyzer identified that rank while the collective was still outstanding. The [validation results](RESULTS.md) document the test conditions, checks, and limits of this implementation.

## Platform ports

- **NVIDIA GPUs (NCCL):** this branch. CCL-D instruments NVIDIA NCCL v2.24.3-1: GPU kernels write progress counters to mapped host memory, and the node agents and analyzer described below are used at run time.
- **Hygon DCU (ROCm/HIP):** the [`rccl` branch](https://github.com/hpdss-group/CCL-D/tree/rccl). The same instrumentation is ported to AMD RCCL v2.22.3-1 for Hygon DCUs (gfx936): DCU kernels write the progress counters, the communicators in a training process share a probe thread and a writer thread, and the node agents and analyzer are unchanged. That branch builds an instrumented `librccl.so` with CMake and was validated on BW1000 with DTK 26.04; see the build instructions there.

## Build

Use Linux, a CUDA and C++ toolchain, and Python 3.9 or later. This example
builds for H100. Set `CUDA_HOME` to your toolkit and adjust `NVCC_GENCODE` for
your GPU. The build writes `build/lib/libnccl.so.2`.

```bash
git clone https://github.com/hpdss-group/CCL-D.git
cd CCL-D
make -j8 src.build CUDA_HOME=/usr/local/cuda \
  NVCC_GENCODE='-gencode=arch=compute_90,code=sm_90'
python3 -m unittest discover -s ccld/tests
```

The H100 validation used CUDA 12.8.2. See the
[NCCL build options](README.NVIDIA.md#build).

## Run with your training job

Use the same CCL-D revision for the agents and analyzer. Generate one token
with `openssl rand -hex 32` and export it as `CCLD_PULL_TOKEN` wherever the
agents or analyzer run.

1. **Start one agent per training node.** Set `TRAIN_NODE_ADDR` to the node
   address reachable from the analyzer. Keep the local socket path for
   that node's training ranks.

   ```bash
   socket_dir="$(mktemp -d)"
   export NCCL_CCLD_NODE_SOCKET="$socket_dir/ccld.sock"
   python3 -m ccld.tools.live_transport \
     --socket "$NCCL_CCLD_NODE_SOCKET" --bind "$TRAIN_NODE_ADDR" --port 0
   ```

2. **Start the analyzer on a CPU host.** Use the `HOST:PORT` shown in each
   agent's `CCLD_NODE_READY` line. The analyzer prints JSON decisions to
   standard output.

   ```bash
   python3 -m ccld.analyzer.live --node "$AGENT_A" --node "$AGENT_B" \
     --baseline-ms 1 --baseline-scope signature --poll-s 0.2
   ```

3. **Launch training with the instrumented library.** Export the agent
   socket for each node into that node's training ranks. Set
   `CCLD_NCCL_LIB` to the build's library directory and use the job's
   existing PyTorch or MPI launcher.

   ```bash
   export NCCL_CCLD_NODE_SOCKET=/path/to/local/ccld.sock
   export CCLD_NCCL_LIB=/path/to/CCL-D/build/lib
   export NCCL_CCLD_ENABLE=1 NCCL_CCLD_MODE=1
   export LD_LIBRARY_PATH="$CCLD_NCCL_LIB${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
   export LD_PRELOAD="$CCLD_NCCL_LIB/libnccl.so.2${LD_PRELOAD:+:$LD_PRELOAD}"
   ```

Keep the agents running until the analyzer drains their buffers. See the
[deployment guide](ccld/docs/live.md) for retention, pull tuning, and observed
waits between communicators.

Reserve one physical CPU core for each node agent on busy training hosts.
Bind the agent to that core and exclude its logical CPUs from the
training ranks' affinity masks. Run the analyzer on a separate CPU
allocation.

### Slurm FSDP example

Run from a shared checkout with your CUDA PyTorch environment active. The
example starts node agents and runs the analyzer on the batch host. It
checks the NCCL library loaded by every rank and saves the training timings,
losses, and diagnostic output under `runs/fsdp-$SLURM_JOB_ID`.

```bash
export CCLD_ROOT="$PWD"
CCLD_PROFILE=smoke sbatch --account YOUR_ACCOUNT --partition YOUR_GPU_PARTITION \
  ccld/slurm/fsdp_train.sh
```

## Diagnose collectives

H1 identifies a rank that has yet to enter a collective. H2 uses mismatched
signatures or partial completion. H3 uses stalled progress. A node agent
can also report a verified rank process exit. Slow diagnoses can identify
delayed entry, communication slowdown, or both. The analyzer reports the
evidence and any root ranks it can confirm.

### Directional waits

- **Ring/Simple or Ring/LL.** Set `NCCL_ALGO=Ring` and
  `NCCL_CCLD_WAIT_ENABLE=1` on the training ranks. For mixed slowdown across hosts,
  add `--ring-wait-phases` and `--baseline-scope signature` to the analyzer.
- **Tree/Simple AllReduce.** Set `NCCL_ALGO=Tree NCCL_PROTO=Simple` and
  `NCCL_CCLD_TREE_WAIT_ENABLE=1`. For mixed slowdown across hosts, set
  `NCCL_CCLD_TREE_SNAPSHOT_MS=1` and add `--tree-cross-host-phases` and
  `--baseline-scope signature` to the analyzer. The analyzer bounds the
  host clock offsets and compares Tree edge waits after the ranks enter.
  The faster snapshot interval applies to active Tree operations.

See the [telemetry reference](ccld/docs/telemetry.md) and the
[replay and fault-injection examples](ccld/docs/experiments.md).

## Citation

If you use CCL-D in your research, please cite the PPoPP 2026 paper. The conference recognized it as a [**Best Paper Nominee**](https://ppopp26.sigplan.org/details/PPoPP-2026-papers/19/CCL-D-A-High-Precision-Diagnostic-System-for-Slow-and-Hang-Anomalies-in-Large-Scale-).

```bibtex
@inproceedings{gu2026ccld,
  author    = {Yida Gu and Fakang Wang and Jianhao Fu and Zhenhang Sun and
               Qianyu Zhang and Hairui Zhao and Xingchen Liu and Yang Tian and
               Wenjing Huang and Zedong Liu and Yifan Chen and Jinwu Yang and
               Yueyuan Zhou and Qian Zhao and Haoxu Li and Tao Wang and
               Feng Yu and Zhan Wang and Guangming Tan and Dingwen Tao},
  title     = {{CCL-D}: A High-Precision Diagnostic System for Slow and Hang
               Anomalies in Large-Scale Model Training},
  booktitle = {Proceedings of the 31st ACM SIGPLAN Annual Symposium on
               Principles and Practice of Parallel Programming},
  series    = {PPoPP '26},
  year      = {2026},
  pages     = {425--438},
  publisher = {Association for Computing Machinery},
  doi       = {10.1145/3774934.3786429},
  note      = {Best Paper Nominee}
}
```

## License

See the [NCCL license](LICENSE.txt), [NVTX license](LICENSE-NVTX.txt),
[CCL-D license](LICENSE-CCLD.txt), and
[third-party notices](THIRD_PARTY_NOTICES.md).
