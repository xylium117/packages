# @veyll/cdc-stream

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Row-level change-data-capture encoder and decoder emitting Insert, Update, Delete, and Snapshot frames with schema-version headers

## Installation

```bash
loom add @veyll/cdc-stream@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicLsn` | `forall t: LastLsn(t) >= 0` |
| `PositiveSchemaVersion` | `forall t: ActiveSchemaVersion(t) >= 1` |
| `NonNegativeFrames` | `forall t: EmittedFrames(t) >= 0` |
| `ValidTxCounter` | `forall t: TxCounter(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
