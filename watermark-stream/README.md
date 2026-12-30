# @veyll/watermark-stream

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Event-time watermark generator (bounded-out-of-orderness, punctuated, per-partition idle handling) with late-data side-outputs.

## Installation

```bash
loom add @veyll/watermark-stream@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `WatermarkNonNegative` | `forall t: GlobalWatermarkMs(t) >= 0` |
| `OnTimeNonNegative` | `forall t: OnTimeCount(t) >= 0` |
| `LateNonNegative` | `forall t: LateSideOutputCount(t) >= 0` |
| `IdleNonNegative` | `forall t: IdlePartitionCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
