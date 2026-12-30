# @veyll/margin-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Portfolio margin, SPAN-style scenario matrices, cross-margin offsets, initial/maintenance tiers, intraday call deadlines, and liquidation cascades.

## Installation

```bash
loom add @veyll/margin-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `EquityAboveMaintenance` | `forall t: AccountEquity(t) >= MaintenanceMargin(t)` |
| `InitialMarginOnOpen` | `forall t: NewTradeMarginRequired(t) <= AvailableExcessMargin(t)` |
| `MaintenanceBelowInitial` | `forall t: MaintenanceMargin(t) <= InitialMargin(t)` |
| `CrossMarginOffsetBounded` | `forall t: CrossMarginOffset(t) <= MaxOffsetCap(t)` |
| `SpanWorstLossCovered` | `forall t: AccountEquity(t) >= SpanWorstCaseLoss(t)` |
| `IntradayCallDeadlineRespected` | `forall t: MarginCallAgeTicks(t) <= MaxCallGraceTicks(t)` |
| `LiquidationStepBounded` | `forall t: LiquidatedNotional(t) <= MaxLiquidationPerTick(t)` |
| `PostLiquidationSolvent` | `forall t: PostLiquidationEquity(t) >= 0` |
| `LeverageCeilingRespected` | `forall t: GrossNotional(t) <= AccountEquity(t) * MaxLeverageFactor(t)` |
| `ConcentrationAddOnCovered` | `forall t: TotalMarginRequired(t) >= BaseMargin(t) + ConcentrationAddOn(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
