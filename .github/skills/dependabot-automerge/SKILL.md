---
name: dependabot-automerge
description: "Set up or repair grouped Dependabot updates plus a CI auto-merge job for a repository. USE FOR: adding .github/dependabot.yml, grouping minor/patch bumps into one weekly PR, auto-merging dependency or GitHub Actions bumps after CI passes, handling \"PR is not mergeable / merge deferred\" behaviour, or auditing a repo that has Dependabot PRs but no auto-merge. DO NOT USE FOR: general CI workflow construction (use playwright-ci-pipeline), or merging feature branches."
---

# Dependabot grouping + auto-merge

Two files, always shipped together: `.github/dependabot.yml` (grouping, so a week of
bumps is one PR instead of ten) and an `auto-merge` job in CI (so that one PR lands
itself once the required jobs pass).

An audit rule of thumb from this workspace: **a `dependabot.yml` without a matching
`auto-merge` job is an incomplete setup** - the noise is grouped but still waits on a
human every week.

## 1. `dependabot.yml`

```yaml
version: 2
updates:
  - package-ecosystem: npm          # or nuget
    directory: /
    schedule:
      interval: weekly
      day: monday
    open-pull-requests-limit: 5
    labels:
      - dependencies
    commit-message:
      prefix: "chore(deps)"
    groups:
      # One PR per week for the patch/minor train; majors stay separate for a human.
      minor-and-patch:
        update-types:
          - minor
          - patch

  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: monthly              # Actions releases are rare; weekly is noise
    open-pull-requests-limit: 3
    labels:
      - dependencies
      - github-actions
    groups:
      github-actions:
        patterns:
          - "*"
```

Repo-specific notes:

- **Nested test projects are separate entries.** A .NET repo with a Playwright suite in
  `tests/qa` needs its own `npm` entry at `directory: "/tests/qa"` with its own group;
  the root entry does not cover it.
- **Pin a logical bundle explicitly** when one package must move with another, e.g.
  `groups: { playwright: { patterns: ['@playwright/test'] } }`.
- **Keep assertion tools out of the general group.** `@playwright/test` upgrades ship new
  browser engine binaries (1.63 -> 1.64.1 pulled WebKit 27.2 and broke three webkit smoke
  tests), and `@axe-core/playwright` upgrades add audit rules (4.13 -> 4.14 began enforcing
  WCAG 2.5.3 label-in-name and turned ~17 a11y specs red). Inside `minor-and-patch` those
  bumps look like routine updates but break the required job, so auto-merge stalls and
  dependencies freeze for weeks. Give them dedicated groups so a failure is attributable and
  does not block the rest of the train.
- **A new audit rule is a finding, not noise.** When axe-core 4.14 failed the suite, the
  correct fix was in the app (the theme toggle's visible text was missing from its
  `aria-label`), not a relaxed baseline or a skipped spec. Check the violation before you
  touch the threshold; a dependency bump that finds a real defect is the system working.
- **`--auto` needs the repo setting.** `gh pr merge --auto` fails with "Auto-merge is not
  allowed" unless Settings -> General -> Pull requests -> Allow auto-merge is enabled, and it
  is only a gate if required status checks are configured.
- Group names are free-form; keep `minor-and-patch` for the general train so Dependabot
  PR titles stay predictable.

## 2. Auto-merge job

```yaml
  auto-merge:
    name: Auto-merge Dependabot minor & patch
    # Gate on the REQUIRED job only. Gating on `build` or on an informational job
    # either merges unverified code or blocks on third-party flakiness.
    needs: test-local
    if: github.event_name == 'pull_request' && github.actor == 'dependabot[bot]'
    runs-on: ubuntu-latest
    permissions:
      contents: write
      pull-requests: write
    steps:
      - name: Fetch Dependabot metadata
        id: metadata
        uses: dependabot/fetch-metadata@v3
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Squash-merge minor, patch & GitHub Actions updates
        # GitHub Actions bumps are validated by this same CI run, so they are safe to
        # auto-merge even on a major; npm/nuget majors stay manual.
        if: >-
          steps.metadata.outputs.update-type == 'version-update:semver-minor' ||
          steps.metadata.outputs.update-type == 'version-update:semver-patch' ||
          steps.metadata.outputs.package-ecosystem == 'github_actions'
        run: |
          gh pr merge --squash "$PR_URL" \
            || echo "::notice::Merge deferred; Dependabot will rebase and retry."
        env:
          PR_URL: ${{ github.event.pull_request.html_url }}
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

## Pitfalls

- **`needs:` must name a job that actually gates quality.** If the repo's e2e job is
  `continue-on-error: true` (external targets), pointing `needs` at it auto-merges
  code that never had a passing required check.
- **`permissions` at job level, not workflow level.** The workflow itself should stay
  `contents: read`; grant `contents: write` + `pull-requests: write` only here.
- **The `|| echo` is deliberate.** `gh pr merge` fails while Dependabot is rebasing or a
  check is still running. Swallowing that turns a red job into a notice; Dependabot
  retries on its next rebase. Removing the `|| echo` creates permanent red Xs.
- **`fetch-metadata` gives `update-type` per PR after grouping** - a grouped PR is
  minor/patch if any member is, which is what you want.
- **Squash, not merge.** Keeps the Dependabot commit-per-bump history out of `main`.
- **Don't auto-merge majors for npm/nuget**, including `0.x` minors that are breaking in
  practice; the metadata does not know about semver-0 semantics.
- **Require the repo setting** "Allow auto-merge" if you switch from the `gh pr merge`
  API call to branch-protection-based auto-merge.

## Verification before declaring done

1. `gh workflow list` and `gh run list --workflow=ci.yml --limit 5` - confirm the new job
   exists and the last run is green.
2. `gh pr list --author "app/dependabot" --state open` - any open grouped PR should now
   be eligible; expect it to merge on its next check completion.
3. Validate YAML locally (`npx yaml-lint`/`python -c "import yaml,sys;yaml.safe_load(open(...))"`)
   - a malformed `dependabot.yml` silently disables updates instead of erroring loudly.
4. Confirm `.github/dependabot.yml` and the CI file agree on directories and ecosystems;
   a missing directory entry means those dependencies are never updated at all.
