# @veyll/settlement-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

T+0/T+1/T+2 DvP and PvP finality windows, fail-to-deliver penalties, corporate action adjustments, cutoff calendars, and irrevocable finality invariants.

## Installation

```bash
loom add @veyll/settlement-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SettlementAfterTrade` | `forall t: SettlementTick(t) >= TradeTick(t)` |
| `SettlementCycleBounded` | `forall t: SettlementCycle(t) >= 0 && SettlementCycle(t) <= 2` |
| `DvPAtomicParity` | `forall t: DvPMatched(t) == 0 \|\| CashDelivered(t) == AssetDelivered(t)` |
| `FinalityIrrevocable` | `forall t: Finalized(t) == 0 \|\| Finalized(t) == 1` |
| `FtdPenaltyNonNegative` | `forall t: FtdPenaltyAccrued(t) >= 0 && FailDays(t) >= 0` |
| `CutoffWindowRespected` | `forall t: SubmissionTick(t) <= CutoffTick(t)` |
| `NonNegativeDelivered` | `forall t: CashDelivered(t) >= 0 && AssetDelivered(t) >= 0` |
| `CorpActionBounded` | `forall t: CorpActionAdj(t) >= -1000000` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
