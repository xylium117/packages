# @veyll/uuid-det

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Seeded deterministic UUIDv4/v7/v8, ULID, and Snowflake-tick ID generators with monotonic collision-free guarantees.

## Installation

```bash
loom add @veyll/uuid-det@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: IdTick(t) >= 0` |
| `NonNegativeCount` | `forall t: GeneratedCount(t) >= 0` |
| `NonNegativeTimestamp` | `forall t: LastTimestampMs(t) >= 0` |
| `ValidSeq` | `forall t: MonotonicSeq(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
