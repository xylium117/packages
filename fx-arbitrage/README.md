# @veyll/fx-arbitrage

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Triangular and multi-hop FX no-arbitrage envelopes, bid-ask spread monotonicity, quote staleness deadlines, cross-rate consistency, and settlement netting laws.

## Installation

```bash
loom add @veyll/fx-arbitrage@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `BidAskMonotonic` | `forall t: BidQuote(t) > 0 && BidQuote(t) <= AskQuote(t)` |
| `MidWithinSpread` | `forall t: MidQuote(t) >= BidQuote(t) && MidQuote(t) <= AskQuote(t)` |
| `TriangularNoArbitrage` | `forall t: TriProduct(t) <= 10000 + FeeEnvelope(t)` |
| `QuoteFreshnessDeadline` | `forall t: QuoteAgeMs(t) >= 0 && QuoteAgeMs(t) <= MaxStaleMs(t)` |
| `CrossRateConsistency` | `forall t: CrossRateDiff(t) >= 0 && CrossRateDiff(t) <= MaxCrossDiff(t)` |
| `SettlementNettingConserved` | `forall t: NetSettlement(t) == GrossReceivable(t) - GrossPayable(t)` |
| `PositiveHopCount` | `forall t: ActiveHopCount(t) >= 1` |
| `NonNegativeFeeEnvelope` | `forall t: FeeEnvelope(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
