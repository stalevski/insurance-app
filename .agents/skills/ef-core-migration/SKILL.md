---
name: ef-core-migration
description: Use when adding or changing an EF Core model, writing a migration, or repairing a database whose schema drifted from the model. Covers naming, review, idempotency, seeding and rollback.
---

# EF Core migration

A migration is a schema change with a rollback path, reviewed like code.

## Rules

1. One migration per logical change. A generated `Add-Migration` bundle of five unrelated
   changes is a review failure.
2. The migration must have a real `Down` (or an explicit, documented "irreversible" note).
3. Never edit a migration that has been applied anywhere. Add a new one.
4. Seed data goes through `HasData` or an idempotent seeder, never a raw `INSERT` in a migration.
5. Destructive operations (drop column, change type) need a two-step deploy: add and backfill,
   then remove.

## Procedure

1. Change the model, then generate the migration:
   `dotnet ef migrations add <VerbNoun> -p src/<Project> -s src/<Startup>`.
2. Read the generated `Up` and `Down` line by line. Common defects: unintended
   `DropColumn` on an ignored property, collation loss, index rename churn, a default value
   that breaks existing rows.
3. Check the SQL without applying it: `dotnet ef migrations script <From> <To>`.
   Read it for locks, table rewrites and missing indexes on foreign keys.
4. Apply to a scratch database and run the tests against it:
   `dotnet ef database update`, then the test suite.
5. Test the rollback: `dotnet ef database update <PreviousMigration>` and confirm the schema
   returns and the app still starts.
6. For a live-data change, follow `postgres-migration` (dual-write, comparison, cutover).
7. Update `PROGRESS.md` if the schema is documented there.

## Checklist

- [ ] Migration name says what it does
- [ ] `Up` and `Down` reviewed line by line
- [ ] Generated SQL inspected before applying
- [ ] Applied to a scratch DB and tests run
- [ ] Rollback tested
- [ ] No data seeding inside the migration
- [ ] Destructive change split into add/backfill/remove

## Failure modes

- Regenerating a migration after it was applied, so environments diverge silently.
- A `Down` that drops a column and therefore loses data the "rollback" was supposed to protect.
- Adding a non-nullable column with no default to a table with rows.
- Seeding reference data in a migration and then editing the seed — the row never updates.
