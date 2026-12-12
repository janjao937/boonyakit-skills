# Frontend — domain playbook

Read before frontend work: components, state, accessibility, performance,
responsive layout.

## Components & state
- One component = one job ("and" = split) · data flows down, events up ·
  never mutate props.
- State ladder: local → URL (query param) → global store; lift only when
  needed; server data lives in a cache/query library, not the global
  store.

## The 4 fetch states
Every fetch UI ships all 4: loading · empty (with the way out) ·
error (with retry) · success.

## Accessibility (mandatory)
Keyboard reachable, visible focus, alt text, aria-label on icon buttons,
contrast ≥ 4.5:1, labels bound to fields, screen-reader-readable errors.

## Performance
- Measure at p75, mobile separate: LCP ≤ 2.5s · INP ≤ 200ms · CLS ≤ 0.1.
- Set image dimensions + lazy-load below the fold; virtualize lists
  > 100 rows; watch fat imports; measure before claiming slow.

## Responsive
- Mobile-first: design the small viewport first, add breakpoints upward.
- Breakpoints by content, not devices — keep the count small
  (e.g. 640/768/1024/1280).
- Fluid layout: relative units (rem/%), clamp() typography, flexible
  grids; no fixed widths on containers.
- Touch targets ≥ 44px; respect safe-area insets on notched phones.
- Test matrix: 360px / 768px / 1280px + orientation change; zero
  horizontal scroll anywhere.
