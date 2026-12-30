# @veyll/epidemic-sir

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Spatial multi-compartment SIR/SEIR/SEIRS epidemiological simulator with vaccination, mobility matrices, and NPI policies.

## Installation

```bash
loom add @veyll/epidemic-sir@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/symplectic`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSimDays` | `forall t: SimDays(t) >= 0` |
| `PopulationConserved` | `forall t: PopulationDrift(t) == 0` |
| `NonNegativeCompartments` | `forall t: NegativeCompartments(t) == 0` |
| `NonNegativeVaccinated` | `forall t: VaccinatedTotal(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
