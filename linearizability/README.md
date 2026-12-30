# @veyll/linearizability

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Single linearization-point witnesses, real-time precedence, sequential specification conformance, strict serializability, and snapshot isolation axioms.

## Installation

```bash
loom add @veyll/linearizability@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `LinearizationPointInInterval` | `forall t: LinTick(t) >= InvokeTick(t) && LinTick(t) < ResponseTick(t)` |
| `RealTimePrecedence` | `forall t: PrecedingLinTick(t) < FollowingLinTick(t)` |
| `SingleLinearizationWitness` | `forall t: LinPointCount(t) == 1` |
| `StrictSerializabilityOrder` | `forall t: TxCommitTick(t) >= TxStartTick(t) && TxCommitTick(t) >= PrevCommittedTxEnd(t)` |
| `SnapshotIsolationNoWriteConflict` | `forall t: SnapshotTick(t) <= TxStartTick(t) && ConcurrentWriteConflicts(t) == 0` |
| `SequentialRegisterConserved` | `forall t: ObservedRegisterValue(t) == ExpectedSeqValue(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
