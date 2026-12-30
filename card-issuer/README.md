# @veyll/card-issuer

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Card authorization state machine, hold/capture/chargeback lifecycle, velocity limits, MCC rules, and clearing settlement files.

## Installation

```bash
loom add @veyll/card-issuer@1.0.0
```

## Composed Dependencies

- `@veyll/ledger`
- `@veyll/rate-limits`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `HoldsWithinBalance` | `forall t: CardHoldsTotal(t) <= CardBalanceTotal(t)` |
| `NonNegativeHolds` | `forall t: CardHoldsTotal(t) >= 0` |
| `NonNegativeSettled` | `forall t: CardSettledTotal(t) >= 0` |
| `VelocityWithinLimit` | `forall t: CardVelocityWindowAmt(t) <= CardVelocityLimit(t)` |
| `ChargebackBounded` | `forall t: CardChargebackTotal(t) <= CardSettledTotal(t)` |
| `MonotonicCardTick` | `forall t: CardTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
