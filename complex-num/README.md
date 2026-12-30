# @veyll/complex-num

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic complex algebra, transcendental functions, Mobius transforms, and Durand-Kerner/Aberth-Ehrlich polynomial root finders

## Installation

```bash
loom add @veyll/complex-num@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `RootEvalsNonNeg` | `forall t: RootEvalCount(t) >= 0` |
| `DegreeNonNeg` | `forall t: ActiveDegree(t) >= 0` |
| `ResidualScaledNonNeg` | `forall t: LastResidualScaled(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
