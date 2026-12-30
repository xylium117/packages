# @core/reversible-ring

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Zero-alloc invertible ring buffer with watermark checkpoints, exact backward stepping, chunked telemetry spill, and sliding statistical summaries.

## Installation

```bash
loom add @core/reversible-ring@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSeq` | `forall t: RingSeq(t) >= 0` |
| `NonNegativeBuffered` | `forall t: BufferedCount(t) >= 0` |
| `NonNegativeSpilled` | `forall t: SpilledChunks(t) >= 0` |
| `NonNegativeCheckpoints` | `forall t: CheckpointCount(t) >= 0` |
| `NonNegativeUndoDepth` | `forall t: UndoDepth(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
