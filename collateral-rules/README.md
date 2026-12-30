# @veyll/collateral-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Over-collateralization ratios, dynamic haircut curves, wrong-way risk caps, rehypothecation limits, LTV liquidation triggers, and substitution legality.

## Installation

```bash
loom add @veyll/collateral-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `OverCollateralized` | `forall t: EffectiveCollateral(t) * 10000 >= DebtNotional(t) * MinOcRatioBps(t)` |
| `HaircutBounded` | `forall t: HaircutBps(t) >= 0 && HaircutBps(t) <= 10000` |
| `EffectiveCollateralConserved` | `forall t: EffectiveCollateral(t) <= CollateralMarketValue(t)` |
| `WrongWayRiskCapped` | `forall t: WrongWayExposure(t) >= 0 && WrongWayExposure(t) <= WrongWayCap(t)` |
| `RehypothecationCapped` | `forall t: RehypothecatedAmount(t) >= 0 && RehypothecatedAmount(t) <= RehypothecationLimit(t)` |
| `LtvBelowLiquidation` | `forall t: CurrentLtvBps(t) >= 0 && CurrentLtvBps(t) < LiquidationLtvBps(t)` |
| `NonNegativeDebt` | `forall t: DebtNotional(t) >= 0 && CollateralMarketValue(t) >= 0` |
| `SubstitutionNonDegrading` | `forall t: SubstitutionDelta(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
