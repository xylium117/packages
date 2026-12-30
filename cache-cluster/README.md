# @veyll/cache-cluster

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Sharded distributed cache with consistent hashing, read-through/write-behind, stampede coalescing, and hot-key replication.

## Installation

```bash
loom add @veyll/cache-cluster@1.0.0
```

## Composed Dependencies

- `@core/bloom-deterministic`
- `@core/lru-deterministic`
- `@veyll/consistent-hash`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeCachedKeys` | `forall t: TotalCachedKeys(t) >= 0` |
| `NonNegativeDirtyKeys` | `forall t: DirtyWriteBehindKeys(t) >= 0` |
| `NonNegativeCoalesced` | `forall t: CoalescedRequests(t) >= 0` |
| `NonNegativeHotReplicas` | `forall t: HotKeyReplicas(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
