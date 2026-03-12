# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

RuView is a WiFi-based human pose estimation and sensing system using Channel State Information (CSI). It has two codebases: Python (`v1/`) and Rust (`rust-port/wifi-densepose-rs/`), plus ESP32 firmware (`firmware/esp32-csi-node/`) and a browser UI (`ui/`).

## Build & Test Commands

### Rust (primary codebase — 16 workspace crates)
```bash
cd rust-port/wifi-densepose-rs

# Full workspace tests (1,300+ tests)
cargo test --workspace --no-default-features

# Single crate check (fast, no GPU)
cargo check -p wifi-densepose-signal --no-default-features

# Single crate tests
cargo test -p wifi-densepose-signal --no-default-features

# Release build
cargo build --release

# Signal processing benchmarks
cargo bench --package wifi-densepose-signal

# WASM build (requires wasm-pack)
wasm-pack build crates/wifi-densepose-wasm --target web --release
```

Note: `wifi-densepose-wasm-edge` is excluded from the workspace (targets `wasm32-unknown-unknown` / `no_std`). Build separately:
```bash
cargo build -p wifi-densepose-wasm-edge --target wasm32-unknown-unknown --release
```

### Python
```bash
# Test suite
cd v1 && python -m pytest tests/ -x -q

# Single test file
cd v1 && python -m pytest tests/test_foo.py -x -q

# Deterministic pipeline proof (Trust Kill Switch)
python v1/data/proof/verify.py

# Regenerate proof hash after numpy/scipy updates
python v1/data/proof/verify.py --generate-hash

# Lint
black --check v1/src/
isort --check v1/src/
flake8 v1/src/
mypy v1/src/
```

### Makefile shortcuts
```bash
make verify           # Trust Kill Switch proof replay
make verify-audit     # Proof + codebase audit for mock/random patterns
make test-rust        # cargo test --workspace
make build-rust       # cargo build --release
make run-api-dev      # Python API with hot-reload (port 8000)
make run-viz          # Serve UI on port 3000
```

### Docker
```bash
docker pull ruvnet/wifi-densepose:latest
docker run -p 3000:3000 ruvnet/wifi-densepose:latest
# Or: make run-docker (uses docker-compose)
```

## Architecture

### Dual Codebase
- **`v1/`** — Python implementation: FastAPI REST API, PyTorch models, CSI processing, CLI (`wifi-densepose` / `wdp`)
- **`rust-port/wifi-densepose-rs/`** — Rust port: 16 workspace crates, Axum API, ONNX/Candle inference, 54K fps signal processing

### Rust Workspace (`rust-port/wifi-densepose-rs/crates/`)

Key crates and their roles:
- **`core`** — Shared types, traits, error types, CSI frame primitives
- **`signal`** — Signal processing pipeline + RuvSense multistatic sensing (14 modules in `src/ruvsense/`)
- **`nn`** — Neural network inference (ONNX, PyTorch/tch, Candle backends)
- **`train`** — Training pipeline with ruvector integration
- **`mat`** — Mass Casualty Assessment Tool (WiFi-Mat) for disaster survivor detection
- **`hardware`** — ESP32 aggregator, TDM protocol, channel hopping
- **`ruvector`** — RuVector integration + cross-viewpoint fusion (`src/viewpoint/`: attention, geometry, coherence, fusion)
- **`desktop`** — Tauri v2 desktop app (node management, OTA, mesh visualization)
- **`sensing-server`** — Lightweight Axum server for WiFi sensing UI
- **`wasm` / `wasm-edge`** — WebAssembly bindings (browser and no_std edge)
- **`vitals`** — Vital sign extraction (breathing, heartbeat) from CSI
- **`wifiscan`** — Multi-BSSID WiFi scanning
- **`cli`** — CLI binary

Crate dependency flow: `core` → `signal` → `nn` → `train`/`mat` → `wasm`/`cli`

### Python Source (`v1/src/`)
- `core/` — CSI processor, phase sanitizer, router interface
- `api/` — FastAPI endpoints
- `hardware/` — Hardware interface layer
- `services/` — Business logic services
- `sensing/` — Sensing mode implementations
- `models/` — ML model definitions
- `database/` — SQLAlchemy + Alembic migrations

### RuvSense Multistatic Sensing (`signal/src/ruvsense/`)
14 specialized modules: multiband fusion, phase alignment, multistatic attention-weighted fusion, coherence gating, 17-keypoint Kalman pose tracker, SVD field model, RF tomography, gesture recognition (DTW), intention detection (pre-movement 200-500ms leads), adversarial signal detection, and more.

### UI (`ui/`)
Static browser frontend: vanilla JS, HTML/CSS. Observatory mode for real-time visualization. Served via `python3 -m http.server 3000 --directory ui` or Docker.

### Firmware (`firmware/esp32-csi-node/`)
ESP32-S3 C firmware for CSI streaming, channel hopping, NVS configuration, TDM protocol.

## Validation Protocol

After significant code changes:
1. `cargo test --workspace --no-default-features` — must pass (0 failures)
2. `python v1/data/proof/verify.py` — must print `VERDICT: PASS`
3. Optionally regenerate witness bundle: `bash scripts/generate-witness-bundle.sh`

The proof system (`v1/data/proof/`) is a Trust Kill Switch: it feeds a deterministic reference signal (1,000 synthetic CSI frames, seed=42) through the production pipeline and verifies the output hash matches `expected_features.sha256`.

## Crate Publishing Order

Must publish in dependency order:
1. `core`, `vitals`, `wifiscan`, `hardware`, `config`, `db` (no internal deps)
2. `signal` (depends on core)
3. `nn`, `ruvector` (workspace only)
4. `train` (depends on signal, nn)
5. `mat` (depends on core, signal, nn)
6. `api`, `sensing-server`, `wasm`, `cli` (downstream)

## Architecture Decisions

57 ADRs in `docs/adr/`. Key decisions:
- ADR-014: SOTA signal processing
- ADR-016: RuVector training pipeline integration
- ADR-024: Contrastive CSI embedding (AETHER)
- ADR-027: Cross-environment domain generalization (MERIDIAN)
- ADR-028: ESP32 capability audit + witness verification
- ADR-029: RuvSense multistatic sensing mode

DDD models in `docs/ddd/` (7 bounded contexts).

## Code Conventions

- **Python**: black (88 chars), isort, flake8, mypy strict mode. Python ≥3.9. Pytest markers: `slow`, `integration`, `unit`, `gpu`, `hardware`, `network`.
- **Rust**: Edition 2021, workspace version `0.3.0`. Use `--no-default-features` for CI (avoids GPU deps like `tch`/`ndarray-linalg`).
- Follow Domain-Driven Design with bounded contexts
- Keep files under 500 lines
- TDD London School (mock-first) for new code

## File Organization

- `docs/adr/` — Architecture Decision Records
- `docs/ddd/` — Domain-Driven Design models
- `rust-port/wifi-densepose-rs/crates/` — Rust workspace crates
- `firmware/esp32-csi-node/main/` — ESP32 C firmware
- `v1/src/` — Python source
- `v1/data/proof/` — Deterministic proof artifacts
- `ui/` — Browser frontend
- `docker/` — Dockerfiles and compose config

## Pre-Merge Checklist

1. Rust tests pass (`cargo test --workspace --no-default-features`)
2. Python proof passes (`python v1/data/proof/verify.py`)
3. Update CHANGELOG.md under `[Unreleased]`
4. Update README.md / CLAUDE.md if scope changed (crate tables, ADR count, etc.)
5. Regenerate witness bundle if tests or proof hash changed
