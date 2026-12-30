# @veyll/derivatives-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Put-call parity bounds, Greeks convexity/monotonicity, option exercise deadlines, futures convergence, and swap cashflow matching invariants.

## Installation

```bash
loom add @veyll/derivatives-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `PutCallParityBounded` | `forall t: ParityResidualBps(t) >= -MaxParitySpreadBps(t) && ParityResidualBps(t) <= MaxParitySpreadBps(t)` |
| `OptionGammaNonNegative` | `forall t: LongOptionGamma(t) >= 0` |
| `CallDeltaBounded` | `forall t: CallDeltaBps(t) >= 0 && CallDeltaBps(t) <= 10000` |
| `PutDeltaBounded` | `forall t: PutDeltaBps(t) >= -10000 && PutDeltaBps(t) <= 0` |
| `ExerciseBeforeDeadline` | `forall t: ExerciseExecuted(t) == 0 \|\| CurrentTick(t) <= ExpiryTick(t)` |
| `FuturesBasisConverges` | `forall t: IsExpiryTick(t) == 0 \|\| FuturesBasisAbs(t) <= MaxExpiryBasis(t)` |
| `SwapNotionalMatched` | `forall t: SwapFixedNotional(t) == SwapFloatNotional(t)` |
| `SwapNetCashflowConserved` | `forall t: SwapNetSettlement(t) == SwapReceiveLeg(t) - SwapPayLeg(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
