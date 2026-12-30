# @core/bitemporal-log

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Full valid-time x transaction-time bitemporal database strand supporting as_of, as_between, retroactive corrections, audit diffs, and point-in-time joins.

## Installation

```bash
loom add @core/bitemporal-log@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicTxClock` | `forall t: TxClock(t) >= 0` |
| `NonNegativeActiveFacts` | `forall t: ActiveFactCount(t) >= 0` |
| `TotalFactsDominateActive` | `forall t: TotalFactCount(t) >= ActiveFactCount(t)` |
| `NonNegativeCorrections` | `forall t: CorrectionCount(t) >= 0` |
| `AuditIntegrityHolds` | `forall t: AuditIntegrity(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
