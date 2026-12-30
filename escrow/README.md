# @veyll/escrow

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Multi-party conditional escrow, milestone workflows, dispute arbitration, FX legs, and regulatory hold management.

## Installation

```bash
loom add @veyll/escrow@1.0.0
```

## Composed Dependencies

- `@veyll/escrow-laws`
- `@veyll/ltl-patterns`
- `@veyll/two-phase-commit`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `EscrowConservation` | `forall t: EscrowLocked(t) + EscrowReleased(t) + EscrowRefunded(t) == EscrowDeposited(t)` |
| `NonNegativeEscrow` | `forall t: EscrowLocked(t) >= 0 && EscrowReleased(t) >= 0 && EscrowRefunded(t) >= 0 && EscrowDeposited(t) >= 0` |
| `NonNegativeHolds` | `forall t: ActiveHolds(t) >= 0` |
| `DisputeBinary` | `forall t: DisputeFrozen(t) == 0 \|\| DisputeFrozen(t) == 1` |
| `ArbitrationSplitConserved` | `forall t: ArbAwardBuyer(t) + ArbAwardSeller(t) == ArbDisputedAmount(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
