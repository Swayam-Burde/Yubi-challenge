**Submission Header:** Problem 1 - High-Precision Bond Pricing Engine

**Candidate Name:** Swayam Burde

**Institution & Roll Identifier:** VIT Bhopal University | 23BAI10606

**GitHub Repository Link:** https://github.com/Swayam-Burde/Yubi-challenge

**Target Commit Hash:** b04adabcc3dfb1b5697099486b1e234ea953b07b

---

## 1. Problem Definition
Fixed-income valuation engines must price heterogeneous debt instruments deterministically across varying day-count rules, coupon frequencies, business-day rolls, and stub periods, while also modeling institutional demand elasticity. Standard `float64` arithmetic introduces cumulative rounding drift in accrued interest and multi-period discounting, and naive YTM root-finders can fail on distressed or negative-yield bonds.

## 2. Solution Approach with usecase
**Workflow:**
1. Construct an immutable `BondSpec` specifying notional, coupon, issue/maturity dates, frequency, day-count, and business-day convention.
2. `schedule.py` builds chronological `CashFlow` periods backward from maturity, handling EOM alignment, business-day rolls, and short/long front stubs.
3. `pricer.py` computes accrued interest, dirty/clean price, Macaulay/modified duration, convexity, `DV01`, and solves YTM from clean or dirty price.
4. `elasticity.py` evaluates institutional demand curves (isoelastic or piecewise order-book) under price and supply shocks to compute elasticity and clearing $(P^*, y^*)$.

**Trade-off:** Using 28-digit `decimal.Decimal` instead of IEEE-754 `float64` sacrifices raw C-level vector speed for exact accounting parity and zero float leakage.

## 3. User Interface Design wherever applicable
A deterministic CLI (`python -m bond_engine.main` / `make run`) executes the automated `pytest` suite, values a 4-bond sample portfolio (`EURO-SNR-2031`, `SOV-ZCB-2030`, `FIN-STUB-2028`, `HY-SUB-2029`) with `DV01` and YTM round-trip error, prints elasticity scenarios, and runs a 50,000-bond throughput benchmark.

## 4. System Architecture & Technical Approach
- **Models & Conventions (`models.py`, `conventions.py`):** Frozen `dataclass` models enforce input invariants at construction. Exact `Decimal` day-count fractions (`30/360 US`, `30E/360`, `ACT/360`, `ACT/365F`, `ACT/ACT ISDA`) and `FOLLOWING`/`PRECEDING` roll variants run inside a 28-digit `localcontext`.
- **DCF & Hybrid YTM Solver (`pricer.py`):** Dirty price $P(y) = \sum CF_i (1 + y/m)^{-t_i}$ uses an iterative discount-factor recurrence $df_i = df_{i-1} / (1 + y/m)$, requiring only one fractional `pow()` per bond, and outputs analytical `DV01`. `solve_ytm` pairs analytical-derivative Newton-Raphson with a pure-`Decimal` Brent fallback on bracket $[y_{\min}, y_{\max}]$.
- **Demand Elasticity (`elasticity.py`):** `ConstantElasticityDemandCurve` and `PiecewiseOrderBookCurve` compute point elasticity, midpoint arc elasticity, yield-spread sensitivity, and clearing $(P^*, y^*)$.

## 5. Invariants, Concurrency & Edge Conditions
- **Invariants:** `Clean + Accrued == Dirty` (`< 10^-12`); par-bond parity (`Coupon == YTM` on coupon dates); `Price(YTM(Price)) == Price` round-trip parity; strict monotonicity ($dP/dy < 0$); analytical `DV01` matching 1bp finite-difference bumps; zero float leakage (`isinstance(x, Decimal)`).
- **Edge Cases:** `settlement >= maturity`, negative yields, `0%` coupon, distressed yields, leap-day EOM rolls (`2028-02-29`), `30E/360` 31st-day clamping, `PRECEDING`/`MODIFIED_PRECEDING` rolls, short/long front stubs, and out-of-depth order-book shocks.
- **Concurrency:** Stateless functions and frozen dataclasses make batch pricing thread- and process-safe.

## 6. Empirical Benchmarks & Performance Metrics
- **Environment:** Python 3.12 (`python:3.12-slim` Docker / local), 28-digit `Decimal` context, `numpy==2.1.3` for latency percentiles.
- **Correctness:** Automated `pytest` suite verifies all financial invariants, convention rules, and `DV01` finite-difference parity.
- **Throughput:** Discount-factor recurrence avoids $N-1$ `Decimal.__pow__` calls per bond, enabling 50,000-bond batch valuation well within the 3-minute execution budget.

## 7. Trade-Off Analysis & Scalability Limits
- **Trade-offs:** Pure-Python `Decimal` guarantees audit-grade determinism and zero C-extension build friction at ~110 us/bond, whereas `float64` arrays would be faster but violate exact accounting parity.
- **10x Scale Bottleneck & Remediation:** At 500,000+ bonds, single-threaded Python execution becomes CPU-bound. Remediation: shard batches across `multiprocessing` workers (leveraging immutable `BondSpec`/`PricingResult`) or move the DCF inner loop to Cython/Rust `decimal128`.

## 8. AI Assistance Audit Log (Mandatory)
- **Tools Used:** Antigravity AI coding assistant for convention extensions, `DV01` integration, test generation, and documentation.
- **Bug Diagnosed & Fixed:** When extending `conventions.py` with `30E/360` and `PRECEDING`/`MODIFIED_PRECEDING` rolls, `MODIFIED_PRECEDING` initially stepped backward across a month boundary without rolling forward when `cur.month != d.month`. Caught during `test_preceding_and_modified_preceding_rolls` on `2025-02-01` (Saturday) and fixed to roll forward to `2025-02-03`.
