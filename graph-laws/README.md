# @veyll/graph-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Acyclicity, k-connectivity, planarity, bipartiteness, degree bounds, dominator/post-dominator invariants, and DAG topological stability specs.

## Installation

```bash
loom add @veyll/graph-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DagAcyclic` | `forall t: CycleCount(t) == 0` |
| `KVertexConnected` | `forall t: MinVertexCut(t) >= RequiredK(t)` |
| `PlanarEdgeBound` | `forall t: PlanarEdges(t) <= 3 * PlanarVertices(t) - 6` |
| `PlanarEulerCharacteristic` | `forall t: PlanarVertices(t) - PlanarEdges(t) + PlanarFaces(t) == 2` |
| `BipartiteTwoColored` | `forall t: SamePartitionEdges(t) == 0` |
| `DegreeBounded` | `forall t: MaxObservedDegree(t) <= MaxAllowedDegree(t)` |
| `HandshakingLemma` | `forall t: DegreeSum(t) == 2 * UndirectedEdges(t)` |
| `EntryDominatesAll` | `forall t: UnreachableFromEntry(t) == 0` |
| `PostDominatorExit` | `forall t: NodesWithoutExitPath(t) == 0` |
| `TopoOrderStable` | `forall t: BackEdgeViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
