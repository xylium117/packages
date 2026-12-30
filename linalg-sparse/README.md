# @veyll/linalg-sparse

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

CSR/CSC sparse matrix engine with Conjugate Gradient, GMRES, BiCGSTAB, and incomplete LU preconditioners

## Installation

```bash
loom add @veyll/linalg-sparse@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SolverItersNonNeg` | `forall t: SolverIters(t) >= 0` |
| `ActiveRowsNonNeg` | `forall t: ActiveRows(t) >= 0` |
| `ConvergenceFlagValid` | `forall t: LastConverged(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
