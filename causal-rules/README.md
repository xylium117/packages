# @veyll/causal-rules

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Happens-before integrity, causal+, read-your-writes, monotonic reads/writes, writes-follow-reads, and no-future-read session consistency specs.

## Installation

```bash
loom add @veyll/causal-rules@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `HappensBeforeAcyclic` | `forall t: CauseClock(t) < EffectClock(t)` |
| `ReadYourWrites` | `forall t: SessionReadClock(t) >= SessionLastWriteClock(t)` |
| `MonotonicReads` | `forall t: CurrentReadClock(t) >= PrevReadClock(t)` |
| `MonotonicWrites` | `forall t: CurrentWriteClock(t) >= PrevWriteClock(t)` |
| `WritesFollowReads` | `forall t: WriteAfterReadClock(t) >= LastObservedReadClock(t)` |
| `NoFutureReads` | `forall t: ObservedClock(t) <= CausalFrontier(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
