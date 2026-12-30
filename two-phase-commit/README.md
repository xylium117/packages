# @veyll/two-phase-commit

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Reversible 2PC coordinator & participant state machines with SagaLog WAL, presumed-abort/commit variants, and heuristic recovery.

## Installation

```bash
loom add @veyll/two-phase-commit@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidCoordPhase` | `forall t: CoordPhase(t) >= 0 && CoordPhase(t) <= 5` |
| `NonNegativeVotes` | `forall t: YesVotes(t) >= 0 && NoVotes(t) >= 0` |
| `AtomicCommitInvariant` | `forall t: CoordPhase(t) != 2 \|\| (NoVotes(t) == 0 && YesVotes(t) >= ParticipantTotal(t))` |
| `NonNegativeWal` | `forall t: WalEntries(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
