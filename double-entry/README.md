# @veyll/double-entry

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

GAAP/IFRS multi-currency chart of accounts, intercompany eliminations, FX revaluation laws, accrual reversal invariants, and 400+ audit counterexample specs.

## Installation

```bash
loom add @veyll/double-entry@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TrialBalanceZero` | `forall t: TotalDebits(t) == TotalCredits(t)` |
| `AccountingEquation` | `forall t: Assets(t) == Liabilities(t) + Equity(t) + NetIncome(t)` |
| `JournalEntryBalanced` | `forall t: EntryDebits(t) == EntryCredits(t)` |
| `NonNegativePosting` | `forall t: PostingAmount(t) >= 0` |
| `CurrencyMatchRequired` | `forall t: EntryCurrencyLines(t) >= 1` |
| `IntercompanyEliminationZero` | `forall t: IntercompanyNet(t) == 0` |
| `FxRevaluationConserved` | `forall t: FxGainLoss(t) == RevaluedFunctional(t) - CarryingFunctional(t)` |
| `AccrualReversalExact` | `forall t: AccrualOpening(t) + AccrualReversal(t) == 0` |
| `PeriodCloseRetainedEarnings` | `forall t: ClosingEquity(t) == OpeningEquity(t) + NetIncome(t) - Dividends(t)` |
| `ContraAccountPolarity` | `forall t: ContraSign(t) <= 0` |
| `SubledgerControlReconciled` | `forall t: ControlAccount(t) == SubledgerSum(t)` |
| `PostingPeriodOpen` | `forall t: PeriodClosed(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
