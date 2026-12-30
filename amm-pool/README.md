# @veyll/amm-pool

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-curve DEX engine (constant-product, StableSwap, concentrated liquidity ticks, limit positions, LP fee accounting).

## Installation

```bash
loom add @veyll/amm-pool@1.0.0
```

## Composed Dependencies

- `@veyll/amm-invariants`
- `@veyll/conservation`
- `@veyll/rational`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PositivePoolReserves` | `forall t: PoolReserveX(t) > 0 && PoolReserveY(t) > 0` |
| `ConstantProductNonDecreasing` | `forall t: PoolReserveX(t) * PoolReserveY(t) >= PoolInvariantK(t)` |
| `NonNegativeLpAndFees` | `forall t: TotalLpSupply(t) >= 0 && ProtocolFeesX(t) >= 0 && ProtocolFeesY(t) >= 0` |
| `TickWithinBounds` | `forall t: CurrentTick(t) >= -887272 && CurrentTick(t) <= 887272` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
