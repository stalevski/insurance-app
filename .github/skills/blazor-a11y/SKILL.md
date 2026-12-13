---
name: blazor-a11y
description: Use when adding or changing a Blazor page or component. Covers what axe misses in Blazor — focus on navigation, EditForm validation announcements, render-mode and interactivity pitfalls.
---

# Blazor accessibility

Blazor's render cycle hides several accessibility bugs that automated scans do not catch.

## What automation misses

1. **Focus after navigation.** Client-side routing does not move focus; screen-reader users stay
   on the old page. Move focus to the page heading on `NavigationManager.LocationChanged`.
2. **EditForm validation.** `ValidationSummary` and `ValidationMessage` announce nothing by
   default. Use `aria-live="polite"` on the summary and `aria-describedby` on the input.
3. **Interactive vs static render.** A statically rendered component cannot respond to input;
   a button that looks live but is not is worse than a disabled one.
4. **Loading and empty states** arrive via `OnInitializedAsync`; announce them with a live region
   instead of silently swapping content.
5. **Tables** rendered from a loop need `<thead>`, `scope` and a caption.
6. **Modals (`<dialog>` or custom)** need focus trap, Escape, and focus return to the trigger.

## Procedure

1. Run the existing axe suite to clear the mechanical findings.
2. Walk the page with keyboard only: tab order, visible focus, no trap, activation with Enter
   and Space.
3. Add page-heading focus on navigation.
4. Wire `aria-live` for validation and for async results.
5. Check 200% zoom and 320 px width; Blazor's grid CSS often overflows here.
6. Add a bUnit or Playwright regression for the specific bug you fixed.

## Checklist

- [ ] Focus moves to the heading on route change
- [ ] Validation errors announced, inputs described
- [ ] Interactive components actually interactive in the deployed render mode
- [ ] Loading/empty states announced
- [ ] Dialog focus handled
- [ ] Keyboard-only pass done
- [ ] Regression test added

## Failure modes

- Passing axe with a component that only works with a mouse.
- A `@onclick` handler in a statically rendered page that never fires.
- Adding `aria-hidden` to silence a contrast warning instead of fixing contrast.
