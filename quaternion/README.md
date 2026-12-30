# @veyll/quaternion

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Unit quaternions, dual quaternions, SLERP/SQUAD interpolation, Euler conversions, and SE(3) rigid-body kinematics

## Installation

```bash
loom add @veyll/quaternion@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `StepsNonNeg` | `forall t: KinematicSteps(t) >= 0` |
| `UpdatesNonNeg` | `forall t: PoseUpdates(t) >= 0` |
| `UnitNormValid` | `forall t: UnitNormStatus(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
