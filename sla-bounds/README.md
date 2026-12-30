# @veyll/sla-bounds

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-window error budgets, burn-rate thresholds, p50/p95/p99 latency envelopes, uptime ratio proofs, maintenance exclusions, and escalation deadlines.

## Installation

```bash
loom add @veyll/sla-bounds@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ErrorBudgetNonNegative` | `forall t: ErrorBudgetRemaining(t) >= 0` |
| `BurnRateWithinCap` | `forall t: BurnRateMilli(t) <= MaxBurnRateMilli(t)` |
| `LatencyP50Envelope` | `forall t: P50LatencyMs(t) <= P50BudgetMs(t)` |
| `LatencyP95Envelope` | `forall t: P95LatencyMs(t) <= P95BudgetMs(t)` |
| `LatencyP99Envelope` | `forall t: P99LatencyMs(t) <= P99BudgetMs(t)` |
| `UptimeRatioSloMet` | `forall t: UptimeBps(t) >= TargetUptimeBps(t)` |
| `MaintenanceExclusionValid` | `forall t: ExcludedDowntime(t) <= ApprovedMaintenance(t)` |
| `EscalationDeadlineMet` | `forall t: IncidentAckTicks(t) <= EscalationLimitTicks(t)` |
| `PercentilesOrdered` | `forall t: P50LatencyMs(t) <= P95LatencyMs(t) && P95LatencyMs(t) <= P99LatencyMs(t)` |
| `BadEventsConserved` | `forall t: TotalRequests(t) >= BadRequests(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
