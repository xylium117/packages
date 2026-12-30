# @veyll/order-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Price-time and pro-rata priority laws, non-crossed book invariants, self-trade prevention, lot and tick size alignment, auction collar bands, and circuit halts.

## Installation

```bash
loom add @veyll/order-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonCrossedBook` | `forall t: BestBid(t) < BestAsk(t)` |
| `PositiveBookPrices` | `forall t: BestBid(t) > 0 && BestAsk(t) > 0` |
| `AuctionCollarUpper` | `forall t: OrderPrice(t) * 10000 <= ReferencePrice(t) * (10000 + CollarBandBps(t))` |
| `AuctionCollarLower` | `forall t: OrderPrice(t) * 10000 >= ReferencePrice(t) * (10000 - CollarBandBps(t))` |
| `TickSizeAligned` | `forall t: OrderPrice(t) % TickSize(t) == 0` |
| `LotSizeAligned` | `forall t: OrderQty(t) > 0 && OrderQty(t) % LotSize(t) == 0` |
| `CircuitStateBinary` | `forall t: CircuitHalted(t) == 0 \|\| CircuitHalted(t) == 1` |
| `SelfTradeInvariant` | `forall t: SelfTradePrevented(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
