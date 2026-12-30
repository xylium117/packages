# @veyll/container-sched

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Bin-packing cluster scheduler supporting affinity/anti-affinity, taints, preemption, gang scheduling, and quotas.

## Installation

```bash
loom add @veyll/container-sched@1.0.0
```

## Composed Dependencies

- `@veyll/bipartite-match`
- `@veyll/fairness-laws`
- `@veyll/schedule-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeScheduled` | `forall t: ScheduledPods(t) >= 0` |
| `NonNegativePreemptions` | `forall t: PreemptedPods(t) >= 0` |
| `NonNegativeAllocatedCpu` | `forall t: AllocatedCpuMillicores(t) >= 0` |
| `ZeroQuotaViolations` | `forall t: QuotaViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
