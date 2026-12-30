# @veyll/payroll-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Gross-to-net reconciliation, statutory floor/ceiling caps, overtime multiplier rules, garnishment priority ordering, retro-pay diffs, and pay-period uniqueness.

## Installation

```bash
loom add @veyll/payroll-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `GrossToNetReconciled` | `forall t: GrossPay(t) - TaxesWithheld(t) - Deductions(t) - Garnishments(t) == NetPay(t)` |
| `NonNegativeNetPay` | `forall t: NetPay(t) >= 0` |
| `MinimumWageFloor` | `forall t: EffectiveHourlyCents(t) >= StatutoryMinWageCents(t)` |
| `TaxableWageCeiling` | `forall t: CappedTaxableWages(t) <= StatutoryWageCap(t)` |
| `OvertimeMultiplierFloor` | `forall t: OvertimeRateBps(t) >= 15000` |
| `GarnishmentDisposableCap` | `forall t: Garnishments(t) <= MaxGarnishable(t)` |
| `PayPeriodUnique` | `forall t: DuplicatePeriodCount(t) == 0` |
| `RetroPayDiffConserved` | `forall t: RetroPayPaid(t) == NewGross(t) - OldGross(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
