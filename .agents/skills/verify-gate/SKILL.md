---
name: verify-gate
description: Use before claiming any change is done. Explains exactly what the verify gate covers, what it does not, and the commands to run for the change type.
---

# Verify gate

`npm run verify` is the definition of done. Exit 0 is the only success signal.

## What verify runs

`lint → format:check → typecheck → test:unit → check:assertions` (plus
`check:customizations` once customizations exist). CI runs the same sequence.

## What verify does not cover

- End-to-end browser flows (`npm run test:e2e`) — run for routes, UI or auth changes.
- Accessibility (`npm run test:a11y`) — run for new or changed screens.
- Build output (`npm run build`) — run when build config or entry points change.
- Migration and seed idempotency — run `npm run seed` twice.

## Procedure

1. Run the smallest command that covers the change (single spec, single workspace test).
2. Run `npm run verify` before claiming done.
3. Run `test:e2e` / `test:a11y` / `build` when the change touches their surface.
4. Paste the actual command and result in the report; never summarise from memory.
5. If a gate fails, fix the cause. Never weaken the assertion, skip a test or edit the gate.

## Checklist

- [ ] Targeted tests green
- [ ] `npm run verify` exit 0
- [ ] e2e/a11y/build run when relevant
- [ ] Docs updated in the same change
- [ ] Report shows the command output
