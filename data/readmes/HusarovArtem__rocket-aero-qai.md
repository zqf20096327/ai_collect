<div align="center">

# rocket-aero-qai

### Rocket Aerodynamics Engineering — Classical Flight Mechanics, AI-Accelerated Surrogate Modeling, and Quantum-Inspired Design Optimization

*A verified C++ Barrowman-method aerodynamics core and point-mass flight simulator, a PyTorch surrogate model, and a rigorously benchmarked quantum-vs-classical design-optimization study.*

![status](https://img.shields.io/badge/status-in%20progress-yellow)
![phase](https://img.shields.io/badge/phase-A%20%7C%20tooling%20bootstrap-blue)
![progress](https://img.shields.io/badge/progress-2%2F40%20steps-orange)
![cpp](https://img.shields.io/badge/C%2B%2B-20-00599C)
![python](https://img.shields.io/badge/python-3.11%2B-3776AB)
![bindings](https://img.shields.io/badge/bindings-pybind11-informational)

</div>

---

## 📖 Overview

An aerospace engineering R&D project: an independently implemented,
rigorously verified rocket aerodynamics and flight-performance model
(not a validated flight-certification tool), extended with machine
learning surrogate modeling and quantum / quantum-inspired combinatorial
optimization for design-space search.

The project benchmarks three competing optimization strategies against
a shared objective — classical numerical optimization, an AI-surrogate-
accelerated Bayesian search, and a QUBO-based solver (simulated
annealing **and** real QAOA on a Qiskit simulator) — for low drag at a
required stability margin, and reports an honest, apples-to-apples
comparison of solution quality and computational cost.

> **Guiding question:** for a Barrowman-style rocket-shape design
> problem, how do a cheap AI surrogate, an exact-but-slow classical
> optimizer, a quantum-inspired annealer, and real QAOA actually compare
> — on solution quality *and* wall-clock — when none of them get to
> cheat with real CFD or real quantum hardware?

It is deliberately **not** a CFD-accurate, 6-DOF rocket simulator and
**not** a claim of quantum advantage — see
[Scope & assumptions](#-scope--assumptions).

## 🧭 Table of contents

- [Overview](#-overview)
- [Progress](#-progress)
- [Architecture](#-architecture)
- [Tech stack](#-tech-stack)
- [Scope & assumptions](#-scope--assumptions)
- [Running it](#-running-it)
- [Where to read more](#-where-to-read-more)

## 📊 Progress

**2 / 40 steps done — Phase A (tooling bootstrap) in progress.**

```
Phase A  Setup & tooling               ███░░░░░░░░░░░░░░░░░ 2/7
Phase B  Barrowman aero core (C++)     ░░░░░░░░░░░░░░░░░░░░ 0/11
Phase C  Atmosphere & trajectory       ░░░░░░░░░░░░░░░░░░░░ 0/5
Phase D  Honest datasets               ░░░░░░░░░░░░░░░░░░░░ 0/3
Phase E  AI surrogate & search         ░░░░░░░░░░░░░░░░░░░░ 0/4
Phase F  Quantum / quantum-inspired    ░░░░░░░░░░░░░░░░░░░░ 0/4
Phase G  Experiments & final demo      ░░░░░░░░░░░░░░░░░░░░ 0/3
Phase H  Docs & contribution polish    ░░░░░░░░░░░░░░░░░░░░ 0/3
```

Full step-by-step log with verification details: [`PROGRESS.md`](PROGRESS.md)
(live, canonical — checkboxes are only ticked after a step is actually
retyped, built, and verified).

## 🏗️ Architecture

```
rocket-aero-qai/
├── CMakeLists.txt            # builds aero_core (C++ lib) + _aero_core (pybind11 module)
├── pyproject.toml            # scikit-build-core backend
├── cpp/
│   ├── include/aero/         # headers: hello.hpp, (later) geometry.hpp, barrowman.hpp, atmosphere.hpp, flight.hpp
│   ├── src/                  # .cpp implementations
│   └── tests/                # Catch2 unit tests (AERO_BUILD_TESTS=ON)
├── bindings/
│   └── aero_core_bindings.cpp  # pybind11 module definition
├── python/rocket_aero_qai/   # Python package (imports the compiled extension)
│   ├── ml/                   # Phase E: surrogate model, training
│   ├── quantum/              # Phase F: QUBO formulation, annealer, QAOA
│   └── optimization/         # Phase E/G: grid/Bayesian search baselines
├── scripts/steps/            # per-step manual verification scripts
├── configs/                  # YAML: design-space bounds, optimizer settings
├── data/                     # generated datasets (gitignored, seed recorded)
├── experiments/               # strategy-comparison runners (Phase G)
├── docs/assumptions.md       # physical/model/tooling assumptions
└── tests/python/              # pytest suite for the Python layer
```

Design principle: the C++ physics core never depends on the ML/quantum
layers, and the optimization strategies (grid, Bayesian, annealer, QAOA)
are swappable against the *same* objective function — so none of them
can quietly cheat by changing what's being optimized.

## 🛠️ Tech stack

| Tool | Role |
| --- | --- |
| **C++20** | aerodynamics core (geometry, Barrowman method, atmosphere, point-mass flight) |
| **pybind11** | C++ ↔ Python bindings |
| **CMake + scikit-build-core** | build system / Python packaging |
| **Catch2** | C++ unit tests |
| **NumPy / SciPy / Matplotlib** | numerics, plots |
| **PyTorch / scikit-learn** | AI surrogate model (Phase E) |
| **Optuna** | Bayesian design search (Phase E) |
| **dimod / dwave-neal** | classical/quantum-*inspired* QUBO annealing (Phase F) |
| **Qiskit + Aer** | real QAOA circuits, simulator backend (Phase F) |
| **pytest** | Python test suite |

No MATLAB — see [`docs/assumptions.md`](docs/assumptions.md) for why.

## 🎯 Scope & assumptions

**Included:** Barrowman-method nosecone/body/fin aerodynamics, static
margin, 3-DOF point-mass flight to apogee, an honest (synthetic-data)
AI surrogate, a real QAOA-on-simulator vs. classical-annealer vs.
Bayesian-search comparison on a shared design-optimization objective.

**Explicitly excluded (by design, not yet):**
- No CFD, no wind-tunnel data, no real flight telemetry
- No 6-DOF attitude dynamics (stretch goal)
- No real quantum hardware — QAOA runs on Qiskit Aer only, and this
  project makes no quantum-advantage claim
- No transonic/supersonic drag correction in the baseline (stretch goal)

Full rationale: [`docs/assumptions.md`](docs/assumptions.md).

## ▶️ Running it

```bash
python -m venv .venv && source .venv/bin/activate
pip install -e ".[dev]"
pytest tests/python -v

# C++ unit tests (optional):
cmake -S . -B build -DAERO_BUILD_TESTS=ON
cmake --build build
ctest --test-dir build
```

## 📚 Where to read more

| File | Contents |
| --- | --- |
| [`PROGRESS.md`](PROGRESS.md) | Canonical, live step-by-step log |
| [`docs/assumptions.md`](docs/assumptions.md) | Physical/model/tooling assumptions |

---

<div align="center">

*An aerospace engineering project in classical aerodynamics, AI surrogate modeling, and quantum-inspired optimization — built and verified one step at a time.*

</div>
