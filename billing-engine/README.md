# @veyll/billing-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

High-volume usage metering, tiered/volume/commit-drawdown rating, proration, invoicing, dunning, and revenue recognition.

## Installation

```bash
loom add @veyll/billing-engine@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/invoice-rules`
- `@veyll/window-tumbling`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `RevenueConservation` | `forall t: TotalRecognizedCents(t) + DeferredRevCents(t) == TotalBilledCents(t)` |
| `NonNegativeBilling` | `forall t: MeteredEvents(t) >= 0 && TotalBilledCents(t) >= 0 && TotalRecognizedCents(t) >= 0 && DeferredRevCents(t) >= 0` |
| `NonNegativeCounts` | `forall t: OpenInvoices(t) >= 0 && DunningAccounts(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
