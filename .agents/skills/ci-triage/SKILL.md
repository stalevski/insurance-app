---
name: ci-triage
description: Use when a GitHub Actions run fails or is cancelled. Pulls the failing job log, classifies the failure and decides whether the code or the workflow is wrong.
---

# CI triage

A red check is a fact, not a verdict. Read the log before changing anything.

## Procedure

1. Find the run and the failing job only:
   ```bash
   gh run list --limit 5
   gh run view <run-id> --log-failed
   gh run view <run-id> --json jobs --jq '.jobs[] | {name, conclusion}'
   ```
2. Classify before fixing:
   | Symptom | Likely cause |
   |---|---|
   | `command not found` / missing browser | setup step, cache key, or `playwright install` skipped |
   | Timeout at a fixed step | lockfile/install, or a service not ready |
   | Passes locally, fails in CI | ordering, shared state, locale/timezone, CPU speed |
   | `cancelled` with no error | concurrency group or a superseded run |
   | Permission denied on token | workflow `permissions:` block |
   | Node/Python version mismatch | `setup-node`/`setup-python` version, `.nvmrc` drift |
3. Reproduce the step locally with the same version and env, or on a branch with `act`/a
   debug workflow that prints `node --version`, `npm ls`, and the failing command's output.
4. Fix the cause: pin the version, correct the cache key, add the missing install, split a
   slow job, or fix the code.
5. Never fix a red check by removing the step, lowering the bar, or adding
   `continue-on-error: true` to a required job.

## Checklist

- [ ] Failing job and step identified
- [ ] Failure classified from the table
- [ ] Reproduced locally or in a debug run
- [ ] Cause fixed, not symptom hidden
- [ ] Workflow change reviewed for secret/permission impact
- [ ] Re-run green and the log pasted

## Failure modes

- Re-running the job until it passes and calling it fixed.
- Making a required check optional.
- Caching `node_modules` (it poisons the build) instead of the package manager store.
