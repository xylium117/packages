# @veyll/outbox-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Transactional outbox & inbox laws: commit-implies-publish atomicity, at-least-once delivery bounds, inbox dedup idempotence, ordering-key preservation, and DLQ routing guarantees.

## Installation

```bash
loom add @veyll/outbox-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `CommitImpliesPublish` | `forall t: OutboxStaged(t) == DbCommitted(t)` |
| `DeliveryWithinBounds` | `forall t: DeliveryAttempts(t) >= 1 && DeliveryAttempts(t) <= MaxDeliveryBound(t)` |
| `InboxDedupIdempotent` | `forall t: DuplicateProcessed(t) == 0` |
| `OrderingKeyPreserved` | `forall t: OutOfOrderCount(t) == 0` |
| `DlqNoMessageLoss` | `forall t: DlqLostMessages(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
