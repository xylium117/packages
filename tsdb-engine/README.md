# @veyll/tsdb-engine

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic time-series database with Gorilla delta-of-delta compression, tumbling downsampling, retention policies, and range query engine.

## Installation

```bash
loom add @veyll/tsdb-engine@1.0.0
```

## Composed Dependencies

- `@veyll/columnar-frame`
- `@veyll/retention-laws`
- `@veyll/window-tumbling`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeSamples` | `forall t: TotalSamples(t) >= 0` |
| `NonNegativeBlocks` | `forall t: CompressedBlocks(t) >= 0` |
| `NonNegativeCutoff` | `forall t: RetentionCutoff(t) >= 0` |
| `NonNegativeEvicted` | `forall t: EvictedSamples(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
