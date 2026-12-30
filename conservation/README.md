# @veyll/conservation

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Closed/open flow conservation, multi-asset supply laws, mint/burn authorization bounds, slippage/dust envelopes, and tick-delta continuity proofs.

## Installation

```bash
loom add @veyll/conservation@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `ClosedFlowConserved` | `forall t: Inflow(t) == Outflow(t) + RetainedDelta(t)` |
| `OpenFlowNetBalance` | `forall t: OpenSupply(t) == OpenSupplyPrev(t) + Minted(t) - Burned(t)` |
| `MultiAssetSupplyConserved` | `forall t: AssetASupply(t) + AssetBSupply(t) == TotalPoolUnits(t)` |
| `MintAuthorityBounded` | `forall t: Minted(t) <= MaxMintCap(t)` |
| `BurnNotExceedingSupply` | `forall t: Burned(t) <= OpenSupplyPrev(t)` |
| `SlippageEnvelopeRespected` | `forall t: ExecutionSlippageBps(t) <= MaxSlippageBps(t)` |
| `DustThresholdBounded` | `forall t: DustRemainder(t) <= MaxDustUnits(t)` |
| `TickDeltaContinuous` | `forall t: TickDelta(t) <= MaxTickDelta(t)` |
| `NegativeDeltaBounded` | `forall t: TickDelta(t) >= MinTickDelta(t)` |
| `ReserveFloorMaintained` | `forall t: ReserveBalance(t) >= MinReserveFloor(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
