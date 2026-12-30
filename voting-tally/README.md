# @veyll/voting-tally

**Class:** `Weave` · **Version:** `1.0.0` · **Edition:** `2026`

Verifiable ranked-choice (STV/IRV), Condorcet, approval, and quadratic voting engines with recount audit trails.

## Installation

```bash
loom add @veyll/voting-tally@1.0.0
```

## Composed Dependencies

- `@veyll/conservation`
- `@veyll/uniqueness`

## Exported Constraints

| Constraint | Formula |
|---|---|
| `NonNegativeBallots` | `forall t: BallotsCast(t) >= 0` |
| `UniqueVoterParity` | `forall t: BallotsCast(t) == UniqueVoters(t)` |
| `ZeroDuplicateBallots` | `forall t: DuplicateBallots(t) == 0` |
| `AuditTrailSynced` | `forall t: AuditEvents(t) >= BallotsCast(t)` |

## Usage & Verification

```bash
veyl check --timeline=all --verify src/lib.vyl
veyl test .
loom check --strict-classes
```

## License

Dual-licensed under `MIT OR Apache-2.0` (see `LICENSE-MIT` and `LICENSE-APACHE`).
