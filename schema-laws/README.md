# @veyll/schema-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Forward/backward/full schema-evolution compatibility, required-field preservation, type-widening legality, enum monotonicity, and strict JSON contract rules.

## Installation

```bash
loom add @veyll/schema-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `BackwardCompatibilityPreserved` | `forall t: BackwardBreaks(t) == 0` |
| `ForwardCompatibilityPreserved` | `forall t: ForwardBreaks(t) == 0` |
| `RequiredFieldsPreserved` | `forall t: DroppedRequiredFields(t) == 0` |
| `TypeWideningOnly` | `forall t: IllegalTypeNarrowing(t) == 0` |
| `EnumMonotonicity` | `forall t: RemovedEnumVariants(t) == 0` |
| `StrictJsonContractValid` | `forall t: ContractViolations(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
