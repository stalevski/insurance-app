---
name: api-contract
description: Use when adding or changing an HTTP endpoint. Keeps route, validation, response schema, contract test and API docs in one change.
---

# API contract

An endpoint is a contract: request shape, response shape, status codes, errors and
authorisation. All five are tested.

## Procedure

1. **Define the request schema with zod** at the route boundary. No `any`, no unchecked body.
2. **Define the response shape** and its error codes (`400` validation, `401` auth, `403`
   entitlement, `404`, `409` state conflict, `422` business rule).
3. **Authorise in the domain**: the route passes the actor; the domain checks entitlement and
   state. A UI check is not authorisation.
4. **Keep the handler thin**: parse → call domain → map result. No business logic in routes.
5. **Add the contract test** in `tests/api/`: happy path, validation failure, auth failure,
   entitlement failure, state conflict.
6. **Update `docs/API.md`** with the endpoint, payloads and error codes in the same change.
7. **Keep idempotency** explicit on mutating endpoints that can be retried.

## Checklist

- [ ] zod schema on input
- [ ] Stable response and error shape
- [ ] Domain-level authorisation
- [ ] Contract tests for happy + 4 failure modes
- [ ] `docs/API.md` updated
- [ ] No secret or PAN in logs or responses
