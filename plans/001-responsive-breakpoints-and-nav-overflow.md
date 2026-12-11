# 001 — Fix cross-device responsiveness for countdown, intro scene, nav, and event cards

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: HIGH
- **Category**: Responsiveness / Layout
- **Estimated scope**: 1 file (`index.html`), ~45 lines CSS

## Problem

Several components break or feel cramped across mobile portrait (`320–480px`) and mobile landscape (`max-height: 560px`) viewports:

1. Countdown tiles (`.cd` / `.tile`) wrap unevenly on narrow phones (`320–375px`):
```css
/* index.html:860-865 & 1304-1314 — current */
.cd {
  display: flex;
  gap: clamp(8px, 2.4vw, 22px);
  justify-content: center;
  flex-wrap: wrap
}
.tile {
  width: clamp(70px, 20vw, 130px);
  aspect-ratio: .82;
```
2. On landscape phones, `#intro .scene` collides with `#intro h2` and `#intro p.hint`:
```css
/* index.html:1462-1470 — current */
.scene {
  position: relative;
  width: min(100vw, calc(100svh*.5625));
  aspect-ratio: 1152/2048;
```
3. `nav` overflows horizontally on mobile without a visual scroll cue (`index.html:315-332`), and `.ec` arch cards (`index.html:1654-1663`) use a tall `160px` top border-radius and `54px 24px 34px` padding that leaves cramped text columns on `320px` screens.

## Target

- On `@media (max-width: 480px)`:
  - `.cd` uses a 4-column CSS Grid (`display: grid; grid-template-columns: repeat(4, minmax(0, 1fr)); gap: 8px; max-width: 360px; margin-inline: auto;`) and `.tile { width: 100%; }` so all 4 units stay on a single balanced row down to `320px`.
  - `.ec` reduces arch radius to `110px 110px 10px 10px` and padding to `40px 18px 28px`.
  - `.paper` and `.vc` use compact horizontal padding (`28px 18px`).
- On `@media (max-height: 560px) and (orientation: landscape)`:
  - `#intro .scene` constrains height to `calc(100svh - 88px)` and `width: auto; max-width: 92vw;` so `#intro h2` and `.hint` never overlap the envelope.
- On `nav` (`@media (max-width: 700px)`):
  - Add a subtle right-edge fade cue (`-webkit-mask-image: linear-gradient(90deg, #000 88%, transparent); mask-image: linear-gradient(90deg, #000 88%, transparent);`) so horizontal scrollability is obvious.

## Repo conventions to follow

- Single-file `<style>` block in `index.html` using `clamp()`, `svh`, and `@media(max-width:700px)` breakpoints (see `index.html:1002-1020`, `1383-1395`).

## Steps

1. In `index.html`, inside `@media(max-width:700px)` (`index.html:1002-1020`), add the `nav` horizontal scroll-fade mask (`mask-image: linear-gradient(90deg, #000 88%, transparent)`).
2. Immediately after `@media(max-width:700px)` (or at the end of `<style>` before `</style>` at `index.html:1798`), add:
   - `@media(max-width:480px)` rules for `.cd`, `.tile`, `.ec`, `.paper`, and `.vc`.
   - `@media(max-height:560px) and (orientation:landscape)` rules for `.scene`, `#intro h2`, and `#intro p.hint`.

## Boundaries

- Do NOT modify JavaScript or HTML structure.
- Do NOT remove `env(safe-area-inset-*)` padding on `:root` or `nav`.

## Verification

- **Mechanical**: Open `index.html` in Chrome DevTools Device Mode at `320×568`, `375×667`, `768×1024`, `1440×900`, and `667×375` (landscape). Confirm zero horizontal page overflow (`document.documentElement.scrollWidth <= window.innerWidth`).
- **Feel check**:
  - Verify all 4 countdown tiles stay aligned in one row at `320px` width.
  - Verify `#intro` heading and hint do not overlap `.scene` in landscape phone view.
  - Verify `nav` right edge fades cleanly on mobile widths.
- **Done when**: All 5 viewport sizes render with zero horizontal page scroll and zero overlapping text.
