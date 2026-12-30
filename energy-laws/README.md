# @veyll/energy-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Conservation of energy, linear/angular momentum, charge, baryon/lepton number, entropy non-decrease, and Hamiltonian symplectic error bounds.

## Installation

```bash
loom add @veyll/energy-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TotalEnergyConserved` | `forall t: KineticEnergy(t) + PotentialEnergy(t) == TotalEnergyBaseline(t)` |
| `LinearMomentumConserved` | `forall t: TotalMomentumX(t) == InitialMomentumX(t)` |
| `AngularMomentumConserved` | `forall t: AngularMomentumZ(t) == InitialAngularMomentumZ(t)` |
| `ChargeConserved` | `forall t: NetCharge(t) == InitialCharge(t)` |
| `BaryonNumberConserved` | `forall t: BaryonNumber3(t) == InitialBaryonNumber3(t)` |
| `LeptonNumberConserved` | `forall t: LeptonNumber(t) == InitialLeptonNumber(t)` |
| `EntropyNonDecreasing` | `forall t: EntropyDelta(t) >= 0` |
| `SymplecticEnergyBounded` | `forall t: SymplecticDriftMicro(t) <= SymplecticTolMicro(t)` |
| `MassEnergyPositive` | `forall t: RestEnergyMicro(t) >= 0` |
| `WorkEnergyTheorem` | `forall t: DeltaKineticEnergy(t) == NetWorkDone(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
