# @core/bloom-deterministic

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Explicit-seed Bloom, Counting Bloom, Cuckoo, and Xor filters built on SplitMix64 with false-positive bounding and mergeable bitsets.

## Installation

```bash
loom add @core/bloom-deterministic@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: FilterTick(t) >= 0` |
| `NonNegativeItems` | `forall t: FilterItems(t) >= 0` |
| `PositiveCapacity` | `forall t: FilterCapacity(t) >= 1` |
| `FilterIntegrity` | `forall t: FilterValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
