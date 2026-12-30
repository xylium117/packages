# @veyll/change-approval

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Policy-gated release & deployment approval workflow with freeze windows, break-glass overrides, and rollback proofs.

## Installation

```bash
loom add @veyll/change-approval@1.0.0
```

## Composed Dependencies

- `@veyll/access-policy`
- `@veyll/audit-trail`
- `@veyll/multisig-policy`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePending` | `forall t: PendingChanges(t) >= 0` |
| `NonNegativeApproved` | `forall t: ApprovedDeploys(t) >= 0` |
| `FreezeBlocksNormalDeploy` | `forall t: FreezeBlocked(t) == 0` |
| `AuditTrailComplete` | `forall t: AuditRecords(t) >= ApprovedDeploys(t) + BreakGlassCount(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
