# @veyll/monte-carlo

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Variance-reduced reproducible Monte Carlo simulation framework: antithetic variates, control variates, Latin hypercube sampling, Sobol QMC, and Metropolis-Hastings MCMC.

## Installation

```bash
loom add @veyll/monte-carlo@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSamples` | `forall t: SamplesDrawn(t) >= 0` |
| `PositiveSeed` | `forall t: RngSeedState(t) >= 1` |
| `VarianceNonNegative` | `forall t: VarianceEstimateMicro(t) >= 0` |
| `AcceptanceCountBounded` | `forall t: McmcAccepted(t) <= McmcProposals(t)` |
| `NonNegativeProposals` | `forall t: McmcProposals(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
