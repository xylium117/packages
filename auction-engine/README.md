# @veyll/auction-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

English, Dutch, Vickrey, sealed-bid, and combinatorial auctions with anti-sniping, reserve prices, and collusion checks.

## Installation

```bash
loom add @veyll/auction-engine@1.0.0
```

## Composed Dependencies

- `@core/priority-timeline`
- `@veyll/deadline-rules`
- `@veyll/uniqueness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ClearingExceedsReserve` | `forall t: ClearingPrice(t) == 0 \|\| ClearingPrice(t) >= ReservePrice(t)` |
| `AntiSnipingExtensionBounded` | `forall t: ExtendedDeadlineMs(t) >= BaseDeadlineMs(t)` |
| `VickreySecondPrice` | `forall t: SecondPricePaid(t) <= WinningBid(t)` |
| `UniqueWinnerAssigned` | `forall t: WinnerCount(t) <= 1` |
| `NoCollusionCleared` | `forall t: CollusionFlagged(t) == 0 \|\| AuctionCleared(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
