# @core/branch-pool

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Speculative multi-timeline fork/merge/cherry-pick/prune pool with copy-on-write state isolation, 3-way conflict resolvers, and VirtualFs snapshots.

## Installation

```bash
loom add @core/branch-pool@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: PoolTick(t) >= 0` |
| `AtLeastOneActive` | `forall t: ActiveBranches(t) >= 1` |
| `NonNegativePruned` | `forall t: PrunedBranches(t) >= 0` |
| `NonNegativeMerged` | `forall t: MergedBranches(t) >= 0` |
| `PoolInvariantValid` | `forall t: PoolInvariantOk(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
