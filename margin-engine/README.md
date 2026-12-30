# @veyll/margin-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Cross-asset portfolio margin, SPAN stress grids, auto-deleveraging, liquidation waterfall, and insurance fund.

## Installation

```bash
loom add @veyll/margin-engine@1.0.0
```

## Composed Dependencies

- `@core/temporal-map`
- `@veyll/collateral-rules`
- `@veyll/margin-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeMarginReqs` | `forall t: InitialMarginReq(t) >= 0 && MaintMarginReq(t) >= 0` |
| `MaintLeqInitial` | `forall t: MaintMarginReq(t) <= InitialMarginReq(t)` |
| `NonNegativeInsurance` | `forall t: InsuranceFund(t) >= 0` |
| `NonNegativeLiqAdl` | `forall t: LiquidatedCount(t) >= 0 && AdlEvents(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
