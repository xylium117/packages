# @veyll/budget-caps

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Hierarchical org/dept/project budget trees, encumbrance vs. actual laws, rollover policies, emergency override quorums, and burn-rate alerts.

## Installation

```bash
loom add @veyll/budget-caps@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `BudgetHierarchyConserved` | `forall t: ChildBudgetsSum(t) <= ParentBudgetCap(t)` |
| `EncumbrancePlusActualBounded` | `forall t: Encumbered(t) + ActualSpend(t) <= EffectiveCap(t)` |
| `EffectiveCapDefined` | `forall t: EffectiveCap(t) == BaseBudget(t) + RolloverAmount(t) + EmergencyOverride(t)` |
| `NonNegativeBudgetBuckets` | `forall t: BaseBudget(t) >= 0 && Encumbered(t) >= 0 && ActualSpend(t) >= 0 && RolloverAmount(t) >= 0` |
| `RolloverWithinPolicyCap` | `forall t: RolloverAmount(t) <= MaxRolloverCap(t)` |
| `EmergencyOverrideQuorum` | `forall t: EmergencyOverride(t) == 0 \|\| OverrideApprovals(t) >= RequiredOverrideQuorum(t)` |
| `BurnRateAlertConsistent` | `forall t: BurnRateBps(t) <= BurnAlertThresholdBps(t) \|\| BurnAlertActive(t) == 1` |
| `EncumbranceNonNegative` | `forall t: Encumbered(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
