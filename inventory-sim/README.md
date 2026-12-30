# @veyll/inventory-sim

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-echelon supply-chain inventory simulator with lead-time uncertainty, (s, Q) / (R, S) policies, bullwhip analysis, and stockout Monte Carlo.

## Installation

```bash
loom add @veyll/inventory-sim@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/monte-carlo`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DayNonNeg` | `forall t: SimDay(t) >= 0` |
| `OnHandNonNeg` | `forall t: TotalOnHand(t) >= 0` |
| `InTransitNonNeg` | `forall t: TotalInTransit(t) >= 0` |
| `BackordersNonNeg` | `forall t: CumulativeBackorders(t) >= 0` |
| `FillRateBounded` | `forall t: FillRateBps(t) >= 0 && FillRateBps(t) <= 10000` |
| `BullwhipPositive` | `forall t: BullwhipRatioMilli(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
