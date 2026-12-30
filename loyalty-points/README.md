# @veyll/loyalty-points

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-tier rewards ledger with FIFO/LIFO expiry, breakage forecasting, partner clearing, and fraud freeze.

## Installation

```bash
loom add @veyll/loyalty-points@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/conservation`
- `@veyll/retention-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PointsConserved` | `forall t: PointsEndBalance(t) == PointsStartBalance(t) + PointsIssued(t) - PointsRedeemed(t) - PointsExpired(t)` |
| `NoNegativeLotRemaining` | `forall t: LotRemainingPoints(t) >= 0` |
| `FrozenAccountNoRedemption` | `forall t: AccountFrozen(t) == 0 \|\| PointsRedeemed(t) == 0` |
| `BreakageBoundedByIssued` | `forall t: ForecastBreakage(t) <= TotalActivePoints(t)` |
| `PartnerClearingBalanced` | `forall t: PartnerSettlementCents(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
