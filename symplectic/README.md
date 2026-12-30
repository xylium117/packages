# @veyll/symplectic

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Full symplectic & geometric ODE integrator suite: Velocity Verlet, Leapfrog, Forest-Ruth, Yoshida 4th/6th/8th order, and Implicit Midpoint with Hamiltonian drift bounds.

## Installation

```bash
loom add @veyll/symplectic@1.0.0
```

## Composed Dependencies

- `@veyll/energy-laws`
- `@veyll/linalg-dense`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSteps` | `forall t: IntegrationSteps(t) >= 0` |
| `SymplecticDriftBounded` | `forall t: EnergyDriftMicro(t) <= MaxDriftMicro(t)` |
| `PositiveStepSize` | `forall t: StepSizeMicro(t) >= 1` |
| `JacobianDetPreserved` | `forall t: PhaseVolumeErrorMicro(t) <= MaxVolumeErrorMicro(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
