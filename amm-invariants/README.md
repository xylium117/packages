# @veyll/amm-invariants

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Constant-product (xy=k), StableSwap amplification curves, concentrated-liquidity tick math bounds, LP share conservation, and TWAP manipulation ceilings.

## Installation

```bash
loom add @veyll/amm-invariants@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ConstantProductNonDecreasing` | `forall t: ReserveX(t) * ReserveY(t) >= InvariantK(t)` |
| `PositiveReserves` | `forall t: ReserveX(t) > 0 && ReserveY(t) > 0` |
| `LpSharesNonNegative` | `forall t: TotalLpShares(t) >= 0` |
| `TickBoundsOrdered` | `forall t: TickLower(t) < TickUpper(t)` |
| `TickWithinProtocolBounds` | `forall t: TickCurrent(t) >= -887272 && TickCurrent(t) <= 887272` |
| `TwapDeviationBounded` | `forall t: SpotPriceBps(t) - TwapPriceBps(t) <= MaxTwapDevBps(t) && TwapPriceBps(t) - SpotPriceBps(t) <= MaxTwapDevBps(t)` |
| `PositiveInvariantK` | `forall t: InvariantK(t) > 0` |
| `PositiveTwapCeiling` | `forall t: MaxTwapDevBps(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
