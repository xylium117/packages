# @core/interval-tree

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Augmented treap interval index supporting overlap, containment, nearest-neighbor, stabbing, and temporal-range batch queries.

## Installation

```bash
loom add @core/interval-tree@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: IndexTick(t) >= 0` |
| `NonNegativeIntervals` | `forall t: IntervalCount(t) >= 0` |
| `MaxHiConsistent` | `forall t: AugmentedValid(t) == 1` |
| `HeapPropertyValid` | `forall t: TreapHeapValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
