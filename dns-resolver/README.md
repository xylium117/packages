# @veyll/dns-resolver

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Deterministic authoritative/recursive DNS model with DNSSEC chain validation, TTL caching, and geo-routing policies.

## Installation

```bash
loom add @veyll/dns-resolver@1.0.0
```

## Composed Dependencies

- `@core/lru-deterministic`
- `@core/patricia-trie`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeCached` | `forall t: CachedRecords(t) >= 0` |
| `NonNegativeHits` | `forall t: CacheHits(t) >= 0` |
| `NonNegativeMisses` | `forall t: CacheMisses(t) >= 0` |
| `NonNegativeDnssecFailures` | `forall t: DnssecFailures(t) >= 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
