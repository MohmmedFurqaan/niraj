# 004 — Stop infinite intro petal and seal ring animations after dismiss

- **Status**: DONE
- **Commit**: uncommitted (not a git repository)
- **Severity**: MEDIUM
- **Category**: Performance
- **Estimated scope**: 1 file (`index.html`), ~8 lines CSS + JS

## Problem

After `#intro` is dismissed (`intro.classList.add('gone')`), the 14 `.petal` elements and `.seal2::after` keep running infinite `@keyframes` animations (`fall` and `ring`) while hidden via `visibility: hidden`:

```css
/* index.html:124-134 — current */
.petal {
  ...
  animation: fall linear infinite
}

/* index.html:1578-1585 — current */
.seal2::after {
  ...
  animation: ring 2.2s infinite
}
```

```js
/* index.html:2039-2050 — current */
function dismissIntro() {
  if (dismissed) return;
  dismissed = true;
  clearTimeout(introTimer);
  intro.classList.add('gone');
  ...
}
```

## Target

1. In CSS, stop `.petal` and `.seal2::after` animations when `#intro.gone` is applied:
```css
#intro.gone .petal,
#intro.gone .seal2::after {
  animation: none;
}
```
2. In `dismissIntro()` (`index.html:2039-2050`), after the `#intro` fade completes (`setTimeout(() => { if (pe) pe.innerHTML = ''; }, 500)`), clear the petal DOM nodes so zero offscreen animated nodes remain.

## Repo conventions to follow

- Intro cleanup lives in `dismissIntro()` (`index.html:2039-2050`).

## Steps

1. Add `#intro.gone .petal, #intro.gone .seal2::after { animation: none; }` right after `#intro.gone` at `index.html:92`.
2. In `dismissIntro()` (`index.html:2039-2050`), schedule `setTimeout(() => { pe.innerHTML = ''; }, 500)` to remove petal nodes after `#intro` finishes fading out.

## Boundaries

- Do NOT alter the `#intro` opening sequence or `#skipIntro` behavior.

## Verification

- **Mechanical**: After dismissing `#intro`, inspect `#petals` in DevTools Elements panel (`$('#petals').children.length === 0`) and confirm `Animations` panel shows zero active infinite animations.
- **Feel check**: Tap `#seal` or `#skipIntro` and confirm `#intro` fades out smoothly without popping petals away prematurely before the fade completes.
- **Done when**: Zero infinite animations remain running after `#intro` is dismissed.
