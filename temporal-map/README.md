# @core/temporal-map

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Persistent tick-indexed KV engine with path-copying, structural sharing, O(log T) get_at(k, t), range scans, diffs, snapshots, compaction, and rollback (~>).

## Installation

```bash
loom add @core/temporal-map@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicTick` | `forall t: MapTick(t) >= 0` |
| `VersionCountConsistent` | `forall t: VersionCount(t) >= EntryCount(t)` |
| `NonNegativeEntries` | `forall t: EntryCount(t) >= 0` |
| `SnapshotIntegrity` | `forall t: MapSnapshotValid(t) == 1` |
| `CompactionPreservesLatest` | `forall t: CompactedLatestPreserved(t) == 1` |
| `RollbackBoundsTick` | `forall t: MapTick(t) >= RollbackFloor(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
