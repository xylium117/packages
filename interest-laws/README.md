# @veyll/interest-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Full day-count conventions (ACT/360, ACT/365, 30/360, ACT/ACT), compounding monotonicity, negative-rate caps, amortization schedules, and accrual bounds.

## Installation

```bash
loom add @veyll/interest-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativePrincipal` | `forall t: PrincipalBalance(t) >= 0` |
| `RateFloorRespected` | `forall t: NominalRateBps(t) >= MinNegativeRateBps(t)` |
| `RateCeilingRespected` | `forall t: NominalRateBps(t) <= MaxUsuryRateBps(t)` |
| `CompoundingMonotonic` | `forall t: CompoundBalance(t) >= SimpleBalance(t)` |
| `AmortizationBalanceNonIncreasing` | `forall t: RemainingPrincipal(t) <= OriginalPrincipal(t)` |
| `PaymentCoversInterest` | `forall t: ScheduledPayment(t) >= AccruedInterest(t)` |
| `AccrualBoundedByPeriod` | `forall t: AccruedInterest(t) <= MaxPeriodAccrual(t)` |
| `DayCountFractionBounded` | `forall t: YearFractionBps(t) >= 0 && YearFractionBps(t) <= 10000` |
| `ZeroPeriodZeroAccrual` | `forall t: AccrualDays(t) >= 0` |
| `ScheduleConservesPrincipal` | `forall t: CumulativePrincipalPaid(t) + RemainingPrincipal(t) == OriginalPrincipal(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
