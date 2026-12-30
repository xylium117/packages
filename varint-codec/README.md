# @veyll/varint-codec

**Class:** `Strand` · **Version:** `1.0.0` · **Edition:** `2026`

LEB128, ZigZag, Protobuf-wire, CBOR, and canonical binary codecs with strict length/nesting bounds and fuzz-grade decoders.

## Installation

```bash
loom add @veyll/varint-codec@1.0.0
```

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeTick` | `forall t: CodecTick(t) >= 0` |
| `NonNegativeBytes` | `forall t: BytesProcessed(t) >= 0` |
| `DepthWithinBounds` | `forall t: NestingDepth(t) >= 0 && NestingDepth(t) <= MaxNestingLimit(t)` |
| `ValidMaxLimit` | `forall t: MaxNestingLimit(t) > 0` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
