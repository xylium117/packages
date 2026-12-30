# @veyll/swim-probe

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

Full SWIM + Lifeguard failure detector (Alive, Suspect, Dead) with indirect ping-req, piggyback dissemination, and suspicion timers.

## Installation

```bash
loom add @veyll/swim-probe@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: SwimTick(t) >= 0` |
| `NonNegativeAlive` | `forall t: AliveCount(t) >= 0` |
| `NonNegativeSuspect` | `forall t: SuspectCount(t) >= 0` |
| `NonNegativeDead` | `forall t: DeadCount(t) >= 0` |
| `BoundedLhm` | `forall t: LocalHealthMultiplier(t) >= 0` |
| `LhmMaxCap` | `forall t: LocalHealthMultiplier(t) <= 8` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
