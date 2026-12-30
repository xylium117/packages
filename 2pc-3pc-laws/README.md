# @veyll/2pc-3pc-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Two-Phase and Three-Phase Commit laws: all-commit-or-all-abort, durable vote preconditions, non-blocking pre-commit timeouts, coordinator failover safety, and orphan-tx resolution.

## Installation

```bash
loom add @veyll/2pc-3pc-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `AllCommitOrAllAbort` | `forall t: (CommitCount(t) == 0 && AbortCount(t) == ParticipantCount(t)) \|\| (AbortCount(t) == 0 && CommitCount(t) == ParticipantCount(t)) \|\| (CommitCount(t) == 0 && AbortCount(t) == 0)` |
| `DurableVotePrecondition` | `forall t: CommitCount(t) == 0 \|\| (DurableYesVotes(t) >= ParticipantCount(t) && DurableNoVotes(t) == 0)` |
| `ThreePcPreCommitBeforeCommit` | `forall t: CommitCount(t) == 0 \|\| PreCommitAcked(t) >= ParticipantCount(t)` |
| `CoordinatorEpochMonotonic` | `forall t: CoordinatorEpoch(t) >= PrevCoordinatorEpoch(t)` |
| `OrphanTxResolved` | `forall t: OrphanTxUnresolved(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
