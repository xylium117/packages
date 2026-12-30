# @veyll/webhook-dispatcher

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Signed, retried, ordered webhook delivery platform with endpoint health breakers, payload inspection, and replay UI feeds.

## Installation

```bash
loom add @veyll/webhook-dispatcher@1.0.0
```

## Composed Dependencies

- `@veyll/outbox-buffer`
- `@veyll/retry-backoff`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePendingDeliveries` | `forall t: PendingDeliveries(t) >= 0` |
| `NonNegativeDelivered` | `forall t: DeliveredCount(t) >= 0` |
| `NonNegativeDeadLetterWebhooks` | `forall t: DeadLetterWebhooks(t) >= 0` |
| `NonNegativeOpenBreakers` | `forall t: OpenBreakers(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
