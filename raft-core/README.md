# @veyll/raft-core

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Full Raft consensus engine with pre-vote, leader elections, log compaction/snapshots, joint-consensus membership changes, and ReadIndex.

## Installation

```bash
loom add @veyll/raft-core@1.0.0
```

## Composed Dependencies

- `@veyll/leader-lease`
- `@veyll/quorum-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicTerm` | `forall t: RaftCurrentTerm(t) >= RaftPrevTerm(t)` |
| `SingleLeaderPerTerm` | `forall t: RaftLeadersInTerm(t) <= 1 && RaftLeadersInTerm(t) >= 0` |
| `QuorumIntersection` | `forall t: 2 * RaftQuorumSize(t) > RaftClusterSize(t)` |
| `CommitIndexMonotonic` | `forall t: RaftCommitIndex(t) >= RaftPrevCommitIndex(t)` |
| `SnapshotWithinCommit` | `forall t: RaftSnapshotIndex(t) <= RaftCommitIndex(t)` |
| `MonotonicRaftTick` | `forall t: RaftTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
