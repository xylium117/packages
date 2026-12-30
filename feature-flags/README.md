# @veyll/feature-flags

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic percentage rollouts, sticky bucketing, prerequisite DAGs, A/B guardrail gates, and instant rollback.

## Installation

```bash
loom add @veyll/feature-flags@1.0.0
```

## Composed Dependencies

- `@core/temporal-map`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeFlags` | `forall t: ActiveFlags(t) >= 0` |
| `NonNegativeEnabled` | `forall t: EnabledFlags(t) >= 0` |
| `EnabledBound` | `forall t: EnabledFlags(t) <= ActiveFlags(t)` |
| `NonNegativeRollbacks` | `forall t: RollbacksTriggered(t) >= 0` |
| `NonNegativeBreaches` | `forall t: GuardrailBreaches(t) >= 0` |
| `NonNegativeEvals` | `forall t: EvaluationsTotal(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
