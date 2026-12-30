# @veyll/mvcc-kv

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Distributed transactional MVCC key-value store with snapshot isolation, SSI conflict detection, WAL, and compaction.

## Installation

```bash
loom add @veyll/mvcc-kv@1.0.0
```

## Composed Dependencies

- `@core/lsm-temporal`
- `@veyll/hlc-clock`
- `@veyll/two-phase-commit`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeActiveTxns` | `forall t: ActiveTxns(t) >= 0` |
| `NonNegativeCommittedTxns` | `forall t: CommittedTxns(t) >= 0` |
| `NonNegativeAbortedTxns` | `forall t: AbortedTxns(t) >= 0` |
| `NonNegativeWalSeq` | `forall t: WalSeq(t) >= 0` |
| `NonNegativeGcWatermark` | `forall t: GcWatermark(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
