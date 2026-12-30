# @core/sparse-merkle

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

256-bit fixed-depth sparse Merkle map with compact default-hash folding, inclusion/non-inclusion proofs, and multi-proof aggregation.

## Installation

```bash
loom add @core/sparse-merkle@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: SmtTick(t) >= 0` |
| `NonNegativeEntries` | `forall t: SmtEntryCount(t) >= 0` |
| `RootIntegrity` | `forall t: SmtRootValid(t) == 1` |
| `NonNegativeProofs` | `forall t: SmtProofsVerified(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
