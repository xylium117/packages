# @veyll/columnar-frame

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic columnar batch format (dictionary, RLE, delta-of-delta, bitpacking encodings) with zone-map predicate pushdown.

## Installation

```bash
loom add @veyll/columnar-frame@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: BatchTick(t) >= 0` |
| `NonNegativeRows` | `forall t: RowCount(t) >= 0` |
| `NonNegativeCols` | `forall t: ColumnCount(t) >= 0` |
| `ValidFrame` | `forall t: FrameValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
