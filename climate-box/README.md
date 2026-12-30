# @veyll/climate-box

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-layer atmosphere/ocean/carbon energy-balance box model with radiative forcing, ice-albedo feedbacks, and symplectic energy-drift bounds.

## Installation

```bash
loom add @veyll/climate-box@1.0.0
```

## Composed Dependencies

- `@veyll/energy-laws`
- `@veyll/symplectic`
- `@veyll/unit-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `YearNonNeg` | `forall t: SimYear(t) >= 0` |
| `TempSurfacePhysical` | `forall t: TempSurfaceMilliK(t) >= 150000 && TempSurfaceMilliK(t) <= 450000` |
| `TempDeepPhysical` | `forall t: TempDeepMilliK(t) >= 200000 && TempDeepMilliK(t) <= 400000` |
| `DriftWithinBound` | `forall t: EnergyDriftMicro(t) >= 0 && EnergyDriftMicro(t) <= EnergyDriftTolMicro(t)` |
| `AlbedoPhysical` | `forall t: AlbedoBps(t) >= 0 && AlbedoBps(t) <= 10000` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
