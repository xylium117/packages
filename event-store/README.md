# @veyll/event-store

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Production CQRS event store with optimistic concurrency, projection runners, schema upcasters, snapshots, and GDPR crypto-shredding.

## Installation

```bash
loom add @veyll/event-store@1.0.0
```

## Composed Dependencies

- `@veyll/compacted-log`
- `@veyll/replay-cursor`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeGlobalSeq` | `forall t: GlobalSequence(t) >= 0` |
| `NonNegativeSnapshots` | `forall t: SnapshotCount(t) >= 0` |
| `NonNegativeShreddedKeys` | `forall t: ShreddedKeys(t) >= 0` |
| `NonNegativeProjOffset` | `forall t: ProjectionOffset(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
