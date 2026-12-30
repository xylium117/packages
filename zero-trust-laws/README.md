# @veyll/zero-trust-laws

**Class:** `Knot` · **Version:** `1.0.0` · **Edition:** `2026`

Continuous mutual authentication, short-lived credential TTLs, device-posture gating, least-route microsegmentation, and lateral-movement blocking specs.

## Installation

```bash
loom add @veyll/zero-trust-laws@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `MutualAuthVerified` | `forall t: UnauthenticatedRequests(t) == 0` |
| `CredentialTtlBounded` | `forall t: CredentialTtl(t) <= MaxCredentialTtl(t)` |
| `CredentialNotExpired` | `forall t: ExpiredCredentialUses(t) == 0` |
| `DevicePostureCompliant` | `forall t: UnhealthyDeviceGrants(t) == 0` |
| `LeastRouteMicrosegmented` | `forall t: UnauthorizedRouteCount(t) == 0` |
| `LateralMovementBlocked` | `forall t: LateralHopCount(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
