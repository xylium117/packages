# @veyll/robotics-bounds

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Joint position/velocity/acceleration/jerk limits, torque envelopes, workspace collision-clearance margins, singularity avoidance, and e-stop laws.

## Installation

```bash
loom add @veyll/robotics-bounds@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `JointPosWithinLimits` | `forall t: JointPosMrad(t) >= JointMinMrad(t) && JointPosMrad(t) <= JointMaxMrad(t)` |
| `JointVelBounded` | `forall t: JointSpeedMradS(t) <= JointMaxSpeedMradS(t)` |
| `JointAccelBounded` | `forall t: JointAccelMradS2(t) <= JointMaxAccelMradS2(t)` |
| `JointJerkBounded` | `forall t: JointJerkMradS3(t) <= JointMaxJerkMradS3(t)` |
| `TorqueEnvelopeRespected` | `forall t: JointTorqueMnm(t) <= JointMaxTorqueMnm(t)` |
| `WorkspaceClearanceSafe` | `forall t: ObstacleClearanceMm(t) >= MinClearanceMm(t)` |
| `SingularityMarginSafe` | `forall t: ManipulabilityDetScaled(t) >= MinManipulabilityScaled(t)` |
| `EStopZeroVelocity` | `forall t: EStopEngaged(t) == 0 \|\| JointSpeedMradS(t) == 0` |
| `EStopZeroTorque` | `forall t: EStopEngaged(t) == 0 \|\| JointTorqueMnm(t) == 0` |
| `StoppingDistanceSafe` | `forall t: BrakingDistanceMm(t) <= ObstacleClearanceMm(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
