# @veyll/privacy-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

GDPR/CCPA/DPDP data-minimization, purpose-limitation, consent-before-process, cross-border residency bounds, and verifiable right-to-erasure proofs.

## Installation

```bash
loom add @veyll/privacy-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DataMinimizationEnforced` | `forall t: ExcessiveFieldsCount(t) == 0` |
| `PurposeLimitationEnforced` | `forall t: UnconsentedPurposeCount(t) == 0` |
| `ConsentBeforeProcess` | `forall t: ProcessingWithoutConsent(t) == 0` |
| `RetentionBoundRespected` | `forall t: ExpiredRetentionCount(t) == 0` |
| `CrossBorderResidencyValid` | `forall t: IllegalTransferCount(t) == 0` |
| `RightToErasureVerified` | `forall t: ResidualErasedCopies(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
