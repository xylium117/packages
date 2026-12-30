# @veyll/rate-limits

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Token-bucket, leaky-bucket, GCRA, sliding-window log/counter, multi-tenant burst sharing, and cooldown invariants across arbitrary tick resolutions.

## Installation

```bash
loom add @veyll/rate-limits@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TokenBucketBounded` | `forall t: BucketTokens(t) >= 0 && BucketTokens(t) <= BucketCapacity(t)` |
| `LeakyBucketBounded` | `forall t: QueueLevel(t) >= 0 && QueueLevel(t) <= QueueCapacity(t)` |
| `GcraTatValid` | `forall t: GcraTat(t) >= 0` |
| `SlidingWindowCap` | `forall t: WindowRequests(t) <= WindowLimit(t)` |
| `TenantShareConserved` | `forall t: SharedPoolUsed(t) <= SharedPoolCap(t)` |
| `TenantFloorGuaranteed` | `forall t: TenantReserved(t) >= TenantMinQuota(t)` |
| `CooldownRespected` | `forall t: CooldownViolation(t) == 0` |
| `RefillRateNonNegative` | `forall t: RefillPerTick(t) >= 0` |
| `AcceptedCostNonNegative` | `forall t: RequestCost(t) >= 0` |
| `BurstCeilingEnforced` | `forall t: BurstUsed(t) <= BurstMax(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
