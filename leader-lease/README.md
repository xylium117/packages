# @veyll/leader-lease

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Single-leader election and lease-renewal strand integrating std::sync::Ballot, pre-vote optimization, and check-quorum step-down.

## Installation

```bash
loom add @veyll/leader-lease@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTerm` | `forall t: Term(t) >= 0` |
| `AtMostOneLeader` | `forall t: LeaderCount(t) <= 1` |
| `NonNegativeLeader` | `forall t: LeaderCount(t) >= 0` |
| `ValidQuorumSize` | `forall t: QuorumSize(t) >= 1` |
| `LeaseRequiresLeader` | `forall t: LeaseActive(t) <= LeaderCount(t)` |
| `NonNegativeStepDowns` | `forall t: StepDownCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
