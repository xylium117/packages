# @veyll/bond-pricing

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Yield curves, bootstrapping, duration/convexity, OAS, cashflow discounting, and accrued-interest pricing engine.

## Installation

```bash
loom add @veyll/bond-pricing@1.0.0
```

## Composed Dependencies

- `@veyll/interest-laws`
- `@veyll/linalg-dense`
- `@veyll/rational`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `CleanPlusAccruedEqualsDirty` | `forall t: DirtyPriceCents(t) == CleanPriceCents(t) + AccruedInterestCents(t)` |
| `AccruedInterestNonNegative` | `forall t: AccruedInterestCents(t) >= 0` |
| `DiscountFactorBounded` | `forall t: DiscountFactorPpm(t) > 0 && DiscountFactorPpm(t) <= 1000000` |
| `DurationNonNegative` | `forall t: MacaulayDurationMillis(t) >= 0` |
| `ConvexityPositiveForOptionFree` | `forall t: OptionFreeFlag(t) == 0 \|\| ConvexityMillis(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
