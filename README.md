# PS3: Does More Recent Data Lead to a Better Portfolio?

*CHEME 5660 · Cornell University · Fall 2026 · Advanced track · Julia*

Global minimum-variance (GMV) portfolios over 8 stocks, estimated on two windows: a long one (2014–2025) and a short, recent one (2025 only). Each window gives a long-only portfolio and a shorts-allowed one. All of them are then held through the first half of 2026, with short-borrowing fees, and compared against an equal-weight portfolio and a 5% benchmark. A multi-asset GBM model estimates each portfolio's probability of beating the benchmark.

## What I implemented (`src/Advanced.jl`)

| Function | What it does |
|:--|:--|
| `estimate_inputs` | Estimates expected growth rates and the covariance matrix from a price window |
| `minimum_variance_weights` | Closed-form GMV weights (shorts allowed) and long-only GMV weights |
| `portfolio_path` | Wealth path of a fixed-weight portfolio over 2026 |
| `borrowing_costs` | Fees on short positions at a given borrowing rate |
| `build_magbm` | Multi-asset GBM model fitted to the estimation window |
| `benchmark_probability` | Simulated probability of beating the 5% benchmark |

## Key results

- **Short windows over-short.** The 2025 shorts-allowed portfolio has a short exposure of 11.4% (AMD and GS), 13 times the 2014–2025 one (0.8%, AMD only). With only 249 observations for 36 covariance entries, `Σ̂⁻¹` amplifies estimation noise.
- **Lower estimated risk did not hold up.** The 2025 shorts-allowed portfolio realized the highest risk (2.39 against an estimated 1.73) and was the only GMV portfolio to finish below the benchmark (USD 10,027 against 10,253).
- **It was the holdings, not the fees.** Holdings explain about 97–99% of the shorts-allowed shortfall. Borrowing fees accrue only on the short value and were small (USD 2–20).
- **The model was overconfident.** The 2025 model gave the shorts-allowed portfolio a 90.8% probability of success, and it failed. The lowest-variance portfolio never had the highest modeled success probability, because GMV ignores growth.

Best realized outcome among GMV portfolios: **2014–2025 long-only** (lowest realized risk and highest wealth, USD 11,433). Equal weight ended higher (USD 12,679) but with much more risk. Full analysis in [`responses/Advanced.md`](responses/Advanced.md).

## Repository layout

```
src/Advanced.jl          my implementation
responses/Advanced.md    full written analysis (3 questions)
results/                 allocations, risk, fees, wealth paths, probabilities, Report.md
data/                    daily prices 2014–2025 and 2026
docs/                    the assignment's mathematical companion (PDF)
ASSIGNMENT.md            original assignment statement
```

## Run it

Requires Julia 1.12.

```bash
julia --project=. --startup-file=no -e 'using Pkg; Pkg.instantiate()'
julia --project=. --startup-file=no check_submission.jl
```

All 32 public tests pass.

## Credits

Assignment, data, support code, tests, mathematical companion and the `VLQuantitativeFinancePackage` are by Prof. Jeffrey Varner (Varner Lab, Cornell). My contribution is the implementation in `src/Advanced.jl` and the analysis in `responses/Advanced.md`.
