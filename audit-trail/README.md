# @veyll/audit-trail

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Tamper-evident enterprise compliance log with causal ordering, legal holds, retention sweeps, and regulator export bundles.

## Installation

```bash
loom add @veyll/audit-trail@1.0.0
```

## Composed Dependencies

- `@veyll/causal-rules`
- `@veyll/merkle-log`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeAuditCount` | `forall t: AuditCount(t) >= 0` |
| `NonNegativeLegalHolds` | `forall t: ActiveLegalHolds(t) >= 0` |
| `NonNegativeSweptRecords` | `forall t: SweptRecords(t) >= 0` |
| `NonNegativeExports` | `forall t: ExportBundles(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
