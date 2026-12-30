# @veyll/interval-arith

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Directed-rounding interval arithmetic, affine arithmetic, Taylor models, and verified root enclosure solvers

## Installation

```bash
loom add @veyll/interval-arith@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeEnclosures` | `forall t: VerifiedEnclosures(t) >= 0` |
| `NonNegativeSubdivisions` | `forall t: SubdivisionSteps(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
