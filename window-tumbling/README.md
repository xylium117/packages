# @veyll/window-tumbling

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

High-throughput tumbling and hopping window accumulator with incremental pre-aggregation, pane firing, and exact retraction diffs.

## Installation

```bash
loom add @veyll/window-tumbling@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ActiveWindowsNonNegative` | `forall t: ActiveWindows(t) >= 0` |
| `FiredPanesNonNegative` | `forall t: FiredPanes(t) >= 0` |
| `RetractionsNonNegative` | `forall t: RetractionCount(t) >= 0` |
| `IngestedNonNegative` | `forall t: IngestedEvents(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
