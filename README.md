# Fixed-Income Valuation & Demand Elasticity Engine

Deterministic fixed-income pricing, risk-sensitivity (`DV01`, duration, convexity), and institutional demand-elasticity engine built with 28-digit `decimal.Decimal` arithmetic.

## Architecture Overview

```text
  [CLI / Benchmark Runner: bond_engine.main & bond_engine.benchmark]
                 |                                |
                 v                                v
  [Conventions & Schedules]              [Demand Elasticity]
   - 30/360 US, 30E/360, ACT/360          - Isoelastic Demand Curve
   - ACT/365F, ACT/ACT ISDA               - Piecewise Order-Book Depth
   - Following / Preceding Rolls          - Point & Arc Elasticity
   - Short & Long Front Stubs             - Market-Clearing (P*, YTM*)
                 |                                |
                 +---------------+----------------+
                                 v
                  [Deterministic DCF Pricer]
                   - Accrued Interest & Clean/Dirty Price
                   - Macaulay / Modified Duration, Convexity, DV01
                   - Hybrid Newton-Raphson + Brent YTM Solver
```

## Core Capabilities

- **Exact Day-Count & Roll Conventions (`conventions.py`, `schedule.py`)**: Supports `30/360 US`, `30E/360` (Eurobond), `ACT/360`, `ACT/365F`, and `ACT/ACT ISDA` with `UNADJUSTED`, `FOLLOWING`, `MODIFIED_FOLLOWING`, `PRECEDING`, and `MODIFIED_PRECEDING` business-day rolls.
- **Discount-Factor Recurrence (`pricer.py`)**: Evaluates $P_{\text{dirty}}(y) = \sum_{i=0}^{N-1} CF_i (1 + y/m)^{-t_i}$ via $df_i = df_{i-1} / (1 + y/m)$, avoiding $N-1$ `pow()` calls while preserving 28-digit `Decimal` precision.
- **Risk & YTM Inversion (`pricer.py`)**: Computes accrued interest, clean/dirty price, Macaulay/modified duration, convexity, and analytical `DV01` ($P_{\text{dirty}} \cdot D_{\text{mod}} \cdot 10^{-4}$). Solves YTM with analytical Newton-Raphson and a pure-`Decimal` Brent fallback.
- **Institutional Demand Elasticity (`elasticity.py`)**: Models isoelastic and piecewise-linear order-book demand curves, computing point elasticity, symmetric arc elasticity, yield-spread sensitivity, and clearing $(P^*, y^*)$.

## Quick Start

Run the full test suite, sample portfolio valuation, elasticity scenarios, and 50,000-bond benchmark in one command:

```bash
make run
```

Or run via Docker (`python:3.12-slim`):

```bash
docker build -t yubi-bond-engine . && docker run --rm yubi-bond-engine
```

Additional targets:
- `make test` — Execute `pytest -v`
- `make benchmark` — Run `python -m bond_engine.main`
- `make docker-run` — Build and run the container
