# @veyll/job-scheduler

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Distributed DAG workflow and cron scheduler with worker leases, priorities, backfills, retries, SLAs, and dead-letter queues.

## Installation

```bash
loom add @veyll/job-scheduler@1.0.0
```

## Composed Dependencies

- `@veyll/lease-timer`
- `@veyll/retry-backoff`
- `@veyll/schedule-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeLeases` | `forall t: ActiveLeases(t) >= 0` |
| `LeaseCapacity` | `forall t: ActiveLeases(t) <= MaxLeases(t)` |
| `NonNegativeQueued` | `forall t: QueuedJobs(t) >= 0` |
| `NonNegativeRunning` | `forall t: RunningJobs(t) >= 0` |
| `NonNegativeCompleted` | `forall t: CompletedJobs(t) >= 0` |
| `NonNegativeDlq` | `forall t: DeadLetterCount(t) >= 0` |
| `ValidBackfillFlag` | `forall t: BackfillActive(t) >= 0` |
| `MaxBackfillFlag` | `forall t: BackfillActive(t) <= 1` |
| `NonNegativeSlaViolations` | `forall t: SlaViolations(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
