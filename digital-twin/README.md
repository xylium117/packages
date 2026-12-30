# @veyll/digital-twin

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Replayable IoT/industrial digital-twin engine with sensor fusion, Kalman state tracking, drift detection, predictive maintenance, and trace export.

## Installation

```bash
loom add @veyll/digital-twin@1.0.0
```

## Composed Dependencies

- `@core/temporal-map`
- `@veyll/kalman-filter`
- `@veyll/sla-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TwinTickNonNeg` | `forall t: TwinTick(t) >= 0` |
| `SensorsNonNeg` | `forall t: ActiveSensors(t) >= 0` |
| `DriftWithinCap` | `forall t: DriftScoreMilli(t) >= 0 && DriftScoreMilli(t) <= MaxDriftMilli(t)` |
| `HealthBounded` | `forall t: HealthScoreBps(t) >= 0 && HealthScoreBps(t) <= 10000` |
| `LatencyWithinSla` | `forall t: SlaLatencyMs(t) >= 0 && SlaLatencyMs(t) <= SlaLatencyCapMs(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
