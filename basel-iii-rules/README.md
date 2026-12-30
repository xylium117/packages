# @veyll/basel-iii-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Basel III CET1/Tier 1/Total capital ratios, LCR/NSFR liquidity coverage rules, leverage ratio ceilings, RWA monotonicity, and stress-test bounds.

## Installation

```bash
loom add @veyll/basel-iii-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `Cet1RatioMinimum` | `forall t: Cet1Bps(t) >= 450` |
| `Tier1RatioMinimum` | `forall t: Tier1Bps(t) >= 600` |
| `TotalCapitalRatioMinimum` | `forall t: TotalCapitalBps(t) >= 800` |
| `CapitalBufferSatisfied` | `forall t: Cet1Bps(t) >= 450 + CapitalConservationBufferBps(t) + GsibSurchargeBps(t)` |
| `LcrCoverageMinimum` | `forall t: LcrBps(t) >= 10000` |
| `NsfrFundingMinimum` | `forall t: NsfrBps(t) >= 10000` |
| `LeverageRatioMinimum` | `forall t: LeverageBps(t) >= 300` |
| `RwaMonotonicity` | `forall t: RwaAfterShock(t) >= RwaBaseline(t)` |
| `StressTestCet1Floor` | `forall t: StressedCet1Bps(t) >= 450` |
| `TierHierarchyOrdered` | `forall t: Cet1Amount(t) <= Tier1Amount(t) && Tier1Amount(t) <= TotalCapitalAmount(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
