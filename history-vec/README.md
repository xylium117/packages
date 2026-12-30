# @core/history-vec

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Persistent RRB-tree vector with O(log_32 N) random access, concatenation, slicing, and full per-tick time-travel reads.

## Installation

```bash
loom add @core/history-vec@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: VecTick(t) >= 0` |
| `NonNegativeLen` | `forall t: VecLen(t) >= 0` |
| `RootCountPositive` | `forall t: RootCount(t) >= 1` |
| `TreeBalanced` | `forall t: RrbInvariantOk(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
