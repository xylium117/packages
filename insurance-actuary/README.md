# @veyll/insurance-actuary

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Insurance underwriting, chain-ladder and Bornhuetter-Ferguson reserve triangles, claims adjudication, and quota-share/XoL reinsurance.

## Installation

```bash
loom add @veyll/insurance-actuary@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/ledger`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeReserves` | `forall t: ActuaryTotalReserves(t) >= 0` |
| `NonNegativeWrittenPremium` | `forall t: ActuaryWrittenPremium(t) >= 0` |
| `SolvencyCapitalHolds` | `forall t: ActuarySurplusCapital(t) + ActuaryWrittenPremium(t) >= ActuaryTotalReserves(t)` |
| `ClaimsWithinPolicyLimits` | `forall t: ActuaryIncurredClaims(t) >= ActuaryPaidClaims(t)` |
| `ReinsuranceCessionBounded` | `forall t: ActuaryCededClaims(t) <= ActuaryIncurredClaims(t)` |
| `MonotonicActuaryTick` | `forall t: ActuaryTick(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
