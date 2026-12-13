---
name: playwright-mutation-check
description: "Prove a Playwright test suite actually detects defects by mutating the page under test and asserting the suite fails. USE FOR: validating a new or AI-generated suite is not vacuously green, reviewing a test task \"does this really test the requirement\", adding a verify:mutations npm script, or explaining/repairing an existing verify-mutations.mjs. DO NOT USE FOR: coverage reporting, flaky-test triage, or mutation testing of application source (this mutates the page the tests load, not the code under test)."
---

# Mutation-check a Playwright suite

A suite can pass while asserting nothing useful. The cheap proof: break one behaviour at a
time in the page the tests load, re-run the suite against the broken copy, and require a
**non-zero exit** for every mutation.

This is the pattern used in `deltatre-task` (`scripts/verify-mutations.mjs`,
`task2/scripts/verify-mutations.mjs`), where each requirement in the README maps to the
mutation that defends it.

## Preconditions

1. The suite is green against the unmutated page. Mutations against a red baseline prove
   nothing.
2. The page is loaded from a URL the harness can override - an env var such as
   `TARGET_PAGE_URL`, `TASK2_MOCK_URL`, or `DELTATRE_PAGE_URL`. If the spec hardcodes a
   path, add the env override first; that change is part of the task.
3. The suite runs headless and fast (`npx playwright test` with no report server).

## Recipe

1. **List the requirements** the suite claims to cover, one mutation per requirement.
2. **Pick mutations that remove the asserted behaviour**, not cosmetic changes:
   - delete or rename the element the test locates
   - change the success message string
   - remove an error message element
   - drop a validation branch (so invalid input is accepted)
   - break focus order (`tabindex="-1"`) when keyboard behaviour is asserted
3. **Write the mutated HTML** to a gitignored `.mutations/` folder, one file per mutation.
4. **Run the suite with the env var pointed at each file**, capture exit code, continue on
   failure so the report lists every mutation.
5. **Exit non-zero if any mutation went undetected.**

```js
// scripts/verify-mutations.mjs
import { spawnSync } from 'node:child_process';
import { mkdirSync, readFileSync, writeFileSync } from 'node:fs';
import { dirname, join } from 'node:path';
import { fileURLToPath, pathToFileURL } from 'node:url';

const here = dirname(fileURLToPath(import.meta.url));
const taskRoot = join(here, '..');
const source = readFileSync(join(taskRoot, 'mock', 'index.html'), 'utf8');
const outDir = join(taskRoot, '.mutations');
mkdirSync(outDir, { recursive: true });

const mutations = [
  { name: 'success-message-removed', from: "'Welcome to Codility'", to: "'Welcome'" },
  { name: 'validation-removed', from: "'Password is required'", to: "'Password missing'" },
  { name: 'tab-order-broken', from: 'id="password-input"', to: 'id="password-input" tabindex="-1"' },
  { name: 'element-removed', from: 'id="submit-button"', to: 'id="submit-button-removed"' },
];

let allDetected = true;
for (const mutation of mutations) {
  const mutated = source.replace(mutation.from, mutation.to);
  if (mutated === source) {
    console.error(`x ${mutation.name}: pattern not found in the page source`);
    allDetected = false;
    continue;
  }
  const file = join(outDir, `${mutation.name}.html`);
  writeFileSync(file, mutated);
  const result = spawnSync('node', [join(taskRoot, 'scripts', 'run-local.mjs')], {
    cwd: taskRoot,
    env: { ...process.env, TARGET_MOCK_URL: pathToFileURL(file).href },
    stdio: 'pipe',
    encoding: 'utf8',
  });
  const detected = result.status !== 0;
  allDetected = allDetected && detected;
  console.log(`${detected ? 'v' : 'x'} ${mutation.name}: ${detected ? 'detected' : 'NOT DETECTED'}`);
}
console.log(allDetected ? '\nAll mutations detected.' : '\nMutation verification FAILED.');
process.exit(allDetected ? 0 : 1);
```

Wire it up as `"verify:mutations": "node scripts/verify-mutations.mjs"` so it runs in one
command, and document the requirement-to-mutation table in the README.

## Pitfalls

- **A mutation that changes nothing must fail the run.** Always verify
  `mutated !== source`; a silently unmatched `from` string makes the whole check pass
  vacuously - the exact failure mode this tool exists to prevent.
- **Assert on exit code, not on log scraping.** A suite that exits 0 because all specs were
  skipped is a false "not detected"; add `--pass-with-no-tests` only deliberately.
- **Mutate behaviour the spec asserts, not internals.** Renaming a CSS class no test
  depends on will "pass undetected" and tell you nothing.
- **Keep `.mutations/` out of git** and out of `test-results/` cleanup paths.
- **Do not weaken the suite to make a mutation detectable.** If a mutation is undetected,
  the missing assertion is the bug; add the assertion.
- **Run mutations serially**; they spawn the suite once per mutation.

## Verification before declaring done

1. Baseline: plain suite run is green.
2. `npm run verify:mutations` reports every mutation detected and exits 0.
3. Sanity-check the tool itself: temporarily break one `from` string and confirm the run
   fails with "pattern not found".
