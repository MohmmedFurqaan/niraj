# 002 — Gate hover-only styles behind @media (hover: hover) and (pointer: fine)

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: HIGH
- **Category**: Accessibility
- **Estimated scope**: 1 file (`index.html`), ~20 lines CSS

## Problem

Interactive controls define `:hover` styles without `@media (hover: hover) and (pointer: fine)`. On iOS/Android touchscreens, tapping a link or button triggers a sticky `:hover` state until the user taps elsewhere:

```css
/* index.html:352-355 — current */
nav a:hover {
  color: var(--bur);
  background: rgba(181, 141, 175, .16)
}

/* index.html:961-963 — current */
.btn:hover {
  background: var(--mauve)
}

/* index.html:1348-1350 — current */
.lnk:hover {
  color: var(--bur)
}

/* index.html:1494-1496 — current */
.skip-btn:hover {
  background: rgba(90, 18, 38, .8)
}
```

(Note: `.seal:hover` at `index.html:263` is dead CSS from an earlier envelope iteration, but gating or removing it avoids future confusion.)

## Target

Wrap all four active `:hover` rules in `@media (hover: hover) and (pointer: fine)` while keeping `:active` press feedback active on all devices:

```css
@media (hover: hover) and (pointer: fine) {
  nav a:hover {
    color: var(--bur);
    background: rgba(181, 141, 175, .16)
  }
  .btn:hover {
    background: var(--mauve)
  }
  .lnk:hover {
    color: var(--bur)
  }
  .skip-btn:hover {
    background: rgba(90, 18, 38, .8)
  }
}
```

## Repo conventions to follow

- Media queries live in `<style>` in `index.html` (exemplar: `@media(prefers-reduced-motion:reduce)` at `index.html:1022`).

## Steps

1. Remove the standalone `nav a:hover`, `.btn:hover`, `.lnk:hover`, and `.skip-btn:hover` blocks at `index.html:352-355`, `961-963`, `1348-1350`, and `1494-1496`.
2. Add a single `@media (hover: hover) and (pointer: fine)` block containing those four `:hover` rules before `</style>`.

## Boundaries

- Do NOT remove `:active` or `:focus-visible` rules — those must remain active on touch and keyboard devices.
- Do NOT touch JavaScript.

## Verification

- **Mechanical**: Inspect computed styles in DevTools with touch emulation enabled (`pointer: coarse`, `hover: none`) and confirm `:hover` rules do not match.
- **Feel check**: On a real phone or Chrome touch-emulated viewport, tap `nav a`, `.btn`, `.lnk`, and `.skip-btn`; confirm immediate `:active` scale-down on press and clean return to rest state on release with no sticky hover highlight.
- **Done when**: Zero `:hover` rules apply on `(hover: none)` devices.
