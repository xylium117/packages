# @veyll/deadline-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Real-time EDF/RMS schedulability bounds, hard/soft/firm deadlines, grace windows, jitter envelopes, priority-inheritance limits, and WCET margins.

## Installation

```bash
loom add @veyll/deadline-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `HardDeadlineMet` | `forall t: CompletionTick(t) <= AbsoluteDeadline(t)` |
| `GraceWindowBounded` | `forall t: SoftOverrunTicks(t) <= GraceWindowTicks(t)` |
| `EdfUtilizationBound` | `forall t: TotalUtilizationBps(t) <= 10000` |
| `RmsUtilizationBound` | `forall t: RmsUtilizationBps(t) <= RmsLiuLaylandCapBps(t)` |
| `JitterEnvelopeBounded` | `forall t: ReleaseJitterTicks(t) <= MaxJitterTicks(t)` |
| `PriorityInheritanceBounded` | `forall t: BlockingTicks(t) <= MaxBlockingTicks(t)` |
| `WcetMarginPreserved` | `forall t: ObservedExecTicks(t) <= WcetCeilingTicks(t)` |
| `FirmDeadlineValueGuard` | `forall t: LateFirmAccepted(t) == 0` |
| `PeriodPositive` | `forall t: TaskPeriodTicks(t) >= 1` |
| `SlackNonNegative` | `forall t: RemainingSlackTicks(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
