# 006 — Add subtle 45ms stagger to event cards (.evg .ec) on scroll reveal

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: LOW
- **Category**: Cohesion & tokens
- **Estimated scope**: 1 file (`index.html`), ~10 lines CSS

## Problem

In the celebrations grid (`.evg`), all five `.ec.rv` event cards enter simultaneously when intersecting the viewport, missing the subtle group choreography (`30–80ms` stagger) recommended for multi-card grids:

```css
/* index.html:1646-1652 — current */
.evg {
  display: grid;
  grid-template-columns: repeat(auto-fit, minmax(270px, 1fr));
  gap: 26px;
  max-width: 1000px;
  margin: 0 auto
}
```

## Target

Apply a non-blocking CSS `transition-delay` stagger (`45ms` per card, capped at `180ms`) on `.evg .ec.rv.in:nth-child(n)` so cards flow in sequentially without delaying interaction:

```css
.evg .ec.rv.in:nth-child(2) { transition-delay: 45ms; }
.evg .ec.rv.in:nth-child(3) { transition-delay: 90ms; }
.evg .ec.rv.in:nth-child(4) { transition-delay: 135ms; }
.evg .ec.rv.in:nth-child(n+5) { transition-delay: 180ms; }
```

## Repo conventions to follow

- Scroll reveals use `.rv` + `.rv.in` via `IntersectionObserver` (`index.html:443-451`, `2073-2078`).

## Steps

1. Add the `.evg .ec.rv.in:nth-child(...)` `transition-delay` rules immediately after `.evg` at `index.html:1652`.
2. Verify `@media(prefers-reduced-motion:reduce)` (`index.html:1044-1047`) already sets `.rv { opacity: 1; transform: none }` so reduced-motion users experience zero delay.

## Boundaries

- Do NOT add `pointer-events: none` during stagger — cards must remain immediately interactive.
- Do NOT exceed `180ms` total stagger delay.

## Verification

- **Mechanical**: Inspect `.evg .ec` computed `transitionDelay` in DevTools after scrolling to `#events`.
- **Feel check**: Scroll into `#events` on desktop (3-column grid) and mobile (1-column); confirm cards cascade gently (`45ms` apart) and feel cohesive rather than sluggish.
- **Done when**: Event cards stagger cleanly on reveal with zero delay under `prefers-reduced-motion`.
