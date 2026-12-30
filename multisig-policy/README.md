# @veyll/multisig-policy

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

M-of-N threshold approval, timelock, spending-tier, and delegation governance engine with full proof receipts.

## Installation

```bash
loom add @veyll/multisig-policy@1.0.0
```

## Composed Dependencies

- `@veyll/deadline-rules`
- `@veyll/quorum-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePending` | `forall t: PendingProposals(t) >= 0` |
| `NonNegativeExecuted` | `forall t: ExecutedProposals(t) >= 0` |
| `NonNegativeRejected` | `forall t: RejectedProposals(t) >= 0` |
| `NonNegativeDelegations` | `forall t: ActiveDelegations(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
