# @veyll/risk-var

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Historical, parametric, and Monte Carlo VaR/ES (Expected Shortfall), Kupiec/Basel III backtesting, and factor stress engine.

## Installation

```bash
loom add @veyll/risk-var@1.0.0
```

## Composed Dependencies

- `@veyll/basel-iii-rules`
- `@veyll/linalg-dense`
- `@veyll/monte-carlo`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicRiskTick` | `forall t: RiskTick(t) >= 0` |
| `NonNegativeVar` | `forall t: VarBps(t) >= 0` |
| `EsDominatesVar` | `forall t: EsBps(t) >= VarBps(t)` |
| `NonNegativeExceptions` | `forall t: BacktestExceptions(t) >= 0` |
| `BaselFloorEnforced` | `forall t: BaselMultiplierBps(t) >= 30000` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
