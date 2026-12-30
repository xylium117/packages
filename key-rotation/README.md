# @veyll/key-rotation

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

KMS key lifecycle engine with envelope encryption, automatic rotation, dual-decrypt grace windows, revocation, and audit logging.

## Installation

```bash
loom add @veyll/key-rotation@1.0.0
```

## Composed Dependencies

- `@core/bitemporal-log`
- `@veyll/zero-trust-laws`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeActiveKeys` | `forall t: ActiveKeys(t) >= 0` |
| `NonNegativeGraceKeys` | `forall t: GraceKeys(t) >= 0` |
| `NonNegativeRevokedKeys` | `forall t: RevokedKeys(t) >= 0` |
| `NonNegativeRotations` | `forall t: RotationCount(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
