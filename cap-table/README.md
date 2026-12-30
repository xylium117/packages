# @veyll/cap-table

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Equity cap-table engine with vesting schedules, 409A/dilution modeling, SAFE/convertible note conversion waterfalls, and exit payouts.

## Installation

```bash
loom add @veyll/cap-table@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/conservation`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicCapTick` | `forall t: CapTick(t) >= 0` |
| `NonNegativeIssuedShares` | `forall t: IssuedShares(t) >= 0` |
| `IssuedWithinAuthorized` | `forall t: IssuedShares(t) <= AuthorizedShares(t)` |
| `NonNegativePool` | `forall t: PoolRemainingShares(t) >= 0` |
| `ExitProceedsConserved` | `forall t: ExitProceedsCents(t) == ExitDistributedCents(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
