# @veyll/workflow-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Durable execution and saga orchestrator supporting timers, signals, compensation graphs, versioning, and deterministic replay.

## Installation

```bash
loom add @veyll/workflow-engine@1.0.0
```

## Composed Dependencies

- `@veyll/saga-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ValidPhase` | `forall t: WorkflowPhase(t) >= 0` |
| `MaxPhase` | `forall t: WorkflowPhase(t) <= 4` |
| `NonNegativeExecuted` | `forall t: ExecutedSteps(t) >= 0` |
| `NonNegativeCompensated` | `forall t: CompensatedSteps(t) >= 0` |
| `CompensatedBound` | `forall t: CompensatedSteps(t) <= ExecutedSteps(t)` |
| `NonNegativeTimers` | `forall t: ActiveTimers(t) >= 0` |
| `NonNegativeSignals` | `forall t: PendingSignals(t) >= 0` |
| `NonNegativeCursor` | `forall t: ReplayCursor(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
