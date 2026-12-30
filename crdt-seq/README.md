# @veyll/crdt-seq

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Collaborative text/list CRDTs (RGA, YATA, LSEQ, Fugue) with rich-text formatting marks, undo/redo, and cursor-position mapping.

## Installation

```bash
loom add @veyll/crdt-seq@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeVisibleLen` | `forall t: VisibleLen(t) >= 0` |
| `NonNegativeSeqNodes` | `forall t: TotalNodes(t) >= VisibleLen(t)` |
| `NonNegativeUndoDepth` | `forall t: UndoDepth(t) >= 0` |
| `PositiveSeqLamport` | `forall t: SeqLamport(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
