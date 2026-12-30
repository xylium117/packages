# @veyll/tax-bounds

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-bracket progressive/marginal tax rules, withholding reconciliation, VAT/GST reverse-charge laws, carryforward loss caps, and jurisdictional rounding.

## Installation

```bash
loom add @veyll/tax-bounds@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `TaxNonNegative` | `forall t: TaxLiability(t) >= 0` |
| `TaxBoundedByGrossIncome` | `forall t: TaxLiability(t) <= GrossIncome(t)` |
| `MarginalRateMonotonic` | `forall t: TopMarginalBps(t) >= BaseMarginalBps(t)` |
| `WithholdingReconciled` | `forall t: TaxLiability(t) == WithheldTax(t) + NetBalanceDue(t)` |
| `VatReverseChargeZeroNet` | `forall t: OutputVat(t) - InputVatCredit(t) == NetVatPayable(t)` |
| `CarryforwardLossCapped` | `forall t: AppliedLossOffset(t) <= MaxLossOffsetCap(t)` |
| `TaxableIncomeNonNegative` | `forall t: TaxableIncome(t) >= 0` |
| `EffectiveRateBounded` | `forall t: EffectiveTaxBps(t) <= TopMarginalBps(t)` |
| `RoundingVarianceBounded` | `forall t: TaxRoundingDelta(t) <= MaxRoundingCents(t)` |
| `JurisdictionRuleActive` | `forall t: ActiveJurisdictionCount(t) >= 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
