# @veyll/retry-backoff

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic exponential and Fibonacci backoff engines with full, equal, and decorrelated SplitMix64 jitter, retry budgets, and hedging timers.

## Installation

```bash
loom add @veyll/retry-backoff@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeAttempts` | `forall t: RetryAttempt(t) >= 0` |
| `AttemptsWithinMax` | `forall t: RetryAttempt(t) <= MaxRetries(t)` |
| `NonNegativeBudget` | `forall t: RetryBudgetTokens(t) >= 0` |
| `NonNegativeHedges` | `forall t: HedgeCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
