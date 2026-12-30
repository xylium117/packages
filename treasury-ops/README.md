# @veyll/treasury-ops

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Cash-pooling, automated sweep trees, FX hedging schedules, liquidity forecasting, and payment-rail routing.

## Installation

```bash
loom add @veyll/treasury-ops@1.0.0
```

## Composed Dependencies

- `@veyll/budget-caps`
- `@veyll/conservation`
- `@veyll/max-flow`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PoolConservation` | `forall t: PoolEndBalance(t) == PoolStartBalance(t) + NetInflows(t) - NetOutflows(t)` |
| `SweepTargetMaintained` | `forall t: TargetAccountBalance(t) >= MinOperatingBuffer(t)` |
| `HedgeCoverageBounded` | `forall t: HedgedExposure(t) <= GrossFxExposure(t)` |
| `RailCapacityRespected` | `forall t: RailRoutedAmount(t) <= RailDailyCap(t)` |
| `ForecastLiquidityPositive` | `forall t: ForecastClosingCash(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
