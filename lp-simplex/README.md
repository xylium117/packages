# @veyll/lp-simplex

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic two-phase and revised Simplex LP solver with Bland's anti-cycling rule and duality certificates

## Installation

```bash
loom add @veyll/lp-simplex@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePivots` | `forall t: SimplexPivots(t) >= 0` |
| `ValidPhase` | `forall t: SimplexPhase(t) >= 1 && SimplexPhase(t) <= 2` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
