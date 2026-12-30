# @veyll/api-gateway

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Policy enforcement API gateway with auth, quotas, schema validation, circuit breakers, request coalescing, and access logs.

## Installation

```bash
loom add @veyll/api-gateway@1.0.0
```

## Composed Dependencies

- `@veyll/access-policy`
- `@veyll/rate-limiter`
- `@veyll/schema-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeRequests` | `forall t: GatewayRequests(t) >= 0` |
| `NonNegativeAuthRejects` | `forall t: RejectedAuth(t) >= 0` |
| `NonNegativeRateLimited` | `forall t: RateLimitedCount(t) >= 0` |
| `NonNegativeCoalesced` | `forall t: CoalescedHits(t) >= 0` |
| `NonNegativeSchemaFailures` | `forall t: SchemaFailures(t) >= 0` |
| `NonNegativeBreakers` | `forall t: OpenUpstreamBreakers(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
