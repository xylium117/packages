# @veyll/payroll-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-jurisdiction pay-run engine with progressive tax brackets, benefits/deductions, retro-pay recalculation, and payslip audit.

## Installation

```bash
loom add @veyll/payroll-engine@1.0.0
```

## Composed Dependencies

- `@veyll/ledger`
- `@veyll/payroll-laws`
- `@veyll/tax-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicPayTick` | `forall t: PayTick(t) >= 0` |
| `NonNegativeGross` | `forall t: TotalGrossCents(t) >= 0` |
| `NonNegativeTaxWithheld` | `forall t: TotalTaxWithheldCents(t) >= 0` |
| `NonNegativeDeductions` | `forall t: TotalDeductionsCents(t) >= 0` |
| `NonNegativeNetPaid` | `forall t: TotalNetPaidCents(t) >= 0` |
| `PayrollBalanced` | `forall t: TotalGrossCents(t) == TotalTaxWithheldCents(t) + TotalDeductionsCents(t) + TotalNetPaidCents(t)` |
| `MinWageCompliant` | `forall t: MinWageOk(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
