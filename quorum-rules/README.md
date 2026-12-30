# @veyll/quorum-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Crash-fault (2f+1), Byzantine (3f+1), flexible/grid quorums, weighted voting, epoch reconfiguration safety, and single-commit-per-term axioms.

## Installation

```bash
loom add @veyll/quorum-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `CrashFaultIntersection` | `forall t: 2 * CrashQuorumSize(t) > CrashClusterSize(t)` |
| `ByzantineFaultTolerance` | `forall t: BftClusterSize(t) >= 3 * BftFaultBound(t) + 1 && BftQuorumSize(t) >= 2 * BftFaultBound(t) + 1` |
| `FlexibleQuorumOverlap` | `forall t: ReadQuorumWeight(t) + WriteQuorumWeight(t) > TotalClusterWeight(t) && 2 * WriteQuorumWeight(t) > TotalClusterWeight(t)` |
| `EpochMonotonicity` | `forall t: EpochNumber(t) >= PrevEpochNumber(t)` |
| `JointReconfigSafety` | `forall t: JointOldApprovals(t) >= JointOldThreshold(t) && JointNewApprovals(t) >= JointNewThreshold(t)` |
| `SingleCommitPerTerm` | `forall t: CommitsInTerm(t) <= 1 && CommitsInTerm(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
