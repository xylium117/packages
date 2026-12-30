# @veyll/astar

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

A*, IDA*, Jump Point Search (JPS), and D*-Lite dynamic replanning pathfinders with admissible heuristic verifiers

## Installation

```bash
loom add @veyll/astar@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeExpansions` | `forall t: AStarExpansions(t) >= 0` |
| `NonNegativeReplans` | `forall t: ReplanCycles(t) >= 0` |
| `NonNegativeJumps` | `forall t: JpsJumps(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
