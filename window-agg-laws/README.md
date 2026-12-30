# @veyll/window-agg-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Tumbling, hopping, sliding, and session window axioms, watermark monotonicity, late-data dropping/side-output bounds, and exact pane completeness.

## Installation

```bash
loom add @veyll/window-agg-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `WatermarkMonotonic` | `forall t: WatermarkTick(t) >= PrevWatermarkTick(t)` |
| `WindowBoundsOrdered` | `forall t: WindowStartTick(t) < WindowEndTick(t)` |
| `AllowedLatenessNonNegative` | `forall t: AllowedLatenessTicks(t) >= 0` |
| `LateDropBounded` | `forall t: DroppedLateEvents(t) <= LateEventBudget(t)` |
| `SideOutputConserved` | `forall t: MainOutputCount(t) + SideOutputCount(t) == TotalIngestedCount(t)` |
| `PaneCompletenessExact` | `forall t: EmittedPaneEvents(t) == ExpectedPaneEvents(t)` |
| `SessionGapPositive` | `forall t: SessionGapTicks(t) >= 1` |
| `HopSlidePositive` | `forall t: HopSlideTicks(t) >= 1` |
| `TumblingDisjoint` | `forall t: TumblingOverlapCount(t) == 0` |
| `FinalizedPaneImmutable` | `forall t: MutatedClosedPane(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
