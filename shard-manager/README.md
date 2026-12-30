# @veyll/shard-manager

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Live shard splitting, merging, rebalancing, hot-key mitigation, and rack-aware replica placement planner.

## Installation

```bash
loom add @veyll/shard-manager@1.0.0
```

## Composed Dependencies

- `@veyll/consistent-hash`
- `@veyll/lp-simplex`
- `@veyll/shard-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MinOneShard` | `forall t: ActiveShards(t) >= 1` |
| `NonNegativeMigrations` | `forall t: PendingMigrations(t) >= 0` |
| `NonNegativeHotKeys` | `forall t: HotKeyIsolations(t) >= 0` |
| `MinReplicationFactor` | `forall t: ReplicationFactor(t) >= 1` |
| `NonNegativeRebalances` | `forall t: RebalanceOps(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
