# @veyll/lease-timer

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Tick-bounded distributed lease engine with monotonic fencing tokens, renewal grace windows, clock-skew safety margins, and auto-expiry.

## Installation

```bash
loom add @veyll/lease-timer@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: LeaseTick(t) >= 0` |
| `NonNegativeLeases` | `forall t: ActiveLeases(t) >= 0` |
| `MonotonicFencingToken` | `forall t: FencingToken(t) >= 0` |
| `PositiveSkewMargin` | `forall t: SkewMargin(t) >= 0` |
| `NonNegativeGraceWindow` | `forall t: GraceWindow(t) >= 0` |
| `NonNegativeExpired` | `forall t: ExpiredCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
