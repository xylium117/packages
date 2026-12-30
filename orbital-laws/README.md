# @veyll/orbital-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Kepler area law, vis-viva energy bounds, escape-velocity thresholds, safe periapsis/atmospheric corridors, and delta-v budget invariants.

## Installation

```bash
loom add @veyll/orbital-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ArealVelocityConserved` | `forall t: SpecificAngMom(t) == InitialAngMom(t)` |
| `BoundOrbitNegativeEnergy` | `forall t: SpecificEnergyJkg(t) < 0` |
| `EscapeThresholdCheck` | `forall t: EscapeSpeedMps(t) > CircularSpeedMps(t)` |
| `PeriapsisAboveAtmosphere` | `forall t: PeriapsisAltKm(t) >= MinSafeAltKm(t)` |
| `EccentricityBound` | `forall t: EccentricityBps(t) >= 0` |
| `EllipseEccentricitySubUnity` | `forall t: EccentricityBps(t) < 10000` |
| `DeltaVBudgetRespected` | `forall t: DeltaVUsedMps(t) <= DeltaVBudgetMps(t)` |
| `PropellantMassPositive` | `forall t: PropellantMassKg(t) >= 0` |
| `VisVivaResidualZero` | `forall t: VisVivaErrorM2s2(t) <= VisVivaTolM2s2(t)` |
| `SemiMajorAxisPositive` | `forall t: SemiMajorAxisKm(t) > 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
