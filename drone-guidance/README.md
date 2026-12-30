# @veyll/drone-guidance

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

3D trajectory planning, geofencing, collision-avoidance envelopes, quaternion attitude control, and battery-return failsafes.

## Installation

```bash
loom add @veyll/drone-guidance@1.0.0
```

## Composed Dependencies

- `@veyll/kalman-filter`
- `@veyll/quaternion`
- `@veyll/robotics-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeGuidanceTicks` | `forall t: GuidanceTicks(t) >= 0` |
| `ZeroGeofenceBreaches` | `forall t: GeofenceBreaches(t) == 0` |
| `ZeroCollisionViolations` | `forall t: CollisionViolations(t) == 0` |
| `BatteryReserveMaintained` | `forall t: BatteryReservePct(t) >= MinBatteryReservePct(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
