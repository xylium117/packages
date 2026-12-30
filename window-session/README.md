# @veyll/window-session

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Inactivity-gap sessionizer supporting out-of-order merging, max-session caps, early speculative triggers, and state eviction.

## Installation

```bash
loom add @veyll/window-session@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `OpenSessionsNonNegative` | `forall t: OpenSessions(t) >= 0` |
| `ClosedSessionsNonNegative` | `forall t: ClosedSessions(t) >= 0` |
| `MergedNonNegative` | `forall t: MergedSessions(t) >= 0` |
| `SpeculativeNonNegative` | `forall t: SpeculativeFires(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
