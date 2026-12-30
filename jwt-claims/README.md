# @veyll/jwt-claims

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic JWT/JWS/PASETO claim validator with JWKS rotation, audience/issuer/skew guards, and revocation lists

## Installation

```bash
loom add @veyll/jwt-claims@1.0.0
```

## Composed Dependencies

- `@veyll/uniqueness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `reject_alg_none` | `Tokens with alg=none or empty algorithm must always be rejected` |
| `jwks_rotation_valid` | `Signing key kid must exist in JWKS, match algorithm, and not be retired` |
| `issuer_and_audience_exact` | `Token iss and aud must match policy expected_iss and expected_aud` |
| `skew_and_ttl_bounded` | `Token nbf/exp must satisfy clock skew bounds and exp - iat <= max_ttl_sec` |
| `jti_no_replay_or_revocation` | `JTI must not be revoked, subject-revoked, or previously seen` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
