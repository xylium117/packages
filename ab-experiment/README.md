# @veyll/ab-experiment

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic A/B experimentation platform: hash bucketing, CUPED variance reduction, sequential SPRT, Bonferroni & Benjamini-Hochberg FDR, SRM detection, and power calculators.

## Installation

```bash
loom add @veyll/ab-experiment@1.0.0
```

## Composed Dependencies

- `@veyll/ml-fairness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeAssignments` | `forall t: TotalAssignments(t) >= 0` |
| `SrmHealthy` | `forall t: SrmMismatchDetected(t) == 0` |
| `FdrLevelValid` | `forall t: FdrAlphaBps(t) >= 1 && FdrAlphaBps(t) <= 5000` |
| `MinGroupSampleSizeMet` | `forall t: MinArmCount(t) >= RequiredArmCount(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
