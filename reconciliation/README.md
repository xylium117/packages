# @veyll/reconciliation

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

High-throughput N-way ledger, bank, and PSP reconciliation engine with fuzzy matching, exception workflows, and audit trails.

## Installation

```bash
loom add @veyll/reconciliation@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/diff-myers`
- `@veyll/double-entry`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MatchedVarianceWithinTolerance` | `forall t: MatchedAmountDiff(t) <= MatchToleranceCents(t)` |
| `ReconciledCountBounded` | `forall t: MatchedCount(t) <= TotalLedgerEntries(t)` |
| `UnmatchedExceptionsTracked` | `forall t: OpenExceptions(t) + ResolvedExceptions(t) >= 0` |
| `AuditTrailAppendOnly` | `forall t: AuditEntryCount(t) >= PreviousAuditCount(t)` |
| `NetBreakZeroWhenClean` | `forall t: OpenExceptions(t) > 0 \|\| UnreconciledBreakCents(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
