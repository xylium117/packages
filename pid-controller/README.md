# @veyll/pid-controller

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Discrete PID/LQR/MPC control suite with back-calculation anti-windup, derivative filtering, bumpless transfer, and saturation bounds.

## Installation

```bash
loom add @veyll/pid-controller@1.0.0
```

## Composed Dependencies

- `@core/reversible-ring`
- `@veyll/unit-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeControlSteps` | `forall t: ControlSteps(t) >= 0` |
| `ZeroSaturationViolations` | `forall t: ActuatorSaturationViolations(t) == 0` |
| `NonNegativeWindupEvents` | `forall t: WindupClampedEvents(t) >= 0` |
| `BumplessTransferValid` | `forall t: BumplessSwitchFlag(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
