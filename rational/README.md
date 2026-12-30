# @veyll/rational

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Arbitrary-precision exact p/q rational and big-integer arithmetic with continued-fraction approximation

## Installation

```bash
loom add @veyll/rational@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeOps` | `forall t: ExactOpsCount(t) >= 0` |
| `NonNegativeReductions` | `forall t: ReductionCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
