---
name: cqrs-outbox
description: Use when adding or changing a command handler, a domain event, a projection or an outbox relay. Keeps writes, events and side effects in the right order and idempotent on replay.
---

# CQRS and the outbox

The command decides, the event records, the projection answers, the outbox delivers. In that
order, in that transaction.

## Rules

1. A command handler loads the aggregate, decides, appends events, and commits once.
2. An event is written to the event store **and** the outbox in the same transaction as the
   state change. No side effect before commit.
3. Handlers are idempotent: same command id twice, one effect.
4. Projections are rebuildable from the event log; never the only copy of anything.
5. External I/O (email, webhook, HTTP) happens in the relay after commit, never inside the
   handler.
6. Consumers tolerate duplicate and out-of-order delivery; they dedupe on event id.

## Procedure

1. Name the command, the events it produces and the aggregate that owns them.
2. Write the failing handler test first: happy path, invalid state, duplicate command id.
3. Append events inside the same `SaveChanges`/transaction as the aggregate state.
4. Add the outbox row in that same transaction; the relay marks it sent only after the
   external call succeeds.
5. Add or update the projection, then prove it rebuilds from zero.
6. Test replay: run the relay twice, then rebuild the projection, and assert the same result.
7. Check the poison path: a message that always fails must land in a dead-letter store with
   the payload kept, not be retried forever.

## Checklist

- [ ] Command, events and aggregate named
- [ ] One transaction for state + events + outbox
- [ ] Handler idempotent on command id
- [ ] Relay survives restart and duplicates
- [ ] Projection rebuild proven
- [ ] Dead-letter path defined
- [ ] No external call inside the handler

## Failure modes

- Publishing an event before the transaction commits, so a rollback leaves a phantom event.
- A relay that deletes the outbox row before the external call returns.
- Projection written as the source of truth and then drifted from the log.
- "At least once" treated as "exactly once" without a dedupe key.
