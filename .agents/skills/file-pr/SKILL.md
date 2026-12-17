---
name: file-pr
description: Use when opening or updating a pull request. Writes a problem-first title and description with a verification section and the model attribution.
---

# File a pull request

Before filing, check whether a PR for this branch already exists (`gh pr view --json number,url`).
Review the diff locally against the base branch (`git diff origin/main...HEAD`) to make sure it
matches the goal.

## Title

PR titles usually become commit messages. Follow the repository's convention and explain **why**
the change matters, not what files were touched.

- Bad: `perf(server): negotiate permessage-deflate on the websocket`
- Good: `perf(server): cut websocket frame size by 70% with gzipping`

Look at recently merged PRs and `git log --oneline -20` for the local style.

## Description

1. **Problem first** - one short paragraph in plain language, from the user's perspective.
2. **What changed** - the solution in a few words, not an inventory of files.
3. **Verification** - how you proved it: the command you ran and its result, or a before/after.
   If no permanent test cleared the repo's bar, write `Tests kept: none` and show the proof.
4. **Attribution** - end with the model and harness that made the change, for example
   `Created with <model> in <harness>.`

Example opening:

> My "new worktree" default was ignored when starting new threads on existing worktrees.
> Now preferences always apply.

## Checklist

- [ ] No PR already exists for this branch
- [ ] Diff reviewed against base; commits are one logical change
- [ ] Title says why, not just what
- [ ] Description leads with the problem, not a file list
- [ ] Verification pasted from an actual run
- [ ] No secrets, tokens, PAN or private details in title, body or attachments
- [ ] Real PR (not draft) when checks should run; use `gh api repos/<owner>/<repo>/pulls`
      if `gh pr create` hits a GraphQL rate limit

If the user also asked to monitor it, continue with the `babysit-pr` skill.
