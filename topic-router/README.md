# @veyll/topic-router

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

MQTT/AMQP-style wildcard (+, #, *) trie router with subscription priority rules, retained messages, and QoS state strands

## Installation

```bash
loom add @veyll/topic-router@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidRootNode` | `forall t: NodeCount(t) >= 1` |
| `NonNegativeSubscriptions` | `forall t: SubscriptionCount(t) >= 0` |
| `NonNegativeRetained` | `forall t: RetainedCount(t) >= 0` |
| `MonotonicMsgId` | `forall t: NextMsgId(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
