# @veyll/gdpr-vault

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Privacy and consent management platform with purpose tags, DSAR export builders, retention timers, and erasure proofs

## Installation

```bash
loom add @veyll/gdpr-vault@1.0.0
```

## Composed Dependencies

- `@veyll/audit-trail`
- `@veyll/privacy-laws`
- `@veyll/retention-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `purpose_consent_required` | `Ingesting personal data for consent-based purposes requires active granted consent` |
| `dsar_excludes_erased` | `DSAR exports must only include non-erased records belonging to the requesting subject` |
| `legal_hold_preserved` | `Records under statutory legal_hold must not be erased until the hold is lifted` |
| `retention_timer_enforced` | `Expired records without legal_hold must be erased during retention sweeps` |
| `audit_trail_append_only` | `Every consent change, ingest, DSAR export, and erasure must append an audit event` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
