# @veyll/autodiff

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Forward-mode dual numbers and reverse-mode tape-based automatic differentiation with checkpointing and gradient checks

## Installation

```bash
loom add @veyll/autodiff@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NodesNonNeg` | `forall t: TapeNodesCount(t) >= 0` |
| `PassesNonNeg` | `forall t: BackwardPasses(t) >= 0` |
| `CheckpointsNonNeg` | `forall t: CheckpointsActive(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
