---
name: schema-design
description: Use when adding or changing tables, constraints, indexes or views. Applies relational design rules — keys, no nullable surprises, constraints over application checks.
---

# Schema design

Use before writing a migration or a repository, so the model has the invariants the code will
rely on.

## Rules from the relational model

1. Every table has a declared **primary key**. Prefer a stable surrogate id plus a natural
   unique constraint where one exists (IBAN, email, product code).
2. **No nullable columns without a reason.** If a value is optional, ask whether it belongs in
   another table or whether a sentinel is safer. Document the meaning of NULL where it is kept.
3. **Constraints in the database**: `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY`, and where the
   database supports it, exclusion ranges. An application check is a courtesy; the constraint is
   the guarantee.
4. **Money and decimals**: integer minor units (`*_minor INTEGER`), never `FLOAT`/`DOUBLE`.
   Rates and percentages are integers in the unit the project declares - in this fleet's SQLite
   apps, basis points (`*_bp INTEGER`, 1 bp = 0.01 %) - never a float.
5. **Dates**: business date is `*_date TEXT` `YYYY-MM-DD`; audit timestamps are `*_at TEXT`
   ISO-8601 UTC; never mix the two in one column (Postgres maps the same distinction to `date`
   and `timestamptz`).
6. **No duplicates** where a unique key is implied - add the unique constraint, do not dedupe in
   the query on read.
7. **Normalise until it hurts, denormalise only with a written reason** and a rebuildable
   projection (balances are projections, not columns).
8. **Foreign keys reference stable ids**, and `ON DELETE` is explicit - usually `RESTRICT` for
   money data; we never delete history.

## Procedure

1. Draw the table with columns, types, nullability, defaults.
2. List the invariants as constraints - write them down before an application check.
3. Add indexes for the queries the code actually runs; check with `EXPLAIN QUERY PLAN` / `EXPLAIN`.
4. Write the migration as additive and forward-only: add column -> backfill -> add constraint ->
   remove old. The runner is numbered SQL with a checksum; there is no down migration.
5. Test with adversarial rows: duplicate keys, null, zero, negative, boundary dates.
6. Update the schema doc and the ADR if a boundary changed.

## Checklist

- [ ] Primary key on every table
- [ ] Nullability deliberate and documented
- [ ] Constraints in the schema (unique, check, FK)
- [ ] Money in minor units, rates in basis points (`*_bp`)
- [ ] Business date vs audit timestamp separated
- [ ] Indexes justified by a query
- [ ] Migration additive and forward-only (checksummed, no down migration)
- [ ] No `SELECT *` in the repository

## References

- `./references/books.md`
