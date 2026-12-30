# @veyll/grid-balancer

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Power-grid DC/AC load flow, renewable battery storage AGC dispatch, frequency regulation, and N-1 thermal-line contingency simulator.

## Installation

```bash
loom add @veyll/grid-balancer@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/linalg-sparse`
- `@veyll/max-flow`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeDispatchTicks` | `forall t: DispatchTicks(t) >= 0` |
| `PowerBalanceConserved` | `forall t: PowerMismatchMw(t) <= MaxMismatchMw(t)` |
| `ZeroThermalOverloads` | `forall t: ThermalOverloads(t) == 0` |
| `FrequencyWithinEnvelope` | `forall t: FrequencyDevMHz(t) <= MaxFreqDevMHz(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
