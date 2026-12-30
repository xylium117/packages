# @veyll/unit-bounds

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Complete SI + imperial + CGS dimensional analysis algebra, unit-conversion exactness, physical non-negativity, and uncertainty-propagation bounds.

## Installation

```bash
loom add @veyll/unit-bounds@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DimensionHomogeneous` | `forall t: DimensionMismatchCount(t) == 0` |
| `ConversionScaleExact` | `forall t: ConversionDriftBps(t) == 0` |
| `MassNonNegative` | `forall t: MassMilligrams(t) >= 0` |
| `KelvinNonNegative` | `forall t: TempMillikelvin(t) >= 0` |
| `LengthNonNegative` | `forall t: LengthMicrometers(t) >= 0` |
| `PressureNonNegative` | `forall t: PressurePascals(t) >= 0` |
| `UncertaintyNonNegative` | `forall t: UncertaintyBoundMicro(t) >= 0` |
| `AdditiveUncertaintyBound` | `forall t: PropagatedSumErr(t) <= ErrA(t) + ErrB(t)` |
| `MultiplicativeRelErrBound` | `forall t: RelErrProdBps(t) <= RelErrABps(t) + RelErrBBps(t)` |
| `DimensionlessTranscendental` | `forall t: NonDimensionlessTranscendental(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
