# @veyll/bipartite-match

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Hopcroft-Karp, Hungarian linear sum assignment, Gale-Shapley stable matching, and weighted matroid intersection

## Installation

```bash
loom add @veyll/bipartite-match@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidMatchCardinality` | `forall t: MatchCardinality(t) >= 0` |
| `ValidStableCount` | `forall t: StablePairsCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
