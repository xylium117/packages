# @veyll/phi-accrual

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic Phi-accrual failure detector with sliding inter-arrival histograms, adaptive threshold tuning, and outage trace replays.

## Installation

```bash
loom add @veyll/phi-accrual@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSamples` | `forall t: SampleCount(t) >= 0` |
| `PositiveThreshold` | `forall t: PhiThresholdScaled(t) >= 100` |
| `ValidSuspectState` | `forall t: SuspectState(t) == 0 \|\| SuspectState(t) == 1` |
| `PositiveWindowCap` | `forall t: WindowCap(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
