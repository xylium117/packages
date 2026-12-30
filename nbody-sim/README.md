# @veyll/nbody-sim

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic gravitational & molecular N-body simulator (direct Verlet, Barnes-Hut octree, and energy/momentum drift audits).

## Installation

```bash
loom add @veyll/nbody-sim@1.0.0
```

## Composed Dependencies

- `@core/rtree-spatial`
- `@veyll/energy-laws`
- `@veyll/symplectic`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSimSteps` | `forall t: SimSteps(t) >= 0` |
| `EnergyDriftBounded` | `forall t: EnergyDriftMicro(t) <= MaxEnergyDriftMicro(t)` |
| `MomentumConserved` | `forall t: MomentumDriftMicro(t) <= MaxMomentumDriftMicro(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
