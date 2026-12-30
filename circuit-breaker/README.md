# @veyll/circuit-breaker

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Production circuit breaker with sliding count/time windows, slow-call thresholds, half-open probe quotas, bulkhead integration, and event hooks.

## Installation

```bash
loom add @veyll/circuit-breaker@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidBreakerState` | `forall t: BreakerState(t) >= 0` |
| `MaxBreakerState` | `forall t: BreakerState(t) <= 2` |
| `NonNegativeInFlight` | `forall t: InFlight(t) >= 0` |
| `BulkheadCap` | `forall t: InFlight(t) <= MaxConcurrent(t)` |
| `HalfOpenProbeCap` | `forall t: HalfOpenProbes(t) <= ProbeQuota(t)` |
| `NonNegativeTrips` | `forall t: TripCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
