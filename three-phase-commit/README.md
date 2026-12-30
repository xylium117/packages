# @veyll/three-phase-commit

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Non-blocking 3PC protocol strand with pre-commit quorum timeouts, coordinator failover, and partition-heal reconciliation.

## Installation

```bash
loom add @veyll/three-phase-commit@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidThreePhaseStep` | `forall t: ThreePhaseStep(t) >= 0 && ThreePhaseStep(t) <= 4` |
| `NonNegativePreCommitAcks` | `forall t: PreCommitAcks(t) >= 0` |
| `PositiveCoordEpoch` | `forall t: CoordinatorEpoch(t) >= 1` |
| `CommitRequiresPreCommit` | `forall t: ThreePhaseStep(t) != 3 \|\| PreCommitAcks(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
