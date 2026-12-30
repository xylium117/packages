# @veyll/config-registry

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Versioned configuration management with schema checks, environment inheritance, canary pushes, and atomic rollback.

## Installation

```bash
loom add @veyll/config-registry@1.0.0
```

## Composed Dependencies

- `@core/temporal-map`
- `@veyll/diff-myers`
- `@veyll/schema-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PositiveVersion` | `forall t: ActiveConfigVersion(t) >= 1` |
| `ValidCanaryPct` | `forall t: CanaryRolloutPct(t) >= 0 && CanaryRolloutPct(t) <= 100` |
| `ZeroSchemaViolations` | `forall t: SchemaViolations(t) == 0` |
| `NonNegativeRollback` | `forall t: PendingRollback(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
