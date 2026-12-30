# @veyll/crdt-sets

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

State-based & delta-state GCounter, PNCounter, GSet, 2PSet, LWWElementSet, ORSet, and AWORSet with causal-context compression.

## Installation

```bash
loom add @veyll/crdt-sets@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeMergeClock` | `forall t: MergeClock(t) >= 0` |
| `NonNegativeActiveDots` | `forall t: ActiveDots(t) >= 0` |
| `NonNegativeTombstoneDots` | `forall t: TombstoneDots(t) >= 0` |
| `PositiveCausalVersion` | `forall t: CausalVersion(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
