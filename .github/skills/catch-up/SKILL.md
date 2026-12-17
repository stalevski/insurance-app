---
name: catch-up
description: Use when the user says "catch up" or resumes work after a break. Rebuilds context from PROGRESS, git and CI, decides whether the work still matters, and gives a 15-second summary.
---

# Catch up on existing work

Get the user back into flow with minimal cognitive load, or clear the work out if it is no longer
needed.

## 1. Rebuild state

Read, in this order:

- `PROGRESS.md` - status, next steps, decision log (the continuity file)
- `git status`, `git log --oneline -10`, `git branch --show-current`, `git fetch --prune`
- the latest `docs/phases/phase-*-report.md` if present
- CI state: `gh run list --limit 3 --json status,conclusion,workflowName,headSha`
- open PRs: `gh pr list --state open --limit 10`

## 2. Check whether the work is still needed

- Was the change already merged or closed?
- Does the problem still exist on the default branch (not fixed, removed or replaced)?
- Is there newer work that supersedes it?
- Is it still significant enough to deserve attention?

Choose **DROP** only when the evidence is clear; choose **CONTINUE** when it is borderline.

## 3A. DROP

Close only PRs/issues opened by this task, with a one-line reason. Stop task-started processes by
recorded PID (never by name or port). Leave shared data and dirty worktree files untouched and
note them.

## 3B. CONTINUE

- Check base-branch changes since divergence for conceptual conflicts (changed APIs, invariants,
  deleted paths). A clean rebase does not prove the implementation still fits.
- Rebase only with the user's permission in this repo; report the state first if not.
- Run the targeted check for the touched area, not the full suite unless the change is broad.

## 4. ELI5 summary

Write so the user can scan it in 15 seconds:

- **What this is**: one sentence on the problem and why it still matters.
- **Where it is**: branch / PR / phase, what is built, CI state.
- **What is left**: 1-3 bullets on real blockers or remaining work.
- **Next step**: one concrete action or single decision, recommendation first.

No commit logs, no diff play-by-play.
