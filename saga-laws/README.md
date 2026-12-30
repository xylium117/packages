# @veyll/saga-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Saga orchestration laws: pivot-transaction boundaries, compensatable vs. retryable step classification, reverse-order compensation completeness, and semantic isolation.

## Installation

```bash
loom add @veyll/saga-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `AtMostOnePivot` | `forall t: PivotCount(t) <= 1` |
| `CompensationCompleteness` | `forall t: SagaAborted(t) == 0 \|\| CompensatedSteps(t) == AppliedBeforeAbort(t)` |
| `ReverseOrderPreserved` | `forall t: ReverseOrderViolations(t) == 0` |
| `SemanticIsolationPreserved` | `forall t: DirtyReadLeaks(t) == 0` |
| `RetryableStepsComplete` | `forall t: SagaCommitted(t) == 0 \|\| RetryableUnfinished(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
