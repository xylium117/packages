# @veyll/signal-dsp

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Real-time deterministic DSP suite: FIR/IIR filter design, windowed FFT, resampling, phase unwrapping, and spectral metrics.

## Installation

```bash
loom add @veyll/signal-dsp@1.0.0
```

## Composed Dependencies

- `@core/reversible-ring`
- `@veyll/complex-num`
- `@veyll/fft-radix2`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `FrameCountNonNeg` | `forall t: DspFrameCount(t) >= 0` |
| `RingBounded` | `forall t: RingBuffered(t) >= 0 && RingBuffered(t) <= RingCapacity(t)` |
| `ParsevalBounded` | `forall t: ParsevalErrMicro(t) >= 0 && ParsevalErrMicro(t) <= ParsevalTolMicro(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
