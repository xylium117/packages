# @veyll/fft-radix2

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Mixed-radix FFT, real FFT, DCT, STFT, window functions, and overlap-add convolution engine

## Installation

```bash
loom add @veyll/fft-radix2@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TransformsNonNeg` | `forall t: FftTransforms(t) >= 0` |
| `FftSizeNonNeg` | `forall t: LastFftSize(t) >= 0` |
| `EnergyValidFlag` | `forall t: ParsevalValid(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
