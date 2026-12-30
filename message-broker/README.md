# @veyll/message-broker

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Partitioned commit-log message broker with consumer groups, rebalancing, exactly-once transactions, retention, and key compaction.

## Installation

```bash
loom add @veyll/message-broker@1.0.0
```

## Composed Dependencies

- `@veyll/compacted-log`
- `@veyll/outbox-laws`
- `@veyll/two-phase-commit`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicPartitionOffsets` | `forall t: HighWatermark(t) >= 0 && NextAppendOffset(t) >= HighWatermark(t)` |
| `ConsumerLagNonNegative` | `forall t: CommittedConsumerOffset(t) <= HighWatermark(t)` |
| `NoDuplicateTxCommit` | `forall t: DuplicateTxCommits(t) == 0` |
| `BoundedRetentionBytes` | `forall t: BrokerTotalBytes(t) >= 0` |
| `SinglePartitionOwner` | `forall t: MultiOwnerPartitions(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
