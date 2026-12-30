# @veyll/mutex-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Mutual exclusion, deadlock/livelock freedom, lock-hierarchy acyclicity, starvation bounds, reentrancy limits, and reader-writer fairness invariants.

## Installation

```bash
loom add @veyll/mutex-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MutualExclusion` | `forall t: HoldersInCritical(t) <= 1 && HoldersInCritical(t) >= 0` |
| `DeadlockFreedom` | `forall t: WaitGraphCycles(t) == 0` |
| `LivelockBounded` | `forall t: LivelockSpins(t) <= MaxSpinBound(t)` |
| `LockHierarchyStrict` | `forall t: NextLockRank(t) > HeldLockRank(t)` |
| `StarvationBounded` | `forall t: WaitTicks(t) <= MaxWaitBound(t)` |
| `ReentrancyBounded` | `forall t: ReentrantDepth(t) >= 0 && ReentrantDepth(t) <= MaxReentrantDepth(t)` |
| `ReaderWriterExclusion` | `forall t: ActiveWriters(t) <= 1 && (ActiveWriters(t) == 0 \|\| ActiveReaders(t) == 0)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
