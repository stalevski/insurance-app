---
name: a11y-audit
description: Use when adding or changing a screen. Runs the automated axe suite and the manual checks WCAG 2.1 AA needs that automation misses.
---

# Accessibility audit

Automation catches roughly a third of issues. Do both.

## Automated

```bash
npx playwright test tests/a11y
```

The suite must stay green for every changed page and every staff role.

## Manual checklist (WCAG 2.1 AA)

- [ ] Keyboard only: every action reachable, focus visible, no trap, logical order
- [ ] Focus on route change and on modal open/close
- [ ] Forms: labels programmatic, errors announced, `aria-describedby` wired
- [ ] Tables: headers, caption, sort state announced
- [ ] Colour: text contrast ≥ 4.5:1, UI components ≥ 3:1, no colour-only meaning
- [ ] Zoom 200% and 320 px width without loss
- [ ] Motion: no autoplay, respects `prefers-reduced-motion`
- [ ] Images: alt or decorative empty alt
- [ ] Live regions for async results (balance updates, approvals)
- [ ] Error pages and empty states reachable and readable

## Procedure

1. Run axe on the changed page in the role that can see the most data.
2. Walk the manual list with keyboard only.
3. Fix the component, not the test; never add an axe exclusion without a written reason.
4. Add a regression assertion for the specific failure.

## Failure modes

- Passing axe with a hidden button that keyboard users cannot reach.
- A modal that traps focus or fails to return it.
- Status messages only conveyed by colour.
