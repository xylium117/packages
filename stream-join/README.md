# @veyll/stream-join

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Temporal window inner, left, outer, and ASOF joins with late-event buffering, watermark eviction, and deterministic tie-breaking.

## Installation

```bash
loom add @veyll/stream-join@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `LeftBufNonNegative` | `forall t: LeftBuffered(t) >= 0` |
| `RightBufNonNegative` | `forall t: RightBuffered(t) >= 0` |
| `MatchedNonNegative` | `forall t: MatchedPairs(t) >= 0` |
| `OuterNonNegative` | `forall t: OuterUnmatched(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
