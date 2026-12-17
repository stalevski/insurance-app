---
name: babysit-pr
description: Use when asked to watch, monitor or babysit a pull request through CI and review bots. Acts only on new checks and verifies findings before changing code.
---

# Babysit a pull request

## Waiting

Never write a busy `sleep` loop. Use a single watcher:

```bash
gh pr checks <pr> --watch          # exits when checks finish
gh pr view <pr> --json state,mergeable,reviewDecision,headRefOid
```

If a wake needs no action, end the turn without posting anything. If GitHub rate limits hit,
check `gh api rate_limit --jq '.resources.graphql'` and prefer REST (`gh api
repos/<owner>/<repo>/pulls/<n>`, `.../commits/<sha>/check-runs`).

## Reviews and CI

- Act only on checks and comments **newer than the latest push** (`headRefOid`).
- Verify every bot finding against the code before changing anything; separate real breaks from
  flakes (`flaky-hunter` for the latter).
- Advisory bots are advisory: fix real bugs they find, never wait for them or hold a merge.
- Dismiss false positives with a written reason and resolve the thread.
- Keep the PR small: prove each fix, keep a permanent test only if it clears the repo's bar.
  If fixes start growing the PR meaningfully, stop and ask the user.
- Never post a comment just to say "still waiting" or "CI is running".

## Base branch and merge

- Run `git fetch` and compare `origin/main` before calling the PR ready or merging. Rebase when
  `BEHIND` or `DIRTY`, or when new base commits touch the PR's files.
- If another PR makes this one obsolete, unwatch, report it and ask before closing.
- **Merge only when explicitly requested** (or via the repo's normal method / merge queue named
  by the user). Never `--admin`.

## Report

Give the PR link, latest head SHA, state (ready / waiting on a human / blocked), the checks
summary, and any decision the user must make.
