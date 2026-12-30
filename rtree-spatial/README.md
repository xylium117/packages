# @core/rtree-spatial

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic 2D/3D R*-tree spatial index with STR bulk loading, kNN, bounding-box queries, dynamic updates, and Hilbert curve ordering.

## Installation

```bash
loom add @core/rtree-spatial@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: SpatialTick(t) >= 0` |
| `NonNegativeEntries` | `forall t: SpatialCount(t) >= 0` |
| `BBoxConsistent` | `forall t: BBoxInvariantOk(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
