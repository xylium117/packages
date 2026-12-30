# @veyll/fx-router

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Smart multi-hop FX and liquidity aggregation router with quote expiration, slippage guards, and split execution.

## Installation

```bash
loom add @veyll/fx-router@1.0.0
```

## Composed Dependencies

- `@veyll/dijkstra`
- `@veyll/fx-arbitrage`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SlippageWithinGuard` | `forall t: RealizedSlippageBps(t) <= MaxSlippageBps(t)` |
| `QuoteFreshnessValid` | `forall t: ExecutionTimeMs(t) <= QuoteExpiryMs(t)` |
| `SplitSumMatchesOrder` | `forall t: TotalSplitInput(t) == OrderAmount(t)` |
| `PositiveOutputAmount` | `forall t: QuotedOutput(t) >= 0` |
| `NoNegativeLiquidity` | `forall t: VenueLiquidity(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
