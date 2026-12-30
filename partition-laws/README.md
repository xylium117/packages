# @veyll/partition-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Network partition laws: split-brain impossibility, minority read-only degradation, asymmetric-partition detection, fencing isolation, and quorum-heal convergence.

## Installation

```bash
loom add @veyll/partition-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NoSplitBrainWriters` | `forall t: PrimaryWritable(t) <= 1` |
| `MinorityReadOnly` | `forall t: MinorityWrites(t) == 0` |
| `QuorumIntersectionNonEmpty` | `forall t: (2 * QuorumThreshold(t)) > TotalNodes(t)` |
| `FencingTokenMonotonic` | `forall t: ActiveFenceToken(t) > StaleFenceToken(t)` |
| `AtMostOneActiveLease` | `forall t: ActiveLeaseCount(t) <= 1` |
| `QuorumHealConverged` | `forall t: DivergentReplicasAfterHeal(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
