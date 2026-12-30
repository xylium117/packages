# @veyll/leader-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

At-most-one leader per term, monotonically increasing fencing tokens, lease exclusivity under clock-drift bounds, and step-down safety.

## Installation

```bash
loom add @veyll/leader-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `AtMostOneLeaderPerTerm` | `forall t: LeadersInTerm(t) <= 1 && LeadersInTerm(t) >= 0` |
| `FencingTokenMonotonic` | `forall t: CurrentFenceToken(t) >= PrevFenceToken(t)` |
| `LeaseExclusivityUnderDrift` | `forall t: OverlappingLeases(t) == 0 && LeaseDriftMargin(t) >= 0` |
| `StepDownOnHigherTerm` | `forall t: LeaderTerm(t) >= HighestSeenTerm(t)` |
| `ActiveLeaderHasValidLease` | `forall t: LeaderActive(t) == 0 \|\| LeaseRemaining(t) > ClockDriftBound(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
