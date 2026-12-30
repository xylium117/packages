# @veyll/access-policy

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Formal RBAC/ABAC/ReBAC policy invariants, deny-overrides-allow, least-privilege proofs, separation-of-duties, delegation depth caps, and privilege-escalation checks.

## Installation

```bash
loom add @veyll/access-policy@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `DenyOverridesAllow` | `forall t: ExplicitDeny(t) * AllowDecision(t) == 0` |
| `LeastPrivilegeSubset` | `forall t: GrantedPerms(t) <= RequiredPerms(t)` |
| `StaticSodDisjoint` | `forall t: StaticSodConflict(t) == 0` |
| `DynamicSodDisjoint` | `forall t: DynamicSodConflict(t) == 0` |
| `DelegationDepthBounded` | `forall t: DelegationDepth(t) <= MaxDelegationDepth(t)` |
| `NoPrivilegeEscalation` | `forall t: EscalatedPerms(t) == 0` |
| `RoleGraphAcyclic` | `forall t: RoleCycleCount(t) == 0` |
| `RebacPathRequired` | `forall t: UnverifiedRebacGrant(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
