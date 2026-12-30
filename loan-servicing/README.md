# @veyll/loan-servicing

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Loan servicing engine covering origination, amortization, escrow tax/insurance disbursement, delinquency buckets, forbearance, and payoff quotes.

## Installation

```bash
loom add @veyll/loan-servicing@1.0.0
```

## Composed Dependencies

- `@veyll/deadline-rules`
- `@veyll/interest-laws`
- `@veyll/ledger`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicLoanTick` | `forall t: LoanTick(t) >= 0` |
| `NonNegativePrincipal` | `forall t: PrincipalOutstandingCents(t) >= 0` |
| `NonNegativeEscrow` | `forall t: EscrowBalanceCents(t) >= 0` |
| `NonNegativeDelinquent` | `forall t: DelinquentLoans(t) >= 0` |
| `NonNegativeInterest` | `forall t: TotalInterestCollectedCents(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
