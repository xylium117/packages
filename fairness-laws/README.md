# @veyll/fairness-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Weak/strong fairness, bounded overtaking, proportional-share scheduling, max-min fairness, DRF multi-resource fairness, and starvation-freedom specs.

## Installation

```bash
loom add @veyll/fairness-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `WeakFairnessProgress` | `forall t: ContinuouslyEnabledIdle(t) <= MaxIdleTicks(t)` |
| `StrongFairnessProgress` | `forall t: InfinitelyEnabledStarved(t) == 0` |
| `BoundedOvertaking` | `forall t: OvertakeCount(t) <= MaxOvertakes(t)` |
| `StarvationFreedom` | `forall t: WaitTicks(t) <= StarvationLimit(t)` |
| `ProportionalShareBounded` | `forall t: ShareLagUnits(t) <= MaxLagUnits(t)` |
| `MaxMinFairnessNonNegative` | `forall t: MinAgentShare(t) >= 0` |
| `DrfDominantShareCap` | `forall t: DominantShareBps(t) <= 10000` |
| `ResourceCapacityConserved` | `forall t: AllocatedUnits(t) <= TotalCapacity(t)` |
| `NoNegativeWeight` | `forall t: AgentWeight(t) >= 1` |
| `WorkConservingIdleZero` | `forall t: UnallocatedWhileDemand(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
