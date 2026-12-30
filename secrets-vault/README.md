# @veyll/secrets-vault

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Dynamic secrets leasing, versioned KV, seal/unseal shamir policies, lease revocation cascades, and access audit.

## Installation

```bash
loom add @veyll/secrets-vault@1.0.0
```

## Composed Dependencies

- `@veyll/audit-trail`
- `@veyll/key-rotation`
- `@veyll/lease-timer`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidSealFlag` | `forall t: SealedState(t) >= 0 && SealedState(t) <= 1` |
| `NonNegativeActiveLeases` | `forall t: ActiveLeases(t) >= 0` |
| `NoLeasesWhileSealed` | `forall t: !(SealedState(t) == 1 && ActiveLeases(t) > 0)` |
| `AuditCoversLeases` | `forall t: AuditEvents(t) >= ActiveLeases(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
