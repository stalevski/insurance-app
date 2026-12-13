---
name: debug-e2e
description: Use when a Playwright spec fails. Run one spec, read the trace, check the repo-specific traps, then confirm with a repeat run and the verify gate.
---

# Debugging a failing Playwright test

Start from the failing spec, not the suite.

## 1. Run the single spec

```bash
npx playwright test tests/ui/payments.ui.spec.ts --project=ui-chromium
npx playwright test tests/ui/payments.ui.spec.ts --project=ui-chromium -g "transfers money"
npx playwright test tests/api/auth.api.spec.ts --project=api
```

Useful: `--repeat-each 3` (flake), `--workers 1` (ordering), `--debug` (inspector), `--ui`.
The config's `webServer` builds and starts the app; do not start a second server.

## 2. Read the trace before editing

`trace: on-first-retry`, `screenshot: only-on-failure`, `video: retain-on-failure`.

```bash
npx playwright show-trace test-results/<test-dir>/trace.zip
npx playwright show-report
```

Network tab = the response the UI ignored. Snapshot = whether the element ever appeared.
Console = client errors. Also check the webServer output for API stack traces.

## 3. Repo traps

- Single origin; don't point tests at the Vite dev server.
- Fresh seeded database per run; create unique data rather than relying on leftovers.
- Locators use `data-test` (`testIdAttribute`), not `id`.
- No `waitForTimeout`, no `force: true`, no `toBeTruthy` — lint errors and assertion-guard
  failures.
- Rate limiting stays on; a sudden logout is usually the limiter.
- Date-driven jobs assert against the seeded `asOf`, not the wall clock.

## 4. Confirm

```bash
npx playwright test <spec> --project=<project> --repeat-each 3
npm run verify
```

Report the spec, the trace evidence, the cause and the command output. Never weaken the test to
go green; `check:assertions` fails when a spec loses a strict assertion.
