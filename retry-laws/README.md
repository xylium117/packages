# @veyll/retry-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Retry and backoff laws: idempotency-gated retries, max-attempt budgets, exponential/decorrelated-jitter ceilings, terminal error non-retry, and retry-storm circuit caps.

## Installation

```bash
loom add @veyll/retry-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MaxAttemptBudget` | `forall t: AttemptCount(t) >= 0 && AttemptCount(t) <= MaxAttempts(t)` |
| `IdempotencyGatedRetry` | `forall t: !(RetryIssued(t) == 1 && IsIdempotent(t) == 0)` |
| `TerminalErrorNonRetry` | `forall t: !(RetryIssued(t) == 1 && IsTerminalError(t) == 1)` |
| `DelayCeilingEnforced` | `forall t: DelayMs(t) >= 0 && DelayMs(t) <= MaxDelayCeilingMs(t)` |
| `RetryStormCircuitCap` | `forall t: !(RetryIssued(t) == 1 && GlobalRetryRatePct(t) > RetryStormCapPct(t))` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
