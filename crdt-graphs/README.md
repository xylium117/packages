# @veyll/crdt-graphs

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Add/remove-wins DAG & general graph CRDTs with deterministic cycle-breaking, topological ordering preservation, and merge diffs.

## Installation

```bash
loom add @veyll/crdt-graphs@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeVertices` | `forall t: VertexCount(t) >= 0` |
| `NonNegativeEdges` | `forall t: EdgeCount(t) >= 0` |
| `DagAcyclic` | `forall t: IsAcyclic(t) == 1` |
| `PositiveGraphEpoch` | `forall t: GraphEpoch(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
