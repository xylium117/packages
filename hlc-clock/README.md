# @veyll/hlc-clock

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Full Hybrid Logical Clock (HLC) engine with max-drift guards, 64/128-bit causal timestamp packing, and monotonicity audits.

## Installation

```bash
loom add @veyll/hlc-clock@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePhysical` | `forall t: HlcPhysical(t) >= 0` |
| `NonNegativeLogical` | `forall t: HlcLogical(t) >= 0` |
| `PositiveMaxDrift` | `forall t: MaxDriftTicks(t) >= 1` |
| `NonNegativeDriftViolations` | `forall t: DriftViolations(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
