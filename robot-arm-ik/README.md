# @veyll/robot-arm-ik

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

6-DOF and 7-DOF serial manipulator forward/inverse kinematics, Jacobian singularities, RRT* path planning, and torque envelope checks.

## Installation

```bash
loom add @veyll/robot-arm-ik@1.0.0
```

## Composed Dependencies

- `@veyll/linalg-dense`
- `@veyll/quaternion`
- `@veyll/robotics-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `KinematicsStepsNonNeg` | `forall t: KinematicsSteps(t) >= 0` |
| `JointLimitsValid` | `forall t: JointOutOfRange(t) == 0` |
| `SingularityMarginOk` | `forall t: ManipulabilityMicro(t) >= MinManipulabilityMicro(t)` |
| `TorqueEnvelopeOk` | `forall t: PeakTorqueMnm(t) <= MaxTorqueMnm(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
