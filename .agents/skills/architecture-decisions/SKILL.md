---
name: architecture-decisions
description: Use when a design choice affects money, permissions, module boundaries or data ownership and must be recorded. Writes a numbered ADR with options, consequences and a fitness function.
---

# Architecture decision record

A decision that is not written down will be re-litigated by the next agent or the next month.
Record decisions in `docs/decisions/NNNN-<slug>.md`.

## When to write one

- a module boundary or ownership rule changes
- a money or permission rule gets a new interpretation
- a technology is adopted or replaced (SQLite -> Postgres, scheduler, library)
- a previously recorded decision is being revisited

## Template

```markdown
# NNNN. <Decision in one line>

- Status: proposed | accepted | superseded by NNNN
- Date: YYYY-MM-DD
- Deciders: <who or which role>
- Value: <the chosen value or rule in one line>
- Source: <citation> | Rationale: <why this value, for a demo choice>

## Context
The forces at play: requirements, constraints, regulation, cost, risk.

## Options considered
| Option | Pros | Cons | Cost of reversal |
|---|---|---|---|

## Decision
The option chosen and why, with the reasoning that tipped it.

## Consequences
What becomes easier, what becomes harder, what must now be true elsewhere.

## Fitness function
The check that keeps this true: a test, a lint rule, a CI gate, or `npm run verify`
runs `scripts/check-<name>`. A decision with no check is a wish.

## Revisit when
The signal that should reopen this decision.
```

## Rules

- One decision per file. Link superseded ADRs instead of editing them.
- Options must include at least one genuinely considered alternative. If there was no
  alternative, say why briefly rather than pretending.
- **Fitness function is not optional** for money and permission decisions. Add the test or
  lint rule in the same commit, or write `fitness function: pending <reason>` and open a task.
- Keep the reasoning in the ADR, not in a code comment that no one finds.
- Decision log in `PROGRESS.md` gets one line linking the ADR.
- A decision that fixes a parameter carries `Value` plus either `Source` (a citation) or
  `Rationale` (a demo choice) - the decision-ledger check reads those fields.
- An open decision is a file in `docs/decisions/open/<n>-<slug>.md`; it blocks the gate until it
  is answered and moved to `docs/decisions/NNNN-<slug>.md`.

## References

- `./references/books.md`
