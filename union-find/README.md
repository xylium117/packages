# @veyll/union-find

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Disjoint-set union with rollback/undo stack, weighted potentials, and dynamic connectivity queries

## Installation

```bash
loom add @veyll/union-find@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeUnions` | `forall t: DsuUnions(t) >= 0` |
| `NonNegativeRollbacks` | `forall t: DsuRollbacks(t) >= 0` |
| `NonNegativeComponents` | `forall t: ComponentCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
