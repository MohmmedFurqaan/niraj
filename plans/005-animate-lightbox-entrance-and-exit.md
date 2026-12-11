# 005 — Animate lightbox (#lb) entrance and exit with opacity and subtle scale

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: MEDIUM
- **Category**: Physicality & origin / Missed opportunities
- **Estimated scope**: 1 file (`index.html`), ~18 lines CSS

## Problem

The photo lightbox `#lb` switches between `display: none` and `display: grid`, causing an abrupt teleport with no entrance or exit motion:

```css
/* index.html:771-791 — current */
#lb {
  position: fixed;
  inset: 0;
  z-index: 90;
  background: rgba(58, 10, 23, .9);
  display: none;
  place-items: center;
  color: var(--champ);
  cursor: pointer;
  padding: 20px;
  text-align: center
}

#lb.on {
  display: grid
}

#lb img {
  max-width: 92vw;
  max-height: 88vh
}
```

## Target

Keep `#lb` as `display: grid` and transition `opacity` + `visibility` on `#lb` and `transform` (`scale(0.95) -> scale(1)`) on `#lb img, #lb > div` in `220ms cubic-bezier(0.23, 1, 0.32, 1)` (never `scale(0)`):

```css
#lb {
  position: fixed;
  inset: 0;
  z-index: 90;
  background: rgba(58, 10, 23, .9);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  display: grid;
  place-items: center;
  color: var(--champ);
  cursor: pointer;
  padding: 20px;
  text-align: center;
  opacity: 0;
  visibility: hidden;
  pointer-events: none;
  transition: opacity 220ms cubic-bezier(0.23, 1, 0.32, 1), visibility 220ms
}

#lb.on {
  opacity: 1;
  visibility: visible;
  pointer-events: auto
}

#lb img,
#lb > div {
  max-width: 92vw;
  max-height: 88vh;
  transform: scale(0.95);
  transition: transform 220ms cubic-bezier(0.23, 1, 0.32, 1)
}

#lb.on img,
#lb.on > div {
  transform: scale(1)
}
```

## Repo conventions to follow

- Overlay visibility pattern matches `#intro` / `#intro.gone` (`index.html:78-92`).

## Steps

1. Replace `#lb`, `#lb.on`, and `#lb img` at `index.html:771-791` with the target CSS above.
2. Add `#lb, #lb img, #lb > div` to `@media(prefers-reduced-motion:reduce)` (`index.html:1031-1037`) so `transform` is disabled and only `200ms` opacity cross-fade remains.
3. Add `#lb { backdrop-filter: none; -webkit-backdrop-filter: none; background: rgba(58, 10, 23, .97); }` to `@media(prefers-reduced-transparency:reduce)` (`index.html:1050-1063`).

## Boundaries

- Do NOT modify the `#lb` click/keydown JS handlers at `index.html:2258-2259`.

## Verification

- **Mechanical**: Toggle `#lb.on` in DevTools or click any `[data-lb]` element and press `Escape` to confirm smooth open/close.
- **Feel check**: In DevTools Animations panel at 25% speed, confirm the image scales from `0.95` to `1.0` (never `0`) with `opacity` in sync, and toggling mid-close reverses smoothly without snapping.
- **Done when**: `#lb` opens and closes smoothly on desktop and mobile with `prefers-reduced-motion` falling back to opacity-only fade.
