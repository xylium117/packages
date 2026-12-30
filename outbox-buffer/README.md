# @veyll/outbox-buffer

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Transactional outbox dispatcher with strict partition-key ordering, batch drainers, exponential retry, ack tracking, and replay checkpoints.

## Installation

```bash
loom add @veyll/outbox-buffer@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePending` | `forall t: OutboxPending(t) >= 0` |
| `NonNegativeAcked` | `forall t: OutboxAcked(t) >= 0` |
| `NonNegativeDeadLetter` | `forall t: OutboxDeadLetter(t) >= 0` |
| `MonotonicCheckpoint` | `forall t: ReplayCheckpoint(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
