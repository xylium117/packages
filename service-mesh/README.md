# @veyll/service-mesh

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Control and data-plane simulator for mTLS, L7 routing, retries, outlier ejection, circuit breaking, and traffic shadowing.

## Installation

```bash
loom add @veyll/service-mesh@1.0.0
```

## Composed Dependencies

- `@veyll/circuit-breaker`
- `@veyll/consistent-hash`
- `@veyll/sla-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeEndpoints` | `forall t: ActiveEndpoints(t) >= 0` |
| `NonNegativeEjected` | `forall t: EjectedEndpoints(t) >= 0` |
| `NonNegativeBreakers` | `forall t: OpenBreakers(t) >= 0` |
| `NonNegativeShadowed` | `forall t: ShadowedRequests(t) >= 0` |
| `NonNegativeMtls` | `forall t: MtlsVerified(t) >= 0` |
| `NonNegativeRetries` | `forall t: RetryAttempts(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
