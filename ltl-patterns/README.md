# @veyll/ltl-patterns

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Full LTL/MTL/CTL specification library: safety, liveness, bounded-horizon Until/Release/LeadsTo, Dwyer property patterns, and minimal counterexample templates.

## Installation

```bash
loom add @veyll/ltl-patterns@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SafetyInvariant` | `forall t: SafetyHolds(t) == 1` |
| `BoundedLiveness` | `forall t: PendingTicks(t) <= MaxResponseTicks(t)` |
| `BoundedUntilHolds` | `forall t: UntilViolated(t) == 0` |
| `ReleaseInvariant` | `forall t: ReleaseViolated(t) == 0` |
| `LeadsToDeadline` | `forall t: LeadsToOverdue(t) == 0` |
| `DwyerAbsenceScope` | `forall t: ForbiddenInScope(t) == 0` |
| `DwyerPrecedenceOrder` | `forall t: EffectWithoutCause(t) == 0` |
| `CtlBranchingInvariant` | `forall t: UnreachableRecovery(t) == 0` |
| `MinimalCounterexampleBounded` | `forall t: CounterexampleDepth(t) >= 0` |
| `MonotonicProgressTick` | `forall t: ProgressCounter(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
