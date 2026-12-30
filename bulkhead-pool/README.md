# @veyll/bulkhead-pool

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-tenant semaphore and queue isolation pool with adaptive concurrency (AIMD, Vegas, Gradient2), fairness tiers, and overload shedding.

## Installation

```bash
loom add @veyll/bulkhead-pool@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeInFlight` | `forall t: PoolInFlight(t) >= 0` |
| `InFlightWithinLimit` | `forall t: PoolInFlight(t) <= PoolLimit(t)` |
| `PositiveLimit` | `forall t: PoolLimit(t) >= 1` |
| `BoundedQueue` | `forall t: PoolQueued(t) >= 0 && PoolQueued(t) <= PoolMaxQueue(t)` |
| `MonotonicShed` | `forall t: PoolShedCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
