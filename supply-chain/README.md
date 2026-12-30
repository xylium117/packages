# @veyll/supply-chain

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

End-to-end lot/serial traceability, bill-of-materials lineage, cold-chain excursions, and custody-transfer ledger.

## Installation

```bash
loom add @veyll/supply-chain@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/merkle-log`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeLotUnits` | `forall t: TotalLotUnits(t) >= 0` |
| `MassBalanceConserved` | `forall t: TotalLotUnits(t) == ConservedLotUnits(t)` |
| `NonNegativeCustodyHops` | `forall t: CustodyHops(t) >= 0` |
| `MerkleLogSynced` | `forall t: MerkleSeq(t) >= CustodyHops(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
