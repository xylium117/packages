# @core/btree-cow

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Copy-on-write persistent B+ tree with MVCC snapshots, prefix compression, range iterators, bulk loading, and structural-invariant checkers.

## Installation

```bash
loom add @core/btree-cow@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTx` | `forall t: TreeTx(t) >= 0` |
| `PositiveNodes` | `forall t: NodeCount(t) >= 1` |
| `PositiveSnapshots` | `forall t: SnapshotCount(t) >= 1` |
| `NonNegativeKeys` | `forall t: ActiveKeyCount(t) >= 0` |
| `PositiveHeight` | `forall t: TreeHeight(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
