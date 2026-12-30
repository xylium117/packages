# @veyll/gossip-ring

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic anti-entropy push/pull gossip, Merkle-tree divergence sync, epidemic broadcast trees (Plumtree), and fanout control.

## Installation

```bash
loom add @veyll/gossip-ring@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeRound` | `forall t: Round(t) >= 0` |
| `NonNegativeEager` | `forall t: EagerPeers(t) >= 0` |
| `NonNegativeLazy` | `forall t: LazyPeers(t) >= 0` |
| `NonNegativeDivergent` | `forall t: DivergentKeys(t) >= 0` |
| `PositiveFanout` | `forall t: Fanout(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
