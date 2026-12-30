# @veyll/totp-verifier

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

RFC 6238/4226 TOTP/HOTP and backup-code engine with drift skew, rate limits, replay blocking, and recovery flows

## Installation

```bash
loom add @veyll/totp-verifier@1.0.0
```

## Composed Dependencies

- `@veyll/rate-limits`
- `@veyll/uniqueness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `totp_replay_blocked` | `A TOTP time-step equal to or older than last_accepted_step must be rejected` |
| `hotp_counter_monotonic` | `HOTP counter must strictly advance on each accepted code` |
| `backup_code_single_use` | `Each recovery backup code may be consumed at most once` |
| `rate_limit_lockout` | `Exceeding max_attempts within window_sec locks verification until locked_until_sec` |
| `drift_skew_bounded` | `Time-step drift checks are bounded by policy skew_steps` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
