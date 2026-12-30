# @veyll/iac-planner

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Infrastructure-as-code dependency graph planner with drift detection, distributed state locking, blast-radius analysis, and safe rollbacks.

## Installation

```bash
loom add @veyll/iac-planner@1.0.0
```

## Composed Dependencies

- `@veyll/diff-myers`
- `@veyll/distributed-lock`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `AcyclicDependencyGraph` | `forall t: CycleCount(t) == 0` |
| `SingleActiveStateLock` | `forall t: ActiveLockOwners(t) <= 1` |
| `BlastRadiusBounded` | `forall t: BlastRadiusCount(t) <= MaxBlastRadius(t)` |
| `RollbackRestoresSnapshot` | `forall t: UnrestoredRollbacks(t) == 0` |
| `ZeroUnplannedApply` | `forall t: UnplannedApplies(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
