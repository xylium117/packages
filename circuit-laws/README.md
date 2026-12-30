# @veyll/circuit-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Circuit-breaker formal laws: Closed/Open/HalfOpen transition legality, slow-call vs. error-rate trip curves, single-probe enforcement, cooldown expiry, and fallback safety.

## Installation

```bash
loom add @veyll/circuit-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidCircuitState` | `forall t: CircuitState(t) >= 0 && CircuitState(t) <= 2` |
| `NoDirectClosedToHalfOpen` | `forall t: !(PrevCircuitState(t) == 0 && CircuitState(t) == 2)` |
| `SingleProbeEnforcement` | `forall t: !(CircuitState(t) == 2 && HalfOpenProbes(t) > MaxHalfOpenProbes(t))` |
| `ProbeCountZeroOutsideHalfOpen` | `forall t: !(CircuitState(t) != 2 && HalfOpenProbes(t) != 0)` |
| `CooldownExpiryBeforeHalfOpen` | `forall t: !(PrevCircuitState(t) == 1 && CircuitState(t) == 2 && CooldownRemaining(t) > 0)` |
| `TripCurveLegality` | `forall t: !(PrevCircuitState(t) == 0 && CircuitState(t) == 1 && ErrorRatePct(t) < ErrorThresholdPct(t) && SlowCallRatePct(t) < SlowThresholdPct(t))` |
| `FallbackSafetyOnOpen` | `forall t: !(CircuitState(t) == 1 && FallbackActive(t) == 1 && FallbackSafe(t) == 0)` |
| `CooldownNonNegative` | `forall t: CooldownRemaining(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
