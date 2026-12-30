# @veyll/oauth-state

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Complete OAuth 2.1 / OIDC / PKCE / Device-Flow / Token-Exchange state machine with replay and CSRF proofs

## Installation

```bash
loom add @veyll/oauth-state@1.0.0
```

## Composed Dependencies

- `@veyll/deadline-rules`
- `@veyll/uniqueness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `pkce_s256_only` | `OAuth 2.1 authorization code flows must enforce PKCE S256 and reject plain downgrade` |
| `csrf_and_nonce_bound` | `CSRF token and OIDC nonce must match the initiating session and never be replayed` |
| `single_use_auth_code` | `Authorization codes and device codes must be single-use and invalidated on exchange` |
| `deadline_enforced` | `All authorization codes, device codes, and sessions must fail after expires_sec` |
| `device_poll_throttled` | `Device flow polling must respect poll_interval_sec` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
