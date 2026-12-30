# @veyll/backpressure-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Backpressure and flow-control laws: bounded buffer non-overflow, high/low watermark hysteresis, priority drop ordering, fair queue weighting, and producer/consumer flow credit invariants.

## Installation

```bash
loom add @veyll/backpressure-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `BufferNonOverflow` | `forall t: BufferOccupancy(t) >= 0 && BufferOccupancy(t) <= BufferCapacity(t)` |
| `WatermarkOrdering` | `forall t: LowWatermark(t) >= 0 && LowWatermark(t) < HighWatermark(t) && HighWatermark(t) <= BufferCapacity(t)` |
| `HighWatermarkTriggersBackpressure` | `forall t: !(BufferOccupancy(t) >= HighWatermark(t) && BackpressureActive(t) == 0)` |
| `LowWatermarkReleasesBackpressure` | `forall t: !(BufferOccupancy(t) <= LowWatermark(t) && BackpressureActive(t) == 1)` |
| `HysteresisBandPreserved` | `forall t: !(BufferOccupancy(t) > LowWatermark(t) && BufferOccupancy(t) < HighWatermark(t) && BackpressureActive(t) != PrevBackpressureActive(t))` |
| `FlowCreditConservation` | `forall t: FlowCredits(t) >= 0 && FlowCredits(t) + InFlightItems(t) <= BufferCapacity(t)` |
| `PriorityDropOrdering` | `forall t: !(DroppedPriority(t) > MinQueuedPriority(t))` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
