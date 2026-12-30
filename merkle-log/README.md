# @veyll/merkle-log

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

RFC 6962 / tlog-style transparency log engine with signed tree heads (STH), inclusion & consistency proofs, and split-view-detecting witness gossip.

## Installation

```bash
loom add @veyll/merkle-log@1.0.0
```

## Composed Dependencies

- `@core/merkle-tree`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeLogSize` | `forall t: LogTreeSize(t) >= 0` |
| `MonotonicLogAppend` | `forall t: LogTreeSize(t) >= PrevLogTreeSize(t)` |
| `ValidSignedTreeHead` | `forall t: SthValid(t) == 1` |
| `WitnessQuorumMet` | `forall t: WitnessCount(t) >= RequiredWitnesses(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
