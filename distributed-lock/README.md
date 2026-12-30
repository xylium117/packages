# @veyll/distributed-lock

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Fencing-token distributed lock & semaphore service with lease renewal, FIFO wait queues, wait-for graph deadlock detection, and deterministic audit replay.

## Installation

```bash
loom add @veyll/distributed-lock@1.0.0
```

## Composed Dependencies

- `@veyll/leader-lease`
- `@veyll/mutex-laws`
- `@veyll/tarjan-scc`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MutualExclusion` | `forall t: HoldersInCritical(t) <= 1 && HoldersInCritical(t) >= 0` |
| `SemaphoreBounded` | `forall t: SemaphoreUsed(t) >= 0 && SemaphoreUsed(t) <= SemaphoreCapacity(t)` |
| `FencingMonotonic` | `forall t: FencingToken(t) >= PrevFencingToken(t)` |
| `DeadlockFreedom` | `forall t: WaitGraphCycles(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
