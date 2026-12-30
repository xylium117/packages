# @veyll/orbital-mission

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-body mission planner: Hohmann and bi-elliptic transfers, Lambert solver, gravity assists, and station-keeping propellant budgets.

## Installation

```bash
loom add @veyll/orbital-mission@1.0.0
```

## Composed Dependencies

- `@veyll/interval-arith`
- `@veyll/orbital-laws`
- `@veyll/symplectic`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MissionBurnsNonNeg` | `forall t: MissionBurns(t) >= 0` |
| `DeltaVBudgetSafe` | `forall t: TotalDeltaVMps(t) <= MaxDeltaVMps(t)` |
| `PropellantRemainingNonNeg` | `forall t: PropellantKg(t) >= 0` |
| `PeriapsisCorridorSafe` | `forall t: MinPeriapsisAltKm(t) >= SafeAltFloorKm(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
