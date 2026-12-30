# @veyll/sat-solver

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic CDCL SAT and small-theory QF_IDL SMT solver with 2-watched literals, conflict-driven clause learning, and DRAT proof emission.

## Installation

```bash
loom add @veyll/sat-solver@1.0.0
```

## Composed Dependencies

- `@core/reversible-ring`
- `@veyll/diff-myers`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DecisionLevelNonNeg` | `forall t: DecisionLevel(t) >= 0` |
| `LearnedClausesNonNeg` | `forall t: LearnedClauses(t) >= 0` |
| `DratStepsNonNeg` | `forall t: DratSteps(t) >= 0` |
| `SolverStateValid` | `forall t: SolverStatus(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
