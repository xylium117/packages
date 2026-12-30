# @veyll/rate-limiter

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Distributed multi-tier rate limiter (Token Bucket, GCRA, Sliding-Window Log) with tenant quota floors, shared burst borrowing, and CRDT G-Counter global sync.

## Installation

```bash
loom add @veyll/rate-limiter@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/crdt-sets`
- `@veyll/rate-limits`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TokenBucketBounded` | `forall t: BucketTokens(t) >= 0 && BucketTokens(t) <= BucketCapacity(t)` |
| `GcraTatValid` | `forall t: GcraTat(t) >= 0` |
| `SlidingWindowCap` | `forall t: WindowRequests(t) <= WindowLimit(t)` |
| `TenantShareConserved` | `forall t: SharedPoolUsed(t) <= SharedPoolCap(t)` |
| `TenantFloorGuaranteed` | `forall t: TenantReserved(t) >= TenantMinQuota(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
