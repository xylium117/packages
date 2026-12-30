# @veyll/dijkstra

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic Dijkstra, bidirectional Dijkstra, multi-source, and Yen's k-shortest-paths with strict node-ID tie-breaking

## Installation

```bash
loom add @veyll/dijkstra@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeRuns` | `forall t: DijkstraRuns(t) >= 0` |
| `NonNegativeRelaxations` | `forall t: Relaxations(t) >= 0` |
| `NonNegativePathsFound` | `forall t: PathsFound(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
