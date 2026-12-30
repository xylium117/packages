# @veyll/anomaly-guard

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic streaming anomaly detector (EWMA, CUSUM, MAD, seasonal decomposition) with alert deduplication.

## Installation

```bash
loom add @veyll/anomaly-guard@1.0.0
```

## Composed Dependencies

- `@core/reversible-ring`
- `@veyll/sla-bounds`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSamples` | `forall t: SamplesProcessed(t) >= 0` |
| `NonNegativeAlerts` | `forall t: AlertsEmitted(t) >= 0` |
| `NonNegativeSuppressed` | `forall t: SuppressedAlerts(t) >= 0` |
| `SlaBreachBounded` | `forall t: SlaBreaches(t) == 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
