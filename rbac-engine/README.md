# @veyll/rbac-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

High-speed RBAC engine with DAG role hierarchies, static/dynamic Separation of Duties, temporal grants, explainable decisions, and policy diffs.

## Installation

```bash
loom add @veyll/rbac-engine@1.0.0
```

## Composed Dependencies

- `@core/temporal-map`
- `@veyll/access-policy`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `RoleGraphAcyclic` | `forall t: RoleCycleCount(t) == 0` |
| `StaticSodDisjoint` | `forall t: StaticSodConflict(t) == 0` |
| `DynamicSodDisjoint` | `forall t: DynamicSodConflict(t) == 0` |
| `ExpiredGrantsDenied` | `forall t: ExpiredGrantAllows(t) == 0` |
| `DenyOverridesAllow` | `forall t: ExplicitDeny(t) * AllowDecision(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
