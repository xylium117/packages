# @veyll/tax-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-country sales tax, VAT, and GST determination engine with nexus rules, exemption certificates, invoice audits, and filing exports.

## Installation

```bash
loom add @veyll/tax-engine@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/invoice-rules`
- `@veyll/tax-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTaxableBase` | `forall t: TaxTotalBase(t) >= 0` |
| `NonNegativeTaxCollected` | `forall t: TaxTotalCollected(t) >= 0` |
| `TaxBoundedByBase` | `forall t: TaxTotalCollected(t) <= TaxTotalBase(t)` |
| `ExemptWithinBase` | `forall t: TaxTotalExempt(t) <= TaxTotalBase(t)` |
| `AuditIntegrityValid` | `forall t: TaxAuditValid(t) == 1` |
| `MonotonicTaxTick` | `forall t: TaxTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
