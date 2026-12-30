# @veyll/crdt-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

CRDT join-semilattice laws (commutativity, associativity, idempotence), inflationary state growth, delta-mutator equivalence, and tombstone convergence.

## Installation

```bash
loom add @veyll/crdt-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SemilatticeCommutative` | `forall t: JoinAB(t) == JoinBA(t)` |
| `SemilatticeAssociative` | `forall t: JoinAssocLeft(t) == JoinAssocRight(t)` |
| `SemilatticeIdempotent` | `forall t: SelfJoin(t) == StateSize(t)` |
| `InflationaryGrowth` | `forall t: StateSize(t) >= PrevStateSize(t)` |
| `DeltaMutatorEquivalence` | `forall t: DeltaApplied(t) == FullMerge(t)` |
| `TombstoneMonotonicity` | `forall t: TombstoneCount(t) >= PrevTombstoneCount(t)` |
| `CausalClockJoinUpperBound` | `forall t: MergedClock(t) >= ClockA(t) && MergedClock(t) >= ClockB(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
