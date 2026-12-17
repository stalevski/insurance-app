---
name: council
description: Use when the user says "council" or asks for independent multi-agent review of risky work. Runs three read-only reviewers with different lenses and loops until they agree.
---

# Council review

Use for a change that is risky enough to deserve more than one reader of the diff: money paths,
permission paths, schema changes.

## Procedure

1. **Prepare**: settle outstanding review comments, fix known issues, run the checks. Skip
   fixes to code that is going to be replaced.
2. **Run three read-only delegates in parallel**, each starting from the diff plus the spec -
   never from the author's reasoning. Give each a distinct lens:
   - **correctness**: state machines, edge cases, error paths, race conditions
   - **money and permissions**: balanced postings, idempotency, server-side entitlement checks,
     maker != checker
   - **tests, docs and contract**: do the tests fail without the change, is the negative case
     covered, does the docs claim more than the code
3. Ask each delegate for a **score out of 10** and a list of findings as
   `file:line - problem - impact - suggested fix`. Tell them to flag low-value or redundant
   tests and not to deduct points for a missing permanent test on a narrow fix when proof is
   given.
4. Verify each finding against the code as results arrive; **do not edit files until all three
   finish the round**.
5. Fix real bugs; ignore style nits and scope creep. Run a fresh round until every delegate hits
   `N/10` (default `N = 8`, or the number the user names).
6. Report the results in the thread. If a PR is open, edit the PR description (do not post a
   comment) to add:

```markdown
## Council review

Rounds: 2

| Delegate    | Round 1 | Round 2 |
| ----------- | ------- | ------- |
| correctness | 7/10    | 9/10    |
| money/perms | 8/10    | 10/10   |
| tests/docs  | 7/10    | 9/10    |
```

Write `no score` if a delegate omits one; never invent a score.

## Guardrails

- Never let review fixes grow the PR meaningfully; if they do, stop and check with the user.
- Do not add tests or helpers purely to chase a higher score.
- Readers are read-only: they find, the orchestrator fixes.
