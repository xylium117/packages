# @veyll/linalg-dense

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

General N x M dense linear algebra (LU, Cholesky, QR, SVD, eigen-decomposition, pseudo-inverse) with condition-number checks

## Installation

```bash
loom add @veyll/linalg-dense@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeFactorizations` | `forall t: FactorizationsDone(t) >= 0` |
| `NonNegativeWarnings` | `forall t: IllConditionedWarnings(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
