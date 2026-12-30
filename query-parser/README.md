# @veyll/query-parser

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Full Pratt/recursive-descent parser, AST, typechecker, and evaluator for boolean/temporal filter expressions (AND/OR/=~ /between).

## Installation

```bash
loom add @veyll/query-parser@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: QueryTick(t) >= 0` |
| `NonNegativeNodes` | `forall t: AstNodeCount(t) >= 0` |
| `DepthBounded` | `forall t: ParseDepth(t) >= 0 && ParseDepth(t) <= MaxParseDepth(t)` |
| `ValidMaxDepth` | `forall t: MaxParseDepth(t) > 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
