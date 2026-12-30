# @core/fenwick-temporal

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Reversible Fenwick & segment-tree suite with lazy propagation, range min/max/sum/GCD, and persistent historical queries.

## Installation

```bash
loom add @core/fenwick-temporal@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: FenwickTick(t) >= 0` |
| `NonNegativeSize` | `forall t: SegTreeSize(t) >= 0` |
| `AtLeastOneSnapshot` | `forall t: HistorySnapshots(t) >= 1` |
| `InvariantPreserved` | `forall t: TreeInvariantValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
