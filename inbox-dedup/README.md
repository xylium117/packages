# @veyll/inbox-dedup

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Idempotent message deduplicator with sliding nonce windows, BLAKE3 payload-hash verification, conflicting-retry detection, and TTL compaction.

## Installation

```bash
loom add @veyll/inbox-dedup@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeEntries` | `forall t: DedupEntries(t) >= 0` |
| `NonNegativeConflicts` | `forall t: DedupConflicts(t) >= 0` |
| `NonNegativeFloor` | `forall t: WindowFloorTick(t) >= 0` |
| `NonNegativeCompacted` | `forall t: CompactedCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
