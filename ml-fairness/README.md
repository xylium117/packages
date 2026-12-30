# @veyll/ml-fairness

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Demographic parity, equalized odds, equal opportunity, predictive calibration, differential privacy epsilon-delta budgets, and monotonicity constraints.

## Installation

```bash
loom add @veyll/ml-fairness@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DemographicParityBounded` | `forall t: DemographicParityGapBps(t) <= MaxParityGapBps(t)` |
| `EqualizedOddsTprBounded` | `forall t: TprGapBps(t) <= MaxEqOddsGapBps(t)` |
| `EqualizedOddsFprBounded` | `forall t: FprGapBps(t) <= MaxEqOddsGapBps(t)` |
| `CalibrationErrorBounded` | `forall t: CalibrationGapBps(t) <= MaxCalGapBps(t)` |
| `DpEpsilonBudgetRespected` | `forall t: EpsilonSpentMicro(t) <= EpsilonBudgetMicro(t)` |
| `DpDeltaBudgetRespected` | `forall t: DeltaSpentNano(t) <= DeltaBudgetNano(t)` |
| `EpsilonNonNegative` | `forall t: EpsilonSpentMicro(t) >= 0` |
| `DeltaNonNegative` | `forall t: DeltaSpentNano(t) >= 0` |
| `MonotonicityViolationsZero` | `forall t: MonotonicityViolations(t) == 0` |
| `MinGroupSampleSizeMet` | `forall t: MinGroupCount(t) >= RequiredGroupCount(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
