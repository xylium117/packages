# @veyll/max-flow

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Dinic, Push-Relabel, Edmonds-Karp, min-cost max-flow, and circulation-with-demands network flow solvers

## Installation

```bash
loom add @veyll/max-flow@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTotalFlow` | `forall t: TotalFlow(t) >= 0` |
| `NonNegativeAugmentations` | `forall t: Augmentations(t) >= 0` |
| `NonNegativeRelabels` | `forall t: Relabels(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
