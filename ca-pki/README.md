# @veyll/ca-pki

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Internal PKI & certificate lifecycle engine (CSR policy, chain validation, CRL/OCSP stapling, short-lived certs).

## Installation

```bash
loom add @veyll/ca-pki@1.0.0
```

## Composed Dependencies

- `@veyll/retention-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeIssued` | `forall t: IssuedCerts(t) >= 0` |
| `RevokedWithinIssued` | `forall t: RevokedCerts(t) <= IssuedCerts(t)` |
| `ShortLivedCertTtl` | `forall t: LastCertTtlMs(t) <= MaxCertTtlMs(t)` |
| `ZeroChainViolations` | `forall t: ChainViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
