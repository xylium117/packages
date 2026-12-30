# @veyll/snapshot-delta

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Binary structural-delta encoder (bsdiff/xdelta-style) over VirtualFs snapshots with checksummed patch chains

## Installation

```bash
loom add @veyll/snapshot-delta@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicSnapshotId` | `forall t: LatestSnapshotId(t) >= 0` |
| `NonNegativeChainLen` | `forall t: ChainLen(t) >= 0` |
| `ValidBlockSize` | `forall t: BlockSize(t) >= 1` |
| `NonNegativeDeltaBytes` | `forall t: TotalDeltaBytes(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
