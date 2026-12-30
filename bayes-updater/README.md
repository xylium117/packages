# @veyll/bayes-updater

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Discrete, conjugate, variational, and particle-filter Bayesian inference engine with credible-interval and prior normalization checks.

## Installation

```bash
loom add @veyll/bayes-updater@1.0.0
```

## Composed Dependencies

- `@veyll/ml-fairness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `StepNonNeg` | `forall t: UpdateStep(t) >= 0` |
| `PriorNormalized` | `forall t: PriorSumMicro(t) >= 999000 && PriorSumMicro(t) <= 1001000` |
| `PosteriorNormalized` | `forall t: PosteriorSumMicro(t) >= 999000 && PosteriorSumMicro(t) <= 1001000` |
| `EssAboveFloor` | `forall t: EffectiveSampleSize(t) >= MinEssThreshold(t)` |
| `ParityBounded` | `forall t: ParityGapBps(t) >= 0 && ParityGapBps(t) <= MaxParityGapBps(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
