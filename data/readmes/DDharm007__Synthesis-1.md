# SYNTHESIS ONE

A local-first neural-network observatory and experimental research platform for inspecting real TensorFlow/Keras, PyTorch, and Hugging Face Transformers models.

## Key Capabilities

- **Preconfigured Model Registry (`M-001`..`M-007`)**:
  - `M-001`: Research MLP on MNIST (TensorFlow/Keras `784 -> 256 -> 128 -> 64 -> 10`) — trained locally and auto-loaded by default.
  - `M-002`: ResNet-18 CNN on CIFAR-10 (PyTorch).
  - `M-003`: GPT-2 Small (`openai-community/gpt2`, Transformers — user-confirmed download).
  - `M-004`: Qwen2.5-3B-Instruct (`Qwen/Qwen2.5-3B-Instruct`, Transformers — user-confirmed download with RAM guard).
  - `M-005`: Custom Leaky Integrate-and-Fire Spiking Neural Network (PyTorch, `T=8` steps).
  - `M-006`: SmolLM2-360M-Instruct (`HuggingFaceTB/SmolLM2-360M-Instruct`, Transformers — local live LLM telemetry).
  - `M-007`: Qwen3-0.6B (`Qwen/Qwen3-0.6B`, Transformers — local live LLM telemetry).
- **Live Neural Instrumentation**: Real PyTorch forward hooks and TensorFlow multi-output extractors with numerical parity checks, overhead timing, unit isolation/rebuild/restore/spawn, and anomaly detection (`NaN`, `Inf`, dead ReLU saturation).
- **Hypothesis Lab (Row Communication & Desperation Neurogenesis)**:
  - **Claim 1 (Critical Unit Isolation & Desperation Neurogenesis)**: Empirically locates top saliency neurons, isolates critical units to test whether static topologies spontaneously spawn new neurons (`NOT VALID` if `0` spawned) vs desperation-gated residual gradient neurogenesis (`VALID` only when spawned neurons measurably recover accuracy and loss).
  - **Claim 2 (Row Communication Verification `R-00..R-07`)**: Audits real within-row vs cross-row activation flux and runtime violations (`NOT VALID` for unconstrained dense networks), plus hard binary row-mask enforcement and 3D/2D Row Communication highlighting.
- **2D/3D Neural Visualization**: Interactive Three.js WebGL and 2D schematic canvas with deterministic IDs (`L-001`, `N-0784`, `C-00001`), layer isolation/collapse, row focus filtering, unit search, live neuron-growth animation, and active pathway highlighting.
- **Neuron Trace (`z = Wx + b`, `a = f(z)`)**: Inspect exact weights, bias, incoming tensor values, downstream connections, copy-paste neuron prompts, and historical activation curves.
- **Research Experiment Engine**:
  - Experiment 001: Self-Healing Neural Networks via modular patch layers (structural damage + FGSM/PGD).
  - Experiment 002: Dynamic Neural Growth.
  - Experiment 003: Neural Pruning & Structural Rewiring.
  - Experiment 004: Communication Constraints (structural & runtime violation detection + hard mask enforcement).
  - Experiment 005: Transformer Analysis.
  - Experiment 006: Paper Hypothesis Validation (Desperation Neurogenesis + Row-Wise Communication Benchmark).
- **Recording & Replay Studio**: Capture timestamped inference and telemetry timelines with markers and interactive replay.

## Local Installation & Running

### 1. Backend (Python 3.12+)

```powershell
cd backend
pip install -r requirements.txt
python scripts/init_models.py
uvicorn app.main:app --host 127.0.0.1 --port 8000
```

### 2. Frontend (Node 20+)

```powershell
cd frontend
npm install
npm run dev
```

Or run both together on Windows:

```powershell
.\run_dev.ps1
```

Open `http://127.0.0.1:3000`.

## Running Automated Tests

```powershell
cd backend
pytest -q

cd ../frontend
npm run typecheck
npm test
```

## Documentation

- [Architecture](docs/ARCHITECTURE.md)
- [API Specification](docs/API.md)
- [Implementation Plan](docs/IMPLEMENTATION_PLAN.md)
