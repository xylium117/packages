# @veyll/sql-planner

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic relational query optimizer with predicate pushdown, cardinality bounds, cost-based join ordering, and explain plans.

## Installation

```bash
loom add @veyll/sql-planner@1.0.0
```

## Composed Dependencies

- `@veyll/columnar-frame`
- `@veyll/query-parser`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PlannedOperatorsNonNeg` | `forall t: PlannedOperators(t) >= 0` |
| `EstimatedCostBounded` | `forall t: PlanCostUnits(t) <= MaxPlanCostUnits(t)` |
| `CardinalityBoundsValid` | `forall t: EstRowsMin(t) <= EstRowsMax(t)` |
| `PushdownAppliedNonNeg` | `forall t: PushedPredicates(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
