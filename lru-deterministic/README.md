# @core/lru-deterministic

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic LRU, LFU, ARC, and TinyLFU caches with explicit tick tie-breaking, admission control, hit-ratio telemetry, and snapshotting.

## Installation

```bash
loom add @core/lru-deterministic@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: CacheTick(t) >= 0` |
| `NonNegativeEntries` | `forall t: CacheEntries(t) >= 0` |
| `BoundedEntries` | `forall t: CacheEntries(t) <= CacheCapacity(t)` |
| `PositiveCapacity` | `forall t: CacheCapacity(t) >= 1` |
| `NonNegativeHits` | `forall t: CacheHits(t) >= 0` |
| `NonNegativeMisses` | `forall t: CacheMisses(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
