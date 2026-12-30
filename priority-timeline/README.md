# @core/priority-timeline

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic discrete-event scheduler supporting calendar queues, pairing/binary heaps, tie-breaking (tick, priority, seq_id), cancellation, and rescheduling.

## Installation

```bash
loom add @core/priority-timeline@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicSimTick` | `forall t: SimTick(t) >= 0` |
| `NonNegativePending` | `forall t: PendingEvents(t) >= 0` |
| `NonNegativeDispatched` | `forall t: DispatchedEvents(t) >= 0` |
| `NonNegativeCancelled` | `forall t: CancelledEvents(t) >= 0` |
| `PositiveSeqId` | `forall t: NextSeqId(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
