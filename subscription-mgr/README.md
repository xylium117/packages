# @veyll/subscription-mgr

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Full lifecycle SaaS subscription engine with trials, prorated upgrades/downgrades, pauses, coupons, renewals, and tax hooks.

## Installation

```bash
loom add @veyll/subscription-mgr@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/deadline-rules`
- `@veyll/ledger`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicSubTick` | `forall t: SubTick(t) >= 0` |
| `NonNegativeActiveSubs` | `forall t: ActiveSubs(t) >= 0` |
| `NonNegativeTrialSubs` | `forall t: TrialSubs(t) >= 0` |
| `NonNegativePausedSubs` | `forall t: PausedSubs(t) >= 0` |
| `NonNegativeMrr` | `forall t: TotalMrrCents(t) >= 0` |
| `NonNegativeTax` | `forall t: TotalTaxCents(t) >= 0` |
| `NoGraceViolations` | `forall t: GraceViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
