# @veyll/schedule-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Scheduling and workforce laws: RCPSP resource-constrained scheduling, no-double-booking, precedence DAG legality, crew shift regulations, rest-period laws, and capacity envelopes.

## Installation

```bash
loom add @veyll/schedule-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `CapacityEnvelope` | `forall t: ResourceDemand(t) >= 0 && ResourceDemand(t) <= ResourceSupply(t)` |
| `WorkerHeadcountBounded` | `forall t: ActiveWorkers(t) >= 0 && ActiveWorkers(t) <= WorkerCapacity(t)` |
| `NoDoubleBooking` | `forall t: DoubleBookedSlots(t) == 0` |
| `PrecedenceDagLegal` | `forall t: PrecedenceViolations(t) == 0` |
| `CrewShiftRegulation` | `forall t: ShiftDurationTicks(t) > 0 && ShiftDurationTicks(t) <= MaxShiftTicks(t)` |
| `RestPeriodLaw` | `forall t: RestPeriodTicks(t) >= MinRestTicks(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
