# @veyll/canary-controller

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Automated SLO-gated progressive delivery controller (blue/green, canary, shadow) with statistical rollback triggers.

## Installation

```bash
loom add @veyll/canary-controller@1.0.0
```

## Composed Dependencies

- `@veyll/ab-experiment`
- `@veyll/sla-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidCanaryTraffic` | `forall t: CanaryTrafficPct(t) >= 0 && CanaryTrafficPct(t) <= 100` |
| `ValidRolloutPhase` | `forall t: RolloutPhaseCode(t) >= 0 && RolloutPhaseCode(t) <= 3` |
| `NonNegativeSloBreaches` | `forall t: SloBreachCount(t) >= 0` |
| `NonNegativeRollbacks` | `forall t: RollbackCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
