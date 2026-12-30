# @veyll/abac-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Attribute-based access control (XACML/Cedar-style) policy engine with deny-overrides, partial evaluation, conflict analysis, and immutable audit logs.

## Installation

```bash
loom add @veyll/abac-engine@1.0.0
```

## Composed Dependencies

- `@veyll/access-policy`
- `@veyll/query-parser`
- `@veyll/schema-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DenyOverridesPermit` | `forall t: ExplicitDenyMatched(t) * PermitDecision(t) == 0` |
| `DefaultDenyFallback` | `forall t: MatchedRules(t) > 0 \|\| PermitDecision(t) == 0` |
| `SchemaValidatedAttributes` | `forall t: InvalidAttributeTypes(t) == 0` |
| `AuditLogMonotonic` | `forall t: AuditEntryCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
