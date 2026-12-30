# @veyll/uniqueness

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Global idempotency keys, sliding nonce anti-replay, single-spend nullifiers, deterministic uniqueness across partitions, and collision-free namespace rules.

## Installation

```bash
loom add @veyll/uniqueness@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `IdempotencySingleEffect` | `forall t: DuplicateEffectCount(t) == 0` |
| `IdempotencyPayloadConsistent` | `forall t: PayloadMismatchCount(t) == 0` |
| `SlidingNonceAntiReplay` | `forall t: ReplayedNonceCount(t) == 0` |
| `NonceWindowBounds` | `forall t: OutOfWindowNonceCount(t) == 0` |
| `SingleSpendNullifier` | `forall t: DoubleSpendCount(t) == 0` |
| `PartitionUniqueness` | `forall t: CrossPartitionDupCount(t) == 0` |
| `NamespaceCollisionFree` | `forall t: NamespaceCollisionCount(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
