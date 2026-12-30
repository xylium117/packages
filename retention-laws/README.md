# @veyll/retention-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Data retention and lifecycle laws: legal-hold overrides, tiered hot/warm/cold archive-before-delete proofs, min-audit retention, max-TTL purge deadlines, and cascade erasure completeness.

## Installation

```bash
loom add @veyll/retention-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `LegalHoldOverridesDelete` | `forall t: !(LegalHoldActive(t) == 1 && Deleted(t) == 1)` |
| `ArchiveBeforeDelete` | `forall t: !(Deleted(t) == 1 && Archived(t) == 0)` |
| `MinAuditRetention` | `forall t: !(Deleted(t) == 1 && AgeTicks(t) < MinAuditTicks(t))` |
| `MaxTtlPurgeDeadline` | `forall t: !(LegalHoldActive(t) == 0 && AgeTicks(t) > MaxTtlTicks(t) && Deleted(t) == 0)` |
| `TierBounds` | `forall t: StorageTier(t) >= 0 && StorageTier(t) <= 3` |
| `CascadeErasureComplete` | `forall t: !(Deleted(t) == 1 && OrphanChildren(t) > 0)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
