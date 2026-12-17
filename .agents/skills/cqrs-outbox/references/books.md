# References — CQRS and the outbox

| Source | Pointer | What it supports |
|---|---|---|
| Bellemare, *Building Event-Driven Microservices* (O'Reilly, 2020) | ch. 1 why event-driven microservices (event streams as the single source of truth); ch. 3 communication and data contracts; ch. 4 integrating with existing systems; ch. 15 testing event-driven microservices | event as fact, contracts that stay backward compatible, testing the pipeline |
| Hohpe & Woolf, *Enterprise Integration Patterns* | ch. 3 messaging, ch. 10 endpoints | outbox, idempotent consumer, dead-letter channel |
| Vernon, *Implementing Domain-Driven Design* | ch. 8 domain events | the domain event as the durable fact |
| G. Young, *Versioning in an Event Sourced System* (Leanpub, free to read) | ch. 3 why you can't update an event; ch. 5 weak schema; ch. 11 internal vs external models; ch. 12 versioning process managers | immutable events, additive-only change, upcasting, long-running process versioning |

Mapping: the outbox row is written in the same transaction as the state change; the relay
delivers at-least-once after commit; the consumer dedupes on event id; a poison message goes to a
dead-letter store with its payload kept.
