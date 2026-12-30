# @veyll/batch-coalescer

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Dual-trigger (byte/count + tick deadline) micro-batcher with adaptive sizing, backpressure signaling, and flush-ordering proofs

## Installation

```bash
loom add @veyll/batch-coalescer@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePending` | `forall t: PendingCount(t) >= 0` |
| `NonNegativeBytes` | `forall t: PendingBytes(t) >= 0` |
| `BoundedTargetCount` | `forall t: TargetCount(t) >= 1` |
| `MonotonicBatchId` | `forall t: NextBatchId(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
