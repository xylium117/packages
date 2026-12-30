# @veyll/cron-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Calendar and cron recurrence laws: calendar/recurrence axioms, DST gap/overlap determinism, leap-year/leap-second handling, catch-up policies, and single-run-per-slot guarantees.

## Installation

```bash
loom add @veyll/cron-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `SingleRunPerSlot` | `forall t: SlotRuns(t) >= 0 && SlotRuns(t) <= MaxRunsPerSlot(t)` |
| `CalendarMonthBounds` | `forall t: Month(t) >= 1 && Month(t) <= 12` |
| `CalendarDayBounds` | `forall t: DayOfMonth(t) >= 1 && DayOfMonth(t) <= 31` |
| `ClockHourMinuteBounds` | `forall t: Hour(t) >= 0 && Hour(t) <= 23 && Minute(t) >= 0 && Minute(t) <= 59` |
| `LeapSecondBounds` | `forall t: Second(t) >= 0 && Second(t) <= 60` |
| `DstDeterminism` | `forall t: DstAmbiguousUnresolved(t) == 0` |
| `CatchupBounded` | `forall t: CatchupBacklog(t) >= 0 && CatchupBacklog(t) <= MaxCatchupRuns(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
