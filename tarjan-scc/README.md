# @veyll/tarjan-scc

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Tarjan and Kosaraju SCC, articulation points, bridges, biconnected components, 2-SAT solver, and Lengauer-Tarjan dominator trees

## Installation

```bash
loom add @veyll/tarjan-scc@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSccCount` | `forall t: SccCount(t) >= 0` |
| `NonNegativeBridgeCount` | `forall t: BridgeCount(t) >= 0` |
| `NonNegativeSatClauses` | `forall t: SatClausesChecked(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
