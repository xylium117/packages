# @core/lsm-temporal

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic log-structured merge-tree with memtable, SSTable formatting, Bloom guards, leveled/tiered compaction, WAL replay, and tick-versioned keys.

## Installation

```bash
loom add @core/lsm-temporal@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: LsmTick(t) >= 0` |
| `NonNegativeWalSeq` | `forall t: WalSeq(t) >= 0` |
| `NonNegativeMemtable` | `forall t: MemtableCount(t) >= 0` |
| `NonNegativeSst` | `forall t: SstCount(t) >= 0` |
| `NonNegativeLiveKeys` | `forall t: LiveKeyEstimate(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
