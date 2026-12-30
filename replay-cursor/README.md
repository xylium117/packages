# @veyll/replay-cursor

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Bidirectional seekable log cursor (step_fwd, step_rev, seek_tick, seek_hash) with bookmark pools and diff streaming.

## Installation

```bash
loom add @veyll/replay-cursor@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: CursorTick(t) >= 0` |
| `NonNegativeLogLen` | `forall t: LogLength(t) >= 0` |
| `CursorInBounds` | `forall t: CursorPos(t) >= 0 && CursorPos(t) <= LogLength(t)` |
| `NonNegativeBookmarks` | `forall t: BookmarkCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
