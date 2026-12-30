# @veyll/paxos-core

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Single-decree, Multi-Paxos, EPaxos, and Mencius consensus protocols with learner catch-up and epoch reconfiguration.

## Installation

```bash
loom add @veyll/paxos-core@1.0.0
```

## Composed Dependencies

- `@veyll/leader-laws`
- `@veyll/quorum-rules`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicBallot` | `forall t: PaxosBallot(t) >= PaxosPrevBallot(t)` |
| `QuorumIntersection` | `forall t: 2 * PaxosQuorumSize(t) > PaxosClusterSize(t)` |
| `SingleChosenPerSlot` | `forall t: PaxosChosenInSlot(t) <= 1 && PaxosChosenInSlot(t) >= 0` |
| `EpochMonotonicity` | `forall t: PaxosEpoch(t) >= PaxosPrevEpoch(t)` |
| `MenciusPartitionValid` | `forall t: PaxosMenciusOwner(t) >= 0` |
| `MonotonicPaxosTick` | `forall t: PaxosTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
