# @veyll/clearinghouse

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

CCP multilateral netting, novation, intraday margin calls, default-fund waterfall, and atomic DvP settlement.

## Installation

```bash
loom add @veyll/clearinghouse@1.0.0
```

## Composed Dependencies

- `@veyll/basel-iii-rules`
- `@veyll/max-flow`
- `@veyll/settlement-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeMargins` | `forall t: TotalInitialMargin(t) >= 0 && DefaultFundPool(t) >= 0 && SkinInGame(t) >= 0` |
| `NonNegativeSettlement` | `forall t: UnsettledGross(t) >= 0 && SettledNet(t) >= 0` |
| `NonNegativeDefaults` | `forall t: DefaultedMembers(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
