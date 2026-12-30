# @veyll/sbom-verifier

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

CycloneDX/SPDX SBOM ingestion, license-compliance graphs, VEX vulnerability reachability, and provenance auditing

## Installation

```bash
loom add @veyll/sbom-verifier@1.0.0
```

## Composed Dependencies

- `@veyll/graph-laws`
- `@veyll/semver-contract`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `sbom_format_valid` | `Only CycloneDX and SPDX SBOM formats with valid root_purl are accepted` |
| `dependency_graph_acyclic` | `Runtime dependency graph must be free of dependency cycles` |
| `license_compliance_enforced` | `All components must have allowed licenses and no forbidden copyleft in runtime` |
| `vex_reachable_vuln_blocked` | `Affected VEX advisories on runtime-reachable components must fail the gate` |
| `provenance_slsa_verified` | `Components must have SHA-256 checksums and meet minimum SLSA provenance level` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
