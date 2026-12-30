# @veyll/invoice-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Line-item/tax/discount exact summation, credit-note linkage, partial payment allocation, currency lock invariants, duplicate detection, and immutability after issue.

## Installation

```bash
loom add @veyll/invoice-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `InvoiceTotalExact` | `forall t: InvoiceSubtotal(t) - InvoiceDiscount(t) + InvoiceTax(t) == InvoiceTotal(t)` |
| `NonNegativeInvoiceAmounts` | `forall t: InvoiceSubtotal(t) >= 0 && InvoiceDiscount(t) >= 0 && InvoiceTax(t) >= 0 && InvoiceTotal(t) >= 0` |
| `PaymentAllocationBounded` | `forall t: PaidAmount(t) + CreditApplied(t) <= InvoiceTotal(t)` |
| `CreditNoteBounded` | `forall t: CreditApplied(t) <= InvoiceTotal(t)` |
| `CurrencyLocked` | `forall t: CurrencyMismatchCount(t) == 0` |
| `NoDuplicateInvoices` | `forall t: DuplicateInvoiceCount(t) == 0` |
| `IssuedInvoiceImmutable` | `forall t: IsIssued(t) == 0 \|\| LineEditDelta(t) == 0` |
| `DiscountBoundedBySubtotal` | `forall t: InvoiceDiscount(t) <= InvoiceSubtotal(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
