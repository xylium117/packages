# @veyll/consistent-hash

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Virtual-node, Rendezvous (HRW), Maglev, and Jump consistent hashing rings with rack-aware replication and minimal-movement rebalance plans.

## Installation

```bash
loom add @veyll/consistent-hash@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeNodes` | `forall t: NodeCount(t) >= 0` |
| `NonNegativeVnodes` | `forall t: VnodeCount(t) >= 0` |
| `PositiveReplication` | `forall t: ReplicationFactor(t) >= 1` |
| `NonNegativeMoved` | `forall t: MovedKeys(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
