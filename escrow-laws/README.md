# @veyll/escrow-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-party release quorums, milestone dependency DAGs, dispute freeze windows, auto-refund expiries, partial release conservation, and arbitration rules.

## Installation

```bash
loom add @veyll/escrow-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `EscrowConservation` | `forall t: EscrowLocked(t) + EscrowReleased(t) + EscrowRefunded(t) == EscrowDeposited(t)` |
| `NonNegativeBalances` | `forall t: EscrowLocked(t) >= 0 && EscrowReleased(t) >= 0 && EscrowRefunded(t) >= 0` |
| `ReleaseQuorumValid` | `forall t: ReleaseApprovals(t) >= RequiredQuorum(t)` |
| `DisputeFreezeActive` | `forall t: DisputeFrozen(t) == 0 \|\| ReleaseDelta(t) == 0` |
| `AutoRefundBeforeExpiry` | `forall t: RefundDelta(t) == 0 \|\| CurrentTick(t) >= ExpiryTick(t)` |
| `ArbitrationSplitConserved` | `forall t: ArbAwardBuyer(t) + ArbAwardSeller(t) == ArbDisputedAmount(t)` |
| `MilestoneCountBounded` | `forall t: CompletedMilestones(t) <= TotalMilestones(t)` |
| `DisputeWindowBounded` | `forall t: DisputeWindowEnd(t) >= DisputeWindowStart(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
