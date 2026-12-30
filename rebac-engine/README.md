# @veyll/rebac-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Zanzibar-style relationship-based authorization (ReBAC) graph engine with check, expand, list-objects, zookie consistency tokens, and deterministic LRU caching.

## Installation

```bash
loom add @veyll/rebac-engine@1.0.0
```

## Composed Dependencies

- `@core/lru-deterministic`
- `@veyll/access-policy`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `RebacPathRequired` | `forall t: UnverifiedRebacGrant(t) == 0` |
| `ZookieMonotonic` | `forall t: CurrentZookie(t) >= 0` |
| `BoundedTraversalDepth` | `forall t: TraversalDepth(t) <= MaxTraversalDepth(t)` |
| `CacheBoundedCapacity` | `forall t: CacheEntries(t) <= MaxCacheCapacity(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
