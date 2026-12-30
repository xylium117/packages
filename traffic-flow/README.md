# @veyll/traffic-flow

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Microscopic IDM car-following and macroscopic intersection signal-optimization simulator with fairness and queue bounds.

## Installation

```bash
loom add @veyll/traffic-flow@1.0.0
```

## Composed Dependencies

- `@veyll/backpressure-laws`
- `@veyll/fairness-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TickNonNeg` | `forall t: SimTick(t) >= 0` |
| `VehiclesNonNeg` | `forall t: TotalVehicles(t) >= 0` |
| `QueueBounded` | `forall t: MaxQueueLen(t) >= 0 && MaxQueueLen(t) <= QueueCap(t)` |
| `FairnessBounded` | `forall t: FairnessGapBps(t) >= 0 && FairnessGapBps(t) <= MaxFairnessGapBps(t)` |
| `MinGreenRespected` | `forall t: ActiveGreenTicks(t) >= MinGreenTicks(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
