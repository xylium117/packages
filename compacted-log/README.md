# @veyll/compacted-log

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Key-compacted append-only log engine with segment rotation, sparse offset indexes, tombstone retention, and crash-safe recovery

## Installation

```bash
loom add @veyll/compacted-log@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicOffsets` | `forall t: HeadOffset(t) >= 0` |
| `ValidActiveSegment` | `forall t: ActiveSegment(t) >= 0 && ActiveSegment(t) < SegmentCount(t)` |
| `BoundedTombstoneRetention` | `forall t: RetentionMs(t) >= 0` |
| `NonNegativeBytes` | `forall t: TotalBytes(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
