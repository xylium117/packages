# @veyll/shard-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Sharding & range-partitioning laws: disjoint complete key-range partitioning, zero dual-ownership during live splits/merges, routing-table monotonicity, and replica-placement anti-affinity.

## Installation

```bash
loom add @veyll/shard-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `CompleteKeyCoverage` | `forall t: CoverageGaps(t) == 0` |
| `DisjointShardRanges` | `forall t: RangeOverlaps(t) == 0` |
| `ZeroDualOwnership` | `forall t: DualOwnershipCount(t) == 0` |
| `RoutingEpochMonotonic` | `forall t: RoutingEpoch(t) >= PrevRoutingEpoch(t)` |
| `ReplicaAntiAffinity` | `forall t: AffinityViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
