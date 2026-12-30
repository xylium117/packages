# @veyll/replication-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Election safety, leader append-only, log matching, leader completeness, state-machine safety, and lagging-replica catch-up bounds.

## Installation

```bash
loom add @veyll/replication-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ElectionSafety` | `forall t: ElectedLeadersInTerm(t) <= 1 && ElectedLeadersInTerm(t) >= 0` |
| `LeaderAppendOnly` | `forall t: LeaderLogLen(t) >= PrevLeaderLogLen(t)` |
| `LogMatchingProperty` | `forall t: LogMatchMismatches(t) == 0` |
| `LeaderCompleteness` | `forall t: MissingCommittedEntries(t) == 0` |
| `StateMachineSafety` | `forall t: StateMachineDivergence(t) == 0` |
| `ReplicaLagBounded` | `forall t: LeaderCommitIndex(t) - ReplicaAppliedIndex(t) <= MaxReplicaLag(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
