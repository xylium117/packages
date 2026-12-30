# @veyll/ledger

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-currency, multi-entity double-entry core banking ledger with accrual schedules, holds, reversals, and IFRS/GAAP export.

## Installation

```bash
loom add @veyll/ledger@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/conservation`
- `@veyll/double-entry`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TrialBalanceBalanced` | `forall t: LedgerTotalDebits(t) == LedgerTotalCredits(t)` |
| `AccountingEquationHolds` | `forall t: LedgerAssets(t) == LedgerLiabilities(t) + LedgerEquity(t) + LedgerNetIncome(t)` |
| `HoldsWithinBalance` | `forall t: LedgerTotalHolds(t) <= LedgerAssets(t)` |
| `NonNegativeHolds` | `forall t: LedgerTotalHolds(t) >= 0` |
| `MonotonicLedgerTick` | `forall t: LedgerTick(t) >= 0` |
| `ReversalConservation` | `forall t: LedgerAuditValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
