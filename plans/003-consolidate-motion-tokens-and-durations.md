# 003 — Consolidate motion tokens and align UI durations to 300ms budget

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: HIGH
- **Category**: Cohesion & tokens / Easing & duration
- **Estimated scope**: 1 file (`index.html`), ~25 lines CSS

## Problem

Motion curves and durations are duplicated inline and exceed the 300ms UI duration budget for non-modal UI elements:

```css
/* index.html:85 — current */
transition: opacity .65s cubic-bezier(.22, 1, .36, 1), visibility .65s;

/* index.html:446 — current */
.rv { opacity: 0; transform: translateY(16px); transition: opacity .55s cubic-bezier(.22, 1, .36, 1), transform .55s cubic-bezier(.22, 1, .36, 1) }

/* index.html:1294 — current */
.cdw { opacity: 0; transform: translateY(16px); transition: opacity .65s cubic-bezier(.22, 1, .36, 1), transform .65s cubic-bezier(.22, 1, .36, 1); pointer-events: none }

/* index.html:1446 & 1453 — current */
#intro h2 { ... transition: opacity 1s }
#intro p.hint { ... transition: opacity 1s }
```

## Target

1. Add shared motion tokens in `:root` (`index.html:14-28`):
```css
--ease-out: cubic-bezier(0.23, 1, 0.32, 1);
--ease-in-out: cubic-bezier(0.77, 0, 0.175, 1);
--dur-press: 120ms;
--dur-ui: 250ms;
--dur-overlay: 400ms;
```
2. Update transitions to reference these tokens:
   - `#intro`: `transition: opacity var(--dur-overlay) var(--ease-out), visibility var(--dur-overlay);`
   - `#intro h2`, `#intro p.hint`: `transition: opacity var(--dur-ui) var(--ease-out);`
   - `.rv`: `transition: opacity 280ms var(--ease-out), transform 280ms var(--ease-out);`
   - `.cdw`: `transition: opacity 300ms var(--ease-out), transform 300ms var(--ease-out);`
   - `.card1`: `transition: transform 1.25s var(--ease-out) .35s;`
   - `.cont`: `transition: opacity 450ms var(--ease-out) .55s;`

## Repo conventions to follow

- Design tokens live in `:root` (`index.html:14-28`, e.g., `--bur`, `--gold`).

## Steps

1. Add `--ease-out`, `--ease-in-out`, `--dur-press`, `--dur-ui`, and `--dur-overlay` to `:root` at `index.html:14-24`.
2. Replace the inline `cubic-bezier(.22, 1, .36, 1)` and oversized durations at `index.html:85`, `446`, `1294`, `1446`, `1453`, `1515`, and `1541` with the target values above.

## Boundaries

- Do NOT modify the `requestAnimationFrame` spring parameters in `<script>`.
- Do NOT alter `@media (prefers-reduced-motion: reduce)` behavior.

## Verification

- **Mechanical**: Verify zero remaining occurrences of `cubic-bezier(.22, 1, .36, 1)` or `opacity 1s` in `index.html`.
- **Feel check**: In Chrome DevTools Animations panel at 25% playback, scroll down the page and reveal the scratch card; confirm `.rv` and `.cdw` settle crisply within ~300ms with strong `ease-out` deceleration.
- **Done when**: All CSS transitions use `:root` motion tokens and non-modal UI reveals stay <= 300ms.
