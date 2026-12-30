# @veyll/semver-contract

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Package export subset rules (required <= exported), breaking-change classification, constraint-strengthening vs. weakening proofs, and yank legality.

## Installation

```bash
loom add @veyll/semver-contract@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ExportSubsetPreserved` | `forall t: MissingRequiredExports(t) == 0` |
| `MajorBumpOnBreaking` | `forall t: UnbumpedBreakingChanges(t) == 0` |
| `PreconditionNotStrengthened` | `forall t: PreconditionStrengthened(t) == 0` |
| `PostconditionNotWeakened` | `forall t: PostconditionWeakened(t) == 0` |
| `SemverMonotonic` | `forall t: VersionRegressionCount(t) == 0` |
| `YankLegalityEnforced` | `forall t: IllegalYankCount(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
