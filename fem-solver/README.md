# @veyll/fem-solver

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

1D/2D linear elastic and heat-transfer finite-element solver with h-refinement, Dirichlet/Neumann boundary conditions, and strain-energy proofs.

## Installation

```bash
loom add @veyll/fem-solver@1.0.0
```

## Composed Dependencies

- `@veyll/energy-laws`
- `@veyll/linalg-sparse`
- `@veyll/unit-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MeshNodesNonNeg` | `forall t: MeshNodes(t) >= 0` |
| `MeshElementsNonNeg` | `forall t: MeshElements(t) >= 0` |
| `EnergyResidualBounded` | `forall t: EnergyResidualMicro(t) <= MaxEnergyResidualMicro(t)` |
| `SolverConvergedFlag` | `forall t: SolverConverged(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
