# @veyll/pbft-core

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

PBFT and HotStuff-style Byzantine consensus with view changes, quorum certificates, checkpoint proofs, and equivocation slashing.

## Installation

```bash
loom add @veyll/pbft-core@1.0.0
```

## Composed Dependencies

- `@core/merkle-tree`
- `@veyll/quorum-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ByzantineQuorumBound` | `forall t: PbftClusterSize(t) >= 3 * PbftFaultBound(t) + 1 && PbftQuorumSize(t) >= 2 * PbftFaultBound(t) + 1` |
| `MonotonicView` | `forall t: PbftView(t) >= PbftPrevView(t)` |
| `CheckpointWithinSequence` | `forall t: PbftCheckpointSeq(t) <= PbftCommitSeq(t)` |
| `SlashedNodesBounded` | `forall t: PbftSlashedCount(t) <= PbftFaultBound(t)` |
| `MonotonicPbftTick` | `forall t: PbftTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
