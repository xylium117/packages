# @veyll/crdt-maps

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Nested AWORMap/LWWMap with recursive dot-kernel convergence, tombstoning, garbage collection, and JSON-patch export.

## Installation

```bash
loom add @veyll/crdt-maps@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeMapEntries` | `forall t: LiveEntries(t) >= 0` |
| `NonNegativeTombstones` | `forall t: TombstoneCount(t) >= 0` |
| `PositiveGcEpoch` | `forall t: GcEpoch(t) >= 1` |
| `MapIntegrity` | `forall t: MapKernelValid(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
