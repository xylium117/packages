# @veyll/kalman-filter

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Linear Kalman, Extended Kalman (EKF), Unscented Kalman (UKF), and RTS smoother with covariance-PSD enforcement

## Installation

```bash
loom add @veyll/kalman-filter@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `FilterStepsNonNeg` | `forall t: FilterSteps(t) >= 0` |
| `JitterCountNonNeg` | `forall t: CovJitterCount(t) >= 0` |
| `PsdValidFlag` | `forall t: CovPsdValid(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
