# @veyll/tabular-etl

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Production CSV/JSON/columnar ETL pipeline with schema inference, validation rules, deduplication, joins, and lineage logs.

## Installation

```bash
loom add @veyll/tabular-etl@1.0.0
```

## Composed Dependencies

- `@veyll/columnar-frame`
- `@veyll/schema-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeIngested` | `forall t: RowsIngested(t) >= 0` |
| `NonNegativeRejected` | `forall t: RowsRejected(t) >= 0` |
| `ZeroSchemaViolations` | `forall t: SchemaViolations(t) == 0` |
| `LineageTracked` | `forall t: LineageEvents(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
