# @veyll/options-pricer

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Options pricing suite with Black-Scholes-Merton, CRR binomial/trinomial trees, finite-difference PDE, Heston stochastic vol, and Greeks.

## Installation

```bash
loom add @veyll/options-pricer@1.0.0
```

## Composed Dependencies

- `@veyll/autodiff`
- `@veyll/derivatives-laws`
- `@veyll/monte-carlo`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MonotonicPricerTick` | `forall t: PricerTick(t) >= 0` |
| `NonNegativeCall` | `forall t: CallPriceCents(t) >= 0` |
| `NonNegativePut` | `forall t: PutPriceCents(t) >= 0` |
| `IntrinsicFloorEnforced` | `forall t: IntrinsicFloorOk(t) == 1` |
| `PutCallParityEnforced` | `forall t: PutCallParityOk(t) == 1` |
| `ConvexityEnforced` | `forall t: ConvexityOk(t) == 1` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
