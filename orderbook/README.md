# @veyll/orderbook

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Institutional CLOB matching engine (limit/market/IOC/FOK/iceberg/stop orders, auctions, halts, STP, L2/L3 market-data feed).

## Installation

```bash
loom add @veyll/orderbook@1.0.0
```

## Composed Dependencies

- `@core/priority-timeline`
- `@veyll/conservation`
- `@veyll/order-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonCrossedBook` | `forall t: BestBidPx(t) < BestAskPx(t)` |
| `BookHaltedBinary` | `forall t: BookHalted(t) == 0 \|\| BookHalted(t) == 1` |
| `NonNegativeBookQty` | `forall t: TotalBidQty(t) >= 0 && TotalAskQty(t) >= 0 && ExecutedQty(t) >= 0` |
| `PositiveOrderSeq` | `forall t: NextOrderSeq(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
